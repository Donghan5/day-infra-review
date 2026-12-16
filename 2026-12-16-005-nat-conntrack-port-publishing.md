---
review_id: "005"
date: 2026-12-16
domain: networking
topic: "NAT and Connection Tracking for Container Port Publishing"
difficulty: intermediate
prerequisites: ["IPv4 routing and ARP", "Linux Network Namespaces", "veth and Linux Bridge", "TCP connections"]
related_topics: ["DNAT", "SNAT", "Conntrack", "Netfilter", "Bridge Networks", "Reverse Proxy"]
estimated_minutes: 15
---

# #005 NAT와 conntrack으로 이해하는 컨테이너 포트 게시

## 1. 학습 목표

- 호스트의 게시 주소와 컨테이너의 리스닝 주소 사이에서 TCP 튜플이 어떻게 바뀌는지 예측한다.
- 첫 패킷에 적용되는 DNAT 규칙과 이후 패킷이 사용하는 연결 추적 상태를 설명한다.
- 두 인터페이스에서 패킷을 비교해 주소 변환, 포워딩, 리스너, 반환 경로 중 어디에서 연결이 멈췄는지 확인한다.

## 2. 선수 지식

[#002 라우팅과 ARP](2026-12-13-002-ipv4-routing-and-arp.md)에서는 IPv4 목적지로 출력 경로를 선택했다. [#004 veth와 Linux Bridge](2026-12-15-004-veth-and-linux-bridge.md)에서는 호스트 쪽 브리지가 컨테이너의 가상 NIC와 연결됐다. 이번 실습은 IPv4 TCP와 커널의 상태 기반 NAT를 사용한다. 호스트 자신이 보내는 트래픽과 사용자 공간 프록시 경로는 구현에 따라 별도로 처리된다.

## 3. 해결하려는 문제

클라이언트는 호스트의 IP와 게시 포트를 안다. 애플리케이션은 별도 네임스페이스의 사설 IP와 서비스 포트에서 리스닝한다. 호스트는 클라이언트의 TCP 연결을 컨테이너로 전달하면서 응답이 처음 접속한 주소와 포트에서 돌아온 것처럼 변환해야 한다.

## 4. 핵심 개념

| 개념 | 역할 |
|---|---|
| DNAT (Destination NAT) | 요청 패킷의 목적지 IP 또는 포트를 변환한다. |
| SNAT (Source NAT) | 패킷의 출발지 IP 또는 포트를 변환한다. 별도 SNAT 없이도 반환 경로가 같은 NAT 호스트를 지나면 이번 포트 게시를 구성할 수 있다. |
| conntrack (Connection Tracking) | 프로토콜, 양쪽 IP·포트 등으로 흐름을 식별하고 원래 방향과 응답 방향의 상태를 추적한다. |
| Netfilter hook | 커널의 패킷 처리 경로에서 규칙이 실행되는 위치다. 이 예시는 수신 후 경로 조회 전인 `prerouting`에 DNAT를 적용한다. |

포트 게시 설정은 호스트 주소·포트를 대상으로 한다. 앱의 TCP 리스닝은 컨테이너 문맥에서 독립적으로 설정한다.

## 5. 내부 동작

1. 외부 클라이언트의 TCP SYN이 호스트 인터페이스에 도착한다. conntrack이 해당 흐름의 상태를 만들고, `prerouting` NAT 체인에서 일치한 DNAT 규칙이 컨테이너 IP와 서비스 포트로 목적지를 바꾼다.
2. 라우팅 조회가 바뀐 목적지 IP로 진행된다. 정책이 이 포워딩을 허용하면 호스트는 패킷을 컨테이너 쪽 인터페이스로 내보낸다. 브리지 네트워크에서는 브리지와 veth가 마지막 Ethernet 구간을 담당한다.
3. 컨테이너의 SYN-ACK이 호스트를 다시 지나면 conntrack이 응답 방향을 연결과 매칭한다. NAT는 앞선 DNAT의 역변환을 적용해 응답의 출발지를 호스트의 게시 IP·포트로 바꾼다.
4. 같은 흐름의 후속 패킷은 첫 패킷에서 정한 NAT 매핑을 사용한다. 그래서 규칙 변경의 효과를 확인할 때 새 TCP 연결과 기존 TCP 연결을 구분해야 한다.

NAT 변환과 포워딩 허용은 별도의 결정이다. DNAT 카운터가 올라가도 이후 경로 또는 필터 정책에서 패킷이 멈출 수 있다.

## 6. 다른 기술과의 연결

DNAT 이후에도 #002의 경로·이웃 조회와 #004의 L2 전달이 필요하다. 호스트가 목적지를 컨테이너 IP로 바꾼 뒤 라우팅할 수 있어야 하고, 같은 링크에서의 ARP와 veth도 동작해야 한다. Docker의 일반적인 bridge NAT 구성은 게시 요청에 따라 이와 같은 주소·포트 변환과 방화벽 규칙을 설정한다. 실제 구현 경로는 네트워크 모드와 데몬 설정에 따라 달라진다.

## 7. 적용 예시

클라이언트가 `192.0.2.10:41000`에서 호스트의 `192.0.2.1:8080`으로 연결한다. 컨테이너는 `198.51.100.20:8000`에 리스닝하고 기본 게이트웨이는 호스트의 내부 주소다. 요청 방향에 별도 SNAT를 적용하지 않는다.

| 관측 지점 | 출발지 IP:포트 | 목적지 IP:포트 |
|---|---|---|
| 외부 링크, 요청 | `192.0.2.10:41000` | `192.0.2.1:8080` |
| 내부 링크, 요청 | `192.0.2.10:41000` | `198.51.100.20:8000` |
| 내부 링크, 응답 | `198.51.100.20:8000` | `192.0.2.10:41000` |
| 외부 링크, 응답 | `192.0.2.1:8080` | `192.0.2.10:41000` |

클라이언트가 보는 연결 상대는 왕복 모두 `192.0.2.1:8080`이다. 반환 패킷이 NAT 호스트를 우회하면 이 호스트의 역변환을 거치지 않는다.

## 8. 도입 기준

- 클라이언트에게 호스트의 주소·포트를 제공해야 하고 서비스 주소는 별도의 컨테이너 네트워크에 있으면 포트 매핑이 적합하다.
- 호출자가 같은 관리망에서 컨테이너 주소로 직접 라우팅할 수 있다면 경로와 접근 정책만으로도 도달성 요구를 충족할 수 있다.
- HTTP 호스트명 기반 라우팅이나 TLS 종료가 필요하면 L7 프록시를 검토한다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 조건 | 비용과 제약 |
|---|---|---|
| 상태 기반 DNAT | 고정된 호스트 포트로 TCP 서비스를 공개 | 반환 경로와 conntrack 항목 수명·용량을 관리 |
| 직접 라우팅 | 클라이언트가 서비스 주소 대역으로 직접 접근 가능 | 경로 광고와 접근 정책을 운영 |
| 리버스 프록시 | 여러 서비스에 TLS 종료, 호스트명 라우팅 또는 HTTP 관측이 필요 | 프록시용 설정과 용량을 관리하며 프록시 구간에 별도 연결이 생김 |

출발지 변환을 추가하면 설계에 따라 반환 트래픽을 호스트 쪽으로 유도할 수 있지만, 백엔드가 네트워크 계층에서 보는 클라이언트 주소도 바뀐다.

## 10. 장애 분석

**증상** — 클라이언트에서 게시 포트의 TCP 연결이 타임아웃된다.

| 관측 | 가설과 검증 |
|---|---|
| 호스트 외부 인터페이스에 SYN이 없다. | 먼저 클라이언트 경로와 업스트림 필터를 확인한다. |
| 외부에는 SYN이 보이지만 내부에는 없다. | 게시 주소와 포트가 일치하는지, DNAT 규칙 카운터가 증가하는지 확인한다. 규칙이 맞으면 변환 후 경로, `ip_forward`, 포워딩 정책을 검사한다. |
| 변환된 SYN이 컨테이너에 도착한다. | 컨테이너에서 `ss -ltn`으로 대상 주소·포트의 리스너를 확인한다. SYN-ACK 또는 RST가 생성되는지도 본다. |
| 내부 링크에 SYN-ACK이 있지만 외부에 없다. | 호스트의 응답 방향 경로, 필터와 conntrack 튜플을 대조한다. 토폴로지에 다른 게이트웨이가 있다면 반환 패킷이 NAT를 수행한 호스트에 실제로 돌아오는지 확인한다. |

다른 네임스페이스에서 실행한 `ss`, `nft`, `conntrack`은 다른 상태를 보여줄 수 있다. 각 관측에 인터페이스와 네임스페이스를 함께 기록하고, 수정 뒤 새 연결에서 동일한 지점을 비교한다.

## 11. 실습

Linux 실습 VM에 `iproute2`, `nftables`, `curl`, `python3`를 준비한다. VM 안에 클라이언트, NAT 라우터, 백엔드 네임스페이스를 만들고 veth 두 쌍으로 연결한다. 브리지를 생략해 주소 변환과 반환 경로를 집중해서 본다. NAT 규칙은 실습 라우터의 네임스페이스 안에서만 설정한다.

```bash
sudo bash <<'LAB'
set -euo pipefail
client="nat-client-$$"
router="nat-router-$$"
backend="nat-backend-$$"
names=()
server_pid=""
site="$(mktemp -d)"

cleanup() {
    if [[ -n "$server_pid" ]]; then
        kill "$server_pid" 2>/dev/null || true
        wait "$server_pid" 2>/dev/null || true
    fi
    for ns in "${names[@]}"; do
        ip netns del "$ns" || true
    done
    rm -r -- "$site"
}
trap cleanup EXIT

for ns in "$client" "$router" "$backend"; do
    ip netns add "$ns"
    names+=("$ns")
    ip -n "$ns" link set lo up
done

configure() {
    ip -n "$1" addr add "$3" dev "$2"
    ip -n "$1" link set "$2" up
}
ip -n "$router" link add outside type veth peer name eth0 netns "$client"
ip -n "$router" link add inside type veth peer name eth0 netns "$backend"
configure "$router" outside 192.0.2.1/24
configure "$router" inside 198.51.100.1/24
configure "$client" eth0 192.0.2.10/24
configure "$backend" eth0 198.51.100.20/24
ip -n "$backend" route add default via 198.51.100.1
ip netns exec "$router" sysctl -qw net.ipv4.ip_forward=1

ip netns exec "$router" nft -f - <<'NFT'
table ip publishing {
    chain prerouting {
        type nat hook prerouting priority dstnat; policy accept;
        iifname "outside" ip daddr 192.0.2.1 tcp dport 8080 counter dnat to 198.51.100.20:8000
    }
}
NFT
printf '%s\n' 'Published-port lab' > "$site/index.html"
ip netns exec "$backend" python3 -m http.server 8000 \
    --bind 198.51.100.20 --directory "$site" &
server_pid=$!

ip netns exec "$client" curl --noproxy '*' -fsS --max-time 2 \
    --retry 4 --retry-connrefused http://192.0.2.1:8080/
ip netns exec "$router" nft list chain ip publishing prerouting
if command -v conntrack >/dev/null; then
    ip netns exec "$router" conntrack -L -p tcp --orig-port-dst 8080
fi
LAB
```

- `curl`은 `Published-port lab`을 받아야 한다. 클라이언트는 내부 대역 경로 없이 호스트의 게시 주소로 접속한다.
- NAT 체인의 규칙 카운터에서 적어도 한 패킷을 예상한다. 이 카운터는 모든 TCP 세그먼트의 수가 아니다. 서버가 뜨기 전에 재시도가 있었다면 새 흐름이 추가로 집계될 수 있다.
- `conntrack`이 설치되어 있으면 원래 방향에서 목적지 포트 8080, 응답 방향에서 출발지 포트 8000을 찾는다. 패킷 관측을 추가할 경우 라우터의 `outside`와 `inside`에서 각각 `tcpdump -ni <interface> 'tcp port 8080 or tcp port 8000'`을 실행하고 위 표와 비교한다.

이 환경에는 실습용 `nft`와 `conntrack`이 없어 NAT 실험 결과는 예상값으로 제시한다.

## 12. 간격 반복

- [#004 veth와 브리지](2026-12-15-004-veth-and-linux-bridge.md) · 1일. 변환된 목적지가 브리지에 붙은 컨테이너라면 어떤 인터페이스에서 프레임을 먼저 캡처할 것인가?
- [#002 IPv4 라우팅과 ARP](2026-12-13-002-ipv4-routing-and-arp.md) · 3일. DNAT가 라우팅 조회보다 먼저 적용되면 어느 목적지 IP로 다음 홉을 찾는가?

## 13. Active Recall

1. 클라이언트가 `192.0.2.1:8080`으로 연결한다. 내부에서 SYN을 본 서버와 외부에서 SYN-ACK을 본 클라이언트는 각각 어느 주소·포트를 상대방으로 보는가?
2. NAT 규칙 카운터는 증가했지만 내부 인터페이스에 SYN이 없다. 이후 어느 단계의 상태를 확인하는가?
3. 포트 매핑을 변경했는데 기존 장기 연결과 새 연결의 목적지가 다르게 관측됐다. 어떤 상태가 차이를 설명하는가?

## 14. 기술 면접 질문

1. 컨테이너가 응답하지만 NAT 호스트 바깥에서 올바른 SYN-ACK을 볼 수 없다. 어떤 관측으로 반환 경로 우회와 방화벽 드롭을 구분하겠는가?
2. 내부 서비스 하나를 여러 팀에 공개해야 한다. 호스트 포트 게시, 직접 라우팅, 리버스 프록시 중 무엇을 선택할지 결정하는 질문을 제시하라.

## 15. 핵심 정리

- 외부 연결의 목적지를 DNAT로 바꾼 뒤 호스트가 변환된 목적지로 라우팅한다.
- conntrack과 NAT 매핑은 왕복의 일관된 튜플을 유지한다.
- 장애 분석은 외부 SYN, 내부 SYN, 내부 SYN-ACK, 외부 SYN-ACK 순서로 관측하면 범위를 좁힐 수 있다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — 컨테이너 쪽 veth와 브리지의 해당 포트에서 관측할 수 있다. 경로 조회에는 변환된 컨테이너 목적지 IP를 사용한다.
- **Active Recall 1** — 서버는 요청의 출발지 `192.0.2.10:41000`을 본다. 클라이언트는 응답의 출발지 `192.0.2.1:8080`을 본다.
- **Active Recall 2** — 변환된 주소의 라우팅, IP 포워딩 활성화, 포워딩 필터를 우선 확인하고 이후 출력 링크와 이웃 상태를 본다.
- **Active Recall 3** — 기존 흐름은 수명이 남은 매핑을 재사용하고, 새 흐름의 첫 패킷은 당시 규칙으로 매핑을 만든다.
- **면접 1** — 백엔드에서 클라이언트 IP로 경로를 조회하고 NAT 호스트 내부 인터페이스에서 응답을 캡처한다. 호스트에 응답이 오면 conntrack 튜플과 포워딩 필터 카운터를 확인한다. 응답이 다른 게이트웨이로 가면 그 경로에서 확인한다.
- **면접 2** — 서비스 주소로 직접 라우팅할 수 있는지, 안정된 호스트 주소가 필요한지, HTTP 라우팅과 TLS 종료가 필요한지부터 확인한다.

</details>

## 16. 참고 자료

- Docker Docs, Port publishing and mapping. 게시 주소와 bridge 네트워크의 NAT 및 라우팅 모드. <https://docs.docker.com/engine/network/port-publishing/>
- Netfilter, nftables man page. Netfilter hooks, NAT chain과 DNAT 문법. <https://netfilter.org/projects/nftables/manpage.html>
- Netfilter, conntrack man page. 원래 방향·응답 방향 조회 필터. <https://netfilter.org/projects/conntrack-tools/conntrack-manpage.html>
- nftables Wiki, Performing Network Address Translation. 첫 패킷에 설정되는 상태 기반 NAT 매핑. <https://wiki.nftables.org/wiki-nftables/index.php/Performing_Network_Address_Translation_(NAT)>
