# 2장. Envoy 프록시 해부학 — Istio를 이해하는 가장 빠른 길

Istio를 처음 접하는 백엔드 개발자에게 한 가지만 조언할 수 있다면, 이렇게 말하고 싶다. "Istio 문서를 읽기 전에 Envoy를 먼저 이해하라." Istio의 데이터 플레인, 그러니까 실제로 트래픽을 받고 보내는 모든 일을 하는 것은 Envoy 프록시다. Istio는 Envoy를 편리하게 관리하기 위한 컨트롤 플레인에 가깝다. Envoy를 모르면 Istio의 동작을 이해할 수 없고, 문제가 생겼을 때 로그를 읽을 수도 없다.

Envoy의 내부를 직접 열어보자. 요청 하나가 Envoy에 들어와서 나가기까지 어떤 경로를 거치는지, 그 경로를 구성하는 핵심 요소들이 무엇인지 함께 따라가보자.

## Envoy는 어떤 프록시인가

Envoy는 C++로 작성된 고성능 프록시다. 원래 Lyft에서 마이크로서비스 간 통신 문제를 해결하기 위해 만들었고, 지금은 CNCF 졸업 프로젝트로 Istio뿐 아니라 수많은 서비스 메시와 API 게이트웨이의 기반이 되고 있다.

Envoy가 다른 프록시(예: Nginx, HAProxy)와 구별되는 특징이 몇 가지 있다.

- **L3/L4/L7 모두 지원**: TCP 수준의 프록시도 되고, HTTP 수준의 정밀한 라우팅도 된다
- **동적 설정**: 설정을 바꿀 때 프록시를 재시작할 필요가 없다. API를 통해 실시간으로 설정이 변경된다
- **풍부한 관측 데이터**: 메트릭, 트레이싱, 로깅을 기본으로 제공한다
- **플러그인 가능한 필터 체인**: 요청과 응답이 지나가는 경로에 필터를 끼워 넣어 동작을 확장할 수 있다

이 중에서도 동적 설정과 필터 체인이 Envoy를 서비스 메시의 데이터 플레인으로 만든 핵심 요소다. 하나씩 살펴보자.

## 요청의 여정 — Listener, Route, Cluster, Endpoint

Envoy 내부에서 요청이 처리되는 과정은 네 가지 핵심 구성요소를 순서대로 거친다. 이 흐름을 이해하면 Envoy 설정 파일의 구조가 자연스럽게 읽힌다.

### Listener — "어디서 들을 것인가"

Listener는 Envoy가 트래픽을 수신하는 지점이다. IP 주소와 포트에 바인딩되어, 들어오는 연결을 받아들인다. 웹 서버의 `listen 8080`과 비슷하다고 생각하면 이해하기 쉽다.

하나의 Envoy 인스턴스에 여러 개의 Listener를 둘 수 있다. 예를 들어 80 포트에서 HTTP 트래픽을 받고, 443 포트에서 HTTPS 트래픽을 받는 식이다. Istio 환경에서 사이드카로 동작하는 Envoy는 보통 15001 포트(아웃바운드)와 15006 포트(인바운드)에서 트래픽을 수신한다.

Listener에는 필터 체인이 붙는다. 들어온 요청을 어떻게 처리할지는 이 필터 체인이 결정한다.

### Route — "어디로 보낼 것인가"

요청이 Listener를 통해 들어오면, 라우팅 규칙에 따라 어떤 목적지로 보낼지 결정한다. HTTP 요청이라면 호스트명, 경로, 헤더 등을 기준으로 매칭한다.

예를 들어 `/api/users`로 들어온 요청은 `users-cluster`로, `/api/orders`로 들어온 요청은 `orders-cluster`로 보내는 식이다. 이 라우팅 테이블을 Route Configuration이라고 부른다.

