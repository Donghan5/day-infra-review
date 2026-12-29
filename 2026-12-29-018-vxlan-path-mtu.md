---
review_id: "018"
date: 2026-12-29
domain: networking
topic: "VXLAN Encapsulation Overhead and Path MTU"
difficulty: intermediate
prerequisites: ["VXLAN encapsulation and VTEPs", "BGP EVPN MAC/IP advertisement", "IPv4 and ICMP"]
related_topics: ["BGP EVPN", "Underlay routing", "Path MTU Discovery", "ICMP", "TCP MSS"]
estimated_minutes: 15
---

# #018 VXLAN 경로 MTU와 캡슐화 오버헤드

EVPN에 목적지 MAC 경로가 있고 작은 ping도 성공한다. 그런데 큰 응답을 받을 때만 연결이 멈춘다. 이 회차에서는 **VXLAN으로 감싼 패킷이 실제 링크를 통과할 수 있는 크기인지** 계산하고 확인한다.

## 1. 학습 목표

- 내부 패킷과 외부 패킷의 길이를 구분하고 VXLAN의 오버헤드를 계산한다.
- BGP EVPN 경로 정상, 작은 ping 성공, 큰 패킷 실패가 함께 나타날 수 있는 이유를 설명한다.
- 실패 위치를 호스트, 송신 터널 종단(VTEP), 언더레이 경로 사이에서 좁힌다.

## 2. 선수 지식

