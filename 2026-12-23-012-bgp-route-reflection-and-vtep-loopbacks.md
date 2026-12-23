---
review_id: "012"
date: 2026-12-23
domain: networking
topic: "BGP Route Reflection and VTEP Loopback Reachability"
difficulty: intermediate
prerequisites: ["IPv4 routing", "BGP peering basics", "VXLAN encapsulation and VTEPs", "EVPN Type 2 and Type 3"]
related_topics: ["OSPF", "BGP Route Reflector", "MP-BGP", "Loopback Interface", "EVPN Next Hop", "VXLAN Data Plane"]
estimated_minutes: 15
---

# #012 BGP Route Reflector와 VTEP 루프백의 도달성

## 1. 학습 목표

- BGP 피어 주소, EVPN next hop, VXLAN 외부 목적지 IP의 역할을 설명한다.
- Leaf A의 EVPN 경로가 Route Reflector(RR)를 거쳐 Leaf B에 전달되는 과정을 추적한다.
- BGP 세션은 정상인데 VXLAN 전달이 실패할 때 어떤 경로와 상태를 먼저 확인할지 결정한다.

## 2. 선수 지식

VXLAN은 Ethernet 프레임을 UDP/IP에 넣어 원격 VTEP로 보낸다. EVPN Type 2는 특정 MAC의 원격 위치를, Type 3은 BUM 전달에 참여하는 종단 정보를 알린다. 이번 예시는 하나의 BGP AS 안에서 iBGP EVPN을 사용하고, OSPF가 언더레이 루프백 도달성을 제공하는 토폴로지다. [#006 VXLAN](2026-12-17-006-vxlan-encapsulation-and-vteps.md) · [#007 BGP EVPN](2026-12-18-007-bgp-evpn-mac-ip-advertisement.md)

## 3. 해결하려는 문제

일반 iBGP에서는 한 iBGP 피어로부터 배운 경로를 다른 iBGP 피어에 다시 광고하는 데 제한이 있다. 모든 leaf가 서로 직접 세션을 맺는 풀 메시(full mesh)로 해결할 수 있지만, leaf를 추가할 때 피어 구성이 늘어난다. RR은 클라이언트 leaf에서 수신한 경로를 반사해 다른 leaf도 도달 정보를 배울 수 있게 한다.

## 4. 핵심 개념

| 항목 | 답하는 질문 |
|---|---|
| 언더레이 IP 경로 | 이 루프백 IP에 가려면 어느 물리 인터페이스와 다음 홉을 쓰는가? |
| BGP 피어 주소 (Peer address) | BGP TCP 세션은 어느 라우터를 상대방으로 삼는가? |
| EVPN next hop | 선택한 EVPN 경로로 프레임을 전달할 때 어느 원격 터널 종단을 사용해야 하는가? |
| VXLAN 외부 목적지 IP | 이번 캡슐화 패킷을 언더레이가 어디로 운반해야 하는가? |
| Route Reflector | iBGP 경로를 어느 클라이언트와 비클라이언트 피어에게 다시 광고하는가? |

루프백 인터페이스의 주소를 BGP 세션의 출발지로 쓰면 특정 물리 인터페이스의 주소에 세션을 묶지 않아도 된다. 링크 장애 뒤 세션을 유지하려면 대체 경로가 존재하고 TCP 세션이 버틸 시간 안에 수렴해야 한다. 같은 leaf 루프백을 BGP 피어 주소와 VTEP 주소로 쓸 수 있으며, 설계에 따라 두 역할을 다른 IP에 맡길 수도 있다.

## 5. 내부 동작

1. **언더레이 수렴.** OSPF가 물리 링크를 통해 경로를 계산한다. 각 장비는 실습에서 광고한 라우터 루프백 프리픽스로 가는 경로를 설치한다.
2. **EVPN 세션 준비.** 각 leaf는 RR의 루프백을 대상으로 BGP TCP 세션을 맺고 L2VPN EVPN 주소 패밀리를 활성화한다. FRR에서 `update-source lo`는 세션의 로컬 출발지 주소 선택에 관여한다.
3. **경로 반사.** Leaf A의 Type 2를 수신한 RR은 적격 경로를 Leaf B로 반사한다. 일반적인 반사에서는 원래 next hop을 유지한다. RFC 4456의 `ORIGINATOR_ID`와 `CLUSTER_LIST`는 반사 루프를 방지하는 데 쓰인다.
4. **경로 설치와 전달.** Leaf B는 경로를 해당 EVPN 인스턴스로 가져오고 next hop 도달성과 설치 상태를 확인한다. A의 MAC으로 프레임을 보낼 때 B는 Leaf A의 VTEP IP로 VXLAN을 캡슐화한다.

## 6. 다른 기술과의 연결

OSPF는 이 설계에서 루프백으로 가는 IP 도달성을 제공한다. MP-BGP는 EVPN 주소 패밀리의 경로를 운반한다. VXLAN은 그 결과를 사용해 Ethernet 프레임을 터널로 전달한다. Leaf B의 브리지 FDB에서 VXLAN 장치로 가는 포트를 찾고, VXLAN FDB에서 원격 VTEP를 확인할 수 있다. [#008 Linux VXLAN FDB](2026-12-19-008-linux-vxlan-fdb-master-and-self.md)

## 7. 적용 예시

Leaf A의 VTEP 루프백은 `192.0.2.11`, Leaf B는 `192.0.2.12`, RR의 피어 루프백은 `192.0.2.254`다. Leaf A 뒤의 MAC으로 Leaf B가 알려진 유니캐스트를 보낸다고 가정한다.

| Leaf B에서 보는 위치 | 예상 목적지 |
|---|---|
| BGP 세션의 피어 | RR `192.0.2.254` |
| Leaf A에서 발생한 Type 2의 next hop | Leaf A VTEP `192.0.2.11` |
| VXLAN 패킷의 외부 IP 목적지 | Leaf A VTEP `192.0.2.11` |

RR을 겸하는 장비가 실제 언더레이 경로 위에 있다면 외부 IP 패킷을 물리적으로 중계할 수 있다. 그 경우에도 캡처에서 VXLAN 외부 목적지는 Leaf A로 유지된다. 중간 장비의 링크 계층 주소는 현재 구간의 다음 홉에 맞게 바뀔 수 있다.

## 8. 도입 기준

- 단일 AS의 leaf가 늘어날 때 iBGP 피어 수와 구성 변경 범위를 줄이려면 RR을 검토한다.
- leaf 두 대만 있는 실습에서 EVPN 경로 교환을 확인하려면 직접 iBGP 피어 하나로도 가능하다.
- 지속적인 경로 교환이 요구되면 RR 장애가 새 광고와 철회에 미치는 영향을 기준으로 이중화와 경로 정책을 설계한다.

## 9. 대안과 트레이드오프

| 구성 | 세션 규모 | 운영 비용 |
|---|---|---|
| leaf 풀 메시 | leaf가 `N`대면 leaf 간 `N(N−1)/2`개 | 장비 추가 때 기존 leaf의 피어 설정도 늘어남 |
| 전용 RR 한 대에 모든 leaf 연결 | leaf–RR 세션 `N`개 | 경로 광고를 중계하는 RR의 상태와 정책을 운영 |
| 전용 RR 두 대에 모든 leaf 연결 | leaf–RR 세션 `2N`개 | 장애 독립성, 일관된 정책과 실제 장애 시 수렴을 확인 |

leaf 8대라면 풀 메시의 28개 세션과 RR 한 대의 leaf–RR 8개 세션을 비교할 수 있다. RR에 연결되는 별도 피어와 RR 사이에 추가되는 세션은 이 계산의 범위 밖이다.

## 10. 장애 분석

| 증상 | 다음 관측 |
|---|---|
| RR과 BGP 세션을 맺지 못함 | 양쪽에서 상대 피어 루프백의 경로와 TCP 출발지 주소를 확인한다. 필요하면 OSPF 이웃과 라우팅 테이블을 본다. |
| RR 피어는 성립했지만 Leaf B에 Type 2가 없음 | Leaf A의 경로 생성 여부, RR의 수신·반사 상태, 주소 패밀리와 피어 정책을 확인한다. |
| Type 2는 보이지만 원격 MAC을 사용하지 못함 | 경로의 RT, VNI 연결, 원격 VTEP next hop 도달성과 FDB 설치 상태를 대조한다. |
| 원격 MAC까지 설치됐지만 프레임이 안 감 | 양쪽 언더레이 캡처에서 UDP·VNI를 대조하고 수신 VTEP 이후의 로컬 전달을 확인한다. |

특히 Leaf B에서 RR 루프백과 Leaf A VTEP 루프백을 각각 조회한다. RR의 주소가 도달 가능하다는 관측으로 원격 VTEP 경로까지 결론 내리면, 제어 평면 피어링만 정상인 장애를 놓칠 수 있다.

## 11. 실습

OSPF와 iBGP EVPN이 이미 구성된 본인 실습 토폴로지에서 진행한다. 아래 주소와 인터페이스는 예시이며 실제 값으로 바꾼다. 먼저 Leaf B에서 RR 피어 도달성과 Leaf A 터널 종단 도달성을 각각 확인한다.

```bash
vtysh -c 'show ip ospf neighbor'
vtysh -c 'show bgp summary'
ip route get 192.0.2.254
ip route get 192.0.2.11
```

Leaf A 뒤 호스트에서 같은 VNI의 다른 호스트로 ping을 보낸 뒤, RR과 Leaf B에서 Type 2의 해당 MAC과 next hop을 비교한다. Leaf B에서 FDB도 조회한다.

```bash
vtysh -c 'show bgp l2vpn evpn route rd all type 2'
bridge fdb show dev vxlan10
```

별도 캡처 터미널에서 Leaf B의 언더레이 인터페이스를 본다. Leaf B의 호스트가 학습된 원격 MAC으로 보낸 프레임은 외부 목적지가 예시의 `192.0.2.11`일 것으로 예상한다. 피어·경로·패킷을 함께 보는 이유는 각 관측에 나타나는 주소의 역할이 다르기 때문이다.

```bash
sudo tcpdump -ni eth0 -vv 'udp dst port 4789 and dst host 192.0.2.11'
```

명령은 문서와 대조했다. 이 환경에는 `vtysh`와 실습 토폴로지가 없어 FRR 출력과 패킷은 예상값이다.

## 12. 간격 반복

- 같은 MAC을 조회했을 때 어느 커널 FDB 항목이 외부 목적지 IP와 연결되는가? [#008 VXLAN FDB](2026-12-19-008-linux-vxlan-fdb-master-and-self.md)
- Type 3은 보이지만 특정 MAC의 Type 2가 없다면 무엇을 추가로 확인할 것인가? [#007 EVPN Type 2와 Type 3](2026-12-18-007-bgp-evpn-mac-ip-advertisement.md)

## 13. Active Recall

1. Leaf B의 RR 피어가 `192.0.2.254`이고 원격 Type 2의 next hop은 `192.0.2.11`이다. Leaf B에서 보내는 known unicast의 외부 IP 목적지를 예측하라.
2. Leaf B는 RR과 연결되지만 Leaf A VTEP의 루프백 경로가 없다. 어느 구간은 동작할 수 있고 어느 구간이 막히는가?
3. 루프백을 BGP TCP 출발지로 사용하던 장비에 물리 링크 하나가 끊겼다. 세션이 유지되려면 어떤 조건이 필요한가?

## 14. 기술 면접 질문

1. leaf 8대로 iBGP EVPN을 구성한다. 세션 수와 제어 평면 장애 범위를 기준으로 풀 메시, 단일 RR, 이중 RR을 비교하라.
2. 한 spine이 RR과 IP 라우터를 겸한다. 패킷 캡처와 라우팅 조회로 두 역할이 어떻게 드러나는지 설명하라.

## 15. 핵심 정리

- RR은 iBGP EVPN 도달 정보를 반사한다. 일반적인 반사에서는 원격 VTEP next hop을 유지한다.
- 언더레이는 RR 피어 IP와 원격 VTEP IP에 각각 IP 도달성을 제공한다.
- 장애를 좁히려면 피어 주소, EVPN next hop, 외부 IP 목적지를 같은 프레임의 경로에서 대조한다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — VXLAN 장치의 `self dst`에서 원격 IP를 확인한다. Type 3만 보이면 로컬 MAC 학습, Type 2 생성·광고와 수신 설치를 추적한다.
- **Active Recall 1** — 알려진 MAC의 VXLAN 외부 목적지는 Leaf A의 `192.0.2.11`이다.
- **Active Recall 2** — RR과의 제어 평면 세션은 성립할 수 있다. Leaf A VTEP로 향하는 언더레이 전달에 필요한 경로가 부족하다.
- **Active Recall 3** — 살아 있는 링크를 통해 상대 루프백과 반환 방향 루프백에 도달해야 한다. 라우팅 수렴과 TCP/BGP 타이머도 영향을 준다.
- **면접 1** — 예시의 세션은 각각 28, 8, 16개다. 단일 RR 장애 때의 경로 교환 중단과, 이중 RR이 같은 장애에 함께 영향을 받는지까지 평가한다.
- **면접 2** — BGP 패킷은 leaf와 RR 사이에서 끝난다. VXLAN 패킷이 같은 spine을 지날 때는 외부 목적지가 원격 leaf다. 커널 경로 조회로 그 패킷의 물리적 다음 홉을 확인한다.

</details>

## 16. 참고 자료

- RFC 4456 §6–8. iBGP 경로 반사, 루프 방지 속성과 next hop 보존. <https://datatracker.ietf.org/doc/html/rfc4456>
- RFC 8365. EVPN 기반 네트워크 가상화와 VXLAN 전달. <https://datatracker.ietf.org/doc/html/rfc8365>
- FRRouting Documentation, BGP. 피어 주소, `update-source`, RR 클라이언트와 EVPN 경로 조회. <https://docs.frrouting.org/en/latest/bgp.html>
- FRRouting Documentation, OSPF. OSPF 이웃과 경로 조회. <https://docs.frrouting.org/en/latest/ospfd.html>
