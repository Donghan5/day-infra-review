---
review_id: "017"
date: 2026-12-28
domain: platform
topic: "Kubernetes Memory Limits and Cgroup OOM"
difficulty: intermediate
prerequisites: ["Kubernetes Pod scheduling", "Kubernetes CPU requests and limits", "Linux virtual memory basics"]
related_topics: ["cgroup v2", "Memory reclaim", "OOM killer", "Node-pressure eviction", "Container restart"]
estimated_minutes: 15
---

# #017 Kubernetes 메모리 제한과 cgroup OOM

## 1. 학습 목표

- 메모리 요청(request), 제한(limit), 실제 사용량이 각각 어디에 쓰이는지 설명한다.
- 메모리 할당에서 회수(reclaim), OOM, 컨테이너 재시작까지의 순서를 추적한다.
- 컨테이너 제한과 노드 메모리 압박을 구별하고 관측 결과로 조치를 선택한다.

## 2. 선수 지식

프로세스는 가상 주소를 사용하고, 커널은 페이지 단위로 실제 메모리를 관리한다. cgroup(control group)은 프로세스 묶음에 자원 사용량을 계상하고 정책을 적용하는 Linux 기능이다. [#016 CPU 요청·제한](2026-12-27-016-kubernetes-cpu-requests-limits.md)에서는 CPU 예산이 주기적으로 보충되는 과정을 봤다. 메모리는 페이지가 해제되거나 회수되어야 사용 공간이 생긴다.

## 3. 해결하려는 문제

같은 노드의 API 여러 개 중 하나가 대형 요청을 동시에 처리하면서 메모리 사용량이 급증한다. 이 증가가 다른 API까지 중단시키는 것을 막으려면 워크로드별로 사용 범위를 제어해야 한다. 배치 단계에서는 자원 요청량을 사용해 노드가 수용할 워크로드를 고르고, 실행 단계에서는 커널이 실제로 계상한 메모리를 관리한다. [Kubernetes — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

## 4. 핵심 개념

| 관측 항목 | 의미 |
|---|---|
| `requests.memory` | 스케줄러가 Pod를 배치할 때 고려하는 메모리 요청량. 실행 중 사용량은 요청을 넘을 수 있다. |
| `limits.memory` | Linux에서 컨테이너의 메모리 사용량을 제약하는 설정. cgroup v2에서는 일반적으로 `memory.max`로 확인한다. |
| `memory.current` | 해당 cgroup과 하위 cgroup에 계상된 현재 메모리 바이트 수. 익명 페이지 외에 파일 캐시와 일부 커널 메모리도 포함된다. |
| `memory.stat` | `anon`, `file` 등 사용량의 구성 정보. 파일 캐시에는 tmpfs·공유 메모리도 포함될 수 있다. |
| `memory.events` | `max`, `oom`, `oom_kill` 등의 누적 카운터. 기본적으로 하위 그룹 사건을 포함하며 `memory.events.local`로 해당 그룹의 로컬 사건을 확인할 수 있다. |

`256Mi`는 268,435,456바이트다. 사용량 해석에는 어느 cgroup에서 값을 읽었는지도 중요하다. 상위 cgroup 제한이 먼저 영향을 줄 수 있다. [Linux kernel — Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)

## 5. 내부 작동 원리

1. **배치** — 일반 컨테이너 하나가 `128Mi`를 요청하면, 스케줄러는 노드의 할당 가능량과 이미 배정된 요청을 고려해 이 Pod가 들어갈 수 있는지 판단한다.
2. **계상** — 일반적인 익명 메모리 할당에서는 프로세스가 가상 주소 공간을 확보한 뒤 실제로 페이지에 쓰면서 물리 메모리 사용과 cgroup 계상이 발생한다.
3. **회수** — cgroup의 메모리 사용량을 제한 내로 유지하기 위해 커널은 회수할 수 있는 페이지를 찾는다. 예를 들어 디스크에서 다시 읽을 수 있는 깨끗한 파일 캐시 페이지를 버릴 수 있다. 익명 메모리 회수 가능성은 스왑 구성 등에도 좌우된다.
4. **종료** — `memory.max`에 도달해 사용량을 충분히 줄일 수 없으면 일반적인 할당 경로에서 cgroup 범위의 OOM(out of memory) 처리가 발생할 수 있다. 커널이 희생 프로세스를 고른다. 모든 할당 실패가 OOM kill로 이어지지는 않는다.
5. **후속 처리** — 컨테이너의 주 프로세스가 종료되면 런타임과 kubelet을 통해 종료 상태가 보고된다. 재시작 정책이 허용하면 kubelet이 같은 Pod 안에서 컨테이너를 재시작할 수 있다. [Linux kernel — Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html), [Kubernetes — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

## 6. 다른 기술과의 관계

- CPU 제한에서 멈춘 작업은 예산이 보충되면 실행을 이어갈 수 있다. 메모리 OOM으로 종료된 프로세스의 인메모리 상태는 사라진다. [#016 CPU 시간 예산](2026-12-27-016-kubernetes-cpu-requests-limits.md)
- 노드 압박 퇴거(node-pressure eviction)는 노드의 메모리 등에 압박이 있을 때 kubelet이 Pod를 종료하는 동작이다. 노드 전체에서 발생하는 커널 OOM도 별도로 가능하며 kubelet 퇴거보다 먼저 일어날 수 있다. [Kubernetes — Node-pressure Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
- 컨테이너 재시작으로 readiness가 실패하면 서비스에 배정할 수 있는 엔드포인트 수가 줄 수 있다. [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)

## 7. 실무 예시

API의 메모리 제한이 `256Mi`이고 기본 사용량이 약 `140Mi`라고 하자. 동시에 처리하는 요청 6개가 각각 `24Mi`의 버퍼를 잠시 유지하면 합계는 약 `284Mi`다. 이 계산은 버퍼가 같은 시점에 유지되고 실제 페이지를 사용한다고 가정한다. 가용 메모리가 충분한 노드에서도 컨테이너 제한이 영향을 줄 수 있다.

**검증할 가설**은 동시 요청 급증이 메모리 피크의 원인이라는 것이다. 같은 총 요청 수로 동시성만 바꿔 `memory.current`의 추이, 완료율, 지연을 비교한다. 요청량이 정상으로 돌아온 뒤에도 베이스라인이 계속 오르면 누수나 캐시 성장을 별도로 조사한다.

## 8. 도입 기준

공용 노드에서 한 워크로드가 차지할 수 있는 메모리를 제한해야 한다면 컨테이너별 제한을 설정한다. 요청량은 스케줄링에 쓰이므로 정상 부하와 대표적인 피크를 함께 측정해 정한다. 단일 프로세스 전용 개발 환경에서 단순 동작을 확인할 때는 별도 상한 실험의 가치가 작다. 자원 한도에서의 동작을 검증할 때는 실제 배포 설정과 맞춘다.

## 9. 대안과 트레이드오프

| 조치 | 이점과 비용 |
|---|---|
| 메모리 제한 상향 | 합법적인 일시 피크를 흡수할 수 있다. 요청량과 노드 여유를 함께 검토해야 하며, 누수로 인한 실패 시점은 늦춰질 수 있다. |
| 동시성 제한과 스트리밍 | 요청당 혹은 동시에 유지할 버퍼를 줄인다. 큐 대기, 거절 동작, 코드 변경 비용을 고려한다. |
| 런타임 힙 또는 캐시 예산 설정 | 앱 내부에서 자원을 먼저 관리할 수 있다. 네이티브 메모리, 스택, 파일 캐시까지 포함할 여유를 별도로 잡는다. |

## 10. 장애 분석

| 증거 | 다음 확인 |
|---|---|
| Pod UID는 같고 컨테이너의 `lastState.terminated.reason`이 `OOMKilled` | 종료 시각, 컨테이너 및 상위 cgroup 제한, 노드 커널 로그를 대조한다. 종료 코드 137만으로 OOM을 판단하기는 어렵다. |
| Pod 상태의 사유가 `Evicted`이고 메시지에 노드 메모리 압박이 기록됨 | 노드의 `MemoryPressure` 조건과 그 시점의 이벤트, 함께 종료된 Pod를 확인한다. |
| 동일 부하에서 대상 cgroup의 `max`·`oom`과 종료 시각이 일치함 | 제한 도달 가설이 강해진다. 비교 실험에서 동시성 또는 제한 한 가지만 바꿔 확인한다. |

`oom_kill`은 해당 그룹에 속한 프로세스가 OOM으로 종료된 횟수이므로 카운터 하나만으로 어느 제한이 원인이었는지 확정하기 어렵다. 재시작 전 cgroup이 없어지면 새 컨테이너에서 읽은 카운터에 이전 사건이 없을 수 있다. OOM 기록이 확인되면 메모리 피크의 원인을 줄이거나 필요한 용량을 확보하고, 같은 부하에서 종료와 사용자 오류가 줄었는지 재측정한다. [Linux kernel — Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)

## 11. 실습과 검증

별도 테스트 클러스터의 기존 실습 네임스페이스에서 단일 Pod를 사용한다. 아래 내용을 `memory-lab.yaml`로 저장한다. 프로세스는 매 단계 최대 16MiB씩 늘리고, 페이지에 실제로 쓰며, 총 128MiB로 실험량을 제한한다. `restartPolicy: Never`로 종료 상태를 관찰한다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: memory-lab
spec:
  restartPolicy: Never
  containers:
    - name: allocator
      image: python:3.13-slim
      resources:
        requests:
          memory: 32Mi
        limits:
          memory: 64Mi
      command: ["python", "-u", "-c"]
      args:
        - |
          import time

          blocks = []
          block_size = 16 * 1024 * 1024
          for _ in range(8):
              block = bytearray(block_size)
              for offset in range(0, block_size, 4096):
                  block[offset] = 1
              blocks.append(block)
              print(f"retained MiB: {16 * len(blocks)}")
              time.sleep(1)
```

```bash
kubectl -n "$LAB_NS" create -f memory-lab.yaml
kubectl -n "$LAB_NS" get pod memory-lab -w
kubectl -n "$LAB_NS" describe pod memory-lab
kubectl -n "$LAB_NS" logs memory-lab
kubectl -n "$LAB_NS" delete pod memory-lab
```

생성 후 watch에서 종료 상태를 확인하고 `Ctrl-C`로 빠져나와 상세 상태와 마지막 할당 로그를 확인한다. 스왑이 비활성화돼 있고 컨테이너 제한이 적용되는 일반적인 환경에서는 `OOMKilled`를 예상한다. Python과 컨테이너가 이미 쓰는 메모리가 있으므로 출력상 마지막 버퍼 크기는 64MiB보다 작을 수 있다. 비교하려면 실습 Pod를 삭제한 뒤 메모리 제한을 192Mi로 바꿔 같은 테스트를 반복한다. 클러스터 적용 및 종료 관측은 수행하지 않았다.

## 12. 간격 반복

- **1일 전 #016** — 같은 Pod에서 CPU 예산 소진과 메모리 예산 소진의 관측 차이를 설명한다. [CPU 요청·제한](2026-12-27-016-kubernetes-cpu-requests-limits.md)
- **3일 전 #014** — 퇴거 승인에 쓰이는 PDB가 컨테이너의 메모리 OOM을 막을 수 있는지 떠올린다. [PDB와 Eviction API](2026-12-25-014-kubernetes-pdb-and-eviction.md)

## 13. 능동 회상

1. Pod가 요청량보다 많은 메모리를 쓰면서도 정상일 수 있는 조건은 무엇인가?
2. 메모리 사용량이 제한에 접근할 때 파일 캐시 회수 가능성에 따라 진행 경로가 어떻게 달라지는가?
3. 종료 코드 137과 `OOMKilled`를 각각 어떻게 해석하며, 원인이 컨테이너 제한인지 확인하려면 무엇을 보겠는가?
4. 제한을 늘린 뒤 실패까지 걸리는 시간만 길어졌다면 어떤 가설을 추가로 검증하겠는가?

## 14. 기술 면접 질문

- 트래픽이 일정한데 배포 후 몇 시간마다 같은 API 컨테이너가 재시작한다. 누수, 피크 동시성, 노드 압박을 각기 어떤 증거로 판별하겠는가?
- 세 복제본의 메모리 요청이 실제 정상 사용량보다 훨씬 낮다. 노드 하나를 점검할 때 스케줄링과 재배치 이후 실행에 어떤 문제가 생길 수 있는가?

## 15. 핵심 정리

- 메모리 요청은 배치 수용량에 반영되고, 메모리 제한은 실행 중 cgroup의 사용량을 제어한다.
- 커널은 페이지를 회수할 수 있는지 확인한다. 회수가 부족하면 메모리 OOM으로 프로세스가 종료될 수 있다.
- Pod 종료 이유와 컨테이너 종료 이유를 구분하고, cgroup 및 노드의 증거를 같은 시각으로 대조한다.

## 16. 출처

- [Kubernetes — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Linux kernel — Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Kubernetes — Node-pressure Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
- [Kubernetes — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