여기서 한 가지 의문이 생길 수 있다. "Nginx의 location 블록과 뭐가 다른가?" 기능적으로는 비슷하지만, 결정적인 차이가 있다. Envoy의 라우팅 규칙은 설정 파일을 수정하고 재시작하지 않아도, 외부 API를 통해 실시간으로 변경할 수 있다. 이 점이 왜 중요한지는 잠시 후 xDS를 다룰 때 다시 살펴보자.

### Cluster — "목적지 그룹은 무엇인가"

Route가 가리키는 목적지가 Cluster다. Cluster는 논리적으로 같은 역할을 하는 엔드포인트들의 그룹이다. 예를 들어 `users-service`라는 Cluster에는 Users 서비스의 인스턴스 3개가 속해 있을 수 있다.

Cluster에는 로드밸런싱 정책, 커넥션 풀 설정, 헬스체크 규칙, 서킷 브레이커 설정 같은 것들이 정의된다. 트래픽을 어떻게 분배하고, 문제가 생긴 인스턴스를 어떻게 감지하고 제외할 것인지를 여기서 결정한다.

Istio의 DestinationRule이 바로 이 Cluster 수준의 설정을 제어하는 리소스라는 것을 기억해두자. 4장에서 자세히 다룬다.

### Endpoint — "구체적으로 어떤 인스턴스인가"

Cluster 안에 속한 개별 인스턴스의 실제 주소(IP:port)가 Endpoint다. `192.168.1.10:8080`, `192.168.1.11:8080`처럼 구체적인 네트워크 위치를 가리킨다.

Kubernetes 환경에서는 Pod의 IP가 Endpoint가 된다. Pod가 생성되거나 삭제될 때마다 Endpoint 목록이 동적으로 갱신된다.

전체 흐름을 정리하면 이렇다.

```
요청 → Listener(포트 바인딩)
       → Filter Chain(요청 처리)
         → Route(라우팅 매칭)
           → Cluster(목적지 그룹 선택)
             → Endpoint(실제 인스턴스로 전달)
```

이 네 단계는 Envoy 설정 파일의 구조와 정확히 대응한다. 설정 파일을 읽을 때 이 흐름을 떠올리면 훨씬 수월하다.

## 필터 체인 — Envoy의 확장성의 비밀

Envoy가 단순한 프록시를 넘어서 서비스 메시의 데이터 플레인 역할을 할 수 있는 이유가 바로 필터 체인 메커니즘이다.

필터 체인이란 뭘까? 요청과 응답이 Envoy를 통과하는 동안 거치는 처리 단계들의 목록이다. 각 필터가 요청이나 응답을 검사하고, 수정하고, 라우팅 결정에 영향을 주거나, 아예 요청을 거부할 수도 있다.

필터는 크게 두 계층으로 나뉜다.

**네트워크 필터(L3/L4)**: TCP 연결 수준에서 동작한다. 가장 중요한 네트워크 필터는 `HttpConnectionManager`(HCM)다. 이 필터가 TCP 스트림을 HTTP 요청과 응답으로 파싱하고, 그 안에서 HTTP 필터 체인을 실행한다.

**HTTP 필터(L7)**: HCM 안에서 동작하며, HTTP 요청/응답의 헤더, 바디를 다룬다. 대표적인 HTTP 필터들을 살펴보자.

- `router`: 라우팅 규칙에 따라 요청을 업스트림으로 전달한다. 거의 모든 설정에 포함되는 기본 필터다
- `jwt_authn`: JWT 토큰을 검증한다
- `ext_authz`: 외부 인가 서비스에 인가 결정을 위임한다
- `fault`: 테스트 목적으로 의도적인 지연이나 에러를 주입한다
- `cors`: CORS 정책을 처리한다

필터의 순서가 중요하다. 요청은 정의된 순서대로 각 필터를 거치고, 응답은 역순으로 거친다. 인증 필터를 라우팅 필터보다 앞에 둬야 인증되지 않은 요청이 업스트림에 도달하지 않는다. 이 순서를 잘못 잡으면 찜찜한 보안 구멍이 생길 수 있다.

