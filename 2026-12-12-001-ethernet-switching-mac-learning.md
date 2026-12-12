---
review_id: "001"
date: 2026-12-12
domain: networking
topic: "Ethernet Switching and MAC Learning"
difficulty: foundational
prerequisites: ["Ethernet frame headers", "Unicast and broadcast"]
related_topics: ["ARP", "VLAN", "Linux Bridge", "VXLAN", "BGP EVPN"]
estimated_minutes: 15
---

# #001 Ethernet 스위칭과 MAC 학습

## 1. 학습 목표

- 프레임 하나가 입력될 때 스위치가 어떤 주소를 학습하고 어떤 주소로 출력 포트를 결정하는지 설명한다.
- 호스트 세 대와 빈 FDB가 주어지면 첫 왕복과 다음 프레임의 출력 포트를 예측한다.
- 호스트의 ARP 상태와 스위치의 FDB 상태를 함께 확인해 지속적인 플러딩의 원인을 좁힌다.

## 2. 선수 지식

Ethernet 프레임 헤더에는 출발지와 목적지 MAC 주소가 있다. 유니캐스트(unicast)는 개별 주소를 대상으로 하고, 브로드캐스트(broadcast)는 `ff:ff:ff:ff:ff:ff`를 목적지로 사용한다. 아래 예시는 한 브리지 도메인에 속한 포트 세 개가 모두 전달 상태이며, 기본 플러딩이 활성화된 일반적인 학습 스위치를 가정한다.

## 3. 해결하려는 문제

스위치에 연결된 위치가 바뀔 때마다 관리자가 MAC 주소와 포트를 수동으로 등록하면 변경이 누락될 수 있다. 모든 프레임을 매번 여러 포트로 복제하면 수신자가 한 대여도 출력 링크 대역폭을 반복해서 사용한다. 학습 스위치는 수신 트래픽에서 주소의 위치를 알아내고, 그 정보가 있는 동안 필요한 포트에만 유니캐스트를 보낸다.

## 4. 핵심 개념

| 용어 | 의미 |
|---|---|
| FDB (Forwarding Database) | L2 전달에 쓰이는 상태. 일반적인 VLAN 인식 브리지에서 동적 유니캐스트 조회 키는 MAC과 VLAN이며, 결과는 출력 포트다. |
| MAC 학습 (MAC learning) | 학습이 허용된 포트에서 수신한 프레임의 출발지 MAC을 입력 포트에 연결한다. |
| 플러딩 (flooding) | 프레임을 같은 브리지 도메인 내에서 해당 프레임을 전달할 수 있는 포트들로 복제한다. 일반적으로 입력 포트를 제외한다. |
| 에이징 (aging) | 출발지로 일정 시간 다시 관측되지 않은 동적 엔트리를 만료시킨다. 고정 엔트리에는 이 동적 학습 수명 규칙이 적용되지 않는다. |

Unknown unicast는 목적지 MAC이 개별 주소이면서 FDB에 해당 위치가 없는 프레임이다. 플러딩해도 프레임의 목적지 MAC은 그대로다. 멀티캐스트는 그룹 주소를 대상으로 하며, IGMP/MLD snooping을 쓰는 환경에서는 수신 포트 집합이 달라질 수 있다.

## 5. 내부 동작

프레임이 들어오면 스위치는 입력 포트와 VLAN 설정으로 소속 브리지 도메인을 식별한다. 포트 상태가 학습을 허용하면 출발지 MAC을 등록하거나 갱신한다. 그다음 아래 규칙으로 일반 유니캐스트의 출력 포트를 선택한다.

| 목적지 FDB 조회 결과 | 기본 동작 |
|---|---|
| 다른 전달 가능 포트 | 그 포트 하나로 전송 |
| 입력 포트 | 일반 설정에서는 해당 포트로 되돌려 보내지 않음 |
| 엔트리 없음 | 같은 도메인의 적격 포트에 플러딩 |

동일 VLAN에서 기존 동적 MAC이 새 포트의 **출발지**로 나타나면 일반적인 학습 설정에서 연결 포트가 갱신된다. VM이 이동한 뒤 아무 프레임도 보내지 않으면 스위치는 새 위치를 즉시 알 수 없다. 기존 엔트리가 남아 있으면 구 포트로 계속 보낼 수 있고, 엔트리가 만료되면 이후 목적지 조회가 실패해 플러딩이 다시 시작될 수 있다.

