---
review_id: "020"
date: 2026-12-31
domain: networking
topic: "EVPN Proxy ARP and ARP Suppression"
difficulty: intermediate
prerequisites: ["IPv4 ARP", "EVPN Type 2 MAC/IP advertisement", "VXLAN ingress replication"]
related_topics: ["Proxy ARP", "ARP suppression", "Neighbor cache", "Bridge FDB", "EVPN Type 3"]
estimated_minutes: 15
---

# #020 EVPN ARP 억제 — 원격 호스트 대신 누가 응답하는가

호스트 A가 같은 서브넷의 호스트 B에게 처음 패킷을 보내려 한다. A의 이웃 캐시는 비어 있다. 송신 쪽 VTEP가 B의 IP와 MAC을 이미 알고 있으면 그 자리에서 ARP에 응답할 수 있다. 이후 A의 실제 데이터 프레임은 여전히 원격 VTEP까지 가야 한다.

## 1. 학습 목표

- ARP 요청에 대리 응답할 때 필요한 IP–MAC 바인딩을 설명한다.
- 바인딩이 있는 경우와 없는 경우의 로컬·터널 패킷을 예측한다.
- ARP 성공 후 데이터가 실패할 때 이웃 상태와 전달 상태를 각각 확인한다.

## 2. 선수 지식

