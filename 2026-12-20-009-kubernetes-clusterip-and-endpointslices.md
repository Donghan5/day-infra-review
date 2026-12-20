---
review_id: "009"
date: 2026-12-20
domain: platform
topic: "Kubernetes ClusterIP Services and EndpointSlice Reconciliation"
difficulty: intermediate
prerequisites: ["IP routing", "TCP connections", "Destination NAT", "Kubernetes Pods and labels"]
related_topics: ["Kubernetes Service", "EndpointSlice", "Readiness Probe", "kube-proxy", "Service DNS", "CNI"]
estimated_minutes: 15
---

# #009 Kubernetes ClusterIP와 EndpointSlice

## 1. 학습 목표

- Service의 `port`와 `targetPort`가 실제 Pod 연결에서 어떻게 쓰이는지 말할 수 있다.
- Pod readiness 변화가 EndpointSlice와 새 연결에 반영되는 경로를 설명한다.
- Service 이름, ClusterIP, Pod IP를 순서대로 확인해 장애가 발생한 계층을 좁힌다.

## 2. 선수 지식

Pod에는 네트워크 주소와 애플리케이션 리스너가 있다. 라벨(label)과 셀렉터(selector)로 객체를 연결할 수 있다. 주소 변환 뒤의 목적지로 패킷을 전달하는 원리는 [#005 DNAT와 conntrack](2026-12-16-005-nat-conntrack-port-publishing.md)에서 복습할 수 있다.

## 3. 해결하려는 문제

클라이언트가 Pod IP를 직접 저장하면 재배포로 Pod가 바뀔 때 주소도 갱신해야 한다. 여러 복제본 중 준비된 Pod를 골라 연결해야 하는 문제도 남는다. ClusterIP Service는 클라이언트에 안정적인 클러스터 내부 주소와 포트를 제공한다. EndpointSlice는 그 이름 뒤에 있는 백엔드 주소와 상태를 표현한다.

## 4. 핵심 개념

| 구성 요소 | 예시와 책임 |
|---|---|
| ClusterIP | 클러스터 내부에서 사용하는 Service의 가상 IP(VIP). 예시에서는 `10.96.40.10`. |
| `port` / `targetPort` | 클라이언트가 접속하는 Service 포트 `80`과 실제 Pod의 리스너 포트 `8080`. |
| EndpointSlice | Service에 연결된 백엔드 주소·포트와 `ready`, `serving`, `terminating` 등의 조건을 가진 API 객체. |
| kube-proxy | Service와 EndpointSlice를 관찰하고 노드의 Service 전달 상태를 갱신한다. 클러스터 구현에 따라 다른 데이터 경로가 같은 역할을 맡을 수 있다. |

기본 동작에서는 준비되지 않은 일반 백엔드가 새 Service 연결의 대상으로 선택되지 않는다. 아래는 `publishNotReadyAddresses`를 사용하지 않고 종료 중인 Pod도 없는 경우다.

## 5. 내부 동작

1. **백엔드 발견.** EndpointSlice 컨트롤러가 Service 셀렉터에 일치하는 Pod를 찾아 주소, 해석된 대상 포트, 준비 상태를 기록한다.
2. **노드 반영.** kube-proxy나 그 역할을 맡은 구현이 Service와 EndpointSlice의 변화를 관찰하고 노드의 전달 상태를 갱신한다. API 객체 갱신과 노드의 반영 사이에는 시간이 걸릴 수 있다.
3. **주소 조회.** 클라이언트가 일반 ClusterIP Service의 이름을 조회하면, 클러스터 DNS를 사용하는 구성에서 그 이름이 Service의 ClusterIP로 해석된다.
4. **연결 전달.** 클라이언트가 VIP의 Service 포트로 TCP 연결을 시작하면 데이터 경로가 사용 가능한 백엔드를 선택한다. kube-proxy의 iptables 모드에서는 DNAT로 목적지를 Pod IP와 대상 포트로 바꾼다.

이 백엔드 선택의 관측 단위는 새 연결이다. HTTP keep-alive로 같은 TCP 연결을 재사용하면 여러 요청이 같은 Pod에 도달할 수 있다. readiness 변경 뒤 이미 열려 있는 연결의 동작은 데이터 경로와 앱 종료 절차에 따라 달라진다.

## 6. 다른 기술과의 연결

Service 전달 상태와 Pod IP로 가는 네트워크 경로를 각각 확인할 수 있다. Service 규칙이 올바르더라도 실제 Pod 네트워크의 경로나 접근 정책에 문제가 있으면 백엔드 요청이 실패할 수 있다. 이때 한 Pod에서 특정 목적지로 보내는 경로를 읽는 방식은 [#002 IPv4 라우팅과 ARP](2026-12-13-002-ipv4-routing-and-arp.md)와 이어진다.

## 7. 적용 예시

| 시점 | Service 주소 | 백엔드 상태 | 새 연결의 예상 대상 |
|---|---|---|---|
| A와 B가 준비됨 | `10.96.40.10:80` | A `10.244.1.7:8080`, B `10.244.2.9:8080` | 정책상 사용 가능한 A 또는 B |
| A의 readiness 실패가 전파됨 | `10.96.40.10:80` | A 준비 실패, B 준비 완료 | B |
| A가 새 Pod C로 교체되고 준비됨 | `10.96.40.10:80` | B와 C 준비 완료 | 정책상 사용 가능한 B 또는 C |

A의 준비 실패는 애플리케이션 프로세스가 종료됐다는 뜻과 구분한다. 준비 실패 중에도 A의 Pod IP로 직접 요청하면 응답할 수 있다.

## 8. 도입 기준

- 클러스터 내부의 호출자가 복제본 변경과 무관하게 같은 주소를 써야 하면 ClusterIP가 적합하다.
- 호출자가 개별 백엔드 주소를 발견하고 직접 선택해야 한다면 headless Service를 검토한다.
- 요구사항에 외부 HTTP 진입점이나 TLS 종료가 있다면 클러스터 내부 Service에 연결되는 별도 진입 계층을 설계한다.

## 9. 대안과 트레이드오프

| 방식 | 적용 상황 | 운영 부담 |
|---|---|---|
| ClusterIP | 내부 클라이언트가 고정된 진입점으로 연결 | Service 데이터 경로와 EndpointSlice 반영 지연을 관측 |
| Headless Service | 구성원별 주소가 필요한 클라이언트 | 주소 선택, 실패한 백엔드 회피, 재시도를 호출자가 처리 |
| Pod IP 직접 호출 | 특정 백엔드의 리스너와 경로를 진단 | 재생성과 이동에 따른 주소 변경을 호출자가 추적 |

## 10. 장애 분석

**증상** — 클러스터 안에서 `review-web` 요청이 실패한다.

| 관측 | 다음 확인 |
|---|---|
| 이름으로 실패하고 ClusterIP로는 성공 | 클라이언트 네임스페이스와 DNS 검색 도메인, DNS 응답을 확인한다. |
| 이름과 VIP가 실패하고 준비된 엔드포인트가 0개 | Service 셀렉터와 Pod 라벨, readiness 이벤트를 본다. |
| 백엔드가 표시되지만 Pod IP와 대상 포트도 실패 | 앱의 리스닝 주소와 포트, Pod 간 경로, NetworkPolicy를 확인한다. |
| 같은 클라이언트에서 대상 Pod IP는 성공하지만 VIP는 실패 | Service 설정과 백엔드 상태를 확인한 뒤, 특정 노드의 Service 전달 상태와 반영 지연을 확인한다. |

원인을 수정한 뒤 동일한 클라이언트에서 이름, VIP, Pod IP를 다시 비교한다. 요청이 일부만 실패하면 여러 백엔드를 개별 확인해 특정 Pod 문제인지 범위를 좁힌다.

## 11. 실습

테스트 클러스터에서 아래 YAML을 `review-web.yaml`로 저장한다. 두 Pod는 자신의 호스트명을 HTTP 응답으로 돌려준다. readiness는 파일의 존재 여부를 확인하므로 HTTP 서버를 계속 실행한 채 준비 상태만 바꿀 수 있다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: review-web
spec:
  replicas: 2
  selector:
    matchLabels: {app: review-web}
  template:
    metadata:
      labels: {app: review-web}
    spec:
      containers:
        - name: web
          image: busybox:1.36.1
          command:
            - sh
            - -ec
            - |
              mkdir -p /www
              hostname > /www/index.html
              touch /tmp/ready
              exec httpd -f -p 8080 -h /www
          ports:
            - {name: http, containerPort: 8080}
          readinessProbe:
            exec:
              command: ["sh", "-c", "test -f /tmp/ready"]
            periodSeconds: 2
            failureThreshold: 1
---
apiVersion: v1
kind: Service
metadata:
  name: review-web
spec:
  selector: {app: review-web}
  ports:
    - {port: 80, targetPort: http}
```

실습에 사용할 이름이 비어 있는 테스트 클러스터에서 시작한다. 배포가 준비되면 Service와 EndpointSlice를 확인한다.

```bash
kubectl create namespace infra009-lab
kubectl -n infra009-lab apply -f review-web.yaml
kubectl -n infra009-lab rollout status deploy/review-web --timeout=90s
kubectl -n infra009-lab run review-client --image=busybox:1.36.1 \
  --restart=Never --command -- sleep 1800
kubectl -n infra009-lab wait --for=condition=Ready pod/review-client --timeout=90s
kubectl -n infra009-lab get svc review-web
kubectl -n infra009-lab get endpointslices \
  -l kubernetes.io/service-name=review-web -o yaml
kubectl -n infra009-lab exec review-client -- wget -T 3 -qO- http://review-web/
```

두 백엔드 중 하나의 준비 상태만 바꾼다. EndpointSlice에 해당 Pod의 `ready: false`가 보일 때까지 조회를 반복하고, 데이터 경로가 반영된 뒤 새 연결에서 응답 호스트명을 비교한다.

```bash
pod=$(kubectl -n infra009-lab get pod -l app=review-web \
  -o jsonpath='{.items[0].metadata.name}')
pod_ip=$(kubectl -n infra009-lab get pod "$pod" -o jsonpath='{.status.podIP}')
kubectl -n infra009-lab exec "$pod" -- rm /tmp/ready
kubectl -n infra009-lab wait --for=condition=Ready=false "pod/$pod" --timeout=30s
kubectl -n infra009-lab get endpointslices \
  -l kubernetes.io/service-name=review-web -o yaml
kubectl -n infra009-lab exec review-client -- wget -T 3 -qO- http://review-web/
kubectl -n infra009-lab exec review-client -- wget -T 3 -qO- "http://$pod_ip:8080/"
kubectl -n infra009-lab exec "$pod" -- touch /tmp/ready
```

기본 IPv4 테스트 클러스터에서 클라이언트는 Service를 통해 다른 준비된 Pod의 응답을 받고, 주소를 직접 지정하면 준비 실패 상태인 Pod의 응답도 받을 수 있다. 실습이 끝나면 전용 네임스페이스를 정리한다.

```bash
kubectl delete namespace infra009-lab
```

이 환경에는 `kubectl`이 없어 클러스터 실습의 응답과 EndpointSlice 출력은 예상값이다.

## 12. 간격 반복

- [#002 라우팅](2026-12-13-002-ipv4-routing-and-arp.md) · 7일. Pod IP가 선택된 뒤 실제 전달 경로가 필요한 이유를 설명하라.
- [#005 DNAT](2026-12-16-005-nat-conntrack-port-publishing.md) · 개념 연결. Service의 목적지가 `ClusterIP:80`에서 `PodIP:8080`으로 바뀔 때 어느 필드가 변하는가?

## 13. Active Recall

1. Service의 `port`는 80, `targetPort`는 8080이다. 클라이언트와 Pod가 각각 확인해야 할 포트는 무엇인가?
2. Deployment의 Pod 두 개가 Running인데 EndpointSlice에서 하나만 준비 상태다. 새 Service 연결에서 어떤 대상을 예상하는가?
3. Service 이름이 해석되지만 VIP 요청은 실패한다. DNS를 확인한 다음 어떤 주소로 요청하겠는가?

## 14. 기술 면접 질문

1. readiness 실패 직후 새 연결과 이미 열려 있던 HTTP 연결의 동작을 각각 어떻게 검증하겠는가?
2. 동일 Service에 대해 한 노드의 클라이언트만 실패한다. 공통 EndpointSlice와 노드별 전달 상태를 어떻게 비교하겠는가?

## 15. 핵심 정리

- ClusterIP는 호출 주소를 제공하고 EndpointSlice는 백엔드 후보와 상태를 제공한다.
- Pod readiness, API의 EndpointSlice, 노드의 전달 상태는 순차적으로 반영된다.
- 같은 클라이언트에서 Service 이름·VIP·Pod IP를 비교하면 DNS, Service 전달, Pod 연결의 실패를 구분할 수 있다.

<details>
<summary>복습·Active Recall·면접 질문 해설</summary>

- **복습** — 목적지 IP와 포트가 Pod의 주소·대상 포트로 바뀌어도, 실제 전달에는 해당 Pod까지 도달하는 경로가 필요하다.
- **Active Recall 1** — 클라이언트는 Service 80에 접속하고 앱은 Pod 8080에서 리스닝한다.
- **Active Recall 2** — 기본 설정에서 노드 반영 후에는 준비된 Pod를 기대한다. Running은 Pod 생명주기 상태이며 readiness는 서비스 트래픽의 적합성을 표시한다.
- **Active Recall 3** — 같은 클라이언트에서 구체적인 Pod IP와 대상 포트로 요청해 Service 경로를 우회한 관측을 얻는다.
- **면접 1** — 준비 상태 변경 전후의 EndpointSlice를 기록하고 새 TCP 연결을 여러 번 연다. 별도로 이미 생성한 연결을 유지하며 응답이나 종료를 관측한다.
- **면접 2** — 같은 백엔드 IP와 VIP를 정상 노드와 문제 노드에서 각각 호출한다. 백엔드 직접 연결이 양쪽 모두 되고 VIP만 한쪽에서 실패하면 그 노드의 Service 규칙과 동기화 상태를 확인한다.

</details>

## 16. 참고 자료

- Kubernetes Documentation, Service. ClusterIP, 셀렉터, 대상 포트와 headless Service. <https://kubernetes.io/docs/concepts/services-networking/service/>
- Kubernetes Documentation, EndpointSlices. 주소, 포트, 준비 상태와 컨트롤러. <https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/>
- Kubernetes Documentation, Virtual IPs and Service Proxies. 노드별 규칙 갱신과 iptables DNAT. <https://kubernetes.io/docs/reference/networking/virtual-ips/>
- Kubernetes Documentation, Debug Services. DNS, Service 및 백엔드 연결 진단. <https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/>
- Kubernetes Documentation, Probes. Readiness의 목적과 서비스 트래픽에 미치는 영향. <https://kubernetes.io/docs/concepts/workloads/pods/probes/>
