---
review_id: "004"
date: 2026-12-15
domain: networking
topic: "Container Packet Flow Through veth and Linux Bridge"
difficulty: foundational
prerequisites: ["Ethernet switching and MAC learning", "IPv4 routing and ARP", "Linux Network Namespaces"]
related_topics: ["veth", "Linux Bridge", "Forwarding Database", "Container Networking", "Packet Capture"]
estimated_minutes: 15
---

# #004 veth와 Linux Bridge를 통한 컨테이너 패킷 흐름

## 1. 학습 목표

- 컨테이너 A의 `eth0`에서 컨테이너 B의 `eth0`까지 ARP와 IPv4 프레임이 지나가는 인터페이스를 설명한다.
- veth 피어의 링크 상태, 브리지 포트 소속, FDB와 이웃 테이블을 각각 확인한다.
- 컨테이너의 경로는 그대로인데 통신이 끊겼을 때, 관측 지점을 골라 단절된 링크를 찾는다.

## 2. 선수 지식

[#003 네트워크 네임스페이스](2026-12-14-003-linux-network-namespace.md)는 인터페이스와 라우팅 상태가 속한 문맥을 설명한다. [#002 라우팅과 ARP](2026-12-13-002-ipv4-routing-and-arp.md)는 다음 홉 IP가 목적지 MAC으로 해석되는 과정을, [#001 스위칭과 MAC 학습](2026-12-12-001-ethernet-switching-mac-learning.md)은 스위치가 출력 포트를 결정하는 과정을 다룬다.

## 3. 해결하려는 문제

각 컨테이너의 소켓과 경로를 독립적으로 유지하면서, 한 노드의 여러 컨테이너가 같은 IPv4 서브넷에서 통신해야 한다. 네임스페이스마다 인터페이스를 연결하고, 그 인터페이스들이 속할 공통 Ethernet 세그먼트를 구성해야 한다.

## 4. 핵심 개념

| 구성 요소 | 담당하는 일 |
|---|---|
| veth (Virtual Ethernet) | 쌍으로 생성되는 가상 Ethernet 인터페이스. 한쪽의 송신 프레임이 피어의 수신으로 들어간다. |
| Linux Bridge | 여러 포트 사이에서 목적지 MAC으로 프레임을 전달하는 소프트웨어 L2 스위치. |
| 브리지 포트 (Bridge port) | 브리지에 등록된 인터페이스. 이 구성에서는 각 컨테이너 veth의 반대쪽 끝이 포트가 된다. |
| FDB | 브리지에서 특정 MAC으로 보낼 때 사용할 포트를 담는 테이블. |
| 이웃 테이블 (Neighbor table) | 컨테이너의 출력 인터페이스에서 IPv4 주소에 대응하는 MAC을 담는 테이블. |

브리지 포트에 IPv4 주소를 설정하지 않은 상태로도 컨테이너 간 L2 전달이 가능하다. 외부 서브넷으로 라우팅할 필요가 있으면 게이트웨이의 IP와 포워딩은 별도로 구성한다.

## 5. 내부 동작

두 컨테이너가 같은 `/24`에 있고 VLAN 필터링과 별도 프레임 필터가 없는 브리지에 연결돼 있다고 가정한다.

```mermaid
flowchart TD
  A["A의 eth0"] --- PA["브리지 포트 pa"]
  PA --- BR["Linux Bridge br0"]
  BR --- PB["브리지 포트 pb"]
  PB --- B["B의 eth0"]
```

위 그림에서 첫 링크와 마지막 링크가 각각 veth 쌍이다. A가 B에게 처음 IPv4 패킷을 보낼 때 흐름은 다음과 같다.

1. A가 연결 경로(connected route)를 선택한다. 출력 인터페이스는 A의 `eth0`이고 ARP 대상은 B의 IP다.
2. A의 `eth0`이 ARP Request를 브로드캐스트하면 피어 `pa`가 수신한다. 브리지는 A의 출발지 MAC을 `pa`에 학습한 뒤, 같은 도메인에서 전달 가능한 다른 포트인 `pb`로 복제한다.
3. `pb`에서 송신한 프레임은 B의 `eth0`에서 수신된다. B가 ARP Reply를 보내면 브리지는 반대 방향에서 B의 MAC을 `pb`에 학습한다. 이미 아는 A의 MAC을 조회해 `pa`로 응답을 보낸다.
4. A는 이웃 테이블의 B MAC으로 ICMP Echo Request를 전송한다. 브리지는 FDB의 B 항목을 보고 `pb`만 선택한다. 순수 브리징 구간에서는 IP TTL이 감소하지 않는다.

## 6. 다른 기술과의 연결

컨테이너 런타임은 네임스페이스·가상 링크·주소를 설정할 수 있다. 설정이 완료된 뒤 각 프레임을 넘기는 데이터 경로는 커널의 veth와 브리지가 담당한다. Docker의 일반적인 bridge 네트워크는 여기에 외부 통신 및 포트 게시를 위한 설정을 더한다. 이 회차의 A↔B 경로는 같은 브리지 내부 통신만을 다룬다.

## 7. 적용 예시

동일 호스트의 API 컨테이너가 캐시 컨테이너의 IPv4 주소에 연결한다. 두 컨테이너에 표시되는 인터페이스 이름이 모두 `eth0`이어도 각 이름은 로컬 네임스페이스에서 해석된다.

| 관측 지점 | 확인할 상태 |
|---|---|
| A의 `eth0` | `ip route get`의 출력 인터페이스, B의 이웃 MAC |
| 브리지의 `pa`와 `pb` | 두 포트의 소속과 상태, FDB에 학습된 A·B MAC |
| B의 `eth0` | ARP Request와 ICMP가 실제로 수신되는지 |

## 8. 도입 기준

- 같은 호스트의 여러 워크로드에 공통 L2 세그먼트가 필요하면 veth와 브리지를 조합한다.
- 네임스페이스 두 개를 연결한 단일 링크로 충분하면 veth 쌍 하나만으로 구성할 수 있다.
- 요구사항이 서로 다른 서브넷 간 IP 연결이면 경로와 게이트웨이를 설계한다. 다중 호스트 사이에서 같은 L2가 필요한 경우에는 물리 L2 연결이나 VXLAN 같은 확장 방식도 검토한다.

## 9. 대안과 트레이드오프

| 방식 | 적합한 조건 | 비용과 제약 |
|---|---|---|
| veth 직접 연결 | 양 끝만 연결하는 고정 구성 | 참여자가 늘면 링크와 경로 구성이 늘어남 |
| 여러 veth를 브리지에 연결 | 같은 호스트에 여러 L2 참여자가 있음 | FDB, 브로드캐스트 범위와 브리지 포트 상태를 관리 |
| L3 경계 배치 | IP 도달성이 요구사항을 충족함 | 연결망마다 경로 설계가 필요하고 L2 브로드캐스트 범위는 줄어듦 |

## 10. 장애 분석

**증상** — A의 `ip route get` 결과는 올바르고 A의 `eth0`도 UP인데 B로의 ping이 실패한다.

1. **관측.** 스위치 네임스페이스에서 `ip link show master br0`와 `bridge link show`로 `pa`와 `pb`의 소속과 전달 상태를 확인한다.
2. **가설.** `pb`가 브리지에서 분리됐다. B의 veth와 피어는 계속 UP일 수 있고, A의 경로와 기존 ARP 항목도 당분간 정상처럼 보일 수 있다.
3. **검증.** A에서 발생시킨 ARP 또는 ICMP가 `pa`에서 수신되고 `pb`에서는 보이지 않는지 양단 캡처로 확인한다. `pb`가 여전히 브리지에 속한다면 포트 상태, VLAN 설정, FDB와 필터 정책을 확인한다.
4. **복구.** 누락된 포트 소속이 원인으로 확인되면 의도한 브리지에 다시 연결한다. ping과 FDB를 다시 조회해 B의 MAC이 올바른 포트에 학습되는지 본다.

캡처는 개별 포트에서 비교한다. `tcpdump -eni pa 'arp or icmp'`와 `tcpdump -eni pb 'arp or icmp'`를 브리지가 속한 네임스페이스에서 실행하면 Ethernet 헤더와 각 포트에서 보인 프레임을 함께 확인할 수 있다.

## 11. 실습

Linux 실습 VM에서 `iproute2`와 `ping`을 사용한다. 아래 블록은 별도 네임스페이스 안에 브리지와 두 veth 쌍을 만들며, VM의 물리 인터페이스에 연결하지 않는다. 정상 통신, 포트 분리, 복구 순으로 확인하고 만든 네임스페이스를 종료 시 제거한다.

```bash
sudo bash <<'LAB'
set -euo pipefail
a="r004-a-$$"
b="r004-b-$$"
sw="r004-sw-$$"
created=()

cleanup() {
    for ns in "${created[@]}"; do
        ip netns del "$ns" || true
    done
}
trap cleanup EXIT

for ns in "$a" "$b" "$sw"; do
    ip netns add "$ns"
    created+=("$ns")
    ip -n "$ns" link set lo up
done

ip -n "$sw" link add br0 type bridge stp_state 0
ip -n "$sw" link set br0 up

connect_host() {
    local host="$1" port="$2" mac="$3" address="$4"
    ip -n "$sw" link add "$port" type veth peer name eth0 netns "$host"
    ip -n "$host" link set eth0 address "$mac"
    ip -n "$host" addr add "$address" dev eth0
    ip -n "$sw" link set "$port" master br0
    ip -n "$sw" link set "$port" up
    ip -n "$host" link set eth0 up
}

connect_host "$a" pa 02:00:00:00:04:0a 192.0.2.10/24
connect_host "$b" pb 02:00:00:00:04:0b 192.0.2.20/24

ip netns exec "$a" ping -c 1 -W 2 192.0.2.20
ip -n "$a" neigh show dev eth0
ip netns exec "$sw" bridge fdb show br br0

ip -n "$sw" link set pb nomaster
ip -n "$sw" link show master br0
ip -n "$a" route get 192.0.2.20
if ip netns exec "$a" ping -c 1 -W 2 192.0.2.20; then
    printf '%s\n' 'Unexpected: ping succeeded with pb detached.' >&2
    exit 1
fi

ip -n "$sw" link set pb master br0
ip netns exec "$a" ping -c 1 -W 2 192.0.2.20
ip netns exec "$sw" bridge fdb show br br0
LAB
```

| 단계 | 예상 결과 |
|---|---|
| 정상 상태 | ping 성공. A의 이웃 테이블에 B의 MAC이 보이고, FDB에는 B의 MAC이 `pb`에 학습된다. |
| 포트 분리 | 브리지 포트 목록에서 `pb`가 사라진다. A의 연결 경로는 그대로지만 ping은 실패한다. |
| 포트 복구 | ping이 다시 성공하고 B의 응답을 통해 FDB에 B의 MAC이 다시 학습된다. |

실행 환경에서 네트워크 장치 설정에 필요한 netlink 접근이 거부됐다. 위 패킷 전달 결과는 실습 VM에서 확인할 예상값이다.

## 12. 간격 반복

- [#003 네임스페이스](2026-12-14-003-linux-network-namespace.md) · 1일. A와 B에 각각 `eth0`가 있는 이유와, A에서 `ip route get`을 실행하면 어느 라우팅 테이블이 조회되는지 설명해 보라.
- [#001 FDB](2026-12-12-001-ethernet-switching-mac-learning.md) · 3일. B의 첫 ARP Reply가 `pb`로 들어올 때, 브리지가 학습하는 MAC과 출력 포트를 골라보라.

## 13. Active Recall

1. ARP 캐시가 비어 있다. A가 B와 같은 서브넷에 있을 때 A의 ARP 대상 IP와 프레임이 지나는 veth 두 쌍을 말해 보라.
2. B의 포트 `pb`를 브리지에서 분리했는데 A의 `ip route get`은 그대로다. 두 상태가 동시에 성립하는 이유는 무엇인가?
3. B의 ARP 응답이 `pb`에서 보이고 `pa`에는 도달하지 않는다. 브리지에서 무엇을 확인할 것인가?

## 14. 기술 면접 질문

1. 같은 노드의 컨테이너 두 개가 통신할 수 없다. 양쪽 `eth0`가 UP이면 어떤 상태와 관측으로 veth 피어, 브리지, 수신자 문제를 구분하겠는가?
2. 두 네임스페이스만 연결하던 구조를 같은 서브넷의 여섯 워크로드로 늘려야 한다. 브리지 도입의 근거와 새로 관리해야 할 상태를 설명하라.

## 15. 핵심 정리

- veth는 프레임을 쌍의 반대쪽으로 넘긴다. 브리지는 여러 포트 중 어디로 보낼지 결정한다.
- 같은 브리지의 컨테이너 통신은 각 네임스페이스의 연결 경로, ARP와 브리지의 FDB를 차례로 거친다.
- 링크 UP과 유효한 IP 경로를 확인한 뒤에도 브리지 포트 소속과 전달 상태를 확인해야 한다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — 인터페이스 이름과 경로 상태는 네임스페이스별로 해석된다. B의 응답을 수신한 브리지는 B MAC을 `pb`에 학습하고 기존 A MAC의 포트 `pa`로 응답을 보낸다.
- **Active Recall 1** — ARP 대상은 B의 IP다. 프레임은 `A:eth0 → pa → br0 → pb → B:eth0`를 지난다.
- **Active Recall 2** — A의 연결 경로는 A의 인터페이스 주소에서 생긴 상태다. `pb`의 브리지 소속이 바뀌어도 A가 보유한 경로는 유지될 수 있다.
- **Active Recall 3** — `pa`의 소속과 전달 상태, A MAC의 FDB 매핑부터 확인한다. VLAN 필터링이나 프레임 필터가 있다면 해당 설정과 카운터도 본다.
- **면접 1** — 네임스페이스별 `ip link`와 브리지 포트 목록에서 토폴로지를 확인한다. A의 송신, `pa`의 수신, `pb`의 송신, B의 수신과 응답을 순서대로 비교한다.
- **면접 2** — 여러 워크로드에 공통 L2가 필요하면 각 veth의 브리지 쪽 포트를 한 브리지에 연결한다. 새로 관리할 상태는 포트 소속과 전달 상태, FDB, 브로드캐스트 범위다.

</details>

## 16. 참고 자료

- Linux man-pages, veth(4). veth 쌍의 전달 동작과 링크 상태. <https://www.man7.org/linux/man-pages/man4/veth.4.html>
- Linux Kernel Documentation, Ethernet Bridging. 프레임 전달과 브리지의 VLAN 동작. <https://docs.kernel.org/networking/bridge.html>
- iproute2, ip-link(8). veth 생성과 인터페이스의 브리지 연결. <https://man7.org/linux/man-pages/man8/ip-link.8.html>
- iproute2, bridge(8). 브리지 포트와 FDB 조회. <https://man7.org/linux/man-pages/man8/bridge.8.html>
- Docker Docs, Bridge network driver. 단일 호스트 브리지 네트워크와 포트 게시. <https://docs.docker.com/engine/network/drivers/bridge/>
