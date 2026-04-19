# 4장. 트래픽 관리 — 배포 전략부터 장애 격리까지

금요일 오후 5시, 새 버전 배포를 앞두고 있다고 상상해보자. 기능은 테스트를 통과했고, 코드 리뷰도 끝났다. 그런데 마음 한쪽이 찜찜하다. "혹시 프로덕션에서 터지면?" 그래서 전체 트래픽의 5%만 새 버전으로 보내보기로 한다. 문제가 생기면 즉시 0%로 되돌리면 된다. 코드 한 줄 고치지 않고, YAML 파일 하나를 수정하는 것만으로.

이것이 Istio 트래픽 관리의 핵심이다. 애플리케이션 코드에 라우팅 로직을 심는 대신, 인프라 레이어에서 트래픽의 흐름을 제어한다. 카나리 배포, 서킷 브레이커, 재시도 정책, 타임아웃 — 이 모든 것을 선언적 설정으로 다룰 수 있다.

함께 살펴보자.

## VirtualService — 트래픽의 교통 신호

VirtualService는 "이 요청을 어디로 보낼 것인가"를 결정하는 리소스다. 2장에서 살펴본 Envoy의 Route 설정을 떠올려보자. VirtualService는 그 Route 설정을 사람이 읽을 수 있는 수준으로 추상화한 것이다.

가장 기본적인 형태부터 보자.

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews-route
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 90
    - destination:
        host: reviews
        subset: v2
      weight: 10
```

이 설정은 `reviews` 서비스로 향하는 트래픽의 90%를 v1으로, 10%를 v2로 보낸다. 배포 자신감이 생기면 비율을 50:50, 그리고 0:100으로 바꾸면 된다. 이것이 가중치 기반 라우팅이다.

그런데 단순히 비율만으로는 부족할 때가 있다. 내부 QA 팀이 새 버전을 먼저 확인하고 싶다면 어떻게 할까? 헤더 기반 매칭이 답이다.

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews-route
spec:
  hosts:
  - reviews
  http:
  - match:
    - headers:
        x-canary-user:
          exact: "true"
    route:
    - destination:
        host: reviews
        subset: v2
  - route:
    - destination:
        host: reviews
        subset: v1
```

`x-canary-user: true` 헤더를 가진 요청만 v2로 보내고, 나머지는 모두 v1으로 간다. QA 팀은 브라우저 확장 프로그램으로 헤더를 추가하면 되고, 일반 사용자는 아무것도 모른 채 기존 버전을 계속 사용한다.

경로 기반 매칭도 가능하다. `/api/v2/`로 시작하는 요청만 새 버전으로 보내거나, 특정 쿼리 파라미터가 있는 요청만 분기시킬 수 있다. 여기서 한 가지 기억해두자 — match 조건은 위에서 아래로 평가되며, 먼저 매칭되는 규칙이 적용된다. 순서가 중요하다.

### 매칭 규칙의 함정

match 조건을 여러 개 조합할 때 흔히 빠지는 실수가 있다. 같은 `match` 블록 안에 여러 조건을 넣으면 AND 연산이고, 별도의 `match` 항목으로 분리하면 OR 연산이다.

```yaml
# AND: 헤더도 맞고, 경로도 맞아야 한다
- match:
  - headers:
      x-canary-user:
        exact: "true"
    uri:
      prefix: "/api/v2"
```

```yaml
# OR: 헤더가 맞거나, 경로가 맞으면 된다
- match:
  - headers:
      x-canary-user:
        exact: "true"
  - uri:
      prefix: "/api/v2"
```

이 차이를 모르면 의도와 전혀 다른 라우팅이 되는데, 디버깅하기가 정말 난감하다. 트래픽이 엉뚱한 곳으로 흘러가는데 YAML을 아무리 들여다봐도 뭐가 잘못인지 안 보이는 경험, 한 번쯤 해봤을 것이다.

## DestinationRule — 라우팅 이후의 정책

