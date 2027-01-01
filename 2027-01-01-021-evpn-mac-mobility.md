---
review_id: "021"
date: 2027-01-01
domain: networking
topic: "EVPN MAC Mobility and Sequence Numbers"
difficulty: intermediate
prerequisites: ["BGP EVPN Type 2", "VXLAN VTEPs", "Linux bridge FDB"]
related_topics: ["MAC Mobility extended community", "BGP route withdrawal", "MAC duplication", "ARP suppression", "Convergence"]
estimated_minutes: 15
---

# #021 EVPN MAC 이동과 시퀀스 번호

가상 머신을 Leaf A에서 Leaf B로 옮겼다. IP와 MAC은 그대로인데, 다른 호스트가 보낸 패킷이 한동안 Leaf A로 간다. 이 회차에서는 **EVPN이 동일 MAC의 최신 위치를 판단하는 방법**과 그 판단이 데이터 평면에 반영됐는지 확인하는 방법을 다룬다.

## 1. 학습 목표

- 두 VTEP가 같은 MAC을 광고할 때 시퀀스 번호가 필요한 이유를 설명한다.
- 새 위치 학습, Type 2 광고, 기존 경로 철회, FDB 갱신을 순서대로 추적한다.
- 일회성 이동과 중복 MAC을 관측 데이터로 구별한다.

## 2. 선수 지식

