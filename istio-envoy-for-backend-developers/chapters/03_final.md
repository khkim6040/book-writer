# 3장. Istio 아키텍처 — 컨트롤 플레인과 데이터 플레인

당신이 운영하는 Kubernetes 클러스터에 서비스가 30개 있다고 해보자. 각 서비스 옆에 Envoy 사이드카가 붙어 있으니 Envoy도 30개다. 이 30개의 Envoy에 라우팅 규칙, mTLS 인증서, 서킷 브레이커 설정을 일일이 넣어야 한다면? 서비스가 새로 뜨거나 죽을 때마다 나머지 29개의 Envoy에 변경 사항을 전파해야 한다면? 생각만 해도 아찔하다.

이 문제를 해결하는 것이 바로 컨트롤 플레인이다. Istio에서는 istiod라는 단일 컴포넌트가 이 역할을 담당한다. 2장에서 살펴본 Envoy가 실제로 트래픽을 처리하는 데이터 플레인이라면, istiod는 그 Envoy들에게 "무엇을 어떻게 하라"고 지시하는 두뇌에 해당한다.

istiod가 어떤 일을 하는지, 사이드카가 어떻게 Pod에 주입되는지, 그리고 개발자가 작성한 YAML이 Envoy 설정으로 변환되기까지의 전체 과정을 따라가보자.

## istiod의 세 가지 역할

과거 Istio는 Pilot, Citadel, Galley라는 세 개의 독립 컴포넌트로 컨트롤 플레인을 구성했다. 지금은 이 세 가지가 istiod라는 하나의 바이너리로 통합되어 있다. 하지만 내부적으로 수행하는 역할은 여전히 세 가지로 나뉜다.

### 서비스 디스커버리 — "누가 어디에 있는가"

istiod는 Kubernetes API 서버를 감시(watch)하면서 서비스, 엔드포인트, Pod의 변화를 실시간으로 추적한다. 새로운 Pod가 생성되면 istiod는 이를 감지하고, 해당 Pod의 IP를 적절한 Cluster의 Endpoint 목록에 추가한 뒤, EDS를 통해 모든 관련 사이드카에 전파한다.

이것이 왜 중요할까? Kubernetes의 기본 서비스 디스커버리(kube-proxy + iptables/IPVS)도 비슷한 일을 하지만, L4 수준에서만 동작한다. istiod와 Envoy의 조합은 L7 수준의 서비스 디스커버리를 제공한다. HTTP 헤더, 경로, 메서드 같은 L7 정보를 기반으로 트래픽을 라우팅할 수 있다는 뜻이다.

### 설정 관리 — "무엇을 어떻게 하라"

개발자가 VirtualService, DestinationRule, Gateway 같은 Istio CRD(Custom Resource Definition)를 작성하면, istiod가 이를 감시하고, Envoy가 이해할 수 있는 xDS 설정으로 변환해서 각 사이드카에 배포한다.

이 변환 과정을 조금 더 구체적으로 따라가보자.

1. 개발자가 VirtualService YAML을 `kubectl apply`로 적용한다
2. Kubernetes API 서버에 해당 리소스가 저장된다
3. istiod의 Config Controller가 이 변경을 감지한다
4. istiod는 VirtualService의 내용을 파싱하여 Envoy의 Route Configuration(RDS)으로 변환한다
5. 변환된 설정을 gRPC 스트리밍을 통해 관련 사이드카에 푸시한다
6. 각 사이드카의 Envoy가 새 라우팅 규칙을 적용한다

이 전체 과정이 Envoy의 재시작 없이, 기존 연결을 끊지 않고 이루어진다. 2장에서 살펴본 xDS의 진가가 여기서 드러난다.

그런데 여기서 한 가지 의문이 생긴다. 30개의 사이드카에 설정이 제대로 전파됐는지 어떻게 확인할 수 있을까? istiod가 설정을 보냈지만, 특정 사이드카가 네트워크 문제로 받지 못했다면? 이 상태를 확인하는 명령이 `istioctl proxy-status`다.

```bash
$ istioctl proxy-status
NAME                    CDS    LDS    EDS    RDS    ECDS   ISTIOD
reviews-v1-xxx          SYNCED SYNCED SYNCED SYNCED ...    istiod-yyy
ratings-v1-xxx          SYNCED SYNCED SYNCED SYNCED ...    istiod-yyy
productpage-v1-xxx      STALE  SYNCED SYNCED SYNCED ...    istiod-yyy
```

`SYNCED`는 istiod가 보낸 설정과 사이드카의 설정이 일치한다는 뜻이다. `STALE`은 istiod가 새 설정을 보냈지만 사이드카가 아직 확인(ACK)하지 않았다는 의미다. 이 상태가 오래 지속되면 문제가 있는 것이니 주의해야 한다. 트러블슈팅할 때 가장 먼저 확인하는 편이 낫다. 기억해두자.

### 인증서 관리 — "서로를 어떻게 신뢰하는가"

istiod는 내부에 인증기관(CA) 기능을 가지고 있다. 각 사이드카에 X.509 인증서를 발급하고, 주기적으로 로테이션한다. 이 인증서가 mTLS(mutual TLS)의 기반이 된다.