VirtualService가 "어디로 보낼까"를 결정한다면, DestinationRule은 "어떻게 보낼까"를 결정한다. 로드밸런싱 알고리즘, 커넥션 풀 크기, 서킷 브레이커 — 이 모든 것이 DestinationRule의 영역이다.

먼저 서브셋을 정의하는 기본 형태를 보자.

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: reviews-destination
spec:
  host: reviews
  trafficPolicy:
    loadBalancer:
      simple: ROUND_ROBIN
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
    trafficPolicy:
      loadBalancer:
        simple: LEAST_REQUEST
```

서브셋은 Kubernetes의 레이블 셀렉터로 Pod 그룹을 나눈다. VirtualService에서 `subset: v1`이라고 쓸 때, 이 DestinationRule에서 정의한 서브셋을 참조하는 것이다. 두 리소스는 항상 짝을 이루어 동작한다는 점을 잊지 말자.

### 로드밸런싱 알고리즘

Istio가 제공하는 로드밸런싱 알고리즘은 네 가지다.

| 알고리즘 | 동작 | 적합한 상황 |
|---------|------|------------|
| ROUND_ROBIN | 순서대로 돌아가며 분배 | 인스턴스 사양이 균일할 때 |
| LEAST_REQUEST | 활성 요청이 가장 적은 인스턴스로 | 처리 시간이 불균일한 워크로드 |
| RANDOM | 무작위 선택 | 대규모 인스턴스 풀에서 간단히 분배 |
| PASSTHROUGH | 로드밸런싱 없이 원래 목적지로 | 외부 서비스 연결 시 |

대부분의 상황에서 ROUND_ROBIN이 무난하다. 하지만 gRPC처럼 하나의 커넥션을 오래 유지하는 프로토콜에서는 LEAST_REQUEST가 훨씬 나은 선택이다. 왜 그럴까? HTTP/2 기반의 gRPC는 단일 TCP 연결 위에 여러 스트림을 다중화한다. ROUND_ROBIN은 새 커넥션을 만들 때만 분배 결정을 내리기 때문에, 한번 연결이 맺어지면 트래픽이 한쪽으로 쏠릴 수 있다. 3장에서 소개한 Mercari가 정확히 이 문제를 겪었다.

### 커넥션 풀 설정

커넥션 풀은 업스트림 서비스로의 연결 수를 제한한다. 설정하지 않으면 Envoy가 무제한으로 커넥션을 열 수 있는데, 이는 업스트림 서비스를 압도하는 결과를 낳을 수 있다.

```yaml
trafficPolicy:
  connectionPool:
    tcp:
      maxConnections: 100
      connectTimeout: 30ms
    http:
      h2UpgradePolicy: DEFAULT
      http1MaxPendingRequests: 100
      http2MaxRequests: 1000
      maxRequestsPerConnection: 10
      maxRetries: 3
```

`maxConnections`는 TCP 연결의 최대 수, `http1MaxPendingRequests`는 대기 중인 HTTP/1.1 요청의 최대 수를 의미한다. 이 한계를 넘으면 Envoy는 추가 요청을 거부하는데 — 맞다, 바로 그 503 에러가 발생한다. 커넥션 풀 설정이 너무 빡빡하면 정상 트래픽도 503으로 튕겨나가고, 너무 느슨하면 업스트림을 과부하로 몰아갈 수 있다. 이 균형을 잡는 것이 번거롭지만, 프로덕션 안정성을 위해 반드시 거쳐야 하는 과정이다.

## 서킷 브레이커 — 장애의 도미노를 끊다

마이크로서비스 환경에서 가장 아찔한 순간은 하나의 서비스 장애가 전체 시스템으로 퍼져나갈 때다. 서비스 A가 서비스 B를 호출하는데 B가 응답하지 않는다고 해보자. A는 타임아웃까지 기다리면서 자원을 붙들고 있고, 그 사이 A에 들어온 다른 요청들도 처리를 못 한다. A를 호출하는 서비스 C도 같은 상황에 빠지고, 결국 시스템 전체가 멈춘다.

서킷 브레이커는 이 도미노를 끊는 장치다. "이 서비스가 계속 실패하면, 더 이상 요청을 보내지 말고 바로 에러를 돌려주자"는 것이다. 연구에 따르면 적절히 구성된 서킷 브레이커는 장애 전파를 약 60%까지 줄일 수 있다.

Istio에서는 DestinationRule의 `outlierDetection`으로 서킷 브레이커를 설정한다.

```yaml
trafficPolicy:
  outlierDetection:
    consecutive5xxErrors: 3
    interval: 10s
    baseEjectionTime: 30s
    maxEjectionPercent: 50
