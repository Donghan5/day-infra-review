---
review_id: "010"
date: 2026-12-21
domain: platform
topic: "CNI and the Pod Network Attachment Lifecycle"
difficulty: intermediate
prerequisites: ["Linux Network Namespaces", "veth and Linux Bridge", "IPv4 routing", "Kubernetes Pods"]
related_topics: ["Container Runtime Interface", "Pod Sandbox", "CNI ADD and DEL", "IPAM", "ClusterIP", "EndpointSlice"]
estimated_minutes: 15
---

# #010 CNI와 Pod 네트워크 연결의 생명주기

## 1. 학습 목표

- kubelet, 컨테이너 런타임, CNI 플러그인, IPAM이 각각 어떤 상태를 만드는지 설명한다.
- 브리지 기반 구현에서 Pod의 `eth0`, IP, 다음 홉이 설정되는 순서를 추적한다.
- Pod IP가 생기기 전의 샌드박스 오류와 IP가 할당된 뒤의 전달 장애를 구분한다.

## 2. 선수 지식

Linux 네트워크 네임스페이스마다 인터페이스와 라우팅 상태가 독립적이다. veth는 네임스페이스 사이에 Ethernet 링크를 만들고, Linux 브리지는 호스트 쪽 링크 여러 개를 연결한다. [#003 네임스페이스](2026-12-14-003-linux-network-namespace.md) · [#004 veth와 브리지](2026-12-15-004-veth-and-linux-bridge.md)

## 3. 해결하려는 문제

스케줄러가 Pod를 어느 노드에 둘지 정해도, 커널에는 아직 그 Pod의 주소나 연결 경로가 준비되지 않았을 수 있다. 런타임은 Pod의 격리 환경에 인터페이스를 붙이고 주소와 경로를 구성해야 한다. CNI(Container Network Interface)는 런타임이 이 작업을 플러그인에 요청하는 호출 규약이다.

## 4. 핵심 개념

| 구성 요소 | 맡는 일 |
|---|---|
| kubelet과 CRI (Container Runtime Interface) | kubelet이 런타임에 Pod 샌드박스 생성·조회·정리를 요청한다. |
| Pod 샌드박스 (Pod sandbox) | 일반 Linux 구성에서 Pod 컨테이너들이 공유할 네트워크 네임스페이스 등의 실행 문맥을 마련한다. |
| CNI 플러그인 | 런타임의 요청에 따라 샌드박스의 네트워크 연결을 설정하거나 정리한다. |
| IPAM (IP Address Management) | 네트워크 설정에 따라 IP 할당·회수와 같은 주소 상태를 관리한다. |
| Pod 네트워크의 데이터 경로 | 설정 이후 패킷을 운반한다. 브리지 기반 예시에서는 커널의 veth와 브리지, 필요한 경우 호스트 라우팅이 이를 담당한다. |

이번 회차는 Linux의 일반적인 비-`hostNetwork` Pod와 CNI `bridge` + `host-local` 예시를 사용한다. 클러스터에 따라 브리지 대신 호스트 라우팅이나 오버레이를 사용할 수 있다.

## 5. 내부 동작

1. **샌드박스 요청.** kubelet이 CRI의 `RunPodSandbox`를 런타임에 요청한다. CNI를 사용하는 이 구성에서 런타임은 네트워크 네임스페이스를 준비하고, 플러그인에 그 문맥의 참조를 넘긴다.
2. **CNI ADD.** 런타임은 설정을 표준 입력으로 전달하고 `CNI_COMMAND=ADD`, `CNI_CONTAINERID`, `CNI_NETNS`, `CNI_IFNAME` 등의 정보를 환경 변수로 제공한다. `CNI_IFNAME`은 Pod 쪽에서 설정할 인터페이스 이름으로, 흔히 `eth0`이다.
3. **주소·링크 적용.** 브리지 플러그인은 veth를 만들어 한쪽을 Pod에 두고 다른 쪽을 호스트 브리지에 연결한다. IPAM에 위임한 결과를 바탕으로 Pod 쪽 IP와 경로를 적용한다. `host-local`은 할당 정보를 해당 노드의 파일시스템에 저장하므로 노드 간 중복 예방은 주소 대역 할당 등 별도 설계가 맡아야 한다.
4. **결과와 정리.** 성공하면 CNI 플러그인은 인터페이스·주소·경로 등을 담을 수 있는 결과를 표준 출력으로 반환한다. 구성에 플러그인 목록이 있으면 ADD는 구성 순서대로, DEL은 역순으로 호출한다. DEL은 연결 정리와 할당 반환에 사용되며, 스펙은 같은 연결에 DEL이 반복 호출될 수 있음을 고려한다.

보통 Pod의 애플리케이션 컨테이너는 샌드박스 네트워크를 공유한다. 한 컨테이너만 재시작해도 기존 샌드박스를 사용하면 네트워크 연결을 다시 만들 필요가 없다. 샌드박스를 재생성하면 새 연결이 설정될 수 있다.

## 6. 다른 기술과의 연결

Pod 연결 준비는 Service 경로가 의존하는 조건 중 하나다. Service 컨트롤러와 전달 구현은 셀렉터, EndpointSlice, 백엔드 상태를 기준으로 동작한다. Pod IP를 얻은 뒤에도 readiness나 셀렉터가 맞지 않으면 Service 연결 대상으로 선택되지 않을 수 있다. [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)

## 7. 적용 예시

예를 들어 노드 A의 브리지 기반 네트워크에 `10.244.1.0/24`가 배정돼 있다. 설정에서 브리지를 게이트웨이 `10.244.1.1`로 쓰고 IPAM이 기본 경로도 제공한다고 가정한다.

| 위치 | 이 토폴로지에서 볼 상태 |
|---|---|
| Pod 네임스페이스 | `eth0`에 `10.244.1.7/24`, 기본 경로의 다음 홉은 `10.244.1.1` |
| 노드 A | Pod veth의 반대쪽 끝이 브리지에 등록되고 브리지에 게이트웨이 주소가 설정됨 |
| 노드 B에서 A의 Pod로 가는 데이터 경로 | `10.244.1.7`에 도달할 경로가 필요. 라우팅 방식 또는 오버레이 방식에 따라 확인할 상태가 달라짐 |

같은 노드의 Pod끼리 통신한다고 해서 노드 B가 A의 Pod 대역까지 전달할 수 있다고 보장할 수는 없다.

## 8. 도입 기준

- Pod마다 독립된 네트워크 문맥과 IP가 필요하면 런타임과 연동하는 Pod 네트워크를 사용한다.
- 한 노드에서 연결 원리를 검증할 때 브리지 기반 CNI로 인터페이스·주소·경로를 한 번에 관찰할 수 있다.
- 멀티노드 배포에서는 노드 간 Pod IP 도달성, 주소 겹침 방지, 필요한 정책을 요구사항으로 두고 플러그인 구성을 고른다.

## 9. 대안과 트레이드오프

| 데이터 경로 | 적합한 조건 | 운영 비용 |
|---|---|---|
| 단일 노드 브리지 | 네임스페이스 사이 연결을 배치하고 확인하는 실습 | 다른 노드까지 도달시키려면 추가 경로가 필요 |
| 라우팅된 Pod 대역 | 언더레이에 Pod 대역을 배포할 수 있음 | 경로 광고, 수렴과 주소 대역 관리 |
| 오버레이 | 언더레이가 터널 종단 IP를 라우팅할 수 있음 | 캡슐화에 따른 MTU와 터널 상태 관리 |

## 10. 장애 분석

| 관측 | 확인할 가설 |
|---|---|
| Pod IP가 비어 있고 `FailedCreatePodSandBox`가 보임 | 이벤트에 나온 런타임 오류를 읽는다. 네트워크 설정 오류라면 노드의 CNI 설정·플러그인 호출·IPAM 오류를 추가로 확인한다. |
| Pod IP가 있지만 자신의 게이트웨이에 연결할 수 없음 | Pod의 인터페이스, 경로와 이웃 상태를 확인한다. 브리지 구성이라면 노드에서 피어의 포트 소속을 본다. |
| 같은 노드는 성공하고 다른 노드의 Pod IP는 실패 | 상대 Pod 대역의 경로, 터널 상태, MTU와 적용되는 네트워크 정책을 관측한다. |
| 같은 클라이언트에서 Pod IP는 성공하지만 Service VIP 실패 | Service 설정과 EndpointSlice의 상태, 클라이언트 노드의 Service 전달 상태를 확인한다. |

이벤트에 샌드박스 생성 실패가 찍혔어도 런타임의 실패 지점은 여러 곳일 수 있다. 상세 오류가 IPAM 할당 실패를 가리킨다면 해당 풀·노드의 할당 상태를 확인하고, 수정 뒤 새 Pod에서 IP와 연결성을 다시 검증한다.

## 11. 실습

테스트 클러스터의 실행 중인 Linux Pod를 대상으로 아래 명령을 조회한다. 예시의 네임스페이스와 Pod 이름은 클러스터에 맞춰 바꾼다. Pod 안의 이미지에는 `ip`가 있어야 한다.

```bash
ns=default
pod=review-web
kubectl -n "$ns" get pod "$pod" -o wide
kubectl -n "$ns" describe pod "$pod"
kubectl -n "$ns" exec "$pod" -- ip -brief addr
kubectl -n "$ns" exec "$pod" -- ip route
```

`get pod`가 보여 주는 IP를 Pod의 인터페이스와 대조한다. `ip route`로 연결 경로와 기본 경로를 확인한다. 생성 중인 Pod의 IP가 비어 있으면 `describe`의 Events부터 읽고, 아직 실행 중인 컨테이너가 없다면 `exec` 단계는 준비된 Pod에서 수행한다.

노드 접근 권한과 CRI 엔드포인트가 설정된 `crictl`이 있으면, `get pod -o wide`에서 확인한 노드로 이동해 같은 이름과 네임스페이스의 샌드박스를 조회한다. 브리지 기반 플러그인을 쓰는 노드에서 실제 브리지 이름이 `cni0`인 경우 마지막 명령으로 포트 연결도 확인할 수 있다.

```bash
sudo crictl pods
read -r -p 'Sandbox ID: ' sandbox_id
sudo crictl inspectp "$sandbox_id"
ip link show master cni0
```

샌드박스의 IP, Pod API의 IP, Pod의 인터페이스 주소가 어떻게 연결되는지 비교한다. 클러스터의 플러그인과 런타임에 따라 출력과 장치 이름은 달라진다. 이 환경에는 `kubectl`이 없어 실제 클러스터 출력은 확인하지 못했다.

## 12. 간격 반복

- 1일 복습. Pod IP가 할당됐는데 Service의 준비된 백엔드가 없는 경우 어떤 API 상태를 확인하는가? [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)
- 7일 복습. 동일한 `eth0` 이름이 여러 Pod에서 동시에 가능한 이유는 무엇인가? [#003 네임스페이스](2026-12-14-003-linux-network-namespace.md)

## 13. Active Recall

1. kubelet의 `RunPodSandbox`와 CNI의 ADD 호출은 각각 누가 받는가?
2. Pod에 IP가 없고 이벤트에 IPAM 할당 실패가 기록됐다. Service의 셀렉터를 확인하기 전에 무엇을 볼 것인가?
3. 같은 노드의 Pod 간 통신만 된다. 노드 간 IP 도달성을 확인하기 위해 어느 지점에서 어떤 상태를 비교할 것인가?

## 14. 기술 면접 질문

1. 새 Pod를 만들 때만 실패하고 오래 실행된 Pod는 정상이다. CNI 설정 오류와 주소 풀 소진을 어떤 증거로 구분하겠는가?
2. 멀티노드 클러스터에서 모든 노드가 `host-local` IPAM을 사용한다. 주소 중복 가능성을 어떻게 판단하고 막겠는가?

## 15. 핵심 정리

- CRI는 kubelet과 런타임의 경계이고 CNI는 런타임과 네트워크 플러그인의 경계다.
- CNI ADD가 네트워크 연결 상태를 구성하면 데이터 경로가 그 상태를 사용해 이후 패킷을 운반한다.
- 장애는 샌드박스 생성, Pod IP 전달, Service 전달 순으로 확인하면 좁힐 수 있다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — Service 셀렉터와 EndpointSlice의 준비 상태를 본다. 인터페이스 이름은 네트워크 네임스페이스별로 해석된다.
- **Active Recall 1** — 런타임이 CRI 요청을 받고, 런타임이 호출한 CNI 플러그인이 ADD를 처리한다.
- **Active Recall 2** — 실패한 Pod가 배치된 노드의 이벤트·플러그인 로그·주소 풀과 할당 상태를 확인한다.
- **Active Recall 3** — 송신 Pod와 노드에서 원격 Pod 목적지 경로를 확인한다. 캡슐화가 있다면 양쪽 노드의 터널 설정과 수신을 비교하고 원격 노드에서 Pod로 전달되는지도 본다.
- **면접 1** — 새 샌드박스의 노드별 실패 로그를 비교한다. 플러그인 실행·설정 오류와 IPAM 풀 소진 메시지를 구분하고, 해당 풀의 범위와 사용량을 대조한다.
- **면접 2** — 각 노드의 실제 풀 범위와 할당 결과를 대조한다. 노드별로 겹치지 않는 대역을 제공하거나 노드 간 할당을 조정하는 IPAM을 사용한다.

</details>

## 16. 참고 자료

- CNI Specification. 런타임 입력, ADD·DEL 계약과 목록 실행 순서. <https://www.cni.dev/docs/spec/>
- Kubernetes Documentation, Network Plugins. Linux Pod 네트워크와 런타임의 역할. <https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/>
- Kubernetes CRI API. `RunPodSandbox`와 샌드박스 조회 계약. <https://github.com/kubernetes/cri-api/blob/master/pkg/apis/runtime/v1/api.proto>
- CNI Plugins, bridge. veth와 호스트 브리지 연결. <https://www.cni.dev/plugins/current/main/bridge/>
- CNI Plugins, host-local. 노드 로컬의 주소 할당 상태. <https://www.cni.dev/plugins/current/ipam/host-local/>
- Kubernetes cri-tools, crictl. CRI 샌드박스 상태 조회. <https://github.com/kubernetes-sigs/cri-tools/blob/master/docs/crictl.md>