같은 IPv4 서브넷에서 호스트는 ARP로 상대 IP의 MAC을 얻는다. [#002 IPv4 라우팅과 ARP](2026-12-13-002-ipv4-routing-and-arp.md)에서 이웃 조회를, [#019 EVPN BUM 복제](2026-12-30-019-evpn-bum-ingress-replication.md)에서 조회에 필요한 브로드캐스트가 원격 VTEP마다 복제되는 과정을 봤다.

## 3. 해결하려는 문제

같은 L2 세그먼트에 16개 VTEP가 참여하면 ingress replication 구성에서 ARP 요청 한 건이 원격 VTEP 15곳으로 복제될 수 있다. 많은 호스트가 반복해서 조회하면 원격 링크와 장비가 이 프레임들을 처리한다. 송신 VTEP가 이미 검증된 바인딩을 활용해 조회를 로컬에서 끝낼 수 있다면 그 요청의 복제를 줄일 수 있다.

## 4. 핵심 개념

| 정보 | 답하는 질문 |
|---|---|
| 호스트 이웃 캐시(neighbor cache) | 이 호스트가 목적지 IP 프레임에 쓸 MAC을 알고 있는가? |
| VTEP의 대리 ARP 바인딩(proxy binding) | 이 브로드캐스트 도메인에서 어떤 IP에 어느 MAC으로 응답할 수 있는가? |
| FDB(Forwarding Database)와 VXLAN 전달 상태 | 목적지 MAC의 프레임을 어느 포트와 원격 VTEP로 보낼 것인가? |
| EVPN Type 2 | 원격 MAC과 선택적인 IP를 광고한다. MAC만 담은 경로는 해당 IP의 대리 응답에 필요한 정보까지 제공하지 않는다. |

이번 회차는 유효한 바인딩이 있으면 대리 응답하고, 일반 ARP 요청의 조회가 빗나가면 플러딩을 허용하는 IPv4 구성을 가정한다. 실제 정책과 지원 기능은 구현에 따라 확인한다. [RFC 7432, §7.2](https://www.rfc-editor.org/rfc/rfc7432.html#section-7.2), [RFC 9161](https://www.rfc-editor.org/rfc/rfc9161.html)

## 5. 내부 작동 원리

1. **학습과 배포** — 원격 VTEP가 로컬 호스트 B의 IP와 MAC을 알아낸다. MAC/IP가 포함된 Type 2를 광고하면 송신 쪽 VTEP가 경로를 해당 세그먼트에 반영해 대리 응답 상태를 마련할 수 있다.
2. **바인딩 조회** — A의 ARP 요청이 송신 쪽 VTEP의 브리지에 들어간다. 요청의 대상 IP를 같은 브로드캐스트 도메인의 대리 ARP 상태에서 조회한다.
3. **조회 성공(hit)** — VTEP가 B의 IP–MAC 바인딩을 담은 ARP 응답을 로컬 호스트에 보낸다. 이 요청은 원격으로 복제되지 않는다. **조회 실패(miss)** 시에는 이 예의 구성에서 ARP를 플러딩하고 원격 호스트의 응답을 기다린다.
4. **데이터 전송** — A는 ARP로 얻은 MAC을 다음 프레임에 넣는다. 브리지와 VXLAN 장치가 그 MAC에 해당하는 전달 상태를 사용해 프레임을 원격 VTEP로 보낸다. ARP 응답 성공은 이 데이터 경로의 성공 여부와 별도로 관측한다. [RFC 9161, §2–3](https://www.rfc-editor.org/rfc/rfc9161.html#section-2)

## 6. 다른 기술과의 관계

- Type 3 IMET는 ARP miss 등에서 플러딩이 필요할 때 원격 복제 대상에 관한 정보를 제공한다. Type 2의 IP–MAC 바인딩은 대리 응답에 쓰일 수 있다. [#007 EVPN MAC/IP 광고](2026-12-18-007-bgp-evpn-mac-ip-advertisement.md)
- Linux/FRR 구성에서는 Linux 브리지가 ARP 억제를 수행하며, FRR 문서는 VXLAN 브리지 포트에 `neigh_suppress`를 설정하는 예를 제공한다. BGP에 경로가 보이면 로컬 데이터 평면에 반영됐는지도 확인한다. [FRRouting — EVPN](https://docs.frrouting.org/en/latest/evpn.html)
- 이미 주소 해석을 마친 뒤 큰 패킷만 실패한다면 캡슐화 MTU를 별도 가설로 둔다. [#018 VXLAN 경로 MTU](2026-12-29-018-vxlan-path-mtu.md)

## 7. 실무 예시

VTEP A, B, C가 같은 VNI에 있고 대상 호스트는 B 뒤에 있다. 각 경우마다 발신 호스트의 이웃 캐시가 비어 있다. 아래는 ARP 요청 한 건만 센다.

| 송신 VTEP 상태 | 송신 호스트가 받는 응답 | 송신 VTEP가 내보내는 외부 ARP 복제본 |
|---|---|---:|
| 유효한 대상 IP–MAC 바인딩 | 송신 VTEP의 대리 ARP 응답 | 0 |
| 바인딩 없음, 플러딩 정상 | 대상 호스트의 응답 | 2 |
| 바인딩 없음, B로의 플러딩 상태 누락 | 이 경로에서 응답을 기대하기 어려움 | 1 |

캐시가 비어 있는 호스트의 트래픽만 비교해야 한다. 호스트의 이웃 캐시가 이미 채워져 있으면 ARP 요청 자체가 생략될 수 있다.

## 8. 도입 기준

같은 브로드캐스트 도메인에 원격 VTEP가 많고 ARP 복제가 반복적으로 링크나 장비에 부담을 준다면 적용을 검토한다. 적용 전에 ARP 발생률, 복제 대상 수, Type 2가 IP 바인딩까지 제공하는 비율과 변경 시 수렴을 확인한다. 고정 단말이 적은 소규모 망에서는 기존 플러딩을 유지하면서 상태 의존성을 줄일 수 있다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 조건과 비용 |
|---|---|
| 대리 ARP 응답 | 재사용 가능한 바인딩이 많을 때 외부 ARP 복제를 줄인다. 바인딩 갱신과 장애 시점의 제어 평면 관측이 중요하다. |
| 기본 ARP 플러딩 | 작은 브로드캐스트 도메인에서 동작을 추적하기 쉽다. 대상 VTEP 수가 늘면 복제 부하가 증가한다. |
| 서브넷 분리 및 라우팅 | L2 연장이 필요 없을 때 브로드캐스트 범위를 줄인다. 주소 체계와 서비스 배치 요구사항을 검토해야 한다. |

## 10. 장애 분석

1. **증상** — 발신 호스트의 ARP는 성공하는데, 이후 보낸 유니캐스트가 시간 초과된다.
2. **초기 관측** — ARP 응답의 MAC이 현재 대상 호스트와 일치하는지 대조한다. 동시에 터널로 나가는 유니캐스트의 외부 목적지 IP를 기록한다.
3. **가설** — 오래된 바인딩으로 틀린 MAC을 받았거나, 올바른 MAC이 오래된 원격 VTEP로 연결된다.
4. **검증** — 해당 IP의 Type 2 광고, 송신 측 이웃 상태와 FDB, 원격 캡처를 시간순으로 비교한다. MAC과 VTEP가 모두 맞고 작은 패킷이 왕복하면 패킷 크기도 비교한다.
5. **조치** — 잘못된 상태를 생성한 학습 또는 갱신 경로를 수정한다. 새 테스트 호스트로 첫 ARP와 후속 유니캐스트를 모두 확인한다.

## 11. 실습과 검증

별도 실습망에서 이미 구성된 Linux/FRR VTEP를 사용한다. `VXLAN_IF`는 VXLAN 포트, `UNDERLAY_IF`는 외부 링크다. SVI(Switched Virtual Interface)가 있는 구성이라면 `SVI`를 해당 VNI의 L3 인터페이스 이름으로 지정한다.

```bash
vtysh -c 'show bgp l2vpn evpn route rd all type 2'
bridge -d link show dev "$VXLAN_IF"
ip neigh show dev "$SVI"
bridge fdb show dev "$VXLAN_IF"
sudo tcpdump -ni "$UNDERLAY_IF" -vv 'udp dst port 4789'
```

Type 2에서 대상 IP와 MAC을 찾고, 포트의 억제 설정과 인접 상태, FDB를 대조한다. `ip neigh` 조회는 Linux에서 해당 바인딩이 SVI에 표시되는 구성에 해당한다. 새 실습 호스트의 액세스 링크에서도 `tcpdump -eni "$ACCESS_IF" arp`를 켠 뒤 대상 IP에 ping을 보낸다. 대리 응답이 작동하면 액세스 링크에서 ARP 응답이 보이고, 외부 캡처에서는 해당 ARP 요청이 빠진 채 뒤이은 유니캐스트 VXLAN 패킷이 나타날 수 있다. 실제 FRR 실습과 패킷 캡처는 수행하지 않았다.

간단한 규모 추정에서는 같은 복제 대상 수를 가정하고 대리 응답한 요청을 차감한다. ARP 요청 100건 중 80건을 대리 응답하고 나머지 요청마다 15곳에 복제한다면 외부 요청 복제본은 1,500개에서 300개로 줄어든다. 이 계산에는 ARP 응답과 후속 데이터 패킷이 포함되지 않는다.

```python
def request_copies(requests, proxy_replies, peers):
    return (requests - proxy_replies) * peers


assert request_copies(100, 0, 15) == 1_500
assert request_copies(100, 80, 15) == 300
assert request_copies(100, 100, 15) == 0
```

## 12. 간격 반복

- **1일 전 #019** — 대리 응답이 없을 때 동일 VNI의 ARP 요청 한 건이 만드는 외부 패킷 수를 설명한다. [EVPN BUM 복제](2026-12-30-019-evpn-bum-ingress-replication.md)
- **연결 복습 #008** — 목적지 MAC을 VXLAN 포트로 보내는 결정과 원격 VTEP를 선택하는 결정을 찾아본다. [Linux VXLAN FDB](2026-12-19-008-linux-vxlan-fdb-master-and-self.md)

## 13. 능동 회상

1. 호스트의 이웃 캐시가 비어 있어도 VTEP의 대리 응답이 가능한 이유는 무엇인가?
2. 대상 MAC의 Type 2는 존재하지만 IP가 비어 있다. 추가 바인딩이 없고 플러딩이 정상이라면 첫 ARP를 어디서 볼 수 있는가?
3. 원격 링크에 ARP가 보이지 않는다. 대리 응답 성공과 전달 실패를 어떤 캡처로 구별할 것인가?
4. 대리 응답률이 낮은 환경에서 억제 기능을 도입할지 어떤 수치로 판단하겠는가?

## 14. 기술 면접 질문

- 워크로드 이동 직후 ARP는 성공하는데 유니캐스트가 예전 VTEP로 간다. IP–MAC과 MAC–VTEP 중 어디를 어떤 순서로 검증하겠는가?
- 32개 VTEP에서 ARP를 줄이려 한다. 기능 적용 전후에 같은 부하를 재현해 어떤 지표와 실패 조건을 비교하겠는가?

## 15. 핵심 정리

- 대리 ARP는 알려진 IP–MAC 정보를 사용해 첫 조회를 로컬에서 끝낼 수 있다.
- 바인딩이 없어서 플러딩하는 구성에서는 BUM 복제 대상과 언더레이 도달성을 확인한다.
- ARP 응답과 후속 유니캐스트를 각각 관측하면 잘못된 주소 해석과 전달 경로 문제를 구별할 수 있다.

## 16. 출처

- [RFC 9161 — Operational Aspects of Proxy ARP/ND in EVPN Networks](https://www.rfc-editor.org/rfc/rfc9161.html)
- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432.html)
- [FRRouting — EVPN](https://docs.frrouting.org/en/latest/evpn.html)
- [Linux bridge(8)](https://man7.org/linux/man-pages/man8/bridge.8.html)