```

이 설정의 의미를 하나씩 짚어보자.

- `consecutive5xxErrors: 3` — 연속 3번 5xx 에러가 발생하면 해당 인스턴스를 제외한다
- `interval: 10s` — 10초마다 에러 상태를 검사한다
- `baseEjectionTime: 30s` — 제외된 인스턴스는 최소 30초간 트래픽을 받지 않는다
- `maxEjectionPercent: 50` — 전체 인스턴스의 50%까지만 제외할 수 있다

마지막 항목이 중요하다. 왜 100%가 아닐까? 모든 인스턴스를 제외하면 서비스를 아예 사용할 수 없게 되기 때문이다. 절반이 살아 있으면 비록 느리더라도 서비스는 계속 동작한다. 이 수치는 서비스의 특성에 따라 조정하는 것이 좋다. 인스턴스가 2개뿐이라면 50%는 1개만 남긴다는 뜻이니, 더 신중하게 설정할 필요가 있다.

### 서킷 브레이커와 커넥션 풀의 관계

여기서 한 가지 의문이 생긴다. 커넥션 풀의 `maxConnections`을 초과하는 요청도 서킷 브레이커가 처리하는 걸까? 그렇다. 정확히 말하면, Envoy의 서킷 브레이킹은 두 가지 메커니즘이 함께 동작한다.

1. **커넥션 풀 제한** — `connectionPool`에서 정의한 한계를 넘으면 즉시 요청을 거부
2. **이상치 탐지** — `outlierDetection`에서 정의한 조건에 따라 불량 인스턴스를 풀에서 제외

두 가지를 함께 쓰는 것이 바람직하다. 커넥션 풀은 전체 트래픽 양을 조절하고, 이상치 탐지는 특정 불량 인스턴스를 격리한다. 하나만 쓰면 방어에 빈틈이 생긴다.

## 재시도 전략 — 실패한 요청에 두 번째 기회를

네트워크는 본질적으로 불안정하다. 일시적인 네트워크 지터, 업스트림 서비스의 순간적인 과부하, Pod가 재시작되는 짧은 순간 — 이런 일시적 장애는 한 번 더 시도하면 성공하는 경우가 많다.

VirtualService에서 재시도 정책을 설정할 수 있다.

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews-route
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
    retries:
      attempts: 3
      perTryTimeout: 2s
      retryOn: 5xx,reset,connect-failure,retriable-4xx
```

`attempts: 3`은 최초 시도 포함 총 3회 시도한다는 뜻이다. `perTryTimeout: 2s`는 각 시도마다 2초의 타임아웃을 둔다. `retryOn`은 어떤 조건에서 재시도할지 정하는데, 여기서 주의가 필요하다.

모든 에러에 대해 재시도하면 좋을까? 전혀 그렇지 않다. POST 요청처럼 멱등성이 보장되지 않는 호출을 무분별하게 재시도하면 데이터가 중복 생성될 수 있다. `retryOn` 조건을 신중하게 선택하자. `connect-failure`(연결 자체가 실패)나 `reset`(연결이 끊김)은 비교적 안전하게 재시도할 수 있지만, `5xx` 전체를 재시도 대상으로 잡으면 이미 과부하 상태인 서버에 부하를 더 가중시킬 수 있다.

