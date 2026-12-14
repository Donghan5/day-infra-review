---
review_id: "003"
date: 2026-12-14
domain: networking
topic: "Linux Network Namespaces and Network State Isolation"
difficulty: foundational
prerequisites: ["IPv4 routing and ARP", "Ethernet switching and MAC learning", "TCP listening sockets"]
related_topics: ["Loopback", "veth", "Linux Bridge", "Container Networking", "Neighbor cache"]
estimated_minutes: 15
---

# #003 Linux Network Namespace의 네트워크 상태 격리

## 1. 학습 목표

- 같은 Linux 커널에서 두 프로세스가 같은 IP와 TCP 포트를 각각 사용할 수 있는 이유를 설명한다.
- 프로세스가 어느 네트워크 네임스페이스에서 소켓을 열었는지와, 어느 네임스페이스를 조회하고 있는지 구분한다.
- 컨테이너의 연결 장애에서 리스너·라우팅·네임스페이스 경계를 확인한다.

## 2. 선수 지식

[#002 IPv4 라우팅과 ARP](2026-12-13-002-ipv4-routing-and-arp.md)에서는 경로가 출력 인터페이스와 다음 홉을 지정하고, 이웃 테이블이 다음 홉의 MAC을 제공했다. 이번에는 **어느 네트워크 상태를 대상으로 그 조회가 실행되는지**를 살펴본다. TCP 리스너는 연결을 받도록 로컬 주소와 포트에 바인딩된 소켓이다.

## 3. 해결하려는 문제

프로세스 두 개가 같은 호스트에서 실행된다. 둘 다 `127.0.0.1:8080`에 서비스 포트를 열고 싶고, 각자 다른 인터페이스와 기본 경로를 가져야 한다. 네트워크 네임스페이스(network namespace)는 한 커널 안에서 각 프로세스가 별도의 네트워크 상태를 사용하도록 한다.

## 4. 핵심 개념

| 리소스 | 네임스페이스별로 관찰할 수 있는 상태 |
|---|---|
| 네트워크 장치 (network device) | 인터페이스 목록, 주소, 링크 상태. 각 네임스페이스에 자체 `lo`가 있다. |
| 라우팅·이웃 상태 | 출력 경로, 다음 홉, 인터페이스별 ARP/이웃 항목 |
| TCP/UDP 소켓 | 리스너와 연결 상태, 포트 바인딩 범위 |
| 네트워크 정책 | 방화벽 규칙과 네임스페이스별 네트워크 설정. sysctl별 적용 범위는 다를 수 있다. |

네임스페이스는 네트워크 상태의 경계를 만든다. CPU·메모리 제한은 cgroups, 프로세스 ID 가시성은 PID 네임스페이스처럼 별도 메커니즘으로 제어한다.

## 5. 내부 동작

1. **실행 문맥 선택.** 새 프로세스는 일반적으로 부모의 네트워크 네임스페이스를 물려받는다. `unshare --net`은 새 네임스페이스에서 명령을 실행한다. 기존 네임스페이스에 들어가는 도구는 적절한 권한으로 `setns(2)`를 사용할 수 있다.
2. **소켓 생성.** `socket()`으로 만든 소켓은 생성 당시의 네트워크 네임스페이스에 속한다. 스레드가 나중에 다른 네임스페이스에 들어가도 이미 열린 소켓의 소속은 유지된다. 새로 만든 소켓은 새 문맥에 속한다.
3. **주소·경로·리스너 조회.** `connect()`에 주어진 목적지가 `127.0.0.1`이면 그 소켓의 네임스페이스 안에서 로컬 전달된다. 연결 대상이 Ethernet 링크 너머라면 같은 네임스페이스의 경로와 이웃 상태가 전달에 쓰인다.
4. **수명.** 프로세스 외에도 열린 네임스페이스 파일 디스크립터나 이름에 연결된 마운트가 참조를 유지할 수 있다. `ip netns del NAME`으로 이름을 지운 뒤에도 실행 중인 프로세스가 참조하면 네임스페이스는 계속 존재할 수 있다.

따라서 A에 리스너가 있어도 B 자체의 루프백에는 별도의 리스너가 필요하다. B에서 A에 연결하려면 두 네임스페이스 사이에 전달 경로를 구성하고 A의 도달 가능한 주소를 사용해야 한다.

## 6. 다른 기술과의 연결

- **veth (Virtual Ethernet).** 백투백 가상 인터페이스 쌍이다. 한쪽에 보낸 프레임은 반대쪽에서 수신된다. 각 끝을 서로 다른 네임스페이스에 두면 Ethernet 링크가 생긴다.
- **Linux Bridge.** 여러 veth 끝을 브리지 포트에 연결하면 [#001의 FDB](2026-12-12-001-ethernet-switching-mac-learning.md)로 프레임을 전달하는 가상 스위치를 만들 수 있다.
- **컨테이너 네트워킹.** 같은 네임스페이스를 공유하는 프로세스는 루프백과 포트 범위도 공유한다. 서로 다른 네임스페이스의 외부 도달성은 veth나 다른 연결 장치, 경로, 방화벽 정책에 따라 결정된다.

## 7. 적용 예시

| 관찰 위치 | 서버 상태 | `127.0.0.1:8080` 연결 결과 |
|---|---|---|
| A의 네임스페이스 | A의 서버가 리스닝 | A의 서버에 연결 |
| B의 네임스페이스 | B의 루프백 UP, 리스너 없음 | 패킷 필터가 없는 실습에서는 연결 거부 |
| B의 네임스페이스 | B의 서버도 동일 주소·포트에 바인딩 | B의 서버에 연결 |

여기서는 루프백 경로만 사용한다. 포트 격리를 관찰하기 위해 veth도 ARP도 필요하지 않다.

## 8. 도입 기준

- 독립적인 IP 주소, 포트 범위, 경로 정책이 필요한 워크로드를 한 호스트에 올릴 때 네트워크 네임스페이스가 적합하다.
- 동일 네트워크 정책을 적용하고 서비스끼리 루프백으로 통신해야 하면 네임스페이스를 공유할 수 있다. 이 경우 포트 충돌과 같은 네트워크 상태 변경의 영향을 함께 받는다.
- 요구사항이 서비스 포트 구분뿐이면 같은 네임스페이스에서 서로 다른 포트에 바인딩하는 구성으로도 충족할 수 있다.

## 9. 대안과 트레이드오프

| 선택 | 얻는 것 | 운영 부담 |
|---|---|---|
| 네트워크 네임스페이스 분리 | 소켓과 경로 상태를 독립적으로 구성 | 링크, IP, 경로, 정책을 구성하고 관측 위치를 추적 |
| 네임스페이스 공유 | 루프백 연결과 단순한 진단 | 포트 공간과 라우팅 상태를 공유 |
| 별도 VM | 별도 게스트 커널과 네트워크 스택 | 게스트 운영 체제와 가상 네트워크까지 관리 |

필요한 격리 범위를 먼저 정하면 링크와 커널을 어디까지 분리해야 하는지 판단할 수 있다.

## 10. 장애 분석

**증상** — 호스트에서 `127.0.0.1:8080` 연결이 거부된다. 컨테이너 안에서는 서비스가 같은 주소에서 요청을 받는다.

1. **관측.** 호스트와 컨테이너 PID의 네임스페이스 식별자를 `readlink /proc/self/ns/net`과 `readlink /proc/<PID>/ns/net`으로 비교한다. PID와 조회 권한이 필요하다.
2. **가설.** 호출자가 자기 루프백을 조회하며, 리스너는 다른 네임스페이스의 루프백에 바인딩됐다.
3. **검증.** 각 문맥에서 `ss -ltn`을 실행해 바인딩 주소를 본다. 이름 있는 네임스페이스라면 `ip netns exec NAME ss -ltn`으로 조회한다. 외부 주소로 연결하는 구성이면 호출자 쪽 경로와 수신자 쪽 바인딩 주소도 확인한다.
4. **해결.** 같은 네임스페이스 내부 호출이면 해당 루프백을 사용한다. 호스트에서 접근할 요구사항이 있으면 도달 가능한 주소에 서비스를 바인딩하고, 필요한 포트 게시나 프록시 경로를 구성한 뒤 원래 호출자 위치에서 재검증한다.

## 11. 실습

Linux 실습 VM의 `unshare`, `iproute2`, `python3`를 사용한다. 첫 번째 새 네트워크 네임스페이스에서 리스너를 열고, 그 안에서 두 번째 네임스페이스를 만들어 동일한 주소·포트를 다시 사용한다. 일반 사용자 실행에는 커널과 실행 환경에서 비특권 사용자 네임스페이스 생성이 허용돼 있어야 한다.

```bash
unshare --user --map-root-user --net python3 - <<'PY'
import os
import socket
import subprocess
import sys

subprocess.run(["ip", "link", "set", "lo", "up"], check=True)
print("A:", os.readlink("/proc/self/ns/net"), flush=True)

inner = """
import os
import socket
import subprocess

subprocess.run(["ip", "link", "set", "lo", "up"], check=True)
print("B:", os.readlink("/proc/self/ns/net"), flush=True)
address = ("127.0.0.1", 8080)

try:
    with socket.create_connection(address, timeout=1):
        raise AssertionError("B unexpectedly reached a listener")
except ConnectionRefusedError:
    print("B before bind: connection refused", flush=True)

with socket.socket() as listener:
    listener.bind(address)
    listener.listen()
    with socket.create_connection(address, timeout=1):
        peer, _ = listener.accept()
        peer.close()
    print("B after bind: connection accepted on 127.0.0.1:8080")
"""

with socket.socket() as listener:
    listener.bind(("127.0.0.1", 8080))
    listener.listen()
    print("A listening on 127.0.0.1:8080", flush=True)
    subprocess.run(["unshare", "--net", sys.executable, "-c", inner], check=True)
PY
```

예상 결과는 두 `net:[…]` 식별자가 서로 다르고, A가 리스닝하는 동안 B의 첫 연결이 거부되는 것이다. B가 동일한 주소와 포트에 바인딩한 뒤에는 B 내부에서 연결이 성립한다. 두 네임스페이스의 루프백만 사용하며 프로세스 종료 시 실습 소켓도 닫힌다. 문서를 작성한 환경에서는 루프백 활성화에 필요한 netlink 접근이 거부되어 연결 결과까지 확인하지 못했다.

## 12. 간격 반복

[#002](2026-12-13-002-ipv4-routing-and-arp.md)에서 A가 원격 주소로 보낼 때 먼저 다음 홉 IP를 정했다. 복습 질문. 네임스페이스 A에는 기본 경로가 있고 B에는 없다면, 같은 목적지에 대한 경로 조회 결과가 왜 달라질까? 답은 아래 해설에서 확인한다.

## 13. Active Recall

1. A가 `127.0.0.1:8080`에서 리스닝한다. B의 루프백이 UP이고 B에는 리스너가 없을 때, B의 연결 결과와 이유를 말해 보라.
2. A에서 소켓을 연 뒤 스레드가 B의 네임스페이스에 들어갔다. 기존 소켓과 이후 새 소켓은 각각 어느 네임스페이스에 속하는가?
3. veth로 두 네임스페이스를 연결하고 A의 veth에 IPv4 주소를 부여했다. A 서버가 여전히 `127.0.0.1`에만 바인딩돼 있다면 B에서 A의 veth 주소로 서버에 접속할 수 있는가?

## 14. 기술 면접 질문

1. 같은 호스트에서 두 컨테이너가 각각 8080을 열었다. 서로 영향을 주지 않는다고 판단하려면 네임스페이스, 바인딩, 호스트 포트 게시에서 무엇을 확인할 것인가?
2. 이름 있는 네임스페이스를 삭제한 뒤에도 서버 프로세스가 살아 있다. 어떤 참조가 네임스페이스를 남겨 둘 수 있고, 어느 관측으로 확인하겠는가?

## 15. 핵심 정리

- 네트워크 네임스페이스마다 인터페이스, 경로, 이웃 테이블과 소켓 바인딩 범위가 독립적이다.
- `127.0.0.1`은 소켓이 속한 네임스페이스의 루프백이다.
- 연결을 진단할 때 호출자와 리스너가 속한 네임스페이스를 먼저 확인한다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — 각 네임스페이스의 라우팅 테이블이 독립적이다. 목적지가 B의 직접 연결 범위 밖이고 일치하는 다른 경로도 없으면 B에서는 경로를 얻을 수 없다.
- **Active Recall 1** — B는 자체 루프백을 사용한다. 그곳에서 리스너를 찾지 못하므로 실습 조건에서는 연결이 거부된다.
- **Active Recall 2** — 기존 소켓은 A에 남고 새 소켓은 B에 속한다.
- **Active Recall 3** — 패킷이 A에 도달해도 목적지 veth 주소가 리스너의 루프백 바인딩과 일치하지 않는다. A의 veth 주소에 리스닝하거나 그 주소의 연결을 받아 줄 프록시 등이 필요하다.
- **면접 1** — 두 PID의 네임스페이스를 비교하고 각 문맥의 `ss -ltn`으로 리스너를 본다. 동일 호스트 주소·포트에 대한 게시 구성도 별도로 확인해 외부 요청의 도착 지점을 판별한다.
- **면접 2** — 프로세스, 열린 네임스페이스 FD, 마운트 참조를 조사한다. 서버의 `/proc/<PID>/ns/net` 식별자와 작업 전 기록을 비교해 서버가 기존 네임스페이스에 남았는지 확인한다.

</details>

## 16. 참고 자료

- Linux man-pages, network_namespaces(7). 격리 대상과 장치 수명. <https://man7.org/linux/man-pages/man7/network_namespaces.7.html>
- iproute2, ip-netns(8). 이름 기반 관리, 네임스페이스 참조, 실행 문맥 전환. <https://man7.org/linux/man-pages/man8/ip-netns.8.html>
- Linux man-pages, setns(2). 호출 스레드의 네임스페이스 변경. <https://man7.org/linux/man-pages/man2/setns.2.html>
- util-linux, unshare(1). 새 네임스페이스에서 명령 실행. <https://man7.org/linux/man-pages/man1/unshare.1.html>
- Linux man-pages, veth(7). 가상 Ethernet 쌍과 네임스페이스 간 연결. <https://man7.org/linux/man-pages/man7/veth.7.html>
- Linux Kernel source, net/ipv4/af_inet.c. IPv4 소켓 생성 시 네임스페이스가 소켓 할당에 전달되는 경로. <https://code.googlesource.com/linux/torvalds/linux/+/b8c60e8fc6f755c2cdf7164931afdbfa670c6646/net/ipv4/af_inet.c>