Istio는 사이드카 Envoy에 필터를 자동으로 구성한다. mTLS 처리, 메트릭 수집, 액세스 로깅 같은 기능들이 모두 Envoy 필터로 구현되어 있다. EnvoyFilter 커스텀 리소스를 사용하면 Istio가 기본으로 구성하는 필터 체인에 개발자가 직접 필터를 추가하거나 수정할 수도 있다.

## xDS — 재시작 없는 동적 설정의 비밀

Envoy의 가장 강력한 특징 중 하나가 xDS(x Discovery Service) API다. 이것이 왜 중요할까?

전통적인 프록시를 생각해보자. Nginx에서 업스트림 서버를 추가하려면 설정 파일을 수정하고 `nginx -s reload`를 실행해야 한다. 서비스 인스턴스가 수시로 생기고 사라지는 Kubernetes 환경에서 이런 방식은 번거롭다.

Envoy는 다른 접근을 취한다. 외부의 관리 서버(Management Server)로부터 gRPC 스트리밍을 통해 설정을 실시간으로 받아온다. 이 관리 서버가 Istio에서는 istiod가 된다. Envoy가 설정을 받아오는 API를 통칭해서 xDS라고 부르며, 앞서 살펴본 네 가지 구성요소 각각에 대응하는 디스커버리 서비스가 있다.

| xDS API | 풀네임 | 제공하는 설정 |
|---------|--------|-------------|
| LDS | Listener Discovery Service | Listener 설정 — 어떤 포트에서 어떤 필터 체인으로 수신할지 |
| RDS | Route Discovery Service | 라우팅 규칙 — 어떤 요청을 어떤 Cluster로 보낼지 |
| CDS | Cluster Discovery Service | Cluster 정의 — 목적지 그룹의 로드밸런싱, 헬스체크 정책 |
| EDS | Endpoint Discovery Service | Endpoint 목록 — 각 Cluster에 속한 실제 인스턴스 주소 |

이 구조가 왜 강력할까? Kubernetes에서 새 Pod가 뜨면, istiod가 이를 감지하고 EDS를 통해 모든 사이드카 Envoy에 새 Endpoint를 알려준다. Pod가 죽으면 해당 Endpoint를 제거한다. VirtualService를 수정하면 istiod가 RDS를 통해 라우팅 규칙을 갱신한다. 이 모든 것이 Envoy를 재시작하지 않고, 심지어 기존 연결을 끊지 않고도 이루어진다.

3장에서 istiod가 Kubernetes CRD를 어떻게 xDS 설정으로 변환해서 배포하는지 더 자세히 살펴보자. 지금은 "Envoy는 외부 서버로부터 설정을 실시간으로 받아와 적용할 수 있다"는 점만 기억해두자.

## 실습 — Envoy를 로컬에서 직접 실행해보기

개념만 읽어서는 감이 잘 안 온다. Envoy를 직접 실행하고 설정 파일을 읽어보자.

가장 간단한 Envoy 정적 설정 파일을 살펴보자. 이 설정은 10000번 포트에서 HTTP 요청을 받아, 모든 요청을 `httpbin.org`로 프록시한다.

```yaml
static_resources:
  listeners:
  - name: listener_0
    address:
      socket_address:
        address: 0.0.0.0
        port_value: 10000
    filter_chains:
    - filters:
      - name: envoy.filters.network.http_connection_manager
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
          stat_prefix: ingress_http
          route_config:
            name: local_route
            virtual_hosts:
            - name: local_service
              domains: ["*"]
              routes:
              - match:
                  prefix: "/"
                route:
                  cluster: httpbin_cluster
          http_filters:
          - name: envoy.filters.http.router
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
  clusters:
  - name: httpbin_cluster
    connect_timeout: 5s
    type: STRICT_DNS
    load_assignment:
      cluster_name: httpbin_cluster
      endpoints:
      - lb_endpoints:
        - endpoint:
            address:
              socket_address:
                address: httpbin.org
                port_value: 80
```