## 6. 다른 기술과의 연결

| 상태 | 어디서 확인하나 | 어떤 질문에 답하나 |
|---|---|---|
| IP 라우팅 테이블 | 호스트 또는 라우터의 `ip route` | 이 목적지 IP로 보내려면 어느 인터페이스와 다음 홉을 쓰는가? |
| ARP/이웃 테이블 | 호스트 또는 라우터의 `ip neigh` | 출력 인터페이스에서 그 다음 홉 IPv4에 대응하는 목적지 MAC은 무엇인가? |
| FDB | 스위치의 MAC 테이블 또는 Linux의 `bridge fdb` | 이 L2 도메인의 목적지 MAC으로 가는 출력 포트는 어디인가? |

같은 서브넷의 첫 통신에서 ARP 요청이 브로드캐스트되면 스위치는 그 요청의 **출발지** MAC을 학습할 수 있다. 일반적인 ARP 유니캐스트 응답은 상대 MAC까지 학습시킨다. 따라서 평소의 첫 `ping`을 캡처하면 ARP 브로드캐스트 뒤 첫 ICMP 자체는 이미 known unicast일 수 있다. VXLAN의 데이터 평면 학습은 이 원리를 원격 위치까지 확장한다. RFC 7348에서 수신 VTEP는 내부 출발지 MAC과 외부 출발지 VTEP IP를 연결해 이후 반환 경로에 활용할 수 있다.

## 7. 적용 예시

A는 포트 1, B는 포트 2, 관찰용 C는 포트 3에 있다. A와 B가 서로의 MAC을 이미 알고, 스위치의 동적 FDB만 비어 있다고 하자.

| 순서 | 입력 프레임 | 학습 결과 | 출력 포트 |
|---|---|---|---|
| 1 | 포트 1의 A → B | A → 1 | 2, 3. B의 위치를 아직 모름 |
| 2 | 포트 2의 B → A | B → 2 | 1. 직전 프레임에서 A를 학습함 |
| 3 | 포트 1의 A → B | A → 1 갱신 | 2. 이제 B의 위치를 알고 있음 |

C의 캡처에서는 첫 프레임의 목적지가 B의 MAC으로 보인다. C가 답장을 보내지 않으면 스위치는 이 흐름만으로 C의 MAC을 학습하지 않는다.

## 8. 도입 기준

- 여러 호스트가 하나의 L2 세그먼트에서 통신하거나, 컨테이너의 가상 NIC를 한 호스트에서 연결해야 하면 학습 브리지가 적합하다.
- 두 인터페이스를 직접 연결해 통신만 확인할 수 있다면 중간 브리지 없이 요구사항을 충족할 수 있다.
- 멀리 떨어진 시스템 사이에서 IP 연결만 필요하면 각 구간에 로컬 L2를 두고 라우팅으로 연결할 수 있다. 여러 호스트에 걸쳐 같은 L2 세그먼트가 필요한 경우에 VXLAN을 검토한다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 조건 | 비용과 제약 |
|---|---|---|
| 동적 학습 | 단말 수나 연결 위치가 자주 바뀜 | 초기 미학습과 만료 후 플러딩, 유한한 FDB 용량 |
| 고정 FDB 엔트리 | 작고 고정된 토폴로지에서 특정 주소의 경로가 항상 같음 | 변경 때 설정을 같이 갱신해야 하며, 누락하면 이전 포트로 전달될 수 있음 |
| L3 경계 추가 | 세그먼트 간 요구사항이 IP 도달성으로 충족됨 | 라우팅 운영이 필요하지만 L2 플러딩 범위를 줄일 수 있음 |

에이징을 짧게 두면 유휴 MAC의 위치가 빨리 사라지고 플러딩이 더 자주 재발할 수 있다. 길게 두면 조용한 단말에 대한 전달 상태를 오래 유지하는 대신, 오래된 위치와 미사용 항목도 오래 남을 수 있다. 먼저 호스트 이동 빈도, FDB 용량, 관측된 플러딩 양을 확인한다.

## 10. 장애 분석

**증상**은 트래픽 당사자가 아닌 포트에서 특정 유니캐스트가 계속 캡처되며 링크 사용량이 증가하는 것이다.