과정은 이렇다. 사이드카의 Envoy가 시작되면 istiod에 인증서 발급을 요청한다. istiod는 해당 워크로드의 서비스 계정(Service Account)을 확인하고, SPIFFE 형식의 ID가 담긴 인증서를 발급한다. 이 인증서는 기본적으로 24시간마다 자동으로 갱신된다.

이 덕분에 개발자가 코드에 TLS 관련 로직을 넣지 않아도, 서비스 간 통신이 자동으로 암호화되고 상호 인증된다. 5장에서 mTLS의 세부 동작과 실전 함정들을 자세히 다룬다.

다만 한 가지 찜찜한 점이 있다. istiod의 CA가 타협(compromise)되면 어떻게 될까? 공격자가 임의의 인증서를 발급할 수 있게 되어, 메시 전체의 신뢰 체계가 무너진다. istiod가 단일 장애점(single point of trust)이 될 수 있다는 것은 보안 관점에서 인지하고 있어야 한다.

## 사이드카 인젝션의 실체

"사이드카가 주입된다"는 말을 많이 듣지만, 실제로 무슨 일이 벌어지는 걸까? 마법처럼 Envoy가 Pod에 붙는 것이 아니다. 꽤 구체적인 메커니즘이 동작한다.

### Mutating Webhook — Pod 생성 가로채기

Istio는 Kubernetes의 Mutating Admission Webhook을 사용한다. 네임스페이스에 `istio-injection=enabled` 레이블이 붙어 있으면, 해당 네임스페이스에서 생성되는 모든 Pod에 대해 Kubernetes API 서버가 istiod에 "이 Pod를 수정해도 되겠느냐"고 물어본다. istiod는 원래의 Pod 스펙에 두 가지를 추가해서 돌려보낸다.

1. **Init Container** (`istio-init`): Pod가 시작될 때 가장 먼저 실행되어 iptables 규칙을 설정한다
2. **사이드카 컨테이너** (`istio-proxy`): Envoy 프록시가 실행되는 컨테이너다

### iptables 트래픽 인터셉트 — 투명한 프록시의 비밀

Init Container가 하는 일이 핵심이다. Pod 내부에 iptables 규칙을 추가해서, 앱 컨테이너에서 나가는 모든 아웃바운드 트래픽과 들어오는 모든 인바운드 트래픽을 Envoy 사이드카로 리다이렉트한다.

그 결과, 애플리케이션 코드는 자기가 직접 목적지에 요청을 보낸다고 생각하지만, 실제로는 같은 Pod 안의 Envoy를 거치게 된다. 이것이 "투명한 프록시(transparent proxy)"라고 불리는 이유다. 애플리케이션 코드에 어떤 변경도 필요 없다.

간략하게 그림으로 표현하면 이렇다.

```
[앱 컨테이너] ---(iptables 리다이렉트)--→ [Envoy 사이드카] --→ 외부
외부 --→ [Envoy 사이드카] ---(iptables 리다이렉트)--→ [앱 컨테이너]
```

이 방식에는 명확한 장점이 있다. 앱 코드를 건드리지 않아도 된다는 것이다. 하지만 문제가 생겼을 때 난감해지는 지점이기도 하다. 네트워크 트래픽이 보이지 않는 곳에서 우회되고 있으니, 기존의 `tcpdump`나 `netstat` 결과가 예상과 다를 수 있다. 7장의 트러블슈팅에서 이 부분을 다시 다룬다.

## Kubernetes CRD에서 Envoy 설정까지

전체 변환 과정을 하나의 흐름으로 정리해보자. 개발자가 카나리 배포를 위해 VirtualService를 작성하는 시나리오를 생각해보자.

```yaml
apiVersion: networking.istio.io/v1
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
      weight: 90
    - destination:
        host: reviews
        subset: v2
      weight: 10
```

이 YAML이 적용되면 다음 과정이 일어난다.

1. `kubectl apply` → Kubernetes API 서버에 VirtualService 리소스 저장
2. istiod의 Config Controller가 변경 감지
3. istiod가 VirtualService를 파싱 → Envoy RDS(Route Discovery Service) 형식으로 변환
4. 변환 결과: reviews 서비스를 호출하는 모든 사이드카의 라우팅 테이블에 "90%는 v1, 10%는 v2"라는 가중치 라우팅 규칙 추가
5. gRPC 스트리밍으로 해당 사이드카들에 설정 푸시
6. 각 Envoy가 새 설정을 적용 — 기존 연결 유지, 재시작 없음

이 흐름의 핵심은 istiod가 번역기 역할을 한다는 것이다. 개발자는 Istio의 고수준 CRD로 의도를 선언하고, istiod가 그것을 Envoy의 저수준 설정으로 번역한다. 2장에서 살펴본 Envoy의 Listener, Route, Cluster, Endpoint가 여기서 다시 등장한다. 개발자가 VirtualService를 쓰면 Route가 바뀌고, DestinationRule을 쓰면 Cluster 설정이 바뀌는 것이다.