### 재시도와 서킷 브레이커의 연계

재시도와 서킷 브레이커를 함께 쓸 때 미묘한 상호작용이 있다. 서킷 브레이커가 특정 인스턴스를 제외한 상태에서 재시도가 발생하면, Envoy는 나머지 건강한 인스턴스로 재시도를 보낸다. 이 조합이 잘 동작하면 일시적 장애에 대한 복원력이 크게 높아진다.

하지만 함정도 있다. 재시도 횟수가 많고 서킷 브레이커의 `maxEjectionPercent`가 높으면, 소수의 건강한 인스턴스에 재시도 트래픽이 몰려 그마저도 과부하에 빠질 수 있다. 재시도 횟수는 2~3회가 적당하고, 커넥션 풀의 `maxRetries` 설정과도 조화를 이루어야 한다.

## 타임아웃 계층 — 시간 제한의 겹겹이

타임아웃 설정에서 가장 난감한 부분은 여러 계층의 타임아웃이 겹친다는 것이다. route-level 타임아웃과 retry-level 타임아웃이 어떻게 상호작용하는지 정확히 이해하지 못하면, 의도와 전혀 다르게 동작하는 상황을 마주하게 된다.

```yaml
http:
- route:
  - destination:
      host: reviews
      subset: v1
  timeout: 10s
  retries:
    attempts: 3
    perTryTimeout: 5s
```

이 설정에서 실제로 요청이 얼마나 걸릴 수 있을까? 단순히 계산하면 `perTryTimeout(5s) × attempts(3) = 15s`이지만, `timeout: 10s`가 전체를 감싸고 있다. 그래서 실제 최대 대기 시간은 10초다. 세 번째 재시도가 진행 중이더라도 전체 10초가 지나면 Envoy가 요청을 끊어버린다.

이 관계를 정리하면 이렇다.

| 설정 | 역할 | 범위 |
|-----|------|------|
| `timeout` | 전체 요청의 최대 대기 시간 | 모든 재시도를 포함한 총 시간 |
| `perTryTimeout` | 개별 시도의 최대 대기 시간 | 한 번의 시도에 적용 |

따라서 `timeout`은 반드시 `perTryTimeout × attempts`보다 작거나 같아야 의미가 있다. 만약 `timeout`이 더 크면, 사실상 전체 타임아웃이 작동하지 않는 것과 같다.

그렇다면 적절한 타임아웃 값은 얼마일까? 정답은 없지만, 몇 가지 원칙은 있다.

- `perTryTimeout`은 서비스의 P99 응답 시간보다 약간 크게 잡는다
- `timeout`은 사용자가 체감하는 최대 허용 대기 시간을 기준으로 잡는다
- 다운스트림(호출하는 쪽)의 타임아웃이 업스트림(호출받는 쪽)의 타임아웃보다 크게 설정되어야 한다. 그렇지 않으면 다운스트림이 먼저 타임아웃을 내고, 업스트림의 정상 응답이 허공에 버려진다

이 마지막 원칙을 어기면 장애가 전파되는 방향이 거꾸로 되어 디버깅이 매우 어렵다. 연구에 따르면 타임아웃 계층을 올바르게 설정하는 것만으로도 장애 전파를 약 60% 줄일 수 있다.

## Gateway — 외부 세계와의 접점

지금까지 다룬 VirtualService와 DestinationRule은 메시 내부 서비스 간의 트래픽을 제어한다. 그렇다면 메시 외부에서 들어오는 트래픽은 어떻게 처리할까? Gateway가 그 역할을 한다.

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: my-gateway
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: my-tls-secret
    hosts:
    - "api.example.com"
```

Gateway는 어떤 포트와 프로토콜로 어떤 호스트의 트래픽을 받을지 정의한다. 하지만 Gateway만으로는 트래픽이 어디로 가는지 알 수 없다. VirtualService와 연결해야 한다.

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-vs
spec:
  hosts:
  - "api.example.com"
  gateways:
  - my-gateway
  http:
  - match:
    - uri:
        prefix: /reviews
    route:
    - destination:
        host: reviews
        port:
          number: 8080
```

