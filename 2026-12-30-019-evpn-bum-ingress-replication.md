---
review_id: "019"
date: 2026-12-30
domain: networking
topic: "EVPN BUM Forwarding with Ingress Replication"
difficulty: intermediate
prerequisites: ["Ethernet broadcast and MAC learning", "IPv4 ARP", "VXLAN VTEPs", "EVPN Type 2 and Type 3"]
related_topics: ["IMET", "VXLAN FDB", "ARP suppression", "Underlay multicast", "Head-end replication"]
estimated_minutes: 15
---

# #019 첫 ARP는 어떻게 원격 VTEP에 도착하는가

호스트가 상대 IP의 MAC 주소를 모를 때 보내는 ARP 요청은 Ethernet 브로드캐스트다. 이번 회차에서는 **송신 VTEP가 같은 VNI의 원격 VTEP마다 그 프레임을 복제하는 과정**을 추적한다.

## 1. 학습 목표

- ARP 브로드캐스트 한 건으로 만들어지는 VXLAN 패킷의 수와 목적지를 예측한다.
- EVPN Type 3 경로, 실제 복제 목록, 외부 UDP 패킷을 같은 사례에서 대조한다.
- 기존 유니캐스트는 성공하지만 새 호스트 통신만 실패할 때 검증 순서를 세운다.

## 2. 선수 지식