설정이 길어 보이지만, 앞서 배운 구조를 떠올리면 읽을 수 있다. 하나씩 짚어보자.

1. **Listener**: `0.0.0.0:10000`에서 수신한다
2. **Filter Chain**: `HttpConnectionManager` 네트워크 필터가 HTTP 요청을 파싱한다
3. **Route**: 모든 경로(`/`)를 `httpbin_cluster`로 보낸다
4. **HTTP Filter**: `router` 필터가 실제로 요청을 업스트림으로 전달한다
5. **Cluster**: `httpbin_cluster`는 `httpbin.org:80`을 가리킨다

Docker가 설치되어 있다면 이 설정을 `envoy.yaml`로 저장하고 실행해볼 수 있다.

```bash
docker run --rm -p 10000:10000 \
  -v $(pwd)/envoy.yaml:/etc/envoy/envoy.yaml \
  envoyproxy/envoy:v1.31-latest
```

그리고 다른 터미널에서 요청을 보내보자.

```bash
curl -s http://localhost:10000/headers | head -20
```

응답이 온다면, 요청이 로컬의 Envoy를 거쳐 httpbin.org까지 다녀온 것이다. 이것이 Envoy가 하는 일의 가장 기본적인 형태다.

이 정적 설정에서 `route_config`를 빼고 RDS로 대체하면, `clusters`를 빼고 CDS로 대체하면 — 그것이 바로 Istio 사이드카의 Envoy가 동작하는 방식이다. 정적 설정 대신 istiod라는 관리 서버에서 설정을 받아오는 것이다.

실제 Istio 환경에서 사이드카의 Envoy 설정이 궁금하다면, 이런 명령으로 확인할 수 있다.

```bash
istioctl proxy-config listeners <pod-name>
istioctl proxy-config routes <pod-name>
istioctl proxy-config clusters <pod-name>
istioctl proxy-config endpoints <pod-name>
```

각 명령이 LDS, RDS, CDS, EDS에 대응한다는 것을 눈치챘을 것이다. 이 명령들은 7장의 트러블슈팅에서 빈번하게 사용하니 기억해두자.

## Envoy가 지원하는 프로토콜들

Envoy는 HTTP/1.1과 HTTP/2만 다루는 게 아니다. TCP, UDP는 물론이고 gRPC(HTTP/2 기반), TLS, 그리고 Redis, MongoDB, PostgreSQL 같은 애플리케이션 프로토콜 수준의 필터도 제공한다.

이 중에서 백엔드 개발자가 특히 주목할 것은 gRPC 지원이다. Kubernetes의 기본 서비스 로드밸런싱은 L4 수준이라, HTTP/2 기반인 gRPC와 잘 맞지 않는다. 하나의 TCP 연결 위에 여러 요청이 멀티플렉싱되는 HTTP/2 특성상, L4 로드밸런서는 첫 번째 연결된 Pod에 모든 요청이 몰리는 현상이 발생한다. Envoy는 L7 수준에서 gRPC 요청을 개별적으로 로드밸런싱할 수 있어 이 문제를 깔끔하게 해결한다. 실제로 Mercari도 이 문제를 Istio(Envoy) 도입으로 해결했다.

## 마무리

지금까지 Envoy의 핵심 구조를 살펴봤다. Listener가 트래픽을 받고, 필터 체인이 처리하고, Route가 목적지를 결정하고, Cluster와 Endpoint로 실제 인스턴스에 전달한다. 그리고 xDS API가 이 모든 설정을 실시간으로 갱신한다.

이 흐름을 잘 기억해두자. Envoy의 내부 구조는 앞으로 이 책의 거의 모든 장에서 반복적으로 참조하게 된다. 트래픽 관리, 보안, 관측, 트러블슈팅 — 모두 결국 Envoy의 설정과 동작으로 귀결되기 때문이다.

다음 장에서는 시야를 넓혀서, istiod가 이 Envoy 사이드카들을 어떻게 관리하고 조율하는지 — Istio의 전체 아키텍처를 조감해보자.