`gateways` 필드에 Gateway 이름을 지정하면, 이 VirtualService는 해당 Gateway를 통해 들어온 트래픽에만 적용된다. `gateways`를 생략하면 메시 내부 트래픽에만 적용되고, `mesh`라는 예약어를 쓰면 메시 내부를 명시적으로 지정할 수 있다.

여기서 흔히 하는 실수가 있다. Gateway에 정의한 `hosts`와 VirtualService의 `hosts`가 일치하지 않으면 트래픽이 라우팅되지 않는다. 둘 다 `api.example.com`으로 맞춰줘야 한다. 이 불일치로 인한 404 에러는 생각보다 자주 발생하는데, Envoy 로그만 봐서는 원인을 파악하기 어렵다. `istioctl analyze`를 실행하면 이런 불일치를 미리 잡아준다.

## 카나리 배포 — YAML로 구현하기

이제 실전이다. VirtualService와 DestinationRule을 조합해서 카나리 배포를 구현해보자. 카나리 배포의 핵심은 새 버전에 적은 양의 트래픽을 보내 안전성을 확인한 후 점진적으로 비율을 높이는 것이다.

먼저 Kubernetes에 두 버전의 Deployment가 있어야 한다.

```yaml
# v1 Deployment (기존 버전)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reviews-v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: reviews
      version: v1
  template:
    metadata:
      labels:
        app: reviews
        version: v1
    spec:
      containers:
      - name: reviews
        image: reviews:1.0
---
# v2 Deployment (새 버전)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reviews-v2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: reviews
      version: v2
  template:
    metadata:
      labels:
        app: reviews
        version: v2
    spec:
      containers:
      - name: reviews
        image: reviews:2.0
```

그 다음 DestinationRule로 서브셋을 정의하고, VirtualService로 트래픽을 분배한다.

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 95
    - destination:
        host: reviews
        subset: v2
      weight: 5
```

5%에서 시작해 10%, 25%, 50%, 100%로 점진적으로 올린다. 각 단계에서 메트릭을 확인하고 문제가 없으면 다음 단계로 넘어간다. 문제가 생기면? VirtualService의 weight만 수정하면 즉시 롤백된다. Deployment를 건드릴 필요가 없다.

주의할 점이 있다. Istio 없이 Kubernetes만으로도 카나리 배포를 흉내 낼 수 있다 — Deployment의 replicas 비율을 조정하는 방식으로. 하지만 이 방식은 트래픽 비율을 정밀하게 제어할 수 없고, 서브셋별 메트릭 수집도 어렵다. replicas 3:1이면 대략 75:25이지만, 5:95 같은 세밀한 비율은 불가능하다.

## 블루-그린 배포 — 한 번에 전환하기

카나리 배포가 점진적이라면, 블루-그린 배포는 "한 방에 전환"하는 전략이다. 새 버전(그린)을 완전히 준비해두고, 트래픽을 한꺼번에 전환한다.

Istio에서는 놀라울 정도로 간단하다.

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v2    # 그린으로 전환
      weight: 100
```

이전에 v1에 100%였던 것을 v2로 바꾸기만 하면 된다. 문제 발생 시 v1으로 되돌리는 것도 같은 방식이다.

블루-그린의 장점은 전환 순간이 명확하다는 것이다. 카나리처럼 두 버전이 동시에 트래픽을 받는 기간이 최소화되므로, 데이터베이스 스키마 변경 같은 호환성 문제가 적다. 단점은 문제가 생기면 100%의 사용자가 영향을 받는다는 것이다. 그래서 블루-그린을 쓸 때는 그린 환경에서 충분한 사전 테스트가 전제되어야 한다.

## 정책 조합의 함정

여기까지 왔다면 VirtualService와 DestinationRule, 재시도와 서킷 브레이커를 각각 이해했을 것이다. 하지만 실전에서는 이것들을 조합해서 쓴다. 그리고 바로 그 조합에서 예상치 못한 문제가 발생한다.

