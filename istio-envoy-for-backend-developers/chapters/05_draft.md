# 5장. mTLS와 보안 — 제로 트러스트를 코드 한 줄 없이

당신의 Kubernetes 클러스터 안에서 서비스 A가 서비스 B를 호출한다고 해보자. 같은 클러스터 안이니까 안전할까? "내부 네트워크니까 괜찮겠지"라는 생각, 솔직히 한 번쯤 해봤을 것이다. 하지만 클러스터 내부에서도 트래픽을 가로챌 수 있고, 악의적인 Pod가 다른 서비스를 사칭할 수 있다. 컨테이너 하나가 뚫리면 내부 통신은 무방비 상태가 된다.

제로 트러스트(Zero Trust)의 핵심은 간단하다. "어디에서 온 요청이든 신뢰하지 않는다." 내부 네트워크라고 해서 예외는 없다. 모든 통신을 암호화하고, 모든 요청의 신원을 확인한다.

그런데 이걸 서비스마다 직접 구현한다면? TLS 인증서를 발급하고, 로테이션하고, 검증 로직을 넣고, 만료되기 전에 갱신하는 코드를 모든 서비스에 심어야 한다. 생각만 해도 끔찍한 일이다.

Istio의 mTLS는 이 모든 것을 애플리케이션 코드 변경 없이 처리한다. 어떻게 가능한지, 그리고 "코드 한 줄 없이"라는 약속에 어떤 함정이 숨어 있는지 함께 살펴보자.

## mTLS 동작 원리 — 인증서의 일생

mTLS에서 m은 mutual, 즉 "상호"를 뜻한다. 일반 TLS에서는 클라이언트가 서버의 신원만 확인하지만, mTLS에서는 서버도 클라이언트의 신원을 확인한다. 양쪽 모두 인증서를 제시하고, 양쪽 모두 상대방의 인증서를 검증한다.

Istio에서 이 과정이 어떻게 자동화되는지 단계별로 따라가보자.

### 1단계: 인증서 발급

서비스가 배포되면 해당 Pod의 사이드카(Envoy)가 istiod에게 인증서를 요청한다. 정확히는 Envoy 안에 내장된 SDS(Secret Discovery Service) 에이전트가 CSR(Certificate Signing Request)을 생성하고, istiod의 CA(Certificate Authority)에게 서명을 요청한다.

istiod는 이 요청을 검증한 뒤 SPIFFE 형식의 인증서를 발급한다. SPIFFE ID는 이렇게 생겼다.

```
spiffe://cluster.local/ns/default/sa/reviews
```

네임스페이스와 서비스 어카운트를 조합한 이 ID가 서비스의 "신분증"이 된다. 같은 서비스 어카운트를 사용하는 Pod들은 같은 ID를 갖는다.

### 2단계: 인증서 로테이션

발급된 인증서는 영원히 유효하지 않다. 기본적으로 24시간마다 자동 갱신된다. 인증서가 만료되기 전에 Envoy가 새 인증서를 요청하고, 기존 연결에 영향 없이 교체가 이루어진다. 이 모든 과정이 앱 코드와 무관하게, Envoy 사이드카 안에서 자동으로 돌아간다.

### 3단계: 상호 인증

서비스 A가 서비스 B를 호출하면 이런 일이 벌어진다.

1. A의 Envoy가 B의 Envoy에게 TLS 핸드셰이크를 시작한다
2. B의 Envoy가 자신의 인증서를 A에게 보낸다
3. A의 Envoy가 B의 인증서를 검증한다 (istiod CA가 서명한 것인지 확인)
4. A의 Envoy도 자신의 인증서를 B에게 보낸다
5. B의 Envoy가 A의 인증서를 검증한다
6. 양쪽 검증이 끝나면 암호화된 채널이 열린다

애플리케이션은 이 과정을 전혀 모른다. A의 앱 코드는 평문 HTTP로 요청을 보내고, Envoy가 이를 가로채 mTLS로 감싼 뒤 전송한다. B 쪽에서도 Envoy가 mTLS를 풀고 평문 HTTP로 앱에 전달한다.

이것이 "코드 한 줄 없이"의 실체다. 정확히 말하면, 인증서 관리와 TLS 핸드셰이크를 사이드카가 대신 처리하는 것이다.

## PeerAuthentication — mTLS 정책의 세 가지 얼굴