1. **관측** — 캡처에서 목적지 MAC과 트래픽 방향을 확인한다. SPAN이나 포트 미러링의 복제본인지도 확인한다.
2. **가설** — 이 스위치가 B를 출발지로 보는 경로가 없어 B의 FDB 항목이 없거나 만료됐다.
3. **검증** — 같은 VLAN에서 B의 FDB 상태와 B 쪽 포트의 학습 상태를 확인한다. B가 실제로 내보낸 프레임이 이 스위치에서 보이는지 추적한다. B의 출발지 프레임을 정상 수신한 뒤에도 학습되지 않으면 포트 정책과 FDB 용량을 확인한다.
4. **원인과 해결** — B가 응답하지만 귀환 경로가 이 스위치를 지나지 않고 항목이 만료되는 것을 확인했다면, 비대칭 경로와 L2 경계를 검토한다. 특정 VLAN에서 잘못 차단한 학습이 원인으로 확인되면 해당 포트 설정을 수정한다. 이후 FDB 항목이 유지되는지와 C 포트의 불필요한 복제량이 줄었는지 재측정한다.

B의 이웃 항목이 호스트에 남아 있는 동안 스위치의 FDB 엔트리만 사라질 수 있다. 이때 `ip neigh`가 정상으로 보여도 스위치에서 unknown unicast가 발생할 수 있다.

## 11. 실습

Linux 실습 VM에서 `iproute2`, `ping`, `tcpdump`, `sysctl`을 준비한다. VM에 아래 실습 이름이 비어 있어야 한다. 네임스페이스 세 개와 veth 쌍을 만들며, 브리지는 VM의 물리 인터페이스에 연결하지 않는다. 아래 결과는 예상 관측값이다. 이 문서 작성 과정에서 실습 명령을 실행하지 않았다.

```bash
set -e
sudo ip link add fdb-lab type bridge stp_state 0
sudo ip link set fdb-lab up
for n in 1 2 3; do
    sudo ip netns add "fdb-h$n"
    sudo ip link add "fdb-p$n" type veth peer name eth0 netns "fdb-h$n"
    sudo ip -n "fdb-h$n" link set eth0 address "02:00:00:00:00:0$n"
    sudo ip netns exec "fdb-h$n" sysctl -qw net.ipv6.conf.eth0.disable_ipv6=1
    sudo ip -n "fdb-h$n" address add "192.0.2.$n/24" dev eth0
    sudo ip link set "fdb-p$n" master fdb-lab
    sudo ip link set "fdb-p$n" up
    sudo ip -n "fdb-h$n" link set eth0 up
done
sudo ip -n fdb-h1 neigh replace 192.0.2.2 lladdr 02:00:00:00:00:02 nud permanent dev eth0
sudo ip -n fdb-h2 neigh replace 192.0.2.1 lladdr 02:00:00:00:00:01 nud permanent dev eth0
sudo bridge fdb show br fdb-lab
```

수동 이웃 항목은 ARP가 ICMP 앞에서 FDB를 채우는 효과를 제거한다. 캡처를 시작하기 전에 마지막 명령으로 두 실습 MAC의 동적 항목이 비어 있는지 확인한다. 브리지나 포트 자체의 다른 항목은 보일 수 있다.

터미널 1에서 C의 링크를 관찰한다. 기본 promiscuous 캡처를 사용하므로 C 앞으로 온 프레임만으로 제한되지 않는다.

```bash
sudo ip netns exec fdb-h3 tcpdump -n -e -i eth0 icmp
```

터미널 2에서 연속 두 번 요청을 보낸 뒤 FDB를 확인한다.

```bash
sudo ip netns exec fdb-h1 ping -c 2 -W 1 192.0.2.2
sudo bridge fdb show br fdb-lab
```

정상 조건에서는 A가 응답 두 개를 받는다. C는 목적지 MAC이 `02:00:00:00:00:02`인 첫 번째 Echo Request만 관찰한다. 이후 FDB에서 A의 MAC은 `fdb-p1`, B의 MAC은 `fdb-p2`에 보여야 한다. 응답이 아예 없으면 두 번째 요청도 플러딩될 수 있으므로 B의 링크와 수신 여부부터 본다.

캡처를 Ctrl+C로 종료한 뒤 다음 명령으로 실습 인터페이스를 제거한다.

```bash
for n in 1 2 3; do
    sudo ip netns del "fdb-h$n"
done
sudo ip link del fdb-lab
```

## 12. 간격 반복