학술 연구에서 흥미로운 결과가 있다. Istio의 트래픽 관리 정책을 조합했을 때, 개별 정책에서는 나타나지 않던 성능 저하가 발생할 수 있다는 것이다. 예를 들어, 재시도 정책과 서킷 브레이커를 함께 적용했을 때 재시도로 인한 추가 부하가 서킷 브레이커를 트리거하고, 서킷 브레이커가 인스턴스를 제외하면 남은 인스턴스에 부하가 집중되어 연쇄적으로 더 많은 인스턴스가 제외되는 현상이다.

이런 상황에 대비하려면 어떻게 해야 할까?

1. **정책을 하나씩 추가한다** — 한 번에 재시도 + 서킷 브레이커 + 타임아웃을 모두 적용하지 말고, 하나씩 추가하며 메트릭 변화를 관찰하자
2. **부하 테스트에서 정책 조합을 검증한다** — 단일 정책에서 잘 동작한다고 조합에서도 잘 동작하리라 가정하지 말자
3. **보수적으로 시작한다** — 재시도 횟수는 2~3회, 서킷 브레이커의 ejection 비율은 낮게 시작해서 점진적으로 조정하자

특히 대규모 마이크로서비스 환경에서는 정책의 영향이 증폭된다. 서비스 A의 재시도가 서비스 B에 2배의 트래픽을 만들고, B의 재시도가 서비스 C에 4배의 트래픽을 만드는 "재시도 폭풍(retry storm)"은 실제 프로덕션에서 종종 발생하는 문제다.

## 전체 그림 — 리소스 간의 관계

지금까지 다룬 리소스들의 관계를 정리해보자.

```
외부 트래픽
    │
    ▼
[Gateway] ─── 어떤 호스트/포트로 받을까
    │
    ▼
[VirtualService] ─── 어디로 보낼까 (라우팅, 매칭, 재시도, 타임아웃)
    │
    ▼
[DestinationRule] ─── 어떻게 보낼까 (LB, 커넥션 풀, 서킷 브레이커, 서브셋)
    │
    ▼
[Envoy Proxy] ─── 실제 트래픽 처리
    │
    ▼
[업스트림 서비스 Pod]
```

Gateway는 메시의 입구, VirtualService는 교통 신호, DestinationRule은 도로의 규칙이다. 이 세 리소스가 맞물려 Istio의 트래픽 관리가 동작한다.

한 가지 더 기억해두자. 이 모든 설정은 결국 2장에서 배운 Envoy 설정으로 변환된다. VirtualService는 Envoy의 Route로, DestinationRule은 Cluster 설정으로, Gateway는 Listener로 변환된다. `istioctl proxy-config routes` 명령으로 실제 Envoy에 전달된 라우팅 설정을 확인할 수 있다. 설정이 의도대로 동작하지 않을 때, 이 명령은 가장 먼저 실행해봐야 할 진단 도구다.

## 마무리

트래픽 관리는 Istio를 도입하는 가장 실질적인 이유 중 하나다. 코드 변경 없이 배포 전략을 구현하고, 장애 전파를 막고, 실패한 요청에 자동으로 두 번째 기회를 줄 수 있다.

하지만 기억해두자 — 정책은 단순하게, 조합은 신중하게. 재시도와 서킷 브레이커가 서로를 증폭시키는 현상, 타임아웃 계층의 미묘한 상호작용, 매칭 규칙의 AND/OR 차이 — 이런 것들은 문서만 읽어서는 체감하기 어렵다. 스테이징 환경에서 직접 실험하며 감을 잡는 수밖에 없다.

다음 장에서는 서비스 메시의 또 다른 핵심 축인 보안을 다룬다. mTLS가 어떻게 동작하고, 코드 한 줄 없이 제로 트러스트를 구현하는 것이 실제로 가능한지 살펴보자.