mTLS를 어떤 범위에, 어떤 수준으로 적용할지 결정하는 것이 PeerAuthentication이다. 세 가지 모드가 있다.

### PERMISSIVE — 유연한 시작

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: PERMISSIVE
```

PERMISSIVE 모드는 mTLS와 평문 트래픽을 모두 허용한다. Istio를 처음 도입할 때 가장 안전한 선택이다. 왜 그럴까? 메시에 아직 편입되지 않은 서비스(사이드카가 없는 서비스)가 있을 수 있기 때문이다. PERMISSIVE로 시작하면 사이드카가 있는 서비스끼리는 자동으로 mTLS를 쓰고, 사이드카가 없는 서비스와의 통신은 평문으로 허용한다.

### STRICT — 타협 없는 보안

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

STRICT 모드는 반드시 mTLS를 사용해야 한다. 평문 트래픽은 거부된다. 보안 요건이 엄격한 환경에서는 이 모드가 목표다. 하지만 한 번에 STRICT로 전환하면 사이드카가 없는 서비스와의 통신이 모두 끊긴다. 이 실수로 인한 장애가 실제로 빈번하게 보고된다.

### DISABLE — mTLS 끄기

특정 워크로드에 대해 mTLS를 명시적으로 끌 수 있다. 레거시 시스템이나 외부 서비스와 통신해야 할 때 사용하지만, 가능하면 쓰지 않는 편이 낫다.

### 우선순위 체계 — 어떤 정책이 이길까?

PeerAuthentication은 세 가지 수준에서 정의할 수 있다.

1. **메시 수준** — `istio-system` 네임스페이스에 정의, 전체 메시에 적용
2. **네임스페이스 수준** — 특정 네임스페이스에 정의, 해당 네임스페이스 내에 적용
3. **워크로드 수준** — `selector`로 특정 Pod에 적용

우선순위는 워크로드 > 네임스페이스 > 메시 순이다. 가장 구체적인 정책이 이긴다.

```yaml
# 메시 수준: PERMISSIVE
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: PERMISSIVE
---
# 워크로드 수준: payment 서비스만 STRICT
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: payment-strict
  namespace: payment
spec:
  selector:
    matchLabels:
      app: payment
  mtls:
    mode: STRICT
```

이 조합에서 payment 서비스는 STRICT, 나머지는 PERMISSIVE로 동작한다. 민감한 서비스부터 STRICT를 적용하고 점진적으로 확대하는 전략이 현실적이다.

그런데 여기서 난감한 상황이 생길 수 있다. 메시 수준은 PERMISSIVE인데 특정 네임스페이스는 STRICT, 그 안의 특정 워크로드는 DISABLE — 이렇게 겹겹이 쌓이면 실제로 어떤 모드가 적용되는지 추적하기가 정말 어렵다. `istioctl analyze` 명령을 습관적으로 실행하자. 정책 충돌을 미리 감지해준다.

## AuthorizationPolicy — 누가 무엇을 할 수 있는가

mTLS가 "통신하는 양쪽이 서로 누구인지 확인"하는 것이라면, AuthorizationPolicy는 "확인된 상대에게 어떤 요청을 허용할 것인가"를 결정한다. 인증(authentication)과 인가(authorization)의 차이다.

### deny-by-default 전략

보안의 기본 원칙은 "기본적으로 모두 거부하고, 필요한 것만 허용"이다. Istio에서 이를 구현하는 방법은 간단하다.

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: my-namespace
spec:
  {}
```

`spec`에 아무 규칙도 없는 AuthorizationPolicy를 만들면, 해당 네임스페이스의 모든 트래픽이 거부된다. 여기서부터 필요한 경로만 하나씩 열어가는 것이다.

### allow 패턴

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-reviews
  namespace: default
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/productpage"]
    to:
    - operation:
        methods: ["GET"]
        paths: ["/api/reviews/*"]