첫 회차라 이전 리뷰는 없다. 이번 회차에서는 Ethernet 헤더와 유니캐스트/브로드캐스트 차이를 사전 복습한다. 다음 라우팅·ARP 회차에서는 이웃 테이블과 FDB 조회의 순서를 다시 짚고, 이후 VXLAN에서 MAC으로 포트나 원격 VTEP를 찾는 과정을 비교한다.

## 13. Active Recall

1. FDB가 비고 A가 B의 MAC을 알고 있다. A가 단방향으로 세 번 보내고 B는 송신하지 않는다. 각 프레임의 출력 포트와 최종 동적 FDB를 예측하라.
2. A에서 B의 이웃 항목을 `permanent`로 설정했는데 C에서도 A → B 프레임을 캡처했다. 두 관측이 동시에 가능한 이유를 설명하라.
3. B가 포트 2에서 포트 3으로 이동했다. 기존 항목이 남아 있을 때 B가 침묵하는 경우와 B가 새 포트에서 프레임을 보낸 경우의 출력 포트를 비교하라. 기존 포트는 유지되는 업링크로 가정한다.

## 14. 기술 면접 질문

1. 백업 작업 중 제3자 포트가 포화된다. 목적지 MAC이 개별 주소일 때, 포트 미러링과 unknown unicast 플러딩을 어떻게 구분하고 FDB 미학습의 원인을 좁힐 것인가?
2. 세 호스트의 서비스가 IP로만 통신하면 된다. 여러 랙에 같은 L2를 확장하자는 제안이 들어왔다. 어떤 요구사항을 물어보고, 어떤 경우에 로컬 L2와 라우팅으로 설계할 것인가?

## 15. 핵심 정리

- 스위치는 **출발지 MAC으로 학습**하고 **목적지 MAC으로 전달**한다.
- 목적지 위치가 미학습이면 같은 L2 도메인에서 적격 포트에 복제한다. 수신 포트 수가 늘어도 유니캐스트 목적지 주소는 유지된다.
- 호스트의 이웃 테이블과 스위치의 FDB는 각자 상태를 유지한다. 문제를 분석할 때 두 테이블과 양방향 캡처를 함께 본다.

<details>
<summary>Active Recall과 면접 질문 해설</summary>

1. A는 포트 1에서 매번 갱신된다. B가 계속 침묵해 B의 위치가 학습되지 않으므로 세 프레임 모두 포트 2와 3으로 나간다. 동적 FDB에는 A → 1만 남는다.
2. A에는 B의 IP를 Ethernet 목적지 MAC으로 바꿀 정보가 있다. 스위치에는 B의 MAC을 출력 포트로 바꿀 정보가 없을 수 있으므로 브리지 도메인 안에서 프레임을 복제한다.
3. B가 침묵하면 기존 항목이 유효한 동안 포트 2로 간다. 정상 학습 상태에서 포트 3으로 B의 출발지 프레임이 들어오면 새 포트가 학습되어 이후 포트 3으로 간다.
4. 미러 세션과 관찰 위치를 확인하고, 해당 VLAN에서 목적지 MAC과 포트 상태를 조회한다. 목적지 호스트가 보내는 프레임이 스위치에 실제로 들어오는지와 학습 이후 복제 여부를 대조한다.
5. 동일 브로드캐스트 도메인이 필요한 검색 프로토콜이나 이동 요구사항이 있는지 확인한다. 서비스 통신이 IP 도달성으로 충분하면 랙별 로컬 L2와 라우팅으로 플러딩 및 장애 범위를 제한할 수 있다.

</details>

## 16. 참고 자료

- Linux Kernel Documentation, Ethernet Bridging. 브리지 동작과 학습·에이징·포트 제어. <https://docs.kernel.org/networking/bridge.html>
- iproute2, bridge(8). FDB 조회와 포트별 전달 설정. <https://man7.org/linux/man-pages/man8/bridge.8.html>
- Cisco, Unicast Flooding in Switched Campus Networks. 비대칭 경로, STP 토폴로지 변경, 테이블 용량에 따른 플러딩. <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6000-series-switches/23563-143.html>
- RFC 826, An Ethernet Address Resolution Protocol. 네트워크 주소와 Ethernet 주소 간 매핑. <https://www.rfc-editor.org/rfc/rfc826>
- RFC 7348 §4.1, Virtual eXtensible Local Area Network (VXLAN). 수신 VTEP의 원격 MAC 학습. <https://www.rfc-editor.org/rfc/rfc7348#section-4.1>
