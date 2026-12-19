---
review_id: "008"
date: 2026-12-19
domain: networking
topic: "Linux VXLAN FDB: Bridge Master, Device Self, and Flood Entries"
difficulty: intermediate
prerequisites: ["Ethernet switching and MAC learning", "Linux Bridge", "VXLAN encapsulation and VTEPs", "BGP EVPN MAC/IP advertisement"]
related_topics: ["Bridge FDB", "VXLAN FDB", "VTEP", "BUM Traffic", "Data Plane Learning", "EVPN Type 2", "EVPN Type 3"]
estimated_minutes: 15
---

# #008 Linux VXLAN FDB의 master, self, 플러딩 엔트리

## 1. 학습 목표

- 같은 MAC이 `master br0`과 `self`로 표시될 때 각 행이 어느 조회에 쓰이는지 설명한다.
- VXLAN 장치의 전부 0인 MAC 엔트리를 읽고 외부 유니캐스트 또는 멀티캐스트 목적지를 예측한다.
- EVPN 경로와 커널 FDB를 대조해 제어 평면에는 경로가 있는데 실제 전달이 실패하는 지점을 찾는다.

## 2. 선수 지식

브리지는 목적지 MAC으로 출력 포트를 고르고, 송신 VXLAN 장치는 외부 목적지 IP로 사용할 VTEP를 고른다. 두 조회의 배경은 [#001 MAC 학습](2026-12-12-001-ethernet-switching-mac-learning.md)과 [#006 VXLAN](2026-12-17-006-vxlan-encapsulation-and-vteps.md)에서 복습할 수 있다. 이번 예시는 일반적인 Linux 소프트웨어 브리지와 VNI 하나를 운반하는 VXLAN 장치를 가정한다.

## 3. 해결하려는 문제

로컬 호스트가 목적지 MAC을 알고 있어도, 그 호스트가 붙은 브리지와 VXLAN 장치는 두 가지 상태가 필요하다. 먼저 프레임을 어느 로컬 포트로 내보낼지 결정하고, 선택한 포트가 VXLAN 장치라면 어떤 원격 IP로 캡슐화할지 결정해야 한다. 두 상태가 `bridge fdb` 출력에 함께 표시되면 같은 MAC이 두 번 나타난다.

## 4. 핵심 개념

| 출력에서 볼 값 | 의미 |
|---|---|
| `dev vxlan10 master br0` | `br0`의 FDB 항목이다. 이 MAC으로 향하는 프레임의 출력 포트는 `vxlan10`이다. |
| `dev vxlan10 dst 192.0.2.2 self` | `vxlan10` 장치 자체의 FDB 항목이다. 이 예시의 외부 목적지는 원격 VTEP `192.0.2.2`다. |
| `00:00:00:00:00:00 … dst … self` | Linux VXLAN 장치의 기본 원격 목적지 또는 플러딩 목록을 나타낼 수 있다. 실제 내부 Ethernet 브로드캐스트의 목적지 MAC은 `ff:ff:ff:ff:ff:ff`다. |
| `extern_learn` | 외부에서 학습된 상태로 표시된 항목이다. EVPN이 설치한 경로를 확인할 때 단서로 쓸 수 있으며 상세 출처는 제어 평면 조회와 대조한다. |

브리지에 VLAN 필터링이 켜져 있으면 `master` 항목을 볼 때 MAC뿐 아니라 VLAN도 맞춰야 한다. VXLAN 쪽도 같은 장치와 VNI 문맥에서 비교한다.

## 5. 내부 동작

1. **브리지 조회.** `br0`은 내부 Ethernet 목적지 MAC으로 출력 포트를 선택한다. 목적지가 미학습이면 VLAN과 포트 설정에서 허용된 쪽으로 플러딩할 수 있다.
2. **VXLAN 장치 조회.** 프레임이 `vxlan10`에 전달되면 장치가 내부 목적지 MAC에 대한 원격 매핑을 찾는다. 일반 Linux VXLAN 송신 경로에서 정확히 맞는 항목이 없으면 동일한 문맥에서 전부 0인 MAC 항목을 조회한다. 그 항목에 등록된 목적지가 있으면 구성에 따라 한 곳 또는 여러 곳으로 프레임을 보낼 수 있다.
3. **캡슐화와 경로 조회.** 원격 주소를 외부 IP 목적지로 사용한다. 언더레이의 IP 경로 조회가 실제 출력 인터페이스와 다음 홉을 정한다.

내부 ARP 브로드캐스트는 원격 VTEP마다 유니캐스트 복제될 수도 있고 멀티캐스트 그룹으로 전달될 수도 있다. 캡처에서 외부 목적지 IP까지 확인해야 두 방식을 구분할 수 있다.

## 6. 다른 기술과의 연결

데이터 평면 학습(flood-and-learn)에서는 수신 VXLAN 장치가 프레임의 내부 출발지 MAC과 외부 출발지 IP의 관계를 학습할 수 있고, 브리지는 역캡슐화된 프레임의 출발지 MAC을 VXLAN 포트에서 학습할 수 있다. FRR EVPN 구성에서는 Type 2로 원격 MAC 정보를 배포하고 커널에 설치한다. FRR은 EVPN에 쓰는 VXLAN 인터페이스에서 동적 MAC/VTEP 학습을 끄는 구성을 권장한다. 로컬 액세스 포트에서 호스트의 MAC을 학습하는 동작은 별도로 본다. [#007 BGP EVPN](2026-12-18-007-bgp-evpn-mac-ip-advertisement.md)

## 7. 적용 예시

VNI 10이 `vxlan10`으로 연결된 두 VTEP의 실습망이다. 아래 출력은 분석을 위해 만든 예시다.

```text
02:00:00:00:10:0b dev vxlan10 master br0
02:00:00:00:10:0b dev vxlan10 dst 192.0.2.2 self
00:00:00:00:00:00 dev vxlan10 dst 192.0.2.2 self permanent
```

목적지가 `02:00:00:00:10:0b`인 프레임은 첫 행을 통해 `vxlan10`으로 향하고 장치는 두 번째 행에서 외부 목적지 `192.0.2.2`를 얻는다. 내부 ARP 브로드캐스트처럼 개별 매핑이 없는 프레임이 장치에 들어오면 세 번째 행으로 같은 원격 VTEP를 선택할 수 있다. **이 예시처럼 피어가 하나면 외부 목적지 IP만으로 두 조회 경로를 구분하기 어렵다.** 내부 목적지 MAC과 각 테이블의 상태를 함께 본다.

## 8. 도입 기준

- 정적 VXLAN에서 첫 ARP처럼 개별 위치를 알기 전에 프레임을 전달해야 하면 기본 피어 또는 복제 목록을 구성한다.
- 다수의 VTEP에서 호스트 위치가 자주 바뀌면 원격 MAC을 배포할 제어 평면을 검토한다.
- 단일 Linux 브리지 안에서만 통신하면 브리지의 출력 포트 조회로 요구사항을 충족할 수 있다.

## 9. 대안과 트레이드오프

| 방식 | 적합한 조건 | 운영 비용 |
|---|---|---|
| 정적 기본 피어 | 고정된 소수의 터널 종단 | 피어 변경에 따라 목록을 갱신해야 함 |
| 송신 VTEP 복제 (Ingress replication) | 멀티캐스트 언더레이 없이 여러 VTEP에 BUM을 전달 | 송신 측의 복제본 수와 대역폭 증가 |
| 언더레이 멀티캐스트 | 언더레이가 그룹 기반 전달을 지원 | 그룹 가입과 멀티캐스트 전달 상태 관리 |

EVPN Type 3은 세그먼트의 BUM 전달 정보를 교환할 수 있게 한다. 실제 복제 방식과 비용은 데이터 평면 구성에 따라 달라진다.

## 10. 장애 분석

**증상** — 원격 MAC의 `master br0` 행은 보이는데 오버레이 연결이 실패한다.

| 관측 | 검증과 다음 단계 |
|---|---|
| 브리지 행이 다른 VLAN이나 포트를 가리킨다. | 액세스 포트의 VLAN 소속과 `bridge fdb show br br0`를 대조한다. |
| 브리지 행은 맞지만 MAC별 `self dst` 행이 없다. | 장치의 기본 플러딩 엔트리와 원격 목적지를 본다. 기본 피어가 올바르면 트래픽이 그곳으로 전달될 수도 있다. EVPN 구성이라면 수신 Type 2와 원격 MAC 설치도 확인한다. |
| 두 행은 맞지만 송신 언더레이에 VXLAN UDP가 없다. | 실제 내부 프레임이 VXLAN 장치에 들어오는지 확인한 뒤 원격 VTEP의 경로와 출력 인터페이스를 검사한다. |
| 외부 UDP는 도착하지만 수신 호스트에서 내부 프레임이 안 보인다. | 수신 VTEP의 UDP 포트와 VNI를 대조하고, 역캡슐화 이후 브리지와 액세스 포트를 추적한다. |

예를 들어 Type 2가 있는데 커널 설치만 누락됐다는 가설은 동일 MAC의 원격 경로, `master` 행, `self dst` 행을 각각 조회해서 검증한다. 원인을 수정한 뒤 동일 MAC과 VNI로 다시 프레임을 보내고 양쪽 캡처를 비교한다.

## 11. 실습

이미 동작 중인 본인 실습 토폴로지에서 실행한다. 아래 이름과 IP는 위 예시의 값으로, 실제 값에 맞춰 바꾼다. BGP 상태와 대조하는 단계는 EVPN 구성에서 적용한다. 먼저 송신 VTEP에서 브리지 소속, VXLAN 설정, 원격 경로를 확인한다.

```bash
ip -d link show dev vxlan10
bridge link show dev vxlan10
bridge fdb show br br0
bridge fdb show dev vxlan10
ip route get 192.0.2.2
```

그다음 별도 터미널 두 개에서 안쪽과 바깥쪽을 각각 캡처한다. 원격으로 테스트 ping을 한 번 보낸 뒤 동일한 왕복의 ARP 또는 ICMP와 VXLAN 헤더를 대조한다. 예시 언더레이 포트는 `eth0`이며 UDP 목적지 포트는 4789다. 이웃이 이미 학습됐다면 첫 ARP는 보이지 않을 수 있다.

```bash
sudo tcpdump -eni vxlan10 'arp or icmp'
```

```bash
sudo tcpdump -ni eth0 -vv 'udp dst port 4789'
```

예상 결과는 내부 목적지가 원격 호스트 MAC이고, 외부 목적지는 `self dst`가 가리키는 VTEP인 것이다. 내부 브로드캐스트의 외부 목적지가 예시의 기본 피어와 일치하는지도 확인한다. 이 환경에서는 netlink 조회 권한과 실습 토폴로지가 없어 라이브 FDB 및 패킷 캡처를 검증하지 못했다.

## 12. 간격 반복

- [#007 EVPN](2026-12-18-007-bgp-evpn-mac-ip-advertisement.md) · 1일. Type 2의 next hop이 위 출력의 어느 값과 연결되는가?
- [#001 MAC 학습](2026-12-12-001-ethernet-switching-mac-learning.md) · 7일. 브리지 조회에 목적지 MAC 항목이 없을 때와 VXLAN 장치 조회에 목적지 MAC 항목이 없을 때, 각 단계가 무엇을 결정하는가?

## 13. Active Recall

1. 동일 MAC이 `master br0`과 `self dst 192.0.2.2`에 모두 있다. 두 행을 차례대로 사용해 패킷 경로를 말해 보라.
2. `00:00:00:00:00:00` 행의 `dst`가 `239.1.1.10`이다. 내부 ARP 요청의 목적지 MAC과 외부 IP 목적지는 무엇인가?
3. 브리지의 MAC별 엔트리는 있고 VXLAN 장치의 MAC별 엔트리는 없다. 외부 UDP가 계속 보일 수 있는 조건은 무엇인가?

## 14. 기술 면접 질문

1. 원격 두 피어 중 한 곳만 호스트 ARP를 받는다. 내부 ARP의 전달과 외부 복제 목록을 어느 지점에서 비교하겠는가?
2. EVPN Type 2와 VXLAN FDB에서 같은 목적지를 확인했다. 그래도 트래픽이 실패하면 어떤 순서로 가설을 좁히겠는가?

## 15. 핵심 정리

- 브리지 `master` 행은 출력 포트를, VXLAN 장치 `self dst` 행은 원격 IP를 보여준다.
- 전부 0인 MAC 행은 VXLAN의 기본 원격 전달에 쓰일 수 있다.
- 브리지 FDB에서 시작해 VXLAN FDB, 언더레이 경로, 실제 헤더 순서로 확인한다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — 이 구성에서 Type 2의 원격 next hop은 VXLAN 장치 항목의 `dst`와 연결된다. 브리지는 어느 로컬 포트로 복제할지를, VXLAN 장치는 어느 외부 IP로 보낼지를 결정한다.
- **Active Recall 1** — 브리지가 `vxlan10`을 고른 뒤 VXLAN 장치가 `192.0.2.2`로 캡슐화한다.
- **Active Recall 2** — 내부는 `ff:ff:ff:ff:ff:ff`, 외부는 `239.1.1.10`이다. 해당 기본 엔트리가 쓰이는 구성을 가정한다.
- **Active Recall 3** — 프레임이 VXLAN 장치까지 들어오고 전부 0인 MAC 엔트리에 사용 가능한 원격 목적지가 등록돼 있으면 외부 UDP가 나갈 수 있다.
- **면접 1** — 송신 브리지와 VXLAN 장치에서 같은 ARP를 확인하고, 장치의 기본 원격 목록 또는 그룹 상태를 외부 캡처와 대조한다. 송신 쪽에 복제본이 있다면 각 VTEP의 언더레이에서 수신 여부를 확인한다.
- **면접 2** — 브리지의 VNI 연결, 원격 VTEP 경로, 양쪽 언더레이 UDP, 수신 VNI와 액세스 출력, 반환 경로 순서로 확인한다.

</details>

## 16. 참고 자료

- iproute2, bridge(8). FDB의 `master`, `self`, `extern_learn` 플래그. <https://man7.org/linux/man-pages/man8/bridge.8.html>
- Linux Kernel Documentation, Virtual eXtensible Local Area Networking. VXLAN 장치의 기본 목적지와 FDB. <https://docs.kernel.org/networking/vxlan.html>
- Linux kernel source, `vxlan_xmit`. MAC 조회가 실패했을 때 전부 0인 MAC을 조회하는 송신 경로. <https://codebrowser.dev/linux/linux/drivers/net/vxlan/vxlan_core.c.html>
- NVIDIA Cumulus Linux Documentation, Ethernet Bridging. 같은 원격 MAC에 대한 브리지 항목과 VXLAN 장치 항목의 출력 예시. <https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/Layer-2/Ethernet-Bridging-VLANs/>
- FRRouting Documentation, EVPN. VXLAN 장치와 브리지 포트에서의 동적 학습 설정. <https://docs.frrouting.org/en/latest/evpn.html>