[#006 VXLAN과 VTEP](2026-12-17-006-vxlan-encapsulation-and-vteps.md)의 내부·외부 헤더를 먼저 떠올린다. [#007 BGP EVPN MAC/IP 광고](2026-12-18-007-bgp-evpn-mac-ip-advertisement.md)에서 본 Type 2 경로는 원격 MAC과 VTEP를 연결하는 데 쓰인다. [#012 경로 반사와 VTEP 루프백](2026-12-23-012-bgp-route-reflection-and-vtep-loopbacks.md)에서는 원격 VTEP까지의 IP 경로를 확인했다.

## 3. 해결하려는 문제

같은 VNI의 두 호스트를 연결하되, 호스트가 보내는 최대 크기의 IP 패킷도 안정적으로 운반해야 한다. VXLAN은 내부 Ethernet 프레임을 UDP/IP에 넣는다. 이때 추가된 헤더까지 실어나르려면 언더레이의 모든 홉에 충분한 MTU가 있어야 한다. [RFC 7348, §4–5](https://www.rfc-editor.org/rfc/rfc7348.html#section-4)

## 4. 핵심 개념

| 항목 | 답하는 질문 |
|---|---|
| BGP EVPN Type 2 | 이 원격 MAC을 어느 VTEP를 통해 전달하는가? |
| 언더레이 IP 라우팅 | 그 VTEP의 IP까지 어느 경로로 가는가? |
| 경로 MTU(Path MTU, PMTU) | 그 경로에서 단편화 없이 전달할 수 있는 최대 IP 패킷은 얼마인가? |

링크의 IP MTU는 그 링크가 전달할 수 있는 IP 패킷 길이다. Ethernet의 외부 링크 헤더와 FCS는 이 계산에서 제외한다. 내부 Ethernet 헤더는 VXLAN 페이로드에 들어가므로 계산에 포함한다. [RFC 7348, §5](https://www.rfc-editor.org/rfc/rfc7348.html#section-5)

## 5. 내부 작동 원리

1. **목적지 선택** — 송신 VTEP가 목적지 MAC으로 원격 VTEP를 찾고 VXLAN에 내부 프레임을 넣는다.
2. **캡슐화** — 태그가 없는 내부 Ethernet, IP 옵션이 없는 외부 IPv4 기준으로 내부 IP 패킷에 Ethernet 14B, VXLAN 8B, UDP 8B, IPv4 20B가 더해진다.
3. **운반** — 외부 IP 패킷이 경로의 링크 MTU를 초과하면 단편화 없이 지나갈 수 없다. IPv4 라우터가 DF(Don't Fragment)가 설정된 패킷을 이 이유로 버리면 송신 측에 ICMP Fragmentation Needed를 보낸다. 통지가 돌아오지 않으면 큰 패킷만 반복적으로 실패할 수 있다. RFC 7348은 송신 VTEP에서 VXLAN 패킷을 단편화하지 않도록 규정하고, 수신 VTEP는 단편화된 패킷을 버릴 수 있다고 명시한다.
4. **복원** — 외부 패킷이 원격 VTEP에 도착하면 VNI에 따라 캡슐을 벗기고 내부 프레임을 로컬 쪽으로 전달한다. [RFC 7348, §4–5](https://www.rfc-editor.org/rfc/rfc7348.html#section-4), [RFC 1191, §2–4](https://www.rfc-editor.org/rfc/rfc1191.html#section-2)

| 항목 | 바이트 |
|---|---:|
| 외부 IP 경로 MTU | 1500 |
| 내부 IP 패킷에 더해지는 헤더 | 50 |
| 단편화 없이 운반할 수 있는 내부 IP 패킷 | 1450 |
| 그 안에 들어가는 기본 IPv4 ICMP Echo 데이터 | 1422 |

내부 IPv4 헤더 20B와 ICMP 헤더 8B까지 빼야 `ping -s`에 넣을 데이터 크기가 나온다. 추가 터널, 내부 VLAN 태그, 외부 IPv6 등이 있으면 해당 헤더를 반영해 다시 계산한다.

## 6. 다른 기술과의 관계

- EVPN과 FDB가 올바른 원격 VTEP를 가리켜도 경로의 패킷 크기 한도는 따로 확인해야 한다. [#008 Linux VXLAN FDB](2026-12-19-008-linux-vxlan-fdb-master-and-self.md)
- IPv4 PMTUD(Path MTU Discovery)는 DF와 ICMP를 활용해 송신자가 크기를 조정하는 메커니즘이다. 터널에서는 외부 패킷의 실패 통지가 먼저 캡슐화 측으로 돌아오므로, 내부 호스트가 어떤 통지를 받는지는 캡슐화 구현과 설정을 기준으로 관측한다.
- TCP MSS(Maximum Segment Size) 조정은 TCP 페이로드 크기에 영향을 준다. 같은 경로의 UDP나 ICMP 크기 한도는 따로 처리해야 한다. [RFC 1191, §2 및 §6](https://www.rfc-editor.org/rfc/rfc1191.html#section-6)

## 7. 실무 예시

VNI 10에서 호스트 A가 B의 API에 접근한다. Type 2와 원격 FDB가 정상이고 64B Echo 데이터는 왕복한다. 외부 경로 MTU가 1500이며 내부 IP MTU가 1500으로 설정되어 있다면, 내부 IP 패킷 1500B는 캡슐화 후 외부 IP 패킷 1550B가 된다. 큰 요청이나 응답만 실패한다면 어느 방향에서 어떤 패킷 크기부터 누락되는지 측정한다. 왕복 ping만으로는 실패 방향을 확정하기 어렵다.

## 8. 도입 기준

VXLAN을 사용하면 오버레이 MTU를 설계에 포함한다. 애플리케이션이 내부 IP MTU 1500을 유지해야 한다면 이 예의 언더레이 경로에 최소 1550B가 필요하다. 호스트의 IP MTU를 조정할 수 있다면 언더레이에서 확인한 PMTU에 맞춰 내부 MTU를 줄이는 방법이 있다. 호스트 간 L2 확장 요구 없이 IP 연결만 필요하다면 일반 라우팅으로 캡슐화와 MTU 조정을 줄일 수 있다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 조건과 비용 |
|---|---|
| 언더레이 MTU 확대 | 기존 내부 MTU를 유지한다. 모든 경로와 우회 링크의 지원 여부를 검증해야 한다. |
| 오버레이 MTU 축소 | 언더레이 변경이 어려운 환경에 적합하다. 워크로드 인터페이스까지 값을 일관되게 적용해야 하며 같은 바이트 수를 보내는 데 필요한 패킷 수가 늘 수 있다. |
| TCP MSS 조정 | TCP 트래픽의 크기를 제어할 수 있는 보완책이다. UDP 워크로드와 경로 MTU 자체는 별도로 검증해야 한다. |

## 10. 장애 분석

1. **증상** — 이름 해석과 작은 ping은 성공하지만 큰 응답이 멈춘다.
2. **초기 관측** — 발신 호스트에서 DF ping 크기를 단계적으로 늘린다. 어느 크기부터 실패하는지, 오류가 즉시 표시되는지 시간 초과인지 기록한다.
3. **가설** — 오버레이 인터페이스의 MTU가 이미 송신을 막았거나, 외부 IP 패킷이 언더레이의 좁은 홉에서 폐기됐다.
4. **검증** — 호스트의 인터페이스와 송·수신 VTEP 외부 인터페이스를 비교한다. 송신 쪽에서도 외부 패킷이 보이지 않으면 로컬 MTU·송신 오류를 먼저 확인한다. 송신 쪽에만 보이면 언더레이 홉별 MTU와 ICMP를 확인하고, 양쪽에서 보이면 수신 VTEP 이후의 전달과 반환 방향을 검사한다. 오프로딩의 영향을 받을 수 있는 로컬 캡처 길이는 필요하면 반대편 관측과 대조한다.
5. **조치** — 확인된 병목에 맞춰 MTU를 정렬한 뒤 양방향의 경계값과 실제 업무 트래픽을 다시 시험한다.

## 11. 실습과 검증

실습 토폴로지에서 `PEER_IP`를 반대편 오버레이 호스트 IPv4 주소로, `UNDERLAY_IF`를 각 VTEP의 외부 인터페이스로 설정한다. ping은 호스트에서, 캡처는 양쪽 VTEP의 실습 인터페이스에서 별도 터미널로 실행한다. 아래 필터는 목적지 UDP 포트 4789인 VXLAN을 가정한다.

```bash
ping -4 -M do -c 2 -W 1 -s 64 "$PEER_IP"
ping -4 -M do -c 2 -W 1 -s 1422 "$PEER_IP"
ping -4 -M do -c 2 -W 1 -s 1423 "$PEER_IP"
sudo tcpdump -ni "$UNDERLAY_IF" -vv 'udp dst port 4789 or icmp'
```

내부 MTU 1450이 발신 호스트에 적용됐다면 1422B 데이터는 송신할 수 있고 1423B는 로컬에서 거부될 수 있다. 호스트 MTU가 더 크고 경로에서 강제된다면 VTEP와 언더레이의 실제 설정에 따라 다른 위치에서 거부되거나 폐기될 수 있다. `-M do`는 내부 IPv4 패킷에 적용된다. 외부 DF는 캡처로 확인한다. [iputils ping(8)](https://man7.org/linux/man-pages/man8/ping.8.html)

아래 산술 검증에는 네트워크 장비가 필요 없다.

```python
outer_path_mtu = 1500
vxlan_overhead = 20 + 8 + 8 + 14
inner_ip_mtu = outer_path_mtu - vxlan_overhead
max_echo_data = inner_ip_mtu - 20 - 8

assert inner_ip_mtu == 1450
assert max_echo_data + 28 + vxlan_overhead == 1500
assert max_echo_data + 1 + 28 + vxlan_overhead == 1501
```

## 12. 간격 반복

- **6일 전 #012** — RR에 도달하는 경로와 원격 데이터 VTEP에 도달하는 경로가 왜 별개인지 설명한다. [경로 반사와 VTEP 루프백](2026-12-23-012-bgp-route-reflection-and-vtep-loopbacks.md)
- **연결 복습 #007** — Type 2와 Type 3가 답하는 질문을 각각 한 줄로 써 본다. [BGP EVPN MAC/IP 광고](2026-12-18-007-bgp-evpn-mac-ip-advertisement.md)

## 13. 능동 회상

1. 외부 PMTU 1500에서 `ping -s 1450`이 경계값 시험으로 부적절한 이유는 무엇인가?
2. 작은 ping은 되고 큰 ping은 시간 초과다. 로컬에서 거부된 패킷과 언더레이에서 폐기된 패킷을 어떻게 구별하는가?
3. MAC 경로와 VTEP 라우팅은 그대로인데 우회 경로로 전환된 후 큰 전송만 실패한다. 무엇을 비교할 것인가?
4. TCP MSS 조정 이후 UDP에서 문제가 남는 이유를 설명한다.

## 14. 기술 면접 질문

- 정상 경로 MTU는 1600이고 장애 시 우회 경로는 1500이다. 내부 IP MTU 1500을 유지해야 할 때 어떤 설계와 검증이 필요한가?
- EVPN 경로와 FDB는 정상이다. 두 번의 패킷 캡처로 큰 응답이 사라지는 위치를 어떻게 특정하겠는가?

## 15. 핵심 정리

- 원격 VTEP 선택, 경로 도달성, 패킷 크기는 서로 다른 전달 조건이다.
- 외부 IPv4와 태그 없는 내부 Ethernet 조건에서는 VXLAN이 내부 IP 패킷에 50B를 더한다.
- 크기 경계와 송수신 캡처를 함께 보면 MTU 문제가 발생한 위치를 좁힐 수 있다.

## 16. 출처

- [RFC 7348 — Virtual eXtensible Local Area Network (VXLAN)](https://www.rfc-editor.org/rfc/rfc7348.html)
- [RFC 8365 — A Network Virtualization Overlay Solution Using EVPN](https://www.rfc-editor.org/rfc/rfc8365.html)
- [RFC 1191 — Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191.html)
- [FRRouting — Ethernet Virtual Private Network (EVPN)](https://docs.frrouting.org/en/latest/evpn.html)
- [iputils ping(8)](https://man7.org/linux/man-pages/man8/ping.8.html)
