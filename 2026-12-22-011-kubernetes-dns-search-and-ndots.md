---
review_id: "011"
date: 2026-12-22
domain: platform
topic: "Kubernetes Service DNS, Search Domains, and ndots"
difficulty: intermediate
prerequisites: ["DNS A and AAAA records", "Kubernetes ClusterIP and EndpointSlice", "Pod networking"]
related_topics: ["CoreDNS", "resolv.conf", "DNS search list", "ndots", "Headless Service", "NXDOMAIN", "SERVFAIL"]
estimated_minutes: 15
---

# #011 Kubernetes Service DNS와 search·ndots

## 1. 학습 목표

- 같은 Service 이름이 어느 네임스페이스에서 조회되는지 예측한다.
- `search`와 `ndots`로 인해 외부 도메인 조회가 여러 DNS 질의를 만들 수 있는 이유를 설명한다.
- DNS 서버 도달성, 이름 해석, Service 연결을 서로 독립적으로 확인한다.

## 2. 선수 지식

DNS의 A·AAAA 레코드는 이름에 연결된 IPv4·IPv6 주소를 제공한다. 일반 ClusterIP Service는 안정적인 연결 주소를, EndpointSlice는 전달에 사용할 백엔드 상태를 제공한다. [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)

## 3. 해결하려는 문제

Pod는 서비스가 재배포되더라도 같은 이름으로 호출하고 싶다. 또 `api`처럼 짧은 이름으로 같은 네임스페이스의 서비스에 접근할 수 있으면 설정이 간단해진다. Pod의 DNS 리졸버는 검색 도메인을 사용해 짧은 이름을 확장하고, 클러스터 DNS는 Service 이름에 해당하는 주소를 반환한다.

## 4. 핵심 개념

| 항목 | 동작 |
|---|---|
| `nameserver` | Pod가 질의를 보낼 DNS 서버 주소. 구성에 따라 클러스터 DNS의 Service IP 또는 노드 로컬 DNS 주소일 수 있다. |
| `search` | 불완전한 이름에 붙여 볼 접미사 목록. 같은 네임스페이스의 짧은 Service 이름을 해석하는 데 쓰인다. |
| `ndots:n` | 일반적인 Linux 리졸버에서 검색 접미사 없이 먼저 조회할지를 결정하는 점 개수 기준. 입력의 점이 기준보다 적으면 검색 후보가 먼저 올 수 있다. |
| 절대 이름 (Absolute DNS name) | 끝에 점을 붙여 루트까지 표기한 이름. 예시는 `api.platform.svc.cluster.local.`이다. |
| CoreDNS | 흔히 쓰는 클러스터 DNS 구현. Kubernetes 플러그인이 클러스터 이름을 처리하고, 구성에 따라 외부 이름은 상위 리졸버로 전달한다. |

예시는 Linux Pod, `ClusterFirst` 정책, 클러스터 도메인 `cluster.local`을 사용한다. 애플리케이션의 리졸버 구현과 실제 `/etc/resolv.conf`에 따라 세부 질의 순서는 달라질 수 있다.

## 5. 내부 동작

1. **후보 생성.** `platform` 네임스페이스의 Pod가 `api`를 조회하면, 리졸버는 검색 목록의 첫 항목을 붙여 `api.platform.svc.cluster.local.`을 질의할 수 있다.
2. **DNS 응답.** 클러스터 DNS가 이 이름을 일반 ClusterIP Service로 확인하면 Service의 IP 계열에 해당하는 A 또는 AAAA 레코드를 반환한다. Headless Service는 구성과 준비 상태에 따라 백엔드 주소를 반환한다.
3. **애플리케이션 연결.** 이름을 해석한 뒤 앱이 반환된 주소에 TCP 연결을 연다. 일반 ClusterIP에서 실제 Pod로 전달하는 과정은 #009의 Service 데이터 경로가 맡는다.

예시 검색 목록이 `platform.svc.cluster.local svc.cluster.local cluster.local`이고 `ndots:5`일 때, `example.org`에는 점이 하나 있다. 검색 후보에 일치하는 응답이 없다면 아래 후보들을 거쳐 `example.org.`를 시도할 수 있다.

| 순서 | 질의 이름 |
|---|---|
| 1 | `example.org.platform.svc.cluster.local.` |
| 2 | `example.org.svc.cluster.local.` |
| 3 | `example.org.cluster.local.` |
| 4 | `example.org.` |

위 표는 접미사 검색이 계속되는 경우의 후보를 보여 준다. 실제 요청 수는 조기 성공, 오류 응답, A·AAAA 조회, 캐시, 재시도에 따라 달라진다. `example.org.`를 DNS 질의 이름으로 지정하면 검색 접미사 확장을 건너뛴다.

## 6. 다른 기술과의 연결