[#007 EVPN MAC/IP 광고](2026-12-18-007-bgp-evpn-mac-ip-advertisement.md)의 Type 2는 MAC과 선택적인 IP를 광고한다. [#008 Linux VXLAN FDB](2026-12-19-008-linux-vxlan-fdb-master-and-self.md)에서는 브리지가 VXLAN 포트를 선택하고 VXLAN 장치가 원격 터널 종단(VTEP)을 선택하는 과정을 봤다.

## 3. 해결하려는 문제

같은 L2 세그먼트 안에서 호스트가 접속 위치를 바꾸면 원격 VTEP도 새 위치로 보내야 한다. 새 광고와 기존 경로의 철회는 같은 시각에 모든 장비에 도달하지 않는다. 수신 장비가 메시지 도착 순서만 사용하면 늦게 도착한 이전 위치로 되돌아갈 수 있다. EVPN은 MAC 이동에 순서를 부여해 여러 광고가 공존하는 동안에도 최신 위치를 선택할 수 있게 한다. [RFC 7432, §15](https://www.rfc-editor.org/rfc/rfc7432.html#section-15)

## 4. 핵심 개념

| 정보 | 역할 |
|---|---|
| Type 2 MAC/IP Advertisement | MAC의 접속 위치 정보를 배포한다. 이 회차에서는 원격 VTEP가 BGP next hop이다. |
| MAC Mobility Extended Community | 이동 순서를 나타내는 시퀀스 번호(sequence number)를 운반한다. 이동 판단 시 이 속성이 없는 기존 광고는 시퀀스 0으로 취급한다. |
| ESI(Ethernet Segment Identifier) | 이더넷 세그먼트 식별자다. 동일한 비영(非零) ESI에 여러 PE가 붙는 멀티홈 구성은 단일 연결 이동과 처리 조건이 다르다. |
| 경로 철회(withdrawal) | 이전 광고자가 기존 경로를 거둔다. 새 경로 선택과 커널 FDB 반영은 별도로 관측할 수 있다. |

아래 예시는 동일 L2 VNI의 단일 연결(single-homed) 호스트 하나를 가정한다. 같은 시퀀스, sticky MAC, 시퀀스 순환의 규칙은 RFC를 참조한다. [RFC 7432, §7.7 및 §15](https://www.rfc-editor.org/rfc/rfc7432.html#section-15)

## 5. 내부 작동 원리

1. **이동 전** — A가 호스트의 MAC을 로컬에서 학습해 광고한다. 이 MAC의 최초 광고에는 일반적으로 이동 속성이 없고 이동 계산에서 시퀀스 0으로 해석된다. B와 관측용 Leaf C는 이 경로를 알고 있다.
2. **새 위치에서 학습** — 호스트가 B에서 프레임을 보낸다. B는 이전에 원격으로 알던 MAC을 이제 로컬에서 학습하고, 기존 시퀀스에 1을 더한 값을 담아 Type 2를 광고한다.
3. **경로 수렴** — C가 같은 세그먼트의 동일 MAC에 대해 비교 가능한 광고를 받으면 더 높은 시퀀스의 B 경로를 선택한다. A는 자신이 광고한 것보다 높은 시퀀스의 이동 광고를 받아 기존 경로를 철회한다.
4. **데이터 평면 반영** — C에서 목적지 MAC에 연결된 원격 VTEP가 B로 갱신되면, 다음 유니캐스트 VXLAN 패킷의 외부 IP 목적지가 B가 된다. B의 언더레이 도달성과 디캡슐화 이후 로컬 전달도 성립해야 통신이 회복된다. [RFC 7432, §15](https://www.rfc-editor.org/rfc/rfc7432.html#section-15), [RFC 8365, §5.1](https://www.rfc-editor.org/rfc/rfc8365.html#section-5.1)

## 6. 다른 기술과의 관계

- MAC과 IP가 유지된 이동에서는 호스트의 IP–MAC 캐시가 여전히 맞을 수 있다. 터널이 예전 VTEP를 가리키는지 확인한다. [#020 EVPN ARP 억제](2026-12-31-020-evpn-arp-suppression.md)
- 경로 반사기(RR)는 새 Type 2를 각 Leaf에 전달한다. RR에서 광고를 확인한 뒤에는 수신 Leaf의 경로 선택과 FDB까지 추적한다. [#012 경로 반사와 VTEP 루프백](2026-12-23-012-bgp-route-reflection-and-vtep-loopbacks.md)

## 7. 실무 예시

| 관측 시점 | C에서 보이는 해당 MAC의 광고 | 기대하는 전달 |
|---|---|---|
| 이동 전 | A, 시퀀스 0 | A로 캡슐화 |
| 경로 교체 중 | A, 시퀀스 0과 B, 시퀀스 1 | B 경로 선택. FDB 반영 지연이 있다면 이전 목적지가 잠시 관측될 수 있음 |
| 수렴 후 | B, 시퀀스 1 | B로 캡슐화 |

전환 손실을 측정하려면 호스트가 B에서 처음 송신한 시각, C에서 B 경로가 선택된 시각, C의 외부 패킷 목적지가 바뀐 시각을 기록한다. 시퀀스 번호는 이동 순서를 알려 주며, 실제 소요 시간은 관측 시각의 차이로 구한다.

## 8. 도입 기준

같은 L2 세그먼트 안에서 주소를 유지하면서 가상 머신을 이동해야 한다면, 정상 이동과 장애 후 재접속에서 경로가 얼마나 빨리 수렴하는지 검증한다. 서비스 수준에서 재접속이나 주소 변경이 가능하고 L2 연장이 필요 없다면, 라우팅과 서비스 발견(service discovery)을 이용해 접속 위치를 갱신할 수 있다.

## 9. 대안과 트레이드오프

| 방식 | 적용 조건과 운영 비용 |
|---|---|
| EVPN MAC 이동 | L2 주소를 유지하면서 원격 MAC 위치를 배포한다. 제어 평면과 FDB의 수렴을 함께 관리한다. |
| 고정 위치와 정적 매핑 | 이동이 거의 없는 소규모 구성에서 예측하기 쉽다. 위치가 바뀌면 관련 매핑들을 갱신해야 한다. |
| L3 재배치와 서비스 발견 | 연결 대상의 주소가 바뀌어도 되는 경우에 적용한다. 탐색 정보 갱신과 기존 연결의 재설계를 고려한다. |

## 10. 장애 분석

1. **증상** — 이동 직후 일부 발신 호스트에서만 패킷 손실이 생긴다.
2. **초기 관측** — C에서 대상 MAC의 Type 2 next hop, 시퀀스, FDB와 외부 UDP 목적지를 기록한다.
3. **가설** — B가 새 로컬 MAC을 학습하지 못했거나, 새 광고가 C에서 선택·설치되지 않았다.
4. **검증** — B에 새 로컬 학습이 없다면 접속 포트를 먼저 본다. B는 광고했는데 C에 없다면 배포와 RT/VNI 적용을 본다. C가 B를 선택했는데 FDB나 패킷이 계속 A를 가리키면 데이터 평면 반영을 조사한다.
5. **조치** — 확인된 단계만 수정하고 첫 성공 패킷까지의 시간을 다시 측정한다. 두 위치에서 같은 MAC을 반복 학습한다면 양쪽 호스트의 설정과 접속 로그를 비교한다. 빠른 이동만으로 중복 MAC을 단정하기 어렵다. [RFC 7432, §15.1](https://www.rfc-editor.org/rfc/rfc7432.html#section-15.1)

## 11. 실습과 검증

전용 FRRouting/Linux 실습망에서 A와 B에 번갈아 붙일 테스트 게스트 하나를 준비한다. 한 번에 한쪽에만 연결하고 게스트 IP와 MAC은 유지한다. 세 번째 Leaf C에서 이동 전과 후에 다음을 비교한다. 장치명은 실습 환경의 값으로 지정한다.

```bash
vtysh -c 'show bgp l2vpn evpn route rd all type 2'
bridge fdb show dev "$VXLAN_IF"
sudo tcpdump -ni "$UNDERLAY_IF" -vv 'udp dst port 4789'
```

이동 후 게스트에서 같은 서브넷의 C 쪽 호스트로 한 번 통신해 새 위치에서 프레임을 내보낸다. C에서 같은 MAC의 새 경로와 FDB의 원격 `dst`를 비교한다. C 쪽 호스트가 게스트로 보낸 유니캐스트의 외부 목적지가 B로 바뀌는 것이 기대 결과다. 실습망에서 FRR 명령과 패킷 캡처는 실행하지 않았다. [FRRouting — EVPN](https://docs.frrouting.org/en/latest/evpn.html), [Linux bridge(8)](https://man7.org/linux/man-pages/man8/bridge.8.html)

아래 Python은 이미 같은 세그먼트에 반영된 후보의 시퀀스가 서로 다른 경우만 비교한다. 새 광고와 이전 광고의 수신 순서를 바꿔 실행해 본다.

```python
old_route = ("A", 0)
new_route = ("B", 1)

assert max([old_route, new_route], key=lambda route: route[1]) == new_route
assert max([new_route, old_route], key=lambda route: route[1]) == new_route
```

## 12. 간격 반복

- **1일 전 #020** — IP–MAC이 유효한 상태에서 유니캐스트가 이전 VTEP로 가는 이유를 설명한다. [EVPN ARP 억제](2026-12-31-020-evpn-arp-suppression.md)
- **연결 복습 #008** — 브리지의 출력 포트 선택과 VXLAN의 외부 목적지 선택을 구별한다. [Linux VXLAN FDB](2026-12-19-008-linux-vxlan-fdb-master-and-self.md)

## 13. 능동 회상

1. MAC 이동 시 새 위치의 광고와 예전 위치의 철회가 동시에 도착할 필요가 없는 이유는 무엇인가?
2. A가 시퀀스 4를 광고 중일 때 B가 MAC을 새 로컬 위치에서 학습하면 어떤 값을 광고하는가?
3. C에서 새 Type 2 경로를 확인했지만 사용자 트래픽은 실패한다. 무엇을 어느 순서로 확인하는가?
4. 이동이 한 번 있었다는 가설과 두 호스트가 같은 MAC을 계속 쓴다는 가설을 구별할 증거는 무엇인가?

## 14. 기술 면접 질문

- 주소를 유지한 가상 머신 이동에서 목표가 1초 이내의 트래픽 복구다. 실측 기준 시각과 실패 판정 조건을 어떻게 정하겠는가?
- 세 Leaf 중 하나만 이전 VTEP를 가리킨다. 경로 배포 오류와 커널 FDB 갱신 실패를 구별하는 관측 절차를 설명하라.

## 15. 핵심 정리

- 시퀀스 번호는 서로 다른 위치의 MAC 광고가 공존할 때 이동 순서를 알려 준다.
- 새 광고 선택, 이전 경로 철회, FDB 갱신은 각각 확인한다.
- 실제 수렴은 발신 쪽 외부 목적지 변화와 양방향 통신으로 검증한다.

## 16. 출처

- [RFC 7432 — BGP MPLS-Based Ethernet VPN, §15 MAC Mobility](https://www.rfc-editor.org/rfc/rfc7432.html#section-15)
- [RFC 8365 — A Network Virtualization Overlay Solution Using EVPN](https://www.rfc-editor.org/rfc/rfc8365.html)
- [FRRouting — EVPN](https://docs.frrouting.org/en/latest/evpn.html)
- [Linux bridge(8)](https://man7.org/linux/man-pages/man8/bridge.8.html)