ARP는 이웃 IP와 MAC의 매핑을 구한다. 같은 서브넷에서 상대 MAC을 모르는 호스트는 ARP 요청을 브로드캐스트한다. [#002 IPv4 라우팅과 ARP](2026-12-13-002-ipv4-routing-and-arp.md), [#007 EVPN MAC/IP 광고](2026-12-18-007-bgp-evpn-mac-ip-advertisement.md)

## 3. 해결하려는 문제

같은 L2 세그먼트가 여러 VTEP에 걸쳐 있으면 로컬 스위치의 플러딩만으로는 원격 호스트까지 브로드캐스트가 전달되지 않는다. 언더레이에 IP 유니캐스트 경로만 있는 환경에서도 원격 세그먼트에 프레임을 전달하려면, 송신 측에서 수신 VTEP 집합을 알고 각각에 복제본을 만들 수 있어야 한다.

## 4. 핵심 개념

| 용어 | 이번 예시에서의 역할 |
|---|---|
| BUM | Broadcast, Unknown Unicast, Multicast. 이번 실습은 이 중 ARP 브로드캐스트를 사용한다. |
| Type 2 MAC/IP Advertisement | 목적지 MAC 및 선택적으로 IP의 도달 정보를 제공한다. 알려진 유니캐스트 목적지를 찾는 데 쓰인다. |
| Type 3 IMET | Inclusive Multicast Ethernet Tag 경로. 원격 VTEP의 세그먼트 참여와 BUM 전달에 필요한 터널 정보를 알린다. |
| Ingress replication | 프레임이 오버레이에 진입하는 VTEP에서 원격 목적지별로 복제본을 만든다. 이 회차에서는 각 복제본의 외부 IP 목적지가 원격 VTEP의 유니캐스트 IP다. |

Type 3의 PMSI Tunnel 속성은 BUM 전달 방식에 관한 정보를 제공한다. 수신한 경로를 해당 세그먼트에 반영할 때는 경로의 Route Target(RT)과 로컬 VNI 매핑도 확인한다. [RFC 7432, §7.3 및 §11](https://www.rfc-editor.org/rfc/rfc7432.html#section-11), [RFC 8365, §5.1.3](https://www.rfc-editor.org/rfc/rfc8365.html#section-5.1.3)

## 5. 내부 작동 원리

Leaf A, B, C가 같은 L2 VNI 10에 참여하는 단일 연결(single-homed) 구성을 가정한다. ARP 억제는 꺼져 있고, 브리지는 해당 VXLAN 포트로 브로드캐스트를 내보내도록 설정되어 있다.

1. **복제 대상 준비** — Leaf A는 B와 C의 IMET 정보를 해당 세그먼트에 반영한다. 데이터 평면에서 VNI 10의 원격 복제 대상은 B와 C다.
2. **프레임 유입** — A의 호스트가 목적지 MAC `ff:ff:ff:ff:ff:ff`인 ARP 요청을 보낸다. 로컬 브리지는 해당 VNI의 VXLAN 포트에도 프레임을 전달한다.
3. **캡슐화와 복제** — A는 VNI 10을 넣은 VXLAN 패킷 두 개를 만든다. 하나의 외부 목적지는 B의 VTEP IP이고 다른 하나는 C의 VTEP IP다. 두 패킷의 내부 목적지 MAC은 모두 브로드캐스트다.
4. **원격 전달** — B와 C는 터널을 벗기고 해당 세그먼트의 로컬 포트에 프레임을 전달한다. 대상 IP를 가진 호스트가 일반적인 유니캐스트 ARP 응답을 보낸다. 응답의 역방향 전달에 쓰이는 FDB와 MAC 매핑은 별도로 관측한다. [RFC 8365, §5.1.3](https://www.rfc-editor.org/rfc/rfc8365.html#section-5.1.3), [RFC 7348, §4.2](https://www.rfc-editor.org/rfc/rfc7348.html#section-4.2)

## 6. 다른 기술과의 관계

- Linux VXLAN에서 장치의 `00:00:00:00:00:00 … dst … self` 행은 구성에 따라 기본 원격 목적지 목록을 표시할 수 있다. 내부 프레임의 실제 목적지 MAC은 캡처로 확인한다. [#008 Linux VXLAN FDB](2026-12-19-008-linux-vxlan-fdb-master-and-self.md)
- ARP 억제(ARP suppression)가 활성화되고 필요한 IP–MAC 바인딩이 있으면 VTEP가 대신 응답할 수 있다. 이 경우 원격 캡처에서 ARP 요청이 보이지 않아도 로컬 호스트가 응답을 받을 수 있다. [RFC 9161 — EVPN Proxy ARP/ND](https://www.rfc-editor.org/rfc/rfc9161.html)
- BGP 경로 반사기(RR)는 경로의 배포에 관여한다. 실제 터널 패킷은 원격 데이터 VTEP까지의 언더레이 경로를 사용한다. [#012 경로 반사와 VTEP 루프백](2026-12-23-012-bgp-route-reflection-and-vtep-loopbacks.md)

## 7. 실무 예시

| 캡처 지점 | ARP 요청 한 건에서 기대하는 관측 |
|---|---|
| A 호스트의 액세스 링크 | 내부 목적지 MAC이 브로드캐스트인 ARP 요청 1건 |
| A의 외부 인터페이스 | 같은 VNI의 VXLAN 패킷 2건. 외부 목적지는 각각 B와 C의 VTEP IP |
| B와 C의 외부 인터페이스 | 각자 자신을 외부 목적지로 하는 패킷 1건씩 |
| B와 C의 로컬 세그먼트 | 양쪽에서 ARP 요청을 볼 수 있고, B에만 대상 호스트가 있다면 B에서 응답이 생성됨 |

이는 최초 ARP 요청 **한 건**만 센 결과다. ARP 재시도, 다른 송신자, 반환 트래픽은 별도로 집계한다. 동일한 복제본을 추적하려면 VNI, 내부 ARP 송신자·대상 IP와 관측 시간을 대조한다.

## 8. 도입 기준

언더레이에 멀티캐스트를 운영하기 어렵고 세그먼트당 원격 VTEP 수가 작다면 ingress replication이 적합하다. 예를 들어 원격 15곳에 복제할 때 초당 100프레임의 브로드캐스트는 송신 VTEP에서 초당 1,500개의 외부 패킷을 만든다. 수용 가능 여부는 송신 링크 여유, 프레임 크기, 실제 브로드캐스트 피크로 판단한다. L2 연장이 불필요한 시스템은 서브넷을 나눠 라우팅함으로써 브로드캐스트 전달 범위를 줄일 수 있다.

## 9. 대안과 트레이드오프

| 방식 | 비용이 생기는 위치 |
|---|---|
| EVPN 기반 ingress replication | 송신 VTEP와 공유되는 초기 경로의 패킷 수가 원격 대상 수에 따라 늘어난다. 원격 대상 변경은 경로로 배포된다. |
| 정적 유니캐스트 복제 | 고정된 소규모 구성에서 동작을 쉽게 추적할 수 있다. 피어 추가와 제거를 각 장치에 반영해야 한다. |
| 언더레이 멀티캐스트 | 트리의 분기 지점에서 복제할 수 있다. 그룹·트리 상태와 장애 시 수렴을 추가로 운영한다. |

## 10. 장애 분석

기존 이웃 캐시가 있는 호스트는 통신하고 새 호스트만 실패한다면, 첫 ARP가 사라지는 위치를 찾는다.

1. **관측** — 발신 호스트의 `ip neigh`에서 상대 IP가 `INCOMPLETE` 또는 `FAILED`인지 확인하고 로컬 링크에서 요청을 확인한다.
2. **가설** — VNI의 복제 목록에 대상 호스트 쪽 VTEP가 빠졌다. ARP 억제가 활성화된 환경이라면 VTEP가 응답했는지부터 확인한다.
3. **검증** — EVPN Type 3, RT/VNI 적용, 로컬 VXLAN 장치 복제 목록을 차례로 비교한다. 목록에 목적지가 있고 외부 UDP가 나가면 양쪽 VTEP의 캡처로 언더레이 도달과 수신 이후의 브리지 전달을 검사한다. 원격 호스트까지 요청이 왔다면 ARP 응답의 반환 경로를 확인한다.
4. **조치** — 증거로 확인된 단계만 수정하고, 이웃 캐시가 비어 있는 테스트 호스트로 첫 요청을 다시 검증한다.

## 11. 실습과 검증

실험용 FRRouting/Linux VTEP 세 대가 이미 같은 VNI에 참여한다고 가정한다. 아래 조회는 송신 VTEP에서 실행한다. `VXLAN_IF`와 `UNDERLAY_IF`는 실습 장치 이름이다.

```bash
vtysh -c 'show bgp l2vpn evpn route rd all type 3'
bridge fdb show dev "$VXLAN_IF"
sudo tcpdump -ni "$UNDERLAY_IF" -vv 'udp dst port 4789'
```

다른 터미널에서 이웃 캐시가 비어 있는 실습 호스트로 동일 서브넷의 대상 IP에 ping을 한 번 보낸다. 캡처에서 반복 ARP를 하나의 복제 사건으로 합치지 않도록 시간과 내부 주소를 확인한다. 예시의 세 VTEP에서는 로컬 ARP 요청 한 건이 원격 목적지 두 곳에서 관측될 것으로 예상한다. 기존 VTEP 설정이나 네트워크 상태에 따라 관측 결과가 달라진다. 실제 FRR 실습과 캡처는 수행하지 않았다. [FRRouting — EVPN](https://docs.frrouting.org/en/latest/evpn.html), [Linux bridge(8)](https://man7.org/linux/man-pages/man8/bridge.8.html)

한 송신점에서의 단순 패킷 수는 다음 모델로 확인할 수 있다. 이 모델은 입력 프레임마다 같은 원격 목록을 사용한다고 가정한다.

```python
def outer_packet_count(input_frames, local_vtep, flood_list):
    remote_vteps = set(flood_list) - {local_vtep}
    return input_frames * len(remote_vteps)


assert outer_packet_count(1, "A", ["A", "B", "C"]) == 2
assert outer_packet_count(4, "A", ["B", "B", "C"]) == 8
assert outer_packet_count(100, 0, range(16)) == 1_500
```

## 12. 간격 반복

- **1일 전 #018** — 복제본 각각이 외부 경로의 MTU에 어떻게 제한되는지 설명한다. [VXLAN 경로 MTU](2026-12-29-018-vxlan-path-mtu.md)
- **7일 전 #012** — RR과 원격 VTEP의 IP를 각각 확인하는 이유를 떠올린다. [경로 반사와 VTEP 루프백](2026-12-23-012-bgp-route-reflection-and-vtep-loopbacks.md)
- **연결 복습 #008** — 실제 프레임의 목적지 MAC과 Linux VXLAN의 기본 원격 목적지 행을 구별한다. [Linux VXLAN FDB](2026-12-19-008-linux-vxlan-fdb-master-and-self.md)

## 13. 능동 회상

1. VTEP 네 곳이 한 VNI에 참여할 때 동일 VNI의 브로드캐스트 한 건이 만드는 외부 패킷의 수와 목적지는 무엇인가?
2. Type 3 경로가 보이는데 A의 외부 인터페이스에서 C로 향하는 패킷이 없다. 어떤 상태를 비교해야 하는가?
3. ARP 요청이 원격에서 보이지 않는데 호스트의 이웃 조회는 성공했다. 어떤 가설들을 세울 수 있는가?
4. 새 단말은 통신하지 못하고 기존 단말은 통신한다. 일반 IP 라우팅 문제와 BUM 전달 문제를 어떻게 구별하는가?

## 14. 기술 면접 질문

- VTEP가 4대에서 40대로 늘면 동일 VNI에서 ingress replication을 계속 운영할 근거를 어떻게 수집하겠는가?
- 세 VTEP 중 하나에서만 신규 ARP가 실패한다. 송신 쪽 복제 설정 문제와 수신 VTEP 이후의 로컬 전달 문제를 어떻게 구분하겠는가?

## 15. 핵심 정리

- Type 3는 BUM 전달 정보를 교환한다. 실제 전달은 VNI의 복제 대상 목록과 외부 패킷으로 확인한다.
- Ingress replication에서는 내부 브로드캐스트 한 건이 원격 VTEP별 외부 유니캐스트 패킷으로 나간다.
- ARP 실패는 요청의 복제, 원격 로컬 전달, 응답의 반환을 차례로 추적한다.

## 16. 출처

- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432.html)
- [RFC 8365 — A Network Virtualization Overlay Solution Using EVPN](https://www.rfc-editor.org/rfc/rfc8365.html)
- [RFC 7348 — Virtual eXtensible Local Area Network (VXLAN)](https://www.rfc-editor.org/rfc/rfc7348.html)
- [RFC 9161 — Operational Aspects of Proxy ARP/ND in EVPN Networks](https://www.rfc-editor.org/rfc/rfc9161.html)
- [FRRouting — EVPN](https://docs.frrouting.org/en/latest/evpn.html)
- [Linux bridge(8)](https://man7.org/linux/man-pages/man8/bridge.8.html)