DNS가 반환한 주소에 도달하려면 DNS Service와 대상 Service 양쪽의 네트워크 경로가 필요하다. Pod가 IP를 갖고도 DNS 서버까지 UDP 또는 TCP 53이 전달되지 않을 수 있다. 문제가 특정 노드에 집중된다면 Pod 네트워크와 해당 노드의 DNS 접근 경로를 비교한다. [#010 CNI와 Pod 네트워크 연결](2026-12-21-010-cni-pod-network-attachment.md)

## 7. 적용 예시

`api` Service는 `platform` 네임스페이스에 있고, 호출자는 `jobs`에 있다. 기본 검색 목록에서 `api`는 먼저 `jobs`의 Service 이름으로 확장된다. `api.platform`으로 조회하면 기본 `svc.cluster.local` 검색 접미사를 통해 `platform`의 Service를 찾을 수 있다. DNS 수준에서 정확한 이름을 한 번 직접 확인하려면 `api.platform.svc.cluster.local.`을 질의한다.

## 8. 도입 기준

- 내부 API나 작업자가 복제본 변화와 무관하게 호출할 이름이 필요하면 Service DNS 이름을 사용한다.
- 서로 다른 네임스페이스에서 호출할 때는 서비스 이름에 대상 네임스페이스를 명시해 어느 서비스가 선택되는지 분명히 한다.
- 외부 도메인 조회 지연에 대응할 때는 먼저 실제 QNAME과 응답 시간을 확인한다. 검색 동작이 원인으로 확인되면 앱의 절대 DNS 이름 사용이나 워크로드 범위의 `dnsConfig` 변경을 검토한다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 조건 | 비용과 제약 |
|---|---|---|
| 짧은 Service 이름 | 호출자와 서비스가 같은 네임스페이스에 있음 | 호출자 네임스페이스가 바뀌면 조회 결과도 바뀔 수 있음 |
| 네임스페이스를 포함한 이름 | 대상 네임스페이스를 명확히 해야 함 | 절대 이름이 아니면 리졸버의 검색 설정을 사용 |
| 끝에 점이 있는 절대 DNS 이름 | 질의할 이름을 고정하고 추가 접미사 후보를 피하려는 경우 | 클러스터 도메인에 의존. HTTP나 TLS 클라이언트 설정에 적용할 때는 호스트명 처리도 함께 확인 |

## 10. 장애 분석

| 관측 | 확인할 가설 |
|---|---|
| 추정한 이름을 조회하면 `NXDOMAIN` | 그 질의 이름이 존재하지 않는다는 응답이다. 실제 QNAME, 네임스페이스, 클러스터 도메인과 Service 이름을 확인한다. |
| 클러스터 이름의 절대 질의가 `SERVFAIL` | DNS 서버가 질의를 처리하지 못한 응답이다. CoreDNS 상태와 로그를 확인한다. 외부 이름에서만 반복되면 포워딩 대상도 확인한다. |
| DNS 응답 자체가 시간 내 도착하지 않음 | 같은 Pod의 `nameserver`와 UDP·TCP 53 도달성, DNS Service의 백엔드 및 노드별 경로를 확인한다. |
| DNS가 올바른 ClusterIP를 반환하지만 HTTP 실패 | 동일 클라이언트에서 VIP와 대상 Pod IP를 비교해 Service 전달·앱 리스너·정책을 좁힌다. |

외부 API 호출이 느린 경우에는 애플리케이션의 DNS 조회 시간과 그 뒤 TCP 연결 시간을 따로 비교한다. DNS 로그나 캡처에서 불필요한 접미사 질의 또는 같은 이름의 반복 전송을 찾고, 변경 후 동일 호출자에서 다시 측정한다.

## 11. 실습

테스트 클러스터의 Linux Pod에서 조회한다. `diagnostics`와 `dns-tools`는 예시이며, 실제 네임스페이스와 `dig`가 설치된 Pod로 바꾼다. 클러스터 도메인이 다르면 쿼리도 맞춰 바꾼다.

```bash
ns=diagnostics
pod=dns-tools
kubectl -n "$ns" exec "$pod" -- cat /etc/resolv.conf
kubectl -n "$ns" exec "$pod" -- dig +search +showsearch kubernetes.default A
kubectl -n "$ns" exec "$pod" -- dig kubernetes.default.svc.cluster.local. A
kubectl -n "$ns" exec "$pod" -- dig +search +showsearch example.org A
kubectl -n "$ns" exec "$pod" -- dig example.org. A
```

첫 두 내부 DNS 조회가 성공하는 IPv4 클러스터에서는 `default/kubernetes`의 ClusterIP가 반환될 것으로 예상한다. 외부 DNS 전달이 허용된 환경에서는 `example.org`를 검색 모드로 조회할 때 보이는 접미사 응답과 절대 이름의 단일 QNAME을 비교한다. `dig`는 검색 설정을 명시적으로 적용하는 진단 도구다. 특정 앱의 실제 동작은 해당 앱에서 재현하거나 권한 있는 실습망에서 DNS 로그·패킷을 확인한다.

클러스터 DNS가 기본 `kube-dns` Service를 사용한다면, DNS 서버 자체의 Service와 엔드포인트를 확인할 수 있다.

```bash
kubectl -n default get svc kubernetes
kubectl -n kube-system get svc kube-dns
kubectl -n kube-system get endpointslices -l kubernetes.io/service-name=kube-dns
```

이 환경에는 `kubectl`과 `dig`가 없어 실제 클러스터 응답과 질의 수를 측정하지 못했다.

## 12. 간격 반복

- 연결 개념 복습. DNS가 ClusterIP를 반환한 다음 실제 백엔드는 어떤 상태를 바탕으로 결정되는가? [#009 ClusterIP와 EndpointSlice](2026-12-20-009-kubernetes-clusterip-and-endpointslices.md)
- 1일 복습. Pod에 주소와 경로가 있다는 관측은 DNS 서버까지의 도달성을 어디까지 입증하는가? [#010 CNI](2026-12-21-010-cni-pod-network-attachment.md)

## 13. Active Recall

1. 호출자가 `jobs`에 있고 `api` Service는 `platform`에 있다. `api`와 `api.platform.svc.cluster.local.`의 첫 질의 후보를 각각 말하라.
2. `ndots:5`에서 `api.platform.svc.cluster.local`을 끝점 없이 입력하면 어떤 추가 질의가 생길 수 있는가?
3. 이름은 올바른 ClusterIP로 해석되지만 HTTP가 실패한다. DNS 다음의 두 비교 지점은 어디인가?

## 14. 기술 면접 질문

1. 내부 Service는 빠른데 외부 도메인 호출만 느리다. 접미사 탐색과 외부 포워더 지연을 어떻게 구분하겠는가?
2. 한 노드의 Pod에서만 DNS 타임아웃이 난다. 클러스터 DNS 전체 장애와 노드별 경로 문제를 구분할 관측을 제안하라.

## 15. 핵심 정리

- 검색 도메인은 짧은 이름을 확장한다. `ndots`는 접미사 없는 이름을 언제 먼저 조회할지에 영향을 준다.
- 끝에 점을 붙인 절대 DNS 이름으로 특정 QNAME을 직접 확인할 수 있다.
- DNS 응답, 반환된 VIP로의 연결, 백엔드 Pod 연결은 각각 따로 진단한다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — Service 전달 구현은 EndpointSlice의 상태를 사용한다. Pod 주소와 경로가 있어도 해당 DNS IP까지의 전달과 53번 포트 응답을 따로 확인해야 한다.
- **Active Recall 1** — 기본 검색 설정이면 `api.jobs.svc.cluster.local.`이 첫 후보다. 절대 이름은 `api.platform.svc.cluster.local.` 자체를 조회한다.
- **Active Recall 2** — 이 이름에는 점이 네 개 있다. 기준이 5면 같은 네임스페이스의 검색 접미사가 붙은 후보가 먼저 조회될 수 있다.
- **Active Recall 3** — 같은 Pod에서 ClusterIP의 Service 포트와 실제 Pod IP의 대상 포트로 각각 요청한다.
- **면접 1** — 같은 Pod에서 검색 질의와 절대 질의의 QNAME별 응답 시간을 비교한다. 검색 후보는 빠르게 실패하고 최종 외부 QNAME만 느리다면 상위 리졸버 전달의 지연을 확인한다.
- **면접 2** — 정상 노드와 문제 노드에서 각 Pod의 DNS 서버 주소를 확인하고, 동일한 절대 이름을 각 설정의 DNS 서버에 질의한다. 문제 노드에서만 타임아웃이면 해당 노드의 DNS Service 또는 노드 로컬 DNS까지의 경로를 추적한다.

</details>

## 16. 참고 자료

- Kubernetes Documentation, DNS for Services and Pods. 검색 목록, 레코드, DNS 정책. <https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/>
- Linux man-pages, resolv.conf(5). `search`와 `ndots` 해석. <https://man7.org/linux/man-pages/man5/resolv.conf.5.html>
- Kubernetes Documentation, Debugging DNS Resolution. Pod의 리졸버 설정과 클러스터 DNS 점검. <https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/>
- CoreDNS, Kubernetes Plugin 및 Forward Plugin. 내부 이름 처리와 외부 질의 포워딩. <https://coredns.io/plugins/kubernetes/> · <https://coredns.io/plugins/forward/>
- ISC BIND 9, Manual Pages. `dig`의 검색 목록 사용과 응답 표시. <https://bind9.readthedocs.io/en/latest/manpages.html>
