---
review_id: "015"
date: 2026-12-26
domain: platform
topic: "Kubernetes Pod Topology Spread Constraints"
difficulty: intermediate
prerequisites: ["Kubernetes Deployment and ReplicaSet", "Kubernetes Pod loss and recovery", "Pod Disruption Budget"]
related_topics: ["kube-scheduler", "Failure Domain", "Node Affinity", "Pod Anti-affinity", "Pod Disruption Budget", "Node Drain"]
estimated_minutes: 15
---

# #015 Kubernetes Pod 토폴로지 분산 제약

## 1. 학습 목표

- 장애 도메인(failure domain)을 기준으로 복제본 배치 요구사항을 표현한다.
- 현재 도메인별 Pod 수로 새 Pod가 배치될 수 있는 위치를 계산한다.
- 영역 장애 이후 분산 조건과 복구 가능 용량이 충돌할 때 판단 근거를 제시한다.

## 2. 선수 지식

ReplicaSet은 원하는 복제본 수를 맞추기 위해 Pod를 생성하고, kube-scheduler는 새 Pod에 노드를 배정한다. 복제본을 만들었다는 사실과 실제로 노드에 배정되어 준비 상태(Ready)에 도달했다는 사실을 구분해 보자. 계획된 퇴거의 승인 조건은 [#014 PDB와 Eviction API](2026-12-25-014-kubernetes-pdb-and-eviction.md)에서 복습할 수 있다.

## 3. 해결하려는 문제

서비스 복제본 세 개가 한 노드에 몰리면 노드 하나의 장애로 모두 사라질 수 있다. 영역 단위 장애까지 고려한다면 서로 다른 노드가 같은 영역에 있다는 사실도 중요하다. 배치 정책을 고르기 전에 어떤 장애에서 복제본 몇 개가 살아남아야 하는지, 장애 동안 살아남은 영역에 일시적으로 복제본을 집중시킬 수 있는지 정한다.

## 4. 핵심 개념

| 항목 | 스케줄러가 사용하는 정보 |
|---|---|
| `topologyKey` | 노드 레이블 키. 같은 키의 값이 같은 노드들이 하나의 도메인을 이룬다. 예를 들어 `topology.kubernetes.io/zone`은 영역, `kubernetes.io/hostname`은 일반적으로 노드 단위다. |
| `labelSelector` | 들어오는 Pod와 같은 네임스페이스에서 분산 계산에 포함할 기존 Pod를 고른다. Deployment의 Pod 템플릿 레이블과 일치하는지 확인한다. |
| `maxSkew` | `DoNotSchedule`에서 배치 후 후보 도메인의 Pod 수와 계산 기준 최솟값 사이에 허용하는 최대 차이다. |
| `whenUnsatisfiable` | `DoNotSchedule`은 조건을 위반하는 후보를 제외한다. `ScheduleAnyway`는 균형을 개선하는 후보를 점수에서 우대하며 다른 스케줄링 조건도 계속 적용된다. |
| `minDomains` | `DoNotSchedule`과 함께 쓴다. 계산 대상 도메인 수가 이 값보다 작으면 최솟값을 0으로 둔다. 생략 시 1을 사용한다. |

스케줄러는 클러스터에 등록된 노드의 레이블에서 도메인을 파악한다. 계산 대상은 `nodeAffinityPolicy`와 `nodeTaintsPolicy` 등의 영향을 받는다. 계산에 포함된 도메인에도 새 Pod의 CPU 요청을 충족하는 노드가 없을 수 있다. [Kubernetes Pod Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

## 5. 내부 작동 원리

단일 제약과 `DoNotSchedule`을 가정하고, 새 Pod도 셀렉터에 일치한다고 하자.

1. 스케줄러는 토폴로지 레이블로 계산 대상 노드를 묶고 도메인별로 셀렉터에 맞는 기존 Pod를 센다.
2. 도메인이 `minDomains` 이상이면 현재 카운트 중 최솟값을 사용한다. 그보다 적으면 0을 사용한다.
3. 후보 노드의 도메인에 새 Pod 한 개를 더한 뒤 **후보 도메인의 배치 후 카운트 − 배치 전 기준 최솟값**을 계산한다. 차이가 `maxSkew` 이하면 이 제약을 통과한다.
4. CPU·메모리, taint, affinity 등 다른 필터까지 통과한 노드가 있어야 스케줄러가 노드를 선택할 수 있다. 통과한 노드가 없으면 Pod는 노드 배정을 기다린다. 하드 분산 제약이 여러 개면 각각을 충족해야 한다.

예를 들어 A/B/C 영역에 각각 `2/1/1`개가 있고 `maxSkew: 1`이면 기준 최솟값은 1이다. A에 배치하면 `3 − 1 = 2`여서 탈락하고, B와 C는 `2 − 1 = 1`이므로 이 제약을 통과한다. 이미 실행 중인 Pod의 이동은 이 배치 결정에서 일어나지 않는다. [kube-scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)

## 6. 다른 기술과의 관계

- **PDB**는 계획된 퇴거의 승인 여부를 판단한다. 토폴로지 분산은 새 Pod의 배치에 관여한다. 퇴거가 승인되어도 교체 Pod의 배치나 준비 상태는 별도로 확인한다.
- **Node Affinity**는 Pod가 갈 수 있는 노드를 레이블로 좁힌다. 그 결과 영역 수가 줄면 같은 분산 설정으로도 결과가 달라질 수 있다.
- **Service와 EndpointSlice**를 확인하면 배치 이후 실제 요청을 받을 준비된 엔드포인트 수를 관찰할 수 있다. 분산 계산은 셀렉터로 Pod를 세므로 준비 상태 기준 집계와 다를 수 있다. [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)

## 7. 실무 예시

복제본 세 개를 A/B/C에 하나씩 둔다. 영역 하나가 사라지면 두 개가 남는다. 이 두 개로 목표 요청량을 감당할 수 있는지는 부하 테스트로 확인해야 한다. 배치의 효과는 영역 장애 시 동시에 잃는 복제본 수를 줄이는 데 있다.

C의 노드가 계산 대상에서 모두 제외되고 C의 복제본을 대체할 Pod가 생겼다고 하자. A와 B에 하나씩 있고 `minDomains: 3`, `maxSkew: 1`이면 기준은 0이다. 새 Pod를 어느 쪽에 넣어도 `2 − 0 = 2`여서 배치되지 않는다. 같은 상태에서 `minDomains`를 생략하면 기준은 1이고 `2 − 1 = 1`이어서 두 영역 모두 분산 필터를 통과한다. 두 계산 모두 A와 B에 다른 스케줄링 조건을 만족하는 노드가 있다는 가정이 필요하다.

## 8. 도입 기준

영역 하나의 장애를 견뎌야 하는 서비스라면 영역 레이블, 복제본 수, 영역별 여유 용량을 함께 설계한다. 정책에서 분산을 강제하는 경우, 장애 중 교체 Pod를 대기시켜도 남은 처리 용량이 허용 범위인지 확인한다. 단일 노드 개발 환경이나 중단을 허용하는 단일 복제본 작업에서는 추가 분산 제약의 실익이 작다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 요구사항과 비용 |
|---|---|
| `DoNotSchedule` | 편중 정도에 상한이 필요하다. 여유 노드가 있어도 위치가 맞지 않으면 배포나 복구가 지연될 수 있다. |
| `ScheduleAnyway` | 정상 시 분산을 선호하고 자원이 부족할 때 배치를 허용한다. 실제 편중 정도는 배치 결과로 확인해야 한다. |
| 필수 Pod Anti-affinity | 같은 도메인에 일치하는 복제본을 함께 두지 않는 규칙에 적합하다. 영역보다 복제본이 많아지면 이 규칙을 유지하려면 영역을 추가해야 한다. |

노드와 영역 모두에서 목표가 있다면 각각의 제약이 제공하는 장애 격리 효과를 검토한다. 유지 비용에는 예비 용량, 영역 간 통신 비용과 지연, 롤아웃 지연 시 원인 분석이 포함된다. [Inter-pod affinity and anti-affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity)

## 10. 장애 분석

1. **증상** — 영역 장애 이후 교체 Pod가 Pending이다.
2. **관측** — Pod에 노드가 배정됐는지 확인한 뒤, `FailedScheduling` 이벤트에서 분산 제약과 자원 부족 관련 사유를 읽는다.
3. **가설** — 계산 대상 도메인이 줄어 기준 최솟값이 0이 되었고, 나머지 영역은 새 Pod를 받으면 `maxSkew`를 초과한다.
4. **검증** — 노드의 실제 레이블, affinity와 taint 정책, Pod 셀렉터 및 일치하는 Pod의 위치로 §5의 계산을 재현한다. 계산상 통과하는 노드가 있다면 리소스 요청이나 taint 등 나머지 필터를 검사한다.
5. **조치** — 가설이 확인되면 요구사항에 맞게 부족한 도메인의 용량을 복구하거나, 장애 중 임시 편중을 허용할지 판단해 Deployment 템플릿을 검토한다. 이후 Pod 배정과 Ready 엔드포인트 수를 다시 확인한다.

## 11. 실습과 검증

Python 3에서 단일 하드 제약을 계산한다. 아래 입력은 셀렉터에 일치하는 Pod 수이며, 새 Pod도 같은 셀렉터에 일치한다. 결과는 분산 필터를 통과한 도메인이다.

```python
def passing_domains(counts, min_domains, max_skew):
    baseline = min(counts.values()) if len(counts) >= min_domains else 0
    return [
        domain
        for domain, count in counts.items()
        if count + 1 - baseline <= max_skew
    ]


assert passing_domains({"A": 2, "B": 1, "C": 1}, 3, 1) == ["B", "C"]
assert passing_domains({"A": 1, "B": 1}, 3, 1) == []
assert passing_domains({"A": 1, "B": 1}, 1, 1) == ["A", "B"]
assert passing_domains({"A": 1, "B": 1, "C": 0}, 3, 1) == ["C"]
```

네 번째 사례는 C 영역에 계산 대상 노드가 남아 있고 일치하는 Pod가 0개일 때의 예상이다. 같은 C 영역이 계산 대상에서 사라지면 두 번째 사례가 된다. Docker나 Kubernetes 없이 계산을 확인할 수 있다.

테스트 클러스터에서는 아래 조회를 사용한다. 실습 네임스페이스를 기존 kubeconfig에 지정하고 `POD_NAME`을 Pending Pod 이름으로 설정한다. 예시는 `app=api`가 실제 셀렉터인 경우다.

```bash
kubectl get nodes -L topology.kubernetes.io/zone
kubectl get pods -l app=api -o wide
kubectl describe pod "${POD_NAME}"
```

첫 명령은 노드와 영역 레이블, 두 번째는 일치하는 Pod의 노드 배정, 세 번째는 배치 실패 이벤트 확인용이다. 클러스터에서 관측할 결과는 구성과 버전에 따라 달라진다. 위 Python 모델은 개념 검증용이며 실제 클러스터 실습은 수행하지 않았다. `minDomains`의 이전 버전 지원 여부는 공식 문서에서 확인한다. [Pod Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

## 12. 간격 반복

- **1일 전 #014** — 퇴거가 승인된 뒤에도 교체 Pod가 Pending일 수 있는 이유를 설명한다. [PDB와 Eviction API](2026-12-25-014-kubernetes-pdb-and-eviction.md)
- **7일 전 #008** — FDB와 스케줄러가 각각 어떤 입력으로 전달 포트와 배치 노드를 결정하는지 떠올린다. [Linux VXLAN FDB의 master와 self](2026-12-19-008-linux-vxlan-fdb-master-and-self.md)
- **인접 회차 #013** — Pod 한 개 손실을 영역 단위 손실로 바꾸면 어떤 지표를 추가로 확인할지 생각한다. [Kubernetes Pod 손실 실험](2026-12-24-013-kubernetes-pod-loss-fault-injection.md)

## 13. 능동 회상

1. A/B/C에 `3/2/2`개가 있고 `maxSkew: 1`이면 어떤 영역에 다음 Pod를 배치할 수 있는가?
2. 적격 노드가 하나도 없는 영역과 적격 노드가 있지만 일치하는 Pod가 0개인 영역을 각각 어떻게 계산하는가?
3. PDB가 퇴거를 허용했고 교체 Pod가 Pending일 때, 배치 실패와 배치 후 준비 실패를 어떤 증거로 구분하는가?
4. 남은 두 영역이 목표 요청량을 처리하지 못할 때 일시적인 편중을 허용하려면 어떤 조건을 먼저 확인해야 하는가?

## 14. 기술 면접 질문

- 정상 시 영역 세 곳에 배치하고 영역 하나가 사라져도 5분 안에 원래 처리량을 회복해야 한다. 분산 정책과 영역별 용량을 어떻게 선정하고 검증하는가?
- 새 Pod의 배치 후보가 없어 롤아웃이 멈췄다. 분산 정책, 리소스 요청, Pod 레이블 오류 중 어느 가설부터 어떻게 검증하는가?

## 15. 핵심 정리

- 분산 계산의 입력은 영역 레이블과 일치하는 Pod의 카운트다.
- `minDomains`는 도메인 수가 부족할 때 기준을 0으로 설정한다. 장애 이후 배치를 예측하려면 이 기준과 실제 남은 용량을 함께 본다.
- 새 Pod의 배치 가능 여부와 준비된 엔드포인트가 제공하는 서비스 처리량은 각각 확인한다.

## 16. 출처

- [Kubernetes — Pod Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Kubernetes — kube-scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Kubernetes — Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Kubernetes — Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