```

이 정책은 `productpage` 서비스 어카운트에서 온 GET 요청만, `/api/reviews/*` 경로에 한해 `reviews` 서비스에 접근할 수 있도록 허용한다. `principals`에 들어가는 값은 mTLS 인증서의 SPIFFE ID다. mTLS가 활성화되어 있어야 이 정보가 확인 가능하다는 점을 잊지 말자.

### deny 패턴

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: deny-external
  namespace: default
spec:
  selector:
    matchLabels:
      app: internal-api
  action: DENY
  rules:
  - from:
    - source:
        notNamespaces: ["default", "backend"]
```

이 정책은 `default`와 `backend` 네임스페이스가 아닌 곳에서 오는 요청을 거부한다. DENY 정책은 ALLOW보다 우선순위가 높다. 즉, 어떤 ALLOW 규칙이 있더라도 DENY 조건에 해당하면 거부된다.

### JWT 기반 end-user 인가

서비스 간 인가를 넘어, 최종 사용자의 JWT 토큰을 기반으로 인가 결정을 내릴 수도 있다.

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: require-jwt
  namespace: default
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
  - from:
    - source:
        requestPrincipals: ["https://accounts.google.com/*"]
    when:
    - key: request.auth.claims[role]
      values: ["admin"]
```

`requestPrincipals`는 JWT의 issuer와 subject를 조합한 값이다. `when` 조건으로 JWT 클레임의 특정 필드 값을 확인할 수 있다. 이 예시에서는 Google 계정으로 인증되고 role이 admin인 사용자만 접근을 허용한다.

하지만 JWT 기반 인가를 쓰려면 먼저 RequestAuthentication으로 JWT 검증 규칙을 정의해야 한다.

```yaml
apiVersion: security.istio.io/v1beta1
kind: RequestAuthentication
metadata:
  name: jwt-auth
  namespace: default
spec:
  selector:
    matchLabels:
      app: reviews
  jwtRules:
  - issuer: "https://accounts.google.com"
    jwksUri: "https://www.googleapis.com/oauth2/v3/certs"
```

RequestAuthentication이 "이 JWT가 유효한가?"를 검증하고, AuthorizationPolicy가 "유효한 JWT를 가진 이 사용자에게 접근을 허용할 것인가?"를 결정한다. 두 리소스를 함께 써야 완전한 end-user 인가가 구현된다.

### 네임스페이스 격리

마이크로서비스 환경에서 네임스페이스를 팀이나 도메인 단위로 나누는 경우가 많다. AuthorizationPolicy로 네임스페이스 간 통신을 격리하면, 한 팀의 서비스가 다른 팀의 내부 API에 접근하는 것을 방지할 수 있다.

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: namespace-isolation
  namespace: payment
spec:
  action: ALLOW
  rules:
  - from:
    - source:
        namespaces: ["payment", "order"]
```

payment 네임스페이스의 서비스에는 payment과 order 네임스페이스에서만 접근할 수 있다. 다른 네임스페이스의 요청은 모두 거부된다. 이런 격리 정책을 네임스페이스마다 적용하면 마이크로서비스 간의 경계가 명확해진다.

## 성능 트레이드오프 — mTLS의 비용

보안에는 대가가 있다. mTLS를 활성화하면 모든 요청에 TLS 핸드셰이크와 암호화/복호화 과정이 추가된다. 실제로 얼마나 느려질까?

연구에 따르면, 3200 RPS 기준에서 mTLS 적용 시 레이턴시 증가는 구현체마다 크게 다르다.

| 구현체 | mTLS 레이턴시 오버헤드 |
|--------|----------------------|
| Istio (사이드카) | 약 166% 증가 |
| Istio Ambient (ztunnel) | 약 8% 증가 |
| Linkerd | 약 33% 증가 |
| Cilium | 약 99% 증가 |

Istio 사이드카 모드의 166%라는 수치가 눈에 띈다. 하지만 이 수치를 곧이곧대로 받아들이기 전에 한 가지 짚고 넘어가자. 이 오버헤드의 대부분은 mTLS 암호화 자체가 아니라, Envoy 사이드카가 수행하는 HTTP 파싱, 헤더 처리, 메트릭 수집 등의 부가 기능에서 비롯된다. Ambient 모드의 ztunnel이 8%에 그치는 이유가 여기에 있다 — ztunnel은 L4 수준에서만 동작하며 HTTP 파싱을 하지 않기 때문이다.

그렇다면 성능이 중요한 서비스에서는 mTLS를 포기해야 할까? 꼭 그렇지는 않다. 몇 가지 전략이 있다.

- P99 레이턴시가 수 밀리초 이내여야 하는 초고성능 경로에만 선택적으로 PERMISSIVE를 적용하고, 나머지는 STRICT를 유지한다
- 8장에서 다룰 Ambient 모드를 검토한다 — mTLS 오버헤드가 극적으로 줄어든다
- 커넥션 재사용을 극대화한다 — TLS 핸드셰이크는 연결 수립 시에만 발생하므로, 커넥션 풀을 적절히 설정하면 핸드셰이크 비용을 분산할 수 있다

## 실전 함정 — 이론과 현실 사이

### 이중 암호화의 덫

애플리케이션이 이미 HTTPS로 통신하고 있는 상태에서 Istio mTLS를 적용하면 어떻게 될까? 앱이 TLS로 암호화한 트래픽을 Envoy가 한 번 더 mTLS로 감싼다. 이중 암호화다.

보안 관점에서는 문제가 없지만, 성능 관점에서는 불필요한 오버헤드다. 암호화를 두 번 하고, 복호화도 두 번 한다. 레이턴시와 CPU 사용량이 쓸데없이 증가한다.

해결 방법은 앱의 TLS를 걷어내는 것이다. Istio가 mTLS를 처리하므로, 앱은 평문 HTTP로 통신하면 된다. 하지만 "앱에서 HTTPS를 걷어내라"는 말이 실무에서 얼마나 난감한지는 경험해본 사람만 안다. 레거시 앱이나 외부 라이브러리가 HTTPS를 강제하는 경우, 간단히 해결되지 않는다. 이럴 때는 이중 암호화의 성능 비용을 감수하거나, 해당 서비스에 대해 Istio mTLS를 DISABLE로 설정하는 선택을 해야 한다.

### 커스텀 CA의 보안 이슈

Istio는 기본적으로 istiod 내장 CA를 사용하지만, 기업 환경에서는 자체 CA를 연동하는 경우가 많다. 이때 커스텀 CA의 루트 인증서를 Kubernetes Secret으로 `istio-system` 네임스페이스에 저장한다.

여기서 문제가 있다. `istio-system` 네임스페이스에 접근 권한이 있는 사람은 이 Secret을 읽을 수 있고, 루트 인증서에 접근할 수 있다는 뜻이다. 이는 전체 메시의 신뢰 체인을 위협할 수 있다.

실전 교훈에서도 이 문제가 지적된다 — istio-system 네임스페이스에 대한 접근 제어를 반드시 강화해야 한다. RBAC으로 Secret 읽기 권한을 최소화하고, 가능하면 외부 KMS(Key Management Service)와 연동하자.

### istiod CA — 단일 장애점

보안 연구에서 흥미롭고도 찜찜한 사실이 밝혀졌다. istiod의 CA가 단일 장애점(single point of trust)이라는 것이다. 만약 istiod가 탈취되면, 공격자는 메시 내 모든 서비스의 인증서를 무단으로 발급할 수 있다. 이는 메시 내부의 어떤 서비스든 사칭할 수 있다는 뜻이다.

이 위험을 줄이려면 어떻게 해야 할까?

- istiod Pod의 보안을 강화한다 — PodSecurityPolicy, NetworkPolicy, 최소 권한 원칙
- istiod를 별도의 격리된 노드에 배치한다
- 인증서 유효 기간을 짧게 유지하여, 탈취되더라도 피해 범위를 줄인다
- 가능하면 외부 CA를 사용하여 istiod와 CA를 분리한다

완벽한 보안은 없다. 하지만 어디가 취약한지 아는 것과 모르는 것은 천지 차이다.

## 마무리

Istio의 보안은 세 개의 층으로 이루어진다. mTLS가 통신을 암호화하고, PeerAuthentication이 암호화 정책을 관리하며, AuthorizationPolicy가 접근 제어를 담당한다. 이 세 층을 잘 조합하면 코드 변경 없이 제로 트러스트에 가까운 보안 체계를 갖출 수 있다.

하지만 잊지 말자 — "코드 한 줄 없이"라는 약속은 인증서 관리에 해당하는 것이지, 보안 정책 설계까지 자동화해주는 것은 아니다. deny-by-default 전략을 세우고, 네임스페이스를 격리하고, 성능 트레이드오프를 저울질하는 것은 여전히 사람의 몫이다.

다음 장에서는 서비스 메시의 세 번째 핵심 축인 관측 가능성을 다룬다. Istio가 "자동으로" 메트릭과 트레이스를 수집한다고 하는데, 그 "자동"이라는 말을 얼마나 믿어도 되는지 함께 확인해보자.
