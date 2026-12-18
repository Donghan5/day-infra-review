---
review_id: "007"
date: 2026-12-18
domain: networking
topic: "BGP EVPN MAC/IP Advertisement and VXLAN Control Plane"
difficulty: intermediate
prerequisites: ["Ethernet switching and MAC learning", "IPv4 routing", "VXLAN encapsulation and VTEPs", "BGP peering basics"]
related_topics: ["EVPN Type 2", "EVPN Type 3", "Route Distinguisher", "Route Target", "VXLAN FDB", "BUM Traffic"]
estimated_minutes: 15
---

# #007 BGP EVPN의 MAC/IP 경로 배포와 VXLAN 제어 평면

## 1. 학습 목표

- 원격 호스트의 MAC을 어느 VTEP로 보낼지 알기까지의 학습·광고·설치 과정을 설명한다.
- Type 2와 Type 3이 각각 어떤 전달 상태에 기여하는지 구분한다.
- BGP 세션, EVPN 경로, 커널 FDB와 패킷 캡처를 대조해 장애 범위를 좁힌다.

## 2. 선수 지식

[#006 VXLAN](2026-12-17-006-vxlan-encapsulation-and-vteps.md)의 송신 VTEP는 외부 목적지 IP를 정해야 프레임을 캡슐화할 수 있다. [#004 Linux Bridge](2026-12-15-004-veth-and-linux-bridge.md)의 브리지는 수신 프레임의 출발지 MAC을 학습하고 목적지 MAC으로 출력 포트를 정한다. BGP 세션이 올라오고 주소 패밀리(address family)가 활성화되면 해당 주소 패밀리의 도달 정보를 교환할 수 있다는 점도 전제로 한다.

## 3. 해결하려는 문제

Leaf A에 새 호스트가 붙었다. Leaf B의 워크로드가 이 호스트의 MAC을 목적지로 프레임을 보낼 때, Leaf B는 터널의 외부 목적지 IP를 알아야 한다. 정적 매핑을 구성할 수는 있지만 호스트와 VTEP의 수가 늘고 호스트가 이동할 때마다 설정을 일관되게 갱신하려면 비용이 든다. EVPN은 이 도달 정보를 BGP의 제어 평면으로 배포한다.

## 4. 핵심 개념

| 항목 | 맡는 일 |
|---|---|
| Type 2 (MAC/IP Advertisement) | 특정 MAC의 도달 위치를 광고한다. 호스트 IP 주소를 함께 실을 수 있으며, MAC만 담은 경로도 유효하다. |
| Type 3 (Inclusive Multicast Ethernet Tag, IMET) | 세그먼트의 BUM 전달에 참여하는 VTEP와 터널 관련 정보를 알린다. Ingress replication 구성에서는 원격 복제 대상 구성에 쓰인다. |
| RD (Route Distinguisher) | EVPN 경로 식별의 일부다. 서로 다른 인스턴스에서 같은 주소가 등장해도 BGP에서 경로를 구분할 수 있다. |
| RT (Route Target) | BGP 확장 커뮤니티로 전달하는 가져오기·내보내기 정책 값이다. 수신 leaf는 import 정책과 일치하는 경로를 해당 EVPN 인스턴스에 가져온다. |
| BGP next hop | 이 예시에서 원격 VTEP로 가는 데 사용하는 next hop. 언더레이 경로 조회로 도달 가능해야 한다. |

Type 2의 MAC/IP 매핑은 지원·설정 조건에 따라 ARP/ND 억제(suppression)에 쓰일 수 있다. Type 3에 원격 VTEP가 보이는 것만으로 특정 호스트 MAC의 위치를 확인할 수는 없다.

## 5. 내부 동작

1. **로컬 학습.** 호스트 A가 Ethernet 프레임을 보낸다. Leaf A는 액세스 포트에서 출발지 MAC을 학습한다. Linux/FRR 구성에서는 커널 브리지와 Zebra가 로컬 상태를 전달하며, 준비된 EVPN 인스턴스의 BGP 프로세스가 Type 2를 만들 수 있다.
2. **경로 광고.** Leaf A는 MAC 도달 정보를 해당 EVPN 인스턴스의 정책과 함께 L2VPN EVPN 주소 패밀리로 보낸다. 예시는 단일 L2 VNI와 단일 연결 호스트를 가정한다.
3. **원격 설치.** Leaf B가 경로를 받아 해당 인스턴스로 가져온다. 경로가 사용 가능하면 FRR의 Zebra가 커널 전달 상태를 프로그래밍한다. 이 단계에서는 수신한 BGP 경로와 실제 FDB 설치 여부를 각각 관측할 수 있다.
4. **데이터 전달.** Leaf B에 A의 MAC을 목적지로 하는 프레임이 도착하면 VXLAN 장치가 원격 VTEP를 선택한다. 외부 IP 목적지는 Leaf A의 VTEP이고, Leaf A가 역캡슐화한 프레임을 액세스 포트로 전달한다.

호스트가 다른 leaf로 이동하면 새 위치의 광고와 기존 경로 변경을 처리해야 한다. MAC Mobility 절차는 이동 정보의 순서를 판단하는 데 쓰인다. 단순 실습에서 호스트 전원을 끈 직후 기존 경로가 남아 있다면, 먼저 액세스 링크 변화가 커널에 전달됐는지와 로컬 MAC 엔트리의 수명을 확인한다.

## 6. 다른 기술과의 연결

언더레이는 원격 VTEP IP까지 도달하는 경로를 제공하고, EVPN은 어느 VTEP가 원격 MAC에 도달하는지 알린다. VXLAN은 그 결과를 사용해 프레임을 운반한다. Type 2가 BGP RIB에 표시돼도 언더레이 경로, VNI 장치 또는 커널 설치 상태가 잘못되면 전달에 실패할 수 있다.

## 7. 적용 예시

두 leaf가 동일 L2 VNI 42에 참여한다. Leaf A의 VTEP IP는 `192.0.2.1`이고 호스트 A의 MAC은 `02:00:00:00:42:0a`다. Leaf B에서 다음 세 가지를 같은 MAC으로 이어서 확인한다.

| 관측 | 예상 결과 |
|---|---|
| BGP EVPN 테이블 | A의 Type 2와 정해진 원격 next hop이 보인다. |
| EVPN 인스턴스와 커널 FDB | A의 MAC을 로컬 VXLAN 장치와 원격 VTEP `192.0.2.1`로 연결한 상태가 보인다. |
| 언더레이 캡처 | B 쪽에서 A로 보내는 알려진 유니캐스트가 외부 IP `192.0.2.1`, VNI 42로 캡슐화된다. |

호스트 A의 IP가 Type 2에 실리지 않았더라도 MAC이 광고될 수 있다. IP와 MAC이 함께 광고되는지를 검증하려면 장비가 어떤 방식으로 로컬 IP 이웃 상태를 얻는지도 확인한다.

## 8. 도입 기준

- 여러 VTEP에 같은 L2 세그먼트가 있고, 호스트 위치 변경을 자동 반영하거나 테넌트별 경로 수입 정책이 필요하면 EVPN을 검토한다.
- 두 VTEP의 피어가 고정된 실습은 정적 유니캐스트로 캡슐화 원리를 검증할 수 있다.
- 동일 L2가 필요하지 않은 서비스는 직접 라우팅으로 도달성 요구를 충족할 수 있다.

## 9. 대안과 트레이드오프

| 방식 | 장점 | 운영 비용 |
|---|---|---|
| 정적 VXLAN 피어 | 작은 고정 망에서 구성을 읽고 추적하기 쉽다. | 피어 변경을 직접 반영하고 BUM 전달 목록을 관리한다. |
| Flood-and-learn | 데이터 평면이 실제 트래픽을 받아 원격 MAC을 학습할 수 있다. | 초기 플러딩 범위와 MAC 상태 수명을 관측해야 한다. |
| BGP EVPN | 제어 평면으로 원격 위치를 배포하고 import 정책을 적용할 수 있다. | 피어·주소 패밀리·RD/RT·VNI 연결과 경로 설치를 운영한다. BUM 전달 방식도 따로 선택한다. |

## 10. 장애 분석

**증상** — 두 leaf의 BGP 세션은 성립했는데 호스트 A의 MAC으로 원격 통신이 실패한다.

| 관측 | 다음 확인 |
|---|---|
| Leaf A에서 로컬 MAC이 보이지 않는다. | 호스트의 송신 여부, 액세스 포트 소속, VLAN과 브리지의 로컬 FDB를 본다. |
| 로컬 MAC은 있으나 Leaf B의 BGP EVPN 테이블에 Type 2가 없다. | Leaf A에서 Type 2를 생성했는지 확인한다. 생성됐다면 EVPN 주소 패밀리 활성화, 이웃 광고 상태, 중간 정책을 확인한다. |
| Leaf B에서 BGP 경로는 보이는데 VNI의 원격 MAC 상태가 없다. | RT import 정책, VNI와 브리지 연결, next hop 도달성, Zebra 상태를 확인한다. |
| 원격 MAC과 next hop이 설치됐는데 데이터가 안 간다. | 양쪽 언더레이에서 UDP 4789와 VNI를 비교하고, 수신 leaf의 역캡슐화 이후 액세스 구간과 반환 경로를 본다. |

확인된 단계에서만 설정을 수정한다. 예를 들어 RT 불일치를 고쳤다면 같은 MAC의 VNI 설치와 실제 패킷 왕복까지 다시 확인한다. BUM만 실패한다면 Type 3과 복제 상태를 별도 가설로 둔다.

## 11. 실습

L2 VNI 42에 참여하는 FRR/Linux leaf 두 대와 호스트 두 대가 있는 실습망에서 읽기 전용 조회와 ping을 사용한다. 아래 `42`, `vx42`, VTEP IP는 예시이며 실습 토폴로지의 값으로 바꾼다. VNI 두 참여자가 ingress replication을 사용한다고 가정한다.

**1. 호스트 A가 트래픽을 보내기 전**, Leaf B에서 Type 3과 Type 2를 각각 조회한다. 두 leaf가 이미 VNI에 참여 중이면 원격 IMET 경로를 볼 수 있다. A의 MAC이 이전 실행에서 남아 있다면 그 사실을 기준 상태에 기록한다.

```bash
vtysh -c 'show bgp l2vpn evpn route rd all type 3'
vtysh -c 'show bgp l2vpn evpn route rd all type 2'
```

**2. 호스트 A에서 Ethernet 트래픽을 발생시킨다.** 호스트 B의 같은 서브넷 주소가 `198.51.100.20`이라고 가정한다. 호스트 A에 이웃 항목이 없으면 ARP 요청부터 시작한다. Leaf A에서 로컬 MAC이 보이는지 확인한다.

```bash
ping -c 2 -W 2 198.51.100.20
```

**3. Leaf B에서 같은 MAC을 세 지점에서 대조한다.** Type 2의 next hop이 Leaf A의 VTEP인지, 해당 VNI에서 원격 MAC으로 보이는지, 커널 VXLAN FDB에 같은 매핑이 있는지 비교한다.

```bash
vtysh -c 'show bgp l2vpn evpn route rd all type 2'
vtysh -c 'show evpn mac vni 42 detail'
bridge fdb show dev vx42
ip route get 192.0.2.1
```

Leaf B에서 A로 테스트 트래픽을 발생시킬 때, Leaf A의 언더레이 인터페이스에서 `tcpdump -ni <underlay-if> -vv 'udp dst port 4789'`로 수신 UDP와 VNI를 볼 수 있다. 명령은 FRR 문서와 대조했다. 이 환경에는 `vtysh`와 실습 토폴로지가 없어 경로 출력과 캡처 결과는 예상값이다.

## 12. 간격 반복

- [#006 VXLAN](2026-12-17-006-vxlan-encapsulation-and-vteps.md) · 1일. Type 2의 next hop이 `192.0.2.1`일 때 내부 목적지 MAC과 외부 목적지 IP를 예측하라.
- [#004 브리지와 veth](2026-12-15-004-veth-and-linux-bridge.md) · 3일. 호스트 A의 첫 프레임이 Leaf A에 진입할 때 브리지가 어느 MAC과 어느 포트를 학습하는지 설명하라.

## 13. Active Recall

1. Type 3은 보이는데 A의 Type 2가 없다. 지금 확인할 수 있는 정보와 A의 MAC 포워딩을 위해 추가로 확인할 정보를 설명하라.
2. 수신 leaf의 BGP 테이블에 원격 MAC이 있지만 해당 VNI에는 원격 MAC이 없다. 어떤 값과 상태를 먼저 비교하겠는가?
3. BGP next hop이 올바르고 VXLAN FDB도 설치돼 있다. Leaf B에서 캡슐화한 패킷의 외부 목적지 IP는 무엇이고, 언더레이 라우터는 어느 헤더를 읽는가?

## 14. 기술 면접 질문

1. 액세스 호스트 한 대가 올라올 때 제어 평면과 데이터 평면을 순서대로 검증하는 시연을 설계하라. 어떤 상태 변경을 성공 기준으로 삼겠는가?
2. IMET 경로는 정상이고 known unicast도 된다. 새 호스트의 첫 ARP만 원격에서 보이지 않을 때 어느 지점에서 가설을 구분하겠는가?

## 15. 핵심 정리

- Type 2는 특정 MAC의 도달 위치를 배포한다. IP 필드는 선택적이다.
- Type 3은 BUM 전달에 참여하는 터널 종단을 발견하는 데 쓰인다.
- 원격 전달을 검증하려면 EVPN 경로, 커널 FDB, 실제 VXLAN 패킷을 같은 대상으로 이어서 본다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — 내부 목적지는 A의 MAC, 외부 목적지는 원격 VTEP IP `192.0.2.1`이다. Leaf A의 브리지는 A의 출발지 MAC을 입력 액세스 포트에 학습한다.
- **Active Recall 1** — Type 3으로 원격 VTEP의 세그먼트 참여를 확인한다. A의 위치는 Leaf A의 로컬 FDB, Type 2 생성·수신, Leaf B의 VNI 설치를 추적해 확인한다.
- **Active Recall 2** — 경로의 RT와 수신 VNI의 import 정책을 대조한다. VNI 매핑, next hop 해석 및 Zebra의 전달 상태도 확인한다.
- **Active Recall 3** — 외부 목적지는 선택한 원격 VTEP IP다. 언더레이 라우터는 외부 IP 헤더로 다음 홉을 찾는다.
- **면접 1** — 호스트 송신 전후에 로컬 FDB, 광고된 Type 2, 원격 Type 2, 설치된 FDB를 같은 MAC으로 비교한다. 프레임을 전송해 외부 VTEP IP와 VNI를 확인하고 반환 트래픽도 관측한다.
- **면접 2** — 송신 브리지와 VXLAN 장치에서 ARP가 보이는지 확인한 뒤, 실제 BUM 복제 목록과 외부 UDP를 비교한다. ARP 억제가 활성화된 환경이면 VTEP가 자체 응답했는지 먼저 확인한다.

</details>

## 16. 참고 자료

- RFC 7432 §7.2–7.3, §15. MAC/IP Advertisement, IMET, MAC Mobility. <https://datatracker.ietf.org/doc/html/rfc7432>
- RFC 8365. EVPN을 VXLAN에 적용할 때의 전달과 복제 방식. <https://datatracker.ietf.org/doc/html/rfc8365>
- FRRouting Documentation, EVPN. Linux 커널 인터페이스와 EVPN 상태 조회. <https://docs.frrouting.org/en/latest/evpn.html>
- FRRouting Documentation, BGP. EVPN 경로 조회 명령과 경로 유형 필터. <https://docs.frrouting.org/en/latest/bgp.html>