## 사이드카의 성능 비용

솔직하게 이야기해보자. 사이드카는 공짜가 아니다.

모든 서비스에 Envoy 프록시 컨테이너가 하나씩 추가되니, 그만큼의 리소스가 더 필요하다. 학술 연구에서 측정된 수치들을 살펴보면 현실이 보인다.

- **CPU**: Pod당 약 0.20 vCPU 추가 소비 (1000 RPS, 1KB 페이로드 기준)
- **메모리**: Pod당 약 60MB 추가 소비
- **레이턴시**: 요청당 27~269% 증가 (워크로드 특성에 따라 편차가 크다)

서비스가 100개라면? 사이드카만으로 20 vCPU, 6GB 메모리가 추가로 필요하다. 클라우드 비용으로 환산하면 결코 무시할 수 없는 금액이다.

레이턴시 오버헤드도 번거롭다. 요청 하나가 서비스 A → B → C를 거치면, 사이드카를 총 6번(각 서비스의 인바운드/아웃바운드) 통과한다. 각 통과마다 조금씩 지연이 추가되니, 호출 체인이 깊을수록 누적 레이턴시가 커진다.

그렇다면 이 오버헤드의 근본 원인은 뭘까? 마이크로아키텍처 수준의 분석에 따르면, Envoy가 요청을 처리할 때 발생하는 L1/L2 캐시 미스가 주요 원인이다. Envoy의 코드 경로가 넓고 데이터 접근 패턴이 불규칙하기 때문에, CPU 캐시 적중률이 떨어지는 것이다. 이런 수준의 세부사항까지 알 필요는 없지만, "사이드카 오버헤드를 단순한 설정 튜닝으로 극적으로 줄이기는 어렵다"는 점은 이해하고 있는 편이 낫다.

## 사이드카 모델의 구조적 한계

성능 비용 외에도, 사이드카 모델에는 몇 가지 구조적 한계가 있다. 이 한계들이 결국 Ambient 모드(8장)의 등장 배경이 되니, 여기서 짚어두자.

**리소스 오버프로비저닝**: 사이드카의 리소스 요청(request)과 제한(limit)을 서비스 특성에 맞게 개별 튜닝하기 어렵다. 보통 클러스터 전체에 동일한 기본값을 적용하는데, 트래픽이 적은 서비스에도 같은 양의 리소스가 할당되어 낭비가 생긴다.

**인젝션 실패**: Mutating Webhook이 동작하지 않으면 사이드카가 주입되지 않는다. 네임스페이스 레이블을 빠뜨렸거나, Webhook이 일시적으로 불가용한 상태에서 Pod가 생성되면, 사이드카 없이 뜬 Pod가 메시 밖에서 통신하게 된다. 이 경우 mTLS가 적용되지 않아 보안 구멍이 생길 수 있다.

**업그레이드 시 재시작**: Istio를 업그레이드하면 새 버전의 사이드카가 필요한데, 이를 위해 모든 Pod를 롤링 재시작해야 한다. 서비스가 수백 개라면 이 재시작 자체가 상당한 운영 부담이다.

**보안 경계의 모호함**: 사이드카는 앱 컨테이너와 같은 Pod 안에서 실행된다. 만약 앱 컨테이너가 침해당하면, 같은 Pod 내의 사이드카도 위험해질 수 있다. 사이드카가 보유한 mTLS 키가 유출되면 해당 워크로드의 신원을 도용할 수 있다.

이 한계들은 사이드카라는 아키텍처 자체에서 비롯된 것이라, Istio 설정 튜닝으로 근본적으로 해결하기 어렵다. 8장에서 다룰 Ambient 모드는 사이드카를 아예 없애는 접근으로 이 문제들을 해결하려 한다. 어떤 방식인지는 그때 자세히 살펴보자.

## 마무리

이번에 살펴본 것을 정리하면 이렇다. istiod는 서비스 디스커버리, 설정 관리, 인증서 관리를 담당하는 컨트롤 플레인이다. 개발자가 Istio CRD로 의도를 선언하면, istiod가 이를 Envoy 설정으로 변환해서 사이드카에 배포한다. 사이드카는 Mutating Webhook과 iptables를 통해 투명하게 주입되고, 앱 코드 변경 없이 트래픽을 인터셉트한다.

문제가 생겼을 때, 먼저 `istioctl proxy-status`로 설정 동기화 상태를 확인하는 습관을 들이자. 설정이 `SYNCED`인데도 문제가 있다면 설정 내용 자체를, `STALE`이나 `NOT SENT`라면 컨트롤 플레인과 사이드카 간의 통신을 의심하는 식으로 범위를 좁혀갈 수 있다.

아키텍처를 이해했으니, 이제 실제로 이 아키텍처 위에서 무엇을 할 수 있는지 살펴볼 차례다. 다음 장에서는 VirtualService와 DestinationRule을 활용해 트래픽을 직접 제어해보자. 카나리 배포, 서킷 브레이커, 재시도 전략 — 백엔드 개발자가 가장 자주 손대는 영역이다.
