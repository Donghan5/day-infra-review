---
review_id: "002"
date: 2026-12-13
domain: networking
topic: "IPv4 Routing and ARP for Next-Hop Delivery"
difficulty: foundational
prerequisites: ["IPv4 prefixes and subnet masks", "Ethernet switching and MAC learning"]
related_topics: ["Longest Prefix Match", "Forwarding Information Base", "Neighbor cache", "Ethernet FDB", "Linux Network Namespace"]
estimated_minutes: 15
---

# #002 IPv4 라우팅과 ARP를 통한 다음 홉 전달

## 1. 학습 목표

- 목적지 IPv4 주소로 출력 인터페이스와 다음 홉을 찾은 뒤, 어느 IP 주소를 ARP로 조회할지 예측한다.
- 라우터를 지나면서 IP 헤더와 Ethernet 헤더가 각각 어떻게 바뀌는지 설명한다.
- `ip route get`, `ip neigh`, 패킷 캡처를 이용해 전달이 멈춘 지점을 찾는다.

## 2. 선수 지식

IPv4 프리픽스 `/24`는 상위 24비트를 비교한다는 뜻이다. Ethernet의 출발지·목적지 MAC과 스위치의 FDB 조회는 [#001 Ethernet 스위칭과 MAC 학습](2026-12-12-001-ethernet-switching-mac-learning.md)에서 복습할 수 있다. 이번 예시는 일반적인 IPv4 유니캐스트 및 Ethernet 링크를 가정하며 NAT와 별도 정책 라우팅을 사용하지 않는다.

## 3. 해결하려는 문제

호스트 A는 원격 호스트 B의 IPv4 주소를 알고 있다. A의 NIC가 Ethernet 프레임을 내보내려면 **현재 링크에서 받을 장치의 MAC**도 필요하다. B가 다른 서브넷에 있으면 우선 연결된 라우터에 패킷을 넘기고, 그 라우터가 자기 쪽의 다음 전달을 결정한다.

## 4. 핵심 개념

| 개념 | 질문 | 결과의 예 |
|---|---|---|
| 가장 긴 프리픽스 일치 (Longest Prefix Match) | 선택된 라우팅 테이블에서 목적지와 일치하는 가장 구체적인 프리픽스는? | `198.51.100.0/24`가 `0.0.0.0/0`보다 우선 |
| 다음 홉 (Next hop) | 이 링크에서 IP 패킷을 받을 장치의 IPv4 주소는? | 직접 연결 경로에서는 목적지 자체, `via` 경로에서는 게이트웨이 |
| 주소 결정 프로토콜 (ARP) | 다음 홉 IP를 이 인터페이스에서 어느 MAC으로 보낼까? | `192.0.2.1 → MAC_R1` |
| FDB (Forwarding Database) | 목적지 MAC에 해당하는 프레임을 어느 스위치 포트로 보낼까? | `MAC_R1 → port 2` |

기본 경로(default route)도 프리픽스 길이가 0인 경로다. Linux에서 정책 라우팅을 쓰는 경우 먼저 어떤 규칙과 테이블이 적용되는지 확인한다. 아래 예시는 동일 테이블 내의 프리픽스 선택을 설명한다.

## 5. 내부 동작

1. **경로 조회.** 커널은 목적지 IP로 경로를 조회해 출력 인터페이스와 다음 홉 IP를 얻는다. 같은 테이블에서 `/24`와 `/0`이 모두 맞으면 `/24` 경로를 선택한다.
2. **이웃 조회.** 커널은 출력 인터페이스의 이웃 테이블에서 해당 다음 홉 IP의 MAC을 찾는다. 사용할 항목이 없으면 이 링크에 ARP Request를 브로드캐스트한다. 일반적인 초기 조회에서 해당 IP를 가진 장치가 유니캐스트 ARP Reply를 보내면, 호스트가 매핑을 사용해 대기 중인 데이터 패킷을 전송할 수 있다.
3. **Ethernet 전송.** 송신 인터페이스의 MAC을 출발지로, 해석한 MAC을 목적지로 프레임을 만들어 전송한다. 중간 L2 스위치는 목적지 MAC을 FDB로 조회한다.
4. **라우터 전달.** 라우터는 수신 프레임에서 IPv4 패킷을 꺼내 목적지 IP에 대해 다시 경로를 선택한다. 정상적으로 전달할 때 TTL을 줄이고 IPv4 헤더 체크섬을 갱신한 뒤, 출력 링크에 맞는 새 Ethernet 헤더를 붙인다. NAT를 적용하지 않는 일반 IP 전달에서는 출발지·목적지 IP가 유지된다.

ARP가 해석하는 주소는 **그 출력 링크의 다음 홉 IP**다. 라우터는 수신한 ARP 브로드캐스트를 IP 패킷처럼 다음 링크로 전달하지 않는다. 다음 링크에서 주소 결정이 필요하면 자신의 출력 인터페이스에서 새 ARP 요청을 보낸다.

## 6. 다른 기술과의 연결

전 회차의 스위치는 ARP 요청 프레임의 출발지 MAC을 보고 FDB를 학습할 수 있다. 같은 순간 호스트 측의 ARP는 IP와 MAC의 매핑을 알아내고 있다. 따라서 호스트에서 `ip neigh`가 정상이어도 스위치의 FDB 엔트리는 독립적으로 만료될 수 있다. Linux Network Namespace에서는 각 네임스페이스의 경로와 이웃 상태를 `ip -n <namespace> route`와 `ip -n <namespace> neigh`로 따로 관찰할 수 있다.

## 7. 적용 예시

```mermaid
flowchart TD
  A["A · 192.0.2.10"] --- L["LAN 1 · 192.0.2.0/24"]
  L --- R["라우터 · 192.0.2.1 / 198.51.100.1"]
  R --- W["LAN 2 · 198.51.100.0/24"]
  W --- B["B · 198.51.100.20"]
```

A의 기본 게이트웨이는 `192.0.2.1`이고, 라우터는 두 LAN에 직접 연결돼 있다. A에서 B로 향하는 Echo Request를 기준으로 보면 다음과 같다.

| 관측 지점 | ARP 대상 IP | 데이터 프레임의 MAC | 데이터 패킷의 목적지 IP |
|---|---|---|---|
| LAN 1 | `192.0.2.1` | `MAC_A → MAC_R1` | `198.51.100.20` |
| LAN 2 | `198.51.100.20` | `MAC_R2 → MAC_B` | `198.51.100.20` |

위 ARP 요청들은 해당 이웃 캐시가 비어 있을 때 관찰된다. A가 TTL 64로 보내면, 라우터 하나를 통과한 LAN 2의 일반적인 캡처에서는 TTL 63이 보인다. B에서 응답하려면 A의 서브넷으로 돌아가는 경로도 필요하다.

## 8. 도입 기준

- 직접 연결된 단일 서브넷에서만 통신하면 호스트는 연결 경로와 ARP로 전달할 수 있다.
- 서로 다른 서브넷 간 IP 연결이 필요하면 L3 전달을 수행할 라우터와 양방향 경로가 필요하다. 인터넷 전체가 필요하지 않다면 필요한 원격 프리픽스에만 경로를 둘 수 있다.
- 네트워크 경계나 장애 범위를 설계할 때, 같은 L2가 필요한 요구사항이 있는지 먼저 확인한다. IP 도달성이면 각 Ethernet 도메인을 라우팅으로 연결할 수 있다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 상황 | 제약 |
|---|---|---|
| 단일 기본 경로 | 호스트의 외부 트래픽이 게이트웨이 하나를 사용 | 경로 분기가 필요하면 더 구체적인 경로 추가 |
| 정적 프리픽스 경로 | 실습 또는 변경이 드문 소규모 네트워크 | 경로 변경과 장애 대응을 직접 관리 |
| 동적 라우팅 | 여러 경로와 변경에 대응해야 하는 라우터 집합 | 경로 정책, 수렴 및 장애 시 동작을 운영해야 함 |

고정 이웃 항목으로 특정 IP–MAC 조합을 유지할 수도 있다. 장치 교체나 MAC 변경을 따라가야 하는 환경에서는 동적 ARP가 변경 비용을 줄인다. 어느 방법도 출력 링크를 선택하는 경로 규칙을 대신하지 않는다.

## 10. 장애 분석

**증상** — A에서 B로 보낸 ping에 응답이 없다. 아래 순서로 처음 어긋난 상태를 찾는다.

| 관측 | 가능한 원인 | 다음 검증 |
|---|---|---|
| A의 `ip route get 198.51.100.20`이 실패하거나 예상과 다른 `dev`를 반환 | 경로 누락, 마스크 오류, 정책 라우팅 | A의 `ip addr`, `ip route`, 필요 시 `ip rule` 확인 |
| A의 게이트웨이 이웃이 `INCOMPLETE`를 거쳐 `FAILED`가 됨 | 해당 링크에서 ARP 답변을 받지 못함 | A와 라우터의 LAN 1 포트 양쪽에서 ARP 캡처. 요청 도달과 응답 반환을 구분 |
| 요청이 라우터의 LAN 1에 보이지만 LAN 2에는 없음 | 포워딩 비활성화, 출력 경로/이웃 문제, 포워딩 필터 | 라우터의 `net.ipv4.ip_forward`, 목적지 경로, B의 이웃 항목, 필터 카운터 확인 |
| 요청이 B에 도달함 | B의 응답 정책 또는 반환 경로 문제 | B의 Echo Reply 생성과 A 방향 경로를 각각 확인 |

예를 들어 A의 마스크나 on-link 경로가 잘못 설정돼 원격 B를 같은 링크로 판단하면, LAN 1에서 게이트웨이 대신 B의 IP를 묻는 ARP가 보일 수 있다. `ip route get`에서 `via` 유무와 캡처의 ARP 대상 IP를 대조해 이 가설을 검증한다. 원인을 수정한 뒤 경로, ARP 응답, ICMP 왕복을 다시 확인한다.

## 11. 실습

Linux 실습 VM에서 `iproute2`, `ping`, `sysctl`을 사용한다. 아래 스크립트는 A–라우터–B의 링크를 네임스페이스 내부에만 만들고 종료 시 제거한다. 명령 구문을 검사했으며 패킷 전송 결과는 예상값이다.

```bash
sudo bash <<'LAB'
set -euo pipefail
a="r002-a-$$"
r="r002-r-$$"
b="r002-b-$$"
created=()

cleanup() {
    for ns in "${created[@]}"; do
        ip netns del "$ns"
    done
}
trap cleanup EXIT

for ns in "$a" "$r" "$b"; do
    ip netns add "$ns"
    created+=("$ns")
    ip -n "$ns" link set lo up
done

ip -n "$a" link add eth0 type veth peer name lan0 netns "$r"
ip -n "$b" link add eth0 type veth peer name lan1 netns "$r"

configure() {
    ip -n "$1" addr add "$3" dev "$2"
    ip -n "$1" link set "$2" up
}
configure "$a" eth0 192.0.2.10/24
configure "$r" lan0 192.0.2.1/24
configure "$r" lan1 198.51.100.1/24
configure "$b" eth0 198.51.100.20/24

ip -n "$a" route add default via 192.0.2.1
ip -n "$b" route add default via 198.51.100.1
ip netns exec "$r" sysctl -qw net.ipv4.ip_forward=1

ip -n "$a" route get 198.51.100.20
ip -n "$r" route get 198.51.100.20
ip netns exec "$a" ping -c 1 -W 2 198.51.100.20
ip -n "$a" neigh show dev eth0
ip -n "$r" neigh show dev lan1
LAB
```

- A의 `route get`은 `via 192.0.2.1 dev eth0`를, 라우터의 조회는 `via` 없이 `dev lan1`을 보여야 한다.
- 왕복이 끝나면 A의 `eth0`에는 `192.0.2.1`의 MAC, 라우터의 `lan1`에는 `198.51.100.20`의 MAC이 보여야 한다. 이웃 항목의 세부 상태 표시와 TTL의 초기값은 실행 환경에 따라 달라질 수 있다.
- Wireshark나 tcpdump로 같은 토폴로지를 관찰한다면 라우터의 두 포트에서 `arp or icmp`를 캡처해, ARP 대상 IP·데이터 프레임 MAC·데이터 패킷 TTL을 비교한다. 재전송 전에 이웃 캐시가 채워져 있으면 ARP가 생략될 수 있다.

## 12. 간격 반복

[#001](2026-12-12-001-ethernet-switching-mac-learning.md) 복습. A의 첫 ARP Request가 스위치를 지나갈 때, 스위치가 학습할 MAC과 프레임의 출력 범위를 말해 보자. Request의 출발지 MAC이 학습되고 브로드캐스트는 같은 브리지 도메인의 적격 포트로 전달된다.

## 13. Active Recall

1. A가 로컬 `192.0.2.30`과 원격 `198.51.100.20`으로 각각 처음 보낸다. 각 ARP 요청의 대상 IP는 무엇인가?
2. 같은 라우팅 테이블에서 `198.51.100.0/24 via 192.0.2.254`와 `default via 192.0.2.1`이 일치한다. `198.51.100.20`으로 전송할 때 어느 게이트웨이 MAC이 필요한가?
3. 같은 Echo Request를 라우터의 두 링크에서 봤다. 목적지 IP, 목적지 MAC, TTL 중 어떤 값이 바뀌는가?

## 14. 기술 면접 질문

1. 두 서버는 각각 자기 게이트웨이에 ping을 보낼 수 있지만 서로에게는 보낼 수 없다. 어떤 지점에서 어떤 명령과 캡처를 써서 전달 경로와 반환 경로를 구분하겠는가?
2. 올바른 `via` 경로가 있는데 게이트웨이 이웃 상태가 `FAILED`다. 라우팅 설정을 변경하기 전에 어떤 증거를 모으겠는가?

## 15. 핵심 정리

- **경로 조회 → 다음 홉 IP 선택 → ARP/이웃 조회 → Ethernet 전송** 순서로 전달한다.
- 라우터는 출력 링크에 맞는 새 Ethernet 헤더를 붙이고 TTL을 줄인다.
- 장애 분석은 경로 조회 결과, 해당 링크의 이웃 상태, 양방향 캡처 순서로 진행한다.

<details>
<summary>Active Recall과 면접 질문 해설</summary>

1. 직접 연결 경로를 쓰는 `192.0.2.30`은 자기 IP가 ARP 대상이다. 원격 B는 기본 경로를 쓰므로 `192.0.2.1`이 대상이다.
2. `/24`가 더 구체적이므로 `192.0.2.254`의 MAC을 조회한다. 이 게이트웨이는 A의 링크에서 도달 가능하다고 가정한다.
3. 목적지 IP는 B의 IP로 유지된다. LAN 1의 목적지 MAC은 라우터 입력 인터페이스, LAN 2의 목적지 MAC은 B의 MAC이다. TTL은 감소한다.
4. 먼저 A에서 B로 가는 경로를 확인하고 라우터의 입력과 출력을 캡처한다. B까지 Request가 도달하면 B에서 A로 향하는 경로를 조회하고 Reply를 역방향으로 추적한다. 각 호스트의 게이트웨이 통신은 로컬 링크의 일부 상태만 확인해 준다.
5. 게이트웨이를 묻는 ARP Request가 송신 포트에서 나가는지, 게이트웨이 포트까지 오는지, Reply가 되돌아오는지 순서대로 확인한다. 그 결과에 따라 링크 상태, VLAN 소속, 게이트웨이 IP 설정을 좁힌다.

</details>

## 16. 참고 자료

- IETF RFC 1812 §5.2.4 및 §5.3.1. IPv4 다음 홉 선택과 TTL 처리. <https://datatracker.ietf.org/doc/html/rfc1812>
- IETF RFC 826. Ethernet ARP 요청·응답과 주소 매핑. <https://datatracker.ietf.org/doc/html/rfc826>
- iproute2, ip-route(8). Linux 경로 조회와 `ip route get`. <https://man7.org/linux/man-pages/man8/ip-route.8.html>
- iproute2, ip-neighbour(8). 이웃 테이블 조회와 상태. <https://man7.org/linux/man-pages/man8/ip-neighbour.8.html>
- Linux Kernel Documentation, IP Sysctl. IPv4 `ip_forward` 설정. <https://docs.kernel.org/networking/ip-sysctl.html>
