---
review_id: "013"
date: 2026-12-24
domain: sre
topic: "Measuring Service Resilience During Kubernetes Pod Loss"
difficulty: intermediate
prerequisites: ["Kubernetes Deployment and ReplicaSet", "ClusterIP and EndpointSlice", "Readiness Probe"]
related_topics: ["Fault Injection", "Steady-State Hypothesis", "Blast Radius", "EndpointSlice", "Pod Termination", "Pod Disruption Budget"]
estimated_minutes: 15
---

# #013 Pod 손실 실험으로 Kubernetes 서비스 복구 측정하기

## 1. 학습 목표

- Pod 하나를 잃는 실험에서 사용자 요청 성공률과 복제본 복구 시간을 각각 측정한다.
- Pod 삭제 이후 엔드포인트 변경과 대체 Pod 준비가 어떻게 진행되는지 설명한다.
- 실험 대상, 중단 기준, 종료 시 확인할 상태를 사전에 정한다.

## 2. 선수 지식

Deployment의 ReplicaSet은 원하는 수의 Pod를 유지한다. Service의 EndpointSlice는 백엔드 주소와 준비 상태를 표현한다. Pod가 제거될 때 이 상태가 사용자 연결에 어떻게 반영되는지가 이번 회차의 관심사다. [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)

## 3. 해결하려는 문제

복제본 두 개가 평소에 정상이어도 하나를 잃는 동안 사용자 요청이 성공하는지는 별도 검증이 필요하다. 나머지 복제본이 요청을 받아야 하고, Service의 백엔드 상태도 바뀌어야 한다. Pod 한 개를 정상 삭제하는 실험으로 사용자 경로와 제어 평면이 각각 어떻게 반응하는지 관찰할 수 있다.

## 4. 핵심 개념

| 항목 | 이 실험에서의 의미 |
|---|---|
| 정상 상태 가설 (Steady-state hypothesis) | Pod 한 개가 사라져도 남은 Pod가 새 요청에 응답한다. 대체 Pod가 준비되면 다시 두 백엔드로 서비스한다. |
| 영향 범위 (Blast radius) | 전용 테스트 클러스터와 전용 네임스페이스의 테스트 Pod 한 개. |
| 사용자 지표 | Service를 통한 새 HTTP 요청의 성공률과 연속 실패 횟수. |
| 복구 시간 | 삭제 요청을 시작한 시각부터 새 Pod가 준비되고 EndpointSlice에 준비된 백엔드가 두 개로 돌아올 때까지의 시간. |

실험 기준은 서비스 요구사항에 맞춰 정한다. 이 문서의 숫자는 실습용이며, 실제 운영 목표는 별도로 정해야 한다.

## 5. 내부 동작

1. **삭제 요청이 수락된다.** API의 기존 Pod에 삭제 시각이 기록된다. kubelet은 유예 시간 안에서 컨테이너 종료 절차를 진행한다.
2. **Service 대상이 바뀐다.** 해당 엔드포인트가 한동안 EndpointSlice에 남아 `terminating: true`, `ready: false`로 표시될 수 있다. 이 실습처럼 준비된 다른 엔드포인트가 있으면 노드의 Service 전달 상태가 갱신된 뒤 새 연결은 남은 백엔드로 향한다.
3. **대체 Pod가 준비된다.** ReplicaSet이 원하는 복제본 수를 맞추기 위해 대체 Pod를 만든다. 스케줄링, 샌드박스 네트워크, 앱 시작, readiness를 거친 뒤 새 주소가 Service 전달에 쓰일 수 있다.

엔드포인트 갱신과 대체 Pod 생성은 서로 독립적으로 진행될 수 있다. 기존 TCP 연결의 종료나 중간 실패는 앱 종료 절차와 데이터 경로에 따라 달라진다. 그래서 새 연결의 결과와 기존 연결 유지 여부를 함께 검증하려면 두 종류의 요청을 따로 관측해야 한다.

## 6. 다른 기술과의 연결

