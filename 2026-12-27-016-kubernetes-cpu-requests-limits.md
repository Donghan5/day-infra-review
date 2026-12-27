---
review_id: "016"
date: 2026-12-27
domain: platform
topic: "Kubernetes CPU Requests, Limits, and Cgroup Throttling"
difficulty: intermediate
prerequisites: ["Kubernetes Pod scheduling", "Linux processes and threads"]
related_topics: ["Kubernetes Pod Topology Spread", "cgroup v2", "CPU weight", "CPU bandwidth control", "Tail latency"]
estimated_minutes: 15
---

# #016 Kubernetes CPU 요청·제한과 cgroup 스로틀링

노드에 CPU 여유가 있는데도 API 요청의 p99 지연이 높아지는 이유를 살펴본다. 핵심은 **노드 배치에 사용하는 CPU 요청량과 실행 중 적용하는 CPU 시간 예산**이 서로 다른 결정에 쓰인다는 점이다.

## 1. 학습 목표

- CPU 요청(request)이 노드 배치와 실행 중 경쟁에 어떻게 반영되는지 설명한다.
- CPU 제한(limit)을 코어 수와 실행 시간으로 해석하고, 병렬 실행 시 예산 소진 시점을 계산한다.
- CPU 제한, 노드 경합, 외부 의존성 지연을 관측 데이터로 구별한다.

## 2. 선수 지식

