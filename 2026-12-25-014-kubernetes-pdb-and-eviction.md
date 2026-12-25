---
review_id: "014"
date: 2026-12-25
domain: platform
topic: "Kubernetes Pod Disruption Budgets and the Eviction API"
difficulty: intermediate
prerequisites: ["Kubernetes Deployment and ReplicaSet", "Pod readiness", "Kubernetes Pod loss and recovery"]
related_topics: ["Pod Disruption Budget", "Eviction API", "Node Drain", "Voluntary Disruption", "EndpointSlice"]
estimated_minutes: 15
---

# #014 Kubernetes PDB와 Eviction API

## 1. 학습 목표

- 계획된 노드 점검에서 제거할 수 있는 Pod 수를 예측한다.
- PDB 상태와 Eviction API 응답으로 drain이 멈춘 이유를 진단한다.
- 복제본 수와 배치 여유를 함께 고려해 점검 순서를 결정한다.

## 2. 선수 지식

ReplicaSet은 원하는 복제본 수를 유지하고 Service는 백엔드의 준비 상태를 반영한다. 앞선 실험에서는 Pod 한 개를 직접 삭제한 뒤 사용자 요청과 복제본 회복을 관측했다. 이번에는 제거 요청이 승인되기 전에 Kubernetes가 검사하는 조건을 살펴본다. [#013 Pod 손실 실험](2026-12-24-013-kubernetes-pod-loss-fault-injection.md)

## 3. 해결하려는 문제

노드를 점검하려면 그 노드의 Pod를 다른 곳에서 다시 띄워야 한다. 실행 중인 복제본을 동시에 너무 많이 내리면 남은 Pod가 트래픽을 감당하지 못할 수 있다. Pod Disruption Budget(PDB)은 정책을 따르는 제거 요청 중에서, 준비된 Pod 수가 설정한 하한보다 낮아질 요청을 제한한다.

## 4. 핵심 개념

| 항목 | 의미 |
|---|---|
| PDB 셀렉터 | 같은 네임스페이스에서 예산을 적용할 Pod를 선택한다. |
| `minAvailable` | 제거 이후에도 유지하려는 건강한 Pod 수 또는 비율. |
| `maxUnavailable` | 허용할 비가용 복제본 수 또는 비율. `minAvailable`과 둘 중 하나를 선언한다. |
| `status.disruptionsAllowed` | 현재 PDB가 허용할 수 있다고 계산한 추가 중단 수. |
| Eviction API | API 서버에 특정 Pod의 정책 적용 제거를 요청하는 인터페이스. |

PDB가 건강한 Pod를 셀 때는 Pod의 `Ready` 조건을 사용한다. Service에서 관측한 HTTP 성공률은 실제 사용자 경로를 측정하는 별도 지표다.

## 5. 내부 동작

1. **예산 계산.** 컨트롤러가 선택한 Pod의 준비 상태와 PDB 사양을 읽어 `currentHealthy`, `desiredHealthy`, `disruptionsAllowed`를 갱신한다.
2. **제거 요청.** 일반적인 `kubectl drain`은 지원되는 클러스터에서 Eviction API를 사용해 Pod별 제거를 요청한다. API 서버가 정책과 현재 상태를 검사한다.
3. **허용 또는 대기.** 건강한 Pod를 하나 더 제거할 여유가 없으면 PDB 때문에 HTTP 429가 반환될 수 있다. API 속도 제한도 429를 반환할 수 있으므로 응답 메시지를 함께 읽는다. 허용되면 종료 절차가 시작되고, 후속 제거 요청은 갱신된 예산을 기준으로 판단한다.
4. **복구.** Deployment가 새 Pod를 만들고 준비 상태가 반영되면 예산에 다시 여유가 생길 수 있다. 준비 상태와 PDB 상태가 언제 갱신되는지 관측한다.

직접 Pod 삭제와 갑작스러운 노드 손실에는 Eviction API의 사전 제한이 적용되지 않는다. 노드 손실로 이미 비가용이 된 Pod는 그 뒤의 예산 계산에 영향을 줄 수 있다.

## 6. 다른 기술과의 연결

PDB는 계획된 제거를 제한한다. ReplicaSet은 대체 Pod를 만들고, 스케줄러는 이를 배치한다. Service는 EndpointSlice 상태를 사용해 준비된 백엔드에 연결을 보낸다. 빈 노드가 없거나 새 Pod가 준비되지 못하면 PDB가 제거를 막는 동안에도 복구가 지연될 수 있다. [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)

## 7. 적용 예시

Deployment의 모든 Pod를 하나의 PDB가 선택하고, `minAvailable: 2`라고 하자. 다른 제거가 진행 중이지 않고 PDB 상태가 현재 Pod 상태를 반영했다고 가정한다.

| 원하는 복제본 | 현재 Ready | 추가로 허용되는 중단 | 건강한 Pod의 제거 요청 |
|---:|---:|---:|---|
| 2 | 2 | 0 | 거부될 것으로 예상 |
| 3 | 2 | 0 | 거부될 것으로 예상 |
| 3 | 3 | 1 | 한 개가 허용될 것으로 예상 |

복제본을 3개로 늘렸어도 세 번째 Pod가 준비되기 전까지 여유는 생기지 않는다. 점검 전에 추가 Pod가 들어갈 노드 자원과 배치 조건을 확인한다.

## 8. 도입 기준

- 노드 점검과 같은 자발적 중단 중 최소 복제본을 지켜야 하는 워크로드에 적용한다.
- 복제본 하나를 유지하면서 정상 제거도 허용하려면 점검 전에 다른 위치에 복제본을 준비할 수 있어야 한다.
- 노드나 가용 영역 장애까지 견뎌야 하면 복제본의 배치와 용량을 별도로 설계한다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 조건 | 운영 비용 |
|---|---|---|
| 고정 `minAvailable` | 최소 처리량이 고정된 복제본 수와 연결됨 | 확장·축소 뒤에도 하한이 같은 의미인지 점검 |
| `maxUnavailable` | 원하는 복제본 수에 맞춰 허용 중단을 계산하고 싶음 | 퍼센트는 올림 처리되므로 소수 복제본에서 허용 수를 확인 |
| 점검 전에 복제본 또는 노드 용량 확보 | 기본 예산에 제거 여유가 부족함 | 일시적으로 자원을 더 사용하고 새 Pod 준비 시간을 기다림 |

## 10. 장애 분석

| 관측 | 확인할 가설 |
|---|---|
| drain이 429를 반복한다. | 응답이 PDB 위반인지 읽고 `disruptionsAllowed`와 일치하는지 확인한다. |
| 원하는 복제본을 늘렸지만 `currentHealthy`는 그대로다. | 새 Pod의 `Pending`, 이미지 시작, readiness 상태와 Events를 확인한다. |
| 준비된 Pod 수와 PDB의 건강한 수가 다르다. | 같은 네임스페이스에서 PDB가 선택한 라벨과 상태 갱신 시점을 대조한다. |
| 제거는 허용됐지만 사용자 요청이 실패한다. | 기존 연결의 종료, Service 엔드포인트 반영 시점과 남은 Pod의 용량을 확인한다. |

준비에 실패한 Pod가 점검을 막는 경우에는 `unhealthyPodEvictionPolicy`도 확인한다. 부팅 장애를 해결할지, 해당 워크로드의 비정상 Pod 제거 정책을 조정할지는 복구 요구사항과 남은 복제본을 기준으로 판단한다.

## 11. 실습

전용 테스트 클러스터에서 #009의 두 복제본을 다시 띄운다. 아래 예시는 kubeconfig 문맥 `kind-infra-lab`과 전용 네임스페이스 `infra009-lab`을 사용한다. 각 값은 본인 테스트 환경에 맞춘다. 실제 노드를 drain하는 대신 Pod 한 개에 대해 Eviction API를 호출한다.

```bash
kubectl --context kind-infra-lab -n infra009-lab create pdb review-web-budget \
  --selector=app=review-web --min-available=2
kubectl --context kind-infra-lab -n infra009-lab get pdb review-web-budget -o yaml
kubectl --context kind-infra-lab -n infra009-lab get pods -l app=review-web
```

PDB가 준비 상태의 두 Pod를 집계한 뒤, 그중 한 개의 이름을 `pod`에 지정한다. 요청의 대상은 그 한 Pod로 제한한다.

```bash
pod='replace-with-ready-pod-name'
kubectl --context kind-infra-lab create \
  --raw "/api/v1/namespaces/infra009-lab/pods/$pod/eviction" -f - <<EOF
{
  "apiVersion": "policy/v1",
  "kind": "Eviction",
  "metadata": {"name": "$pod", "namespace": "infra009-lab"}
}
EOF
```

첫 요청은 PDB 위반으로 거부될 것으로 예상한다. 그다음 여유 용량이 있는 테스트 환경에서 Deployment를 3개로 확장한다. 준비된 Pod 세 개와 `disruptionsAllowed: 1`을 확인한 뒤 같은 Pod에 제거 요청을 한 번 보낸다.

```bash
kubectl --context kind-infra-lab -n infra009-lab scale deployment/review-web --replicas=3
kubectl --context kind-infra-lab -n infra009-lab rollout status deployment/review-web --timeout=90s
kubectl --context kind-infra-lab -n infra009-lab get pdb review-web-budget -o yaml
```

두 번째 요청이 수락되면 선택한 Pod가 종료되고 대체 복제본이 만들어질 것으로 예상한다. 준비에 실패하거나 예산이 계속 0이면 해당 Pod의 Events를 먼저 확인한다. 실습이 끝나면 테스트 네임스페이스를 정리한다. 이 환경에는 `kubectl`이 없어 실제 API 응답은 확인하지 못했다.

## 12. 간격 반복

- 1일 복습. 계획된 제거가 허용된 뒤 사용자 가용성은 어떤 관측으로 입증할 수 있는가? [#013 Pod 손실 실험](2026-12-24-013-kubernetes-pod-loss-fault-injection.md)
- 개념 연결. 새 Pod가 준비된 뒤 어느 상태가 변해야 Service 백엔드로 선택되는가? [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)

## 13. Active Recall

1. 복제본은 4개, Ready는 3개, `minAvailable: 3`이다. 정상 Pod를 하나 더 제거할 수 있는가?
2. PDB의 허용 중단 수가 0일 때, 직접 Pod 삭제와 Eviction API의 결과가 왜 달라질 수 있는가?
3. 복제본을 확장했는데 drain이 계속 대기한다. 어떤 상태를 어떤 순서로 확인할 것인가?

## 14. 기술 면접 질문

1. 노드 점검을 앞두고 PDB는 0을 표시하며 남은 노드의 자원도 부족하다. 서비스의 하한을 지키면서 점검 계획을 어떻게 바꿀 것인가?
2. 팀이 PDB를 설정했으니 단일 노드 장애에도 서비스가 유지된다고 판단했다. 어떤 배치 조건과 사용자 관측이 더 필요한가?

## 15. 핵심 정리

- PDB는 올바른 Pod를 선택하고 건강한 복제본을 기준으로 계획된 제거를 제한한다.
- 429가 보이면 응답 메시지, PDB 상태, 대체 Pod의 준비 상태를 함께 본다.
- 노드 점검에 필요한 여유는 PDB뿐 아니라 용량과 복제본 배치에서 확보한다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — 제거 구간 전후의 실제 요청을 관측한다. 새 Pod가 준비되면 EndpointSlice의 조건과 노드의 Service 전달 상태에 반영돼야 한다.
- **Active Recall 1** — 준비된 수가 하한과 같아 정상 Pod를 하나 더 제거할 여유는 0이다.
- **Active Recall 2** — 직접 삭제에는 Eviction API의 PDB 검사가 적용되지 않는다.
- **Active Recall 3** — 원하는 복제본 수, 새 Pod 배치·readiness, 현재 PDB의 `currentHealthy`와 `disruptionsAllowed`, 제거 요청 오류를 차례로 확인한다.
- **면접 1** — 먼저 다른 노드에서 예약 가능 용량을 확보하고 추가 복제본이 준비된 뒤 점검을 재개한다. 용량 확보가 불가능하면 점검 범위나 시점을 조정한다.
- **면접 2** — 같은 노드에 복제본이 몰렸는지, 살아남은 노드가 트래픽을 받을 수 있는지, 실제 요청 결과와 복제본 복구 시간이 요구사항을 만족하는지 확인한다.

</details>

## 16. 참고 자료

- Kubernetes Documentation, Specifying a Disruption Budget. 셀렉터, 상태 계산, 퍼센트 처리와 비정상 Pod 정책. <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>
- Kubernetes Documentation, API-initiated Eviction. Eviction 요청과 429 응답 의미. <https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/>
- Kubernetes Documentation, Pod Disruptions. 자발적 중단과 PDB 적용 범위. <https://kubernetes.io/docs/concepts/workloads/pods/disruptions/>
- Kubernetes kubectl Reference, drain. 노드 점검과 Eviction API 사용. <https://kubernetes.io/docs/reference/kubectl/generated/kubectl_drain/>