대체 Pod의 시작이 늦으면 생성 이벤트에서 스케줄링, 이미지 받기, 샌드박스 네트워크 등 어느 단계가 오래 걸리는지 확인한다. Pod는 준비됐는데 Service에 반영이 늦으면 EndpointSlice와 노드별 전달 상태를 대조한다. [#010 CNI와 Pod 네트워크 연결](2026-12-21-010-cni-pod-network-attachment.md)

## 7. 적용 예시

두 백엔드가 있는 HTTP API가 있다. 실습에서는 삭제 전 요청 10건으로 기준 상태를 잡고, 삭제 직후와 복구 이후의 새 요청을 시간순으로 기록한다.

| 실습 판정 | 예시 기준 |
|---|---|
| 시작 조건 | 백엔드 두 개가 준비 상태이고, 기준 요청 10건이 모두 성공함 |
| 가용성 가설 | 삭제 구간에 Service 요청 실패가 관측되지 않음 |
| 복구 목표 | 삭제 요청부터 60초 안에 새 Pod와 기존 Pod가 모두 준비된 엔드포인트로 관측됨 |
| 중단 기준 | 요청이 3회 연속 실패하거나 준비된 엔드포인트가 0개가 되면 추가 주입 없이 관측과 복구로 전환 |

삭제 한 번은 실행 후 되돌릴 수 없으므로 중단은 다음 주입을 멈추고 서비스 상태를 복구하는 것을 뜻한다. 준비된 백엔드가 한 개도 없다면 남은 Pod의 상태와 대체 Pod 이벤트를 바로 확인한다.

## 8. 도입 기준

- 복제본을 하나 잃어도 사용자 트래픽을 유지해야 하는 서비스에서 이 실험이 적합하다.
- 직접 Pod 삭제는 정상 종료와 교체를 검증하는 데 쓸 수 있다. 노드 단절이나 강제 프로세스 종료에서의 동작을 알아야 한다면 그 조건에 맞는 별도 실험을 설계한다.
- 첫 실험은 공유 워크로드와 분리된 테스트 클러스터에서 한 Pod만 대상으로 잡는다.

## 9. 대안과 트레이드오프

| 방식 | 검증하는 범위 | 운영 고려점 |
|---|---|---|
| 준비 상태만 변경 | 기존 Pod의 Service 백엔드 제외 | 스케줄링과 대체 Pod 생성은 관찰 범위 밖 |
| Pod 정상 삭제 | 종료와 교체 중의 Service 응답 | 직접 삭제는 Pod Disruption Budget(PDB)의 제한을 우회하므로 실험자가 대상을 제한 |
| Eviction API로 제거 | PDB가 적용되는 계획된 제거 | 현재 가용 복제본 수와 PDB에 따라 요청이 거절될 수 있음 |

## 10. 장애 분석

| 관측 | 확인할 가설 |
|---|---|
| 삭제 직후 소수 요청만 실패 | 앱 종료와 Service 전달 갱신의 시간차를 의심한다. 실패 시각을 삭제 시각, EndpointSlice 조건 변경, 앱 종료 로그와 비교한다. |
| 남은 Pod가 준비 상태인데 반복적으로 실패 | 같은 클라이언트에서 남은 Pod IP와 Service를 비교해 앱·Pod 경로와 Service 전달을 좁힌다. |
| 요청은 계속 성공하지만 대체 Pod가 오래 준비되지 않음 | 복제본 복구 지연이다. 대체 Pod의 Events와 readiness 실패 사유를 먼저 확인한다. |
| 실험 내내 요청이 성공하지만 응답 지연이 증가 | 남은 한 Pod의 처리 용량과 클라이언트가 관측한 응답 시간을 기준 상태와 대조한다. |

클라이언트가 낮은 빈도로 요청하면 짧은 중단을 놓칠 수 있다. 결과에는 측정 빈도와 테스트 부하를 함께 기록한다.

## 11. 실습

전용 테스트 클러스터에서 #009의 두 복제본과 `review-client`를 다시 만든다. #009의 정리 명령은 실험 완료 후 실행한다. 아래 `kind-infra-lab`은 예시 kubeconfig 문맥 이름이다. 세 터미널에서 같은 문맥을 사용한다.

**터미널 1**에서 Service에 새 HTTP 요청을 반복해 결과와 응답 Pod의 호스트명을 기록한다. 기준 요청이 최소 10번 성공한 뒤 주입을 시작한다. 이 샘플러는 요청 후 1초를 기다리므로 실제 간격은 응답 시간에 따라 달라진다.

```bash
kubectl --context kind-infra-lab -n infra009-lab exec review-client -- sh -c '
  while true; do
    timestamp=$(date -u +%FT%TZ)
    if backend=$(wget -T 2 -qO- http://review-web/); then
      printf "%s ok %s\n" "$timestamp" "$backend"
    else
      printf "%s failed\n" "$timestamp"
    fi
    sleep 1
  done
'
```

**터미널 2**에서 Service 백엔드 상태를 지켜본다. `-w`를 켜기 전 출력에서 준비된 엔드포인트가 두 개 있는지 확인한다.

```bash
kubectl --context kind-infra-lab -n infra009-lab get endpointslices \
  -l kubernetes.io/service-name=review-web -o yaml -w
```

**터미널 3**에서 대상 Pod를 확인한 뒤 한 개만 정상 삭제한다. `<pod-name>`을 실제 이름으로 바꾸고 삭제 요청 직전 시각을 기록한다.

```bash
kubectl --context kind-infra-lab -n infra009-lab get pod -l app=review-web -o wide
date -u +%FT%TZ
kubectl --context kind-infra-lab -n infra009-lab delete pod '<pod-name>' --wait=false
kubectl --context kind-infra-lab -n infra009-lab get pod -l app=review-web -o wide -w
```

예상 결과는 준비된 엔드포인트가 일시적으로 하나가 되고, 대체 Pod가 준비되면 두 개로 회복되는 것이다. 전환이 빠르면 중간 상태를 관측하기 어려울 수 있다. 요청 로그의 실패 수와 EndpointSlice 회복 시각을 따로 기록한다. 관측을 끝내면 각 터미널에서 Ctrl+C로 중지한다. 이 환경에는 `kubectl`이 없어 실제 클러스터 실험 결과는 확인하지 못했다.

## 12. 간격 반복

- 준비 상태가 바뀐 Pod가 EndpointSlice에 남아 있을 때 새 연결이 어느 Pod로 가는가? [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)
- 대체 Pod가 IP를 얻기 전 샌드박스 오류를 보이면 어느 지점에서 확인할 것인가? [#010 CNI](2026-12-21-010-cni-pod-network-attachment.md)

## 13. Active Recall

1. 복제본이 다시 두 개라는 결과만으로 사용자 중단이 없었다고 말할 수 있는가? 필요한 증거를 설명하라.
2. 대체 Pod가 이미 만들어졌지만 EndpointSlice에는 준비된 엔드포인트가 하나다. 가능한 이유를 두 개 말하라.
3. 허용 중단 예산이 있는 서비스에서 `kubectl delete pod`가 실험 범위를 대신 제한해 주는가?

## 14. 기술 면접 질문

1. Pod 손실 직후 2초간만 HTTP 오류가 난다. 종료 순서와 엔드포인트 반영 지연 중 무엇이 영향을 주는지 어떻게 확인하겠는가?
2. 두 복제본 중 한 대를 잃어도 실습 요청은 정상이다. 이를 실제 가용성 목표에 적용하려면 어떤 조건으로 반복 검증하겠는가?

## 15. 핵심 정리

- 요청 성공률과 백엔드 복구 시간을 각각 관측한다.
- Pod 종료, EndpointSlice 반영, 대체 Pod 준비를 시간순으로 연결해 실패 구간을 찾는다.
- 영향 범위와 중단 기준을 정한 뒤 한 번에 한 Pod만 대상으로 실험한다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — 반영 후 새 연결은 남은 준비 백엔드로 향한다. 대체 Pod에 IP가 없다면 생성 이벤트와 노드의 런타임·CNI 로그를 확인한다.
- **Active Recall 1** — 삭제 구간 전후 동일한 관측 지점에서 보낸 새 요청의 결과와 시각이 필요하다. 복제본 수는 회복 여부를 알려 준다.
- **Active Recall 2** — 대체 앱의 readiness가 아직 통과하지 않았거나, 통과했지만 EndpointSlice에 아직 반영되지 않았을 수 있다.
- **Active Recall 3** — 직접 Pod 삭제는 PDB 제한을 우회한다. 전용 네임스페이스와 명시한 한 개의 Pod로 실험 범위를 제한한다.
- **면접 1** — 실패한 요청과 기존 Pod 종료 로그, EndpointSlice 조건을 같은 시간축에 놓는다. 필요하면 새 연결의 대상 Pod까지 기록해 죽는 Pod를 계속 선택했는지 확인한다.
- **면접 2** — 대표 트래픽 양과 지연 기준을 정한다. 노드 배치, 긴 연결, 동일 노드 장애 등 필요한 조건을 하나씩 바꾸며 결과를 비교한다.

</details>

## 16. 참고 자료

- Principles of Chaos Engineering. 정상 상태 가설과 영향 범위 제한. <https://principlesofchaos.org/>
- Kubernetes Documentation, Pod Lifecycle. 유예 종료와 엔드포인트 조건. <https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/>
- Kubernetes Documentation, ReplicaSet. 원하는 복제본 수 유지. <https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/>
- Kubernetes Documentation, Pod Disruptions. 직접 삭제, Eviction API와 PDB 적용 범위. <https://kubernetes.io/docs/concepts/workloads/pods/disruptions/>
- Kubernetes Documentation, EndpointSlices. `ready`, `serving`, `terminating` 조건. <https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/>