Pod의 노드 배정은 kube-scheduler가 담당한다. [#015 토폴로지 분산 제약](2026-12-26-015-kubernetes-pod-topology-spread.md)에서 영역별 분산을 살펴봤다. 이번에는 같은 노드의 CPU 시간을 여러 워크로드가 어떻게 나누는지 본다. Linux에서 두 스레드가 서로 다른 논리 CPU에서 각각 10ms 동안 실행되면 벽시계(wall-clock) 시간은 10ms, 합산 CPU 시간은 20ms다.

## 3. 해결하려는 문제

공용 노드에서 짧은 HTTP 요청을 처리하는 API와 CPU 집약적인 배치 작업을 함께 실행한다. API에는 부하가 몰려도 응답 지연을 줄일 여유가 필요하고, 배치 작업에는 노드가 한가할 때 더 많은 CPU를 쓸 수 있는 유연성이 필요하다. CPU 요청은 배치 시 수용량을 계산하는 데 쓰이고 실행 중 경합 시 배분에 관여한다. CPU 제한은 컨테이너가 일정 기간에 쓸 수 있는 CPU 시간을 제한한다. [Kubernetes — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

## 4. 핵심 개념

| 항목 | 의미 |
|---|---|
| `1 CPU` | Kubernetes의 CPU 단위 한 개. `500m`은 0.5 CPU다. |
| CPU 요청 | 스케줄러가 노드의 할당 가능량(Allocatable)과 이미 배정된 요청량을 비교할 때 쓰는 값. Linux에서 실행 중 CPU를 놓고 경쟁할 때 상대 가중치에도 관여한다. |
| CPU 제한 | Linux의 일반적인 CPU 대역폭 설정에서 지정한 주기당 사용 가능한 CPU 시간의 상한을 정한다. |
| `cpu.weight` | cgroup v2에서 경쟁하는 그룹 간 CPU 배분에 쓰는 상대 가중치다. 실제 몫은 다른 그룹의 가중치, 계층 및 실행 가능한 작업에 따라 달라진다. |
| `cpu.max` | cgroup v2의 `quota period`. 단위는 마이크로초(µs)다. 첫 값이 `max`이면 그 그룹 자체의 할당량 제한이 없으며 상위 그룹의 제한은 여전히 적용될 수 있다. |

위 예시는 Linux cgroup v2와 일반적인 CPU 스케줄링 정책을 전제로 한다. [Linux kernel — Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)

## 5. 내부 작동 원리

1. **배치** — 일반 컨테이너 하나가 있는 Pod의 CPU 요청이 `250m`이고 후보 노드의 미배정 요청량이 `200m`이면 CPU 필터를 통과하지 못한다. 현재 노드의 CPU 사용률이 낮아도 배정된 요청량은 그대로 고려된다.
2. **실행** — 노드에 배정되면 kubelet과 컨테이너 런타임이 Linux cgroup에 CPU 설정을 반영한다. CPU 요청은 경합 시 상대 배분에 쓰인다. 여유가 있으면 실제 사용량이 요청을 초과할 수 있고, CPU 제한을 지정했다면 그 예산이 적용된다.
3. **예산 소진** — 커널은 그룹의 CPU 시간 할당량을 필요할 때 각 CPU의 실행 큐에 나누어 준다. 실행 가능한 스레드가 더 많은 시간이 필요한데 받을 수 있는 예산이 없으면 해당 실행 큐의 작업이 제한된다(throttling). 일반적인 예산 보충은 다음 주기 경계에서 일어난다. [Linux kernel — CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html)

`cpu.max = 50000 100000`이라면 100ms마다 합산 CPU 시간 50ms를 쓸 수 있다. 주기 시작과 함께 두 스레드가 각자 다른 CPU에서 쉬지 않고 실행된다는 단순화된 모델에서는 약 25ms 만에 합산 50ms를 소비한다. 이때 다음 보충까지 약 75ms가 남는다. 이는 예산 계산이며 실제 요청 하나의 지연을 예측한 값은 아니다. 시작 시점, 스레드 수, 커널의 실행 큐별 배분과 상위 cgroup 제한이 관측값에 영향을 준다.

## 6. 다른 기술과의 관계

- 토폴로지 분산 제약과 CPU 요청은 모두 노드 후보를 좁힌다. 영역 분산 기준을 만족하는 노드에 새 Pod의 CPU 요청을 수용할 공간이 있는지도 확인한다.
- [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)에서 본 Ready 엔드포인트는 트래픽을 받을 수 있는 후보다. Ready 상태에서도 개별 요청의 p99 지연은 높을 수 있다.
- [#014 PDB와 Eviction API](2026-12-25-014-kubernetes-pdb-and-eviction.md)의 퇴거 예산은 계획된 퇴거를 제한한다. 점검 후 남은 Pod가 목표 처리량을 감당하는지는 별도의 용량 검증이 필요하다.

## 7. 실무 예시

HTTP API가 요청당 평균 2ms의 CPU 시간을 소비하고, 복제본 하나가 초당 100건을 처리한다면 평균 수요는 약 0.2 CPU다. 요청 25건이 거의 동시에 들어오면 평균 비용을 그대로 적용해도 합산 50ms CPU 시간이 필요하다. 백그라운드 작업까지 같은 cgroup에서 실행되면 `500m` 제한을 가진 복제본은 한 주기 예산을 다 쓸 수 있다. 이 사례는 평균 처리량이 낮아도 순간 부하가 꼬리 지연(tail latency)을 만들 수 있다는 가설이다. 같은 평균 요청률에서 균등 유입과 묶음 유입을 비교해 검증한다.

## 8. 도입 기준

공용 노드에서 개별 작업의 CPU 사용량에 상한이 필요하면 제한을 설정한다. 순간 부하에 민감한 API는 CPU 요청을 실측에 맞추고, 제한 유지·완화·제거가 p99와 공용 노드의 다른 작업에 미치는 영향을 비교한다. 클러스터 정책이나 상위 cgroup 제한이 있는 환경에서는 선언한 설정과 실제 적용된 설정을 함께 읽는다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 조건과 비용 |
|---|---|
| 요청과 제한 지정 | CPU 상한이 필요한 공용 노드에 적합하다. 제한이 작으면 여유 CPU가 있어도 순간 부하를 흡수하기 어렵다. |
| 요청 유지, 컨테이너 CPU 제한 생략 | 정책이 허용하고 순간 부하가 큰 서비스에 적용할 수 있다. CPU 경합이 생길 때 공존 워크로드의 지연을 함께 평가해야 한다. |
| 동시성 제한 또는 부하 분산 | CPU 수요의 순간 피크를 줄일 수 있다. 동시성 제한은 큐 대기나 거절을 만들고, 복제본 추가는 비용과 운영 부담을 늘린다. |

## 10. 장애 분석

1. **증상** — 요청률이 비슷한데 p99만 악화된다.
2. **초기 관측** — 배포 전후 같은 부하에서 요청 지연, 컨테이너 CPU 사용량과 노드 CPU 경합을 비교한다. CPU 사용량을 긴 구간으로 평균하면 짧은 제한 구간을 놓칠 수 있다.
3. **가설** — API가 자신의 CPU 예산을 소진한다. 대안 가설로 노드 경합과 데이터베이스 지연을 둔다.
4. **검증** — 같은 시간 창에 `cpu.max`와 `cpu.stat`의 `nr_throttled` 증가량을 읽고, 지연과 함께 비교한다. 필요하면 상위 cgroup의 제한도 확인한다. 카운터 증가만으로 요청 지연의 원인을 확정하기 어려우므로, 격리된 테스트에서 동일 부하를 유지한 채 CPU 제한만 바꿔 p99를 비교한다. 값이 그대로라면 노드 경합이나 의존성 지연을 살핀다.
5. **조치** — 제한이 원인으로 확인되면 상한 또는 요청당 병렬도를 조정한다. p99, 오류율, 다른 워크로드의 응답 시간이 함께 허용 범위에 드는지 다시 확인한다.

## 11. 실습과 검증

아래 Python은 CPU 두 개를 동시에 쓸 수 있고 각 주기의 시작에 작업이 실행되는 이상적인 상황에서 예산을 계산한다. 시간 단위는 µs다. 두 사례로 병렬 실행이 예산을 더 빨리 소비하는지 확인한다.

```python
def budget_window(quota, period, busy_cpus):
    running = min(period, quota / busy_cpus)
    return running, period - running


assert budget_window(50_000, 100_000, 1) == (50_000, 50_000)
assert budget_window(50_000, 100_000, 2) == (25_000, 75_000)
```

cgroup v2를 사용하는 테스트 클러스터에서 CPU 제한이 `500m`인 Linux 컨테이너를 대상으로 조회한다. `NS`, `POD`, `CONTAINER`는 실습 대상 이름이고, 컨테이너에 `cat`이 있어야 한다.

```bash
kubectl -n "$NS" exec "$POD" -c "$CONTAINER" -- \
  cat /sys/fs/cgroup/cpu.max /sys/fs/cgroup/cpu.stat
```

컨테이너 cgroup이 해당 경로에 노출되어 있고 주기가 100ms라면 첫 줄은 `50000 100000`을 예상한다. 같은 명령을 유휴 구간 전후와 동일 길이의 부하 구간 전후에 실행해 `usage_usec`과 `nr_throttled`의 차이를 비교한다. 시간당 요청을 고정하고 부하를 짧은 구간에 모으면 스로틀링이 늘어나는지 관찰할 수 있다. 마운트 구성에 따라 경로가 다르면 컨테이너의 `/proc/self/cgroup`과 `/proc/self/mountinfo`로 실제 cgroup 위치를 확인한다. 출력의 카운터는 CPU 그룹의 누적 통계다. 실제 클러스터 조회와 부하 실습은 수행하지 않았다. [Linux kernel — Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)

## 12. 간격 반복

- **1일 전 #015** — 영역 조건을 충족하는 노드에도 새 Pod가 Pending일 때 CPU 요청의 영향을 설명한다. [토폴로지 분산 제약](2026-12-26-015-kubernetes-pod-topology-spread.md)
- **3일 전 #013** — Pod 하나를 잃은 뒤 남은 복제본에 부하가 집중될 때 처리량과 p99를 함께 보는 이유를 떠올린다. [Pod 손실 실험](2026-12-24-013-kubernetes-pod-loss-fault-injection.md)

## 13. 능동 회상

1. CPU 사용률이 낮은 노드에서 `Insufficient cpu`로 Pod 배치가 실패할 수 있는 이유는 무엇인가?
2. `cpu.max`가 `20000 100000`이고 스레드 네 개가 서로 다른 CPU에서 주기 시작부터 실행되면 예산을 언제 소진할 것으로 예상하는가?
3. `nr_throttled`가 늘었지만 p99가 그대로라면 어떤 결론을 내릴 수 있는가?
4. 배치 작업과 API가 같은 노드에 있다. 제한을 완화하기 전 어떤 측정으로 다른 작업에 대한 영향을 검증하겠는가?

## 14. 기술 면접 질문

- CPU 사용량 대시보드는 평소와 같은데 롤아웃 이후 p99가 두 배가 됐다. CPU 제한, 노드 경합, 다운스트림 지연을 어떻게 구별하겠는가?
- 세 영역에 하나씩 배치한 API가 한 영역을 잃었다. 남은 두 영역이 목표 처리량을 유지할 수 있는지 배치 여유와 런타임 CPU 예산 관점에서 설명하라.

## 15. 핵심 정리

- CPU 요청은 노드의 배치 수용량과 실행 중 경합 시 배분에 관여한다.
- CPU 제한은 주기당 합산 CPU 시간을 제어한다. 병렬 실행은 주기 안에서 예산을 더 빨리 소진할 수 있다.
- 제한이 지연의 원인인지 판단하려면 같은 시간 창의 카운터와 지연을 비교하고 통제된 부하 테스트로 확인한다.

## 16. 출처

- [Kubernetes — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Linux kernel — Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Linux kernel — CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html)
