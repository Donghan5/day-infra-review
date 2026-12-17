---
review_id: "006"
date: 2026-12-17
domain: networking
topic: "VXLAN Encapsulation and VTEP Data Path"
difficulty: intermediate
prerequisites: ["Ethernet switching and MAC learning", "IPv4 routing and ARP", "veth and Linux Bridge"]
related_topics: ["VNI", "VTEP", "Underlay and Overlay", "BUM Traffic", "MTU", "BGP EVPN"]
estimated_minutes: 15
---

# #006 VXLAN의 L2 캡슐화와 VTEP 간 데이터 경로

## 1. 학습 목표

- 원격 호스트로 향하는 프레임에서 내부 목적지 MAC, 외부 목적지 IP, VNI의 역할을 설명한다.
- 첫 ARP와 이후 유니캐스트가 VTEP 사이를 어떻게 지나가는지 예측한다.
- 패킷 캡처와 두 종류의 FDB 조회로 액세스 구간, 터널, 언더레이 장애를 구분한다.

## 2. 선수 지식

[#004 veth와 Linux Bridge](2026-12-15-004-veth-and-linux-bridge.md)의 로컬 브리지는 목적지 MAC을 보고 출력 포트를 정한다. [#002 IPv4 라우팅과 ARP](2026-12-13-002-ipv4-routing-and-arp.md)의 라우터는 IP 목적지를 보고 다음 홉을 찾는다. VXLAN은 이 두 동작을 겹쳐 사용한다.

## 3. 해결하려는 문제

두 서버의 워크로드가 동일 Ethernet 세그먼트에 있어야 하지만, 서버 사이의 물리망은 IP로 라우팅된다. VXLAN은 Ethernet 프레임을 UDP/IP에 넣어 IP망을 건너게 한다. 양 끝의 터널 종단이 프레임을 다시 꺼내 각 로컬 Ethernet 세그먼트에 전달한다.

## 4. 핵심 개념

| 개념 | 전달에서의 역할 |
|---|---|
| 언더레이 (Underlay) | 외부 목적지 IP로 라우팅하는 네트워크. |
| 오버레이 (Overlay) | 워크로드가 사용하는 가상 Ethernet 세그먼트. |
| VTEP (VXLAN Tunnel Endpoint) | 내부 프레임을 캡슐화하거나 외부 헤더를 제거하는 터널 종단. |
| VNI (VXLAN Network Identifier) | 24비트 VXLAN 세그먼트 식별자. 수신 측에서 프레임을 어느 오버레이에 넘길지 결정하는 데 쓰인다. |
| BUM | Broadcast, Unknown Unicast, Multicast. 원격으로 복제할 대상 집합이나 운반 방식이 필요할 수 있다. |

브리지와 VXLAN 포워딩 데이터베이스(FDB)를 함께 쓸 때, 브리지 FDB는 MAC이 로컬 포트와 VXLAN 포트 중 어디에 있는지 알려준다. VXLAN FDB는 해당 장치 문맥에서 원격 MAC과 VTEP IP를 연결한다. Linux에서 둘 다 `bridge fdb`로 다룰 수 있어 출력 해석 시 조회 대상을 확인해야 한다.

## 5. 내부 동작

1. **액세스 입력.** A가 원격 B의 MAC으로 Ethernet 프레임을 보낸다. 송신 쪽 브리지는 로컬 포트와 터널 포트 중에서 전달할 곳을 찾는다.
2. **원격 종단 선택.** VTEP A는 알려진 원격 MAC의 터널 목적지를 찾는다. 목적지가 미학습이거나 브로드캐스트라면 구성된 BUM 전달 방법을 적용한다.
3. **캡슐화와 언더레이 전달.** 내부 Ethernet 프레임 앞에 VXLAN 헤더, UDP 헤더, 외부 IP 헤더를 붙인다. 언더레이는 외부 목적지 IP를 라우팅한다. RFC 7348에서 권장하는 VXLAN UDP 목적지 포트는 `4789`다.
4. **역캡슐화와 액세스 출력.** VTEP B는 수신한 VXLAN 패킷의 VNI를 오버레이 문맥에 연결하고 내부 프레임을 꺼낸다. 그 프레임은 로컬 브리지를 통해 B 쪽으로 전달된다.

외부 Ethernet 헤더가 붙은 링크에서의 순서는 **외부 Ethernet → 외부 IP → UDP → VXLAN → 내부 Ethernet → 내부 페이로드**다. 내부 프레임에 IP 패킷이 들어 있는 경우, 언더레이 라우터가 줄이는 TTL은 외부 IP 헤더의 TTL이다.

## 6. 다른 기술과의 연결

- **ARP.** B의 MAC이 미해결 상태라면 A는 같은 오버레이에서 ARP Request를 브로드캐스트한다. 안쪽이 브로드캐스트여도 두 VTEP 사이에서는 바깥쪽 목적지 IP가 유니캐스트일 수 있다.
- **Flood-and-learn.** RFC 7348의 학습 방식에서는 수신 VTEP가 내부 출발지 MAC과 외부 출발지 VTEP IP를 바탕으로 원격 위치를 학습할 수 있다.
- **BGP EVPN.** 원격 MAC 및 관련 IP 도달 정보를 제어 평면으로 배포할 수 있다. 프레임을 실제로 캡슐화하고 전달하는 데이터 경로는 VTEP가 담당한다.

## 7. 적용 예시

호스트 A와 B는 VNI 42에 속한다. A의 VTEP IP는 `192.0.2.1`, B의 VTEP IP는 `192.0.2.2`다. 두 VTEP는 상대를 기본 원격 목적지로 가진다.

| 패킷 | 내부 목적지 MAC | 외부 목적지 IP |
|---|---|---|
| A의 첫 ARP Request | `ff:ff:ff:ff:ff:ff` | `192.0.2.2` |
| B의 ARP Reply | A의 MAC | `192.0.2.1` |
| A의 첫 ICMP Echo Request | B의 MAC | `192.0.2.2` |

이 토폴로지에서 송신 VTEP는 단일 원격 대상으로 BUM도 전달한다. 더 많은 VTEP에 같은 프레임을 보내야 하면 송신 VTEP가 여러 유니캐스트 복제본을 만들거나, 멀티캐스트를 지원하는 언더레이가 분기를 맡을 수 있다.

## 8. 도입 기준

- 여러 서버에 공통 L2 세그먼트가 필요하고 그 사이를 라우팅된 IP망으로 연결했다면 VXLAN을 검토한다.
- 한 호스트 안의 L2 연결은 Linux Bridge로 구성할 수 있다.
- 요구사항이 서비스 간 IP 도달성이라면 직접 L3 라우팅도 검토한다. 불필요한 L2 확장은 브로드캐스트와 장애의 영향 범위를 넓힐 수 있다.

## 9. 대안과 트레이드오프

| 방식 | 적용 조건 | 운영 비용 |
|---|---|---|
| 정적 원격 VTEP | 피어가 적고 구성이 고정됨 | 피어 추가나 변경을 수동으로 반영. 여러 유니캐스트 복제본은 송신 링크를 더 사용함. |
| 언더레이 멀티캐스트 | 여러 VTEP에 도달해야 하고 언더레이가 멀티캐스트를 지원 | 언더레이 그룹과 전달 상태를 운영하고 점검해야 함. |
| 직접 L3 라우팅 | 동일 L2 없이 IP 통신이 가능함 | 오버레이 캡슐화 없이도 경로 광고와 접근 정책을 운영해야 함. |

외부 IPv4 헤더에 옵션이 없고 내부 VLAN 태그도 없다면 언더레이 IP MTU 기준으로 **50바이트**가 추가된다. 외부 IPv4 20, UDP 8, VXLAN 8, 내부 Ethernet 14바이트의 합이다. 따라서 언더레이 경로 MTU가 1500이면 내부 IP MTU 1450을 출발점으로 삼을 수 있다. 외부 IPv6, 내부 태그, 추가 터널이 있으면 실제 헤더 길이로 다시 계산한다.

## 10. 장애 분석

**증상** — 두 VTEP의 언더레이 IP에는 ping이 되지만, 오버레이 워크로드의 ARP 요청에 응답이 없다.

| 관측 지점 | 확인할 가설 |
|---|---|
| 송신 액세스 포트와 VXLAN 장치 | 내부 ARP가 브리지에서 터널 포트로 전달되는가? 포트 소속과 FDB 또는 플러딩 설정을 확인한다. |
| 양쪽 언더레이 인터페이스 | 송신 쪽에서 보인 UDP VXLAN 패킷이 수신 쪽에도 도착하는가? 외부 목적지 IP와 UDP 포트, 경로와 필터를 확인한다. |
| 수신 VXLAN 장치와 액세스 포트 | 들어온 VNI와 수신 VTEP 설정이 일치하는가? 역캡슐화된 프레임이 B 쪽으로 나가는가? |
| 응답 방향의 같은 지점 | B가 응답을 생성하고 반대쪽 터널로 회신하는가? 원격 VTEP 매핑과 링크를 확인한다. |

작은 ping만 성공하고 큰 패킷이 실패할 때는 경로 MTU를 별도 가설로 둔다. 크기를 바꾸며 재현하고, 외부 캡처에서 조각화나 ICMP 오류를 찾아 본다. 근거가 확인되면 오버레이 MTU를 낮추거나 전체 언더레이 경로의 MTU를 맞춘 뒤 같은 크기로 검증한다.

## 11. 실습

Linux 실습 VM에 `iproute2`, `ping`, `tcpdump`를 준비한다. 아래 블록은 두 네임스페이스와 veth 언더레이를 만들고 VXLAN 장치에 오버레이 IP를 직접 배치한다. 브리지 포트가 추가된 토폴로지에서도 외부 캡슐화는 같은 방식으로 관측할 수 있다. 이름이 비어 있는 실습 VM에서 실행한다.

```bash
set -e
sudo ip netns add vxlab-a
sudo ip netns add vxlab-b
sudo ip -n vxlab-a link add under0 type veth peer name under0 netns vxlab-b
sudo ip -n vxlab-a addr add 192.0.2.1/24 dev under0
sudo ip -n vxlab-b addr add 192.0.2.2/24 dev under0
sudo ip -n vxlab-a link set under0 up
sudo ip -n vxlab-b link set under0 up

sudo ip -n vxlab-a link add vx42 type vxlan id 42 dev under0 \
    local 192.0.2.1 remote 192.0.2.2 dstport 4789
sudo ip -n vxlab-b link add vx42 type vxlan id 42 dev under0 \
    local 192.0.2.2 remote 192.0.2.1 dstport 4789
sudo ip -n vxlab-a addr add 198.51.100.10/24 dev vx42
sudo ip -n vxlab-b addr add 198.51.100.20/24 dev vx42
sudo ip -n vxlab-a link set vx42 mtu 1450 up
sudo ip -n vxlab-b link set vx42 mtu 1450 up
```

한 터미널에서 외부 UDP 헤더와 VNI를 본다. 다른 터미널에서 첫 ping을 보내고 오버레이 이웃과 VXLAN FDB를 조회한다.

```bash
sudo ip netns exec vxlab-a tcpdump -ni under0 -vv 'udp dst port 4789'
```

```bash
sudo ip netns exec vxlab-a ping -c 2 -W 2 198.51.100.20
sudo ip -n vxlab-a neigh show dev vx42
sudo ip netns exec vxlab-a bridge fdb show dev vx42
```

예상 결과는 외부에서 `192.0.2.1 ↔ 192.0.2.2`의 UDP와 VNI 42가 보이고, 내부에서 `198.51.100.10 ↔ 198.51.100.20`의 ARP와 ICMP가 전달되는 것이다. 내부만 직접 캡처하려면 같은 네임스페이스의 `vx42`에서 `tcpdump -eni vx42 'arp or icmp'`를 실행한다. 캡처를 종료한 뒤 다음과 같이 실습 자원을 정리한다.

```bash
sudo ip netns del vxlab-a
sudo ip netns del vxlab-b
```

실행 환경에서 네트워크 장치 설정에 필요한 netlink 접근이 거부됐다. 패킷 전달 결과는 실습 VM에서 확인할 예상값이다.

## 12. 간격 반복

- [#003 네트워크 네임스페이스](2026-12-14-003-linux-network-namespace.md) · 3일. 한 VM에서 두 네임스페이스가 각각 `under0`과 `vx42`라는 이름을 가질 수 있는 이유는 무엇인가?
- [#001 FDB](2026-12-12-001-ethernet-switching-mac-learning.md) · 개념 연결. 브리지가 VXLAN 포트로 프레임을 넘길 때와 VTEP가 터널 종단을 고를 때 조회하는 값의 차이를 설명해 보라.

## 13. Active Recall

1. 실습의 첫 ARP 요청에서 내부 목적지 MAC과 외부 목적지 IP를 예측하라.
2. 언더레이 라우터 하나를 지나면 어떤 IP 헤더의 TTL이 줄어드는가? VNI는 어디에 들어 있는가?
3. IPv4 언더레이 MTU가 1500이고 내부 VLAN 태그가 없다. 위 가정에서 내부 IP 패킷 1500바이트를 그대로 보내기 어려운 이유를 계산하라.

## 14. 기술 면접 질문

1. 양쪽 VTEP IP가 도달 가능하고 송신 측에서 VXLAN UDP 패킷을 확인했다. 어느 지점에서 무엇을 확인해 필터 드롭, VNI 불일치, 수신 액세스 구성 문제를 구분하겠는가?
2. VTEP 두 대에 정적 유니캐스트를 썼다. 여러 랙으로 확대할 때 데이터 평면 복제 비용과 원격 도달 정보의 배포 비용을 어떻게 평가하겠는가?

## 15. 핵심 정리

- 내부 목적지 MAC은 오버레이 수신자를, 외부 목적지 IP는 언더레이가 도달해야 할 터널 종단을 가리킨다.
- VNI는 수신 VTEP에서 내부 프레임을 어느 세그먼트에 넘길지 결정하는 데 쓰인다.
- 장애 지점은 내부 프레임, 외부 UDP/IP, 역캡슐화 이후를 순서대로 관측해 좁힌다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — 인터페이스 이름과 경로는 각 네임스페이스 안에서 해석된다. 브리지의 MAC 조회는 출력 포트를 찾고, VXLAN 장치의 원격 MAC 조회는 VTEP IP를 찾는다.
- **Active Recall 1** — 내부 목적지는 `ff:ff:ff:ff:ff:ff`, 외부 목적지는 실습에 설정된 `192.0.2.2`다.
- **Active Recall 2** — 언더레이 라우터는 외부 IP TTL을 줄인다. VNI는 UDP 페이로드의 VXLAN 헤더에 있다.
- **Active Recall 3** — 외부 IP 20 + UDP 8 + VXLAN 8 + 내부 Ethernet 14바이트 때문에 외부 IP 패킷이 1550바이트가 된다.
- **면접 1** — 수신 언더레이에서 UDP 도착 여부를 본다. 도착하면 UDP 목적지 포트와 VNI를 로컬 설정과 비교하고, VXLAN 장치와 액세스 포트 사이에서 내부 프레임 전달을 추적한다.
- **면접 2** — VNI별 참여 VTEP 수와 BUM 트래픽 양으로 복제본과 대역폭을 추정한다. 원격 MAC 이동·추가 시 정적 설정의 갱신 규모와 운영 정책을 평가해 제어 평면 도입 필요성을 판단한다.

</details>

## 16. 참고 자료

- RFC 7348 §4–5. VXLAN 전달, MTU, 헤더 형식. <https://datatracker.ietf.org/doc/html/rfc7348>
- Linux Kernel Documentation, Virtual eXtensible Local Area Networking. Linux VXLAN과 FDB. <https://docs.kernel.org/networking/vxlan.html>
- iproute2, ip-link(8). VXLAN 장치의 `id`, `remote`, `group`, `dstport` 설정. <https://man7.org/linux/man-pages/man8/ip-link.8.html>
- iproute2, bridge(8). 브리지와 VXLAN FDB 조회. <https://man7.org/linux/man-pages/man8/bridge.8.html>
