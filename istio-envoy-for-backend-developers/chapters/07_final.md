# 7장. 트러블슈팅 레시피 — 503 에러부터 사이드카 지옥까지

금요일 오후 5시, 배포 직후 대시보드에 503 에러가 치솟기 시작한다고 상상해보자. 서비스 코드는 한 줄도 바꾸지 않았다. 헬스체크는 정상이다. 그런데 클라이언트에게 돌아가는 응답의 절반이 503이다. 로그를 열어보면 `upstream connect error or disconnect/reset before headers`라는 Envoy의 암호 같은 메시지만 반복된다. 어디서부터 손을 대야 할까?

서비스 메시 환경에서 가장 난감한 순간은 문제의 원인이 애플리케이션인지, 사이드카인지, 컨트롤 플레인인지 구분이 안 될 때다. 전통적인 Kubernetes 환경이라면 파드 로그와 서비스 상태만 보면 됐지만, 사이드카가 끼어들면 의심해야 할 지점이 두 배로 늘어난다. 이 장은 그 순간을 위한 레시피 북이다. 반복해서 꺼내 보는 것을 목표로 구성했으니, 당장 문제가 없더라도 한번 훑어두자.

## 503 에러 완전 정복

503은 Istio 환경에서 가장 흔하면서도 가장 다양한 원인을 가진 에러다. GitHub Issues에서 503을 검색하면 수백 개의 이슈가 쏟아지고, 커뮤니티에서는 "503의 늪"이라는 표현까지 등장할 정도다. 왜 이렇게 원인이 다양할까? Envoy가 업스트림 연결에 실패하는 거의 모든 상황을 503으로 뭉뚱그려 보고하기 때문이다. 같은 503이라도 원인은 천차만별이니, 에러 코드만 보고 판단하면 안 된다.

원인별로 분류하고, 각각의 진단 경로를 살펴보자.

### 사이드카 시작 순서 문제

가장 흔한 503의 원인부터 살펴보자. 파드가 시작될 때 애플리케이션 컨테이너와 Envoy 사이드카 컨테이너는 동시에 시작된다. Kubernetes의 컨테이너 시작 순서는 보장되지 않는다. 문제는 애플리케이션이 먼저 준비되어 외부로 요청을 보내려 하는데, 아직 Envoy가 리스너를 열지 못한 상황이다. iptables 규칙에 의해 모든 아웃바운드 트래픽은 Envoy를 거쳐야 하니, 준비되지 않은 Envoy에 요청이 도착하면 당연히 503이 된다.

이 문제가 특히 난감한 이유는 간헐적으로 발생한다는 점이다. Envoy가 빨리 시작되면 문제없고, 느리게 시작되면 에러가 터진다. 노드의 부하 상태, 이미지 캐시 여부, 네트워크 지연에 따라 Envoy의 시작 시간이 달라지니, 배포할 때마다 결과가 달라진다. 개발 환경에서는 한 번도 발생하지 않다가 프로덕션에서만 나타나는 경우도 흔하다. 재현이 어려우니 디버깅도 어렵다.

이 문제를 경험한 개발자의 전형적인 반응은 "배포 직후 1~2분만 에러가 나고 이후에는 괜찮아요"다. 이 패턴을 들으면 사이드카 시작 순서를 가장 먼저 의심하자.

해결책은 단순하다. `holdApplicationUntilProxyStarts` 설정을 활성화하면 된다.

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    defaultConfig:
      holdApplicationUntilProxyStarts: true
```

이 설정을 켜면 Envoy 사이드카가 준비될 때까지 애플리케이션 컨테이너의 시작을 지연시킨다. 내부적으로는 Envoy가 readiness probe를 통과할 때까지 다른 컨테이너의 시작을 막는 방식이다. 파드 시작 시간이 약간 늘어나지만, 시작 직후의 503 에러는 완전히 사라진다.

개별 파드에만 적용하고 싶다면 어노테이션을 사용할 수도 있다.

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    metadata:
      annotations:
        proxy.istio.io/config: '{"holdApplicationUntilProxyStarts": true}'
```

기억해두자 — 이 설정 하나가 배포 직후의 에러 폭풍을 막아준다. 새로 Istio를 도입하는 환경이라면 메시 전체에 기본으로 켜두는 것을 권장한다.

### Rolling Update 중 503

배포 중에만 503이 발생하는 패턴도 있다. 앞서 다룬 시작 순서 문제와 비슷해 보이지만, 원인은 정반대 방향이다. 새 파드의 시작이 아니라 기존 파드의 종료 과정에서 발생한다.

Rolling update 중 이전 버전의 파드가 종료되는 과정을 떠올려보자. Kubernetes가 파드에 SIGTERM을 보내면, 파드는 종료 준비에 들어간다. 그런데 Kubernetes의 엔드포인트 목록에서 해당 파드가 제거되는 데는 시간이 걸린다. kube-proxy가 iptables 규칙을 업데이트하고, Istio의 istiod가 엔드포인트 변경을 감지하고, 이를 각 사이드카에 xDS로 전파하는 과정이 순차적으로 일어난다. 이 짧은 틈 동안 다른 파드의 Envoy는 여전히 종료 중인 파드를 건강한 업스트림으로 알고 있으니, 요청을 보내면 `connection reset by peer`와 함께 503이 발생한다.

이 문제를 해결하려면 파드가 종료 신호를 받아도 즉시 리스너를 닫지 않도록 약간의 유예 시간을 주어야 한다.

```yaml
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 5"]
```

`preStop` 훅에 5초 대기를 추가하면, Kubernetes와 Istio가 엔드포인트 목록을 갱신할 시간을 벌 수 있다. 5초면 대부분의 경우 충분하지만, 트래픽이 아주 많거나 istiod의 xDS 전파가 느린 환경이라면 10~15초까지 늘려야 할 수도 있다.

`terminationGracePeriodSeconds`도 함께 조정하자. 기본값은 30초인데, `preStop` 대기 시간 + 애플리케이션의 graceful shutdown 시간을 합산한 값보다 커야 한다. 그렇지 않으면 Kubernetes가 유예 시간이 끝나기 전에 SIGKILL로 강제 종료해버린다.

```yaml
spec:
  terminationGracePeriodSeconds: 45
  containers:
  - name: my-app
    lifecycle:
      preStop:
        exec:
          command: ["/bin/sh", "-c", "sleep 10"]
```

### 업스트림 서비스 과부하와 서킷 브레이커

503의 세 번째 주범은 단순하지만 놓치기 쉽다. 업스트림 서비스가 처리 한계에 도달하면 Envoy의 커넥션 풀이 고갈되고, 새 요청은 503으로 거부된다. 이 경우 Envoy 로그에 `overflow` 플래그가 찍힌다.

DestinationRule의 `connectionPool` 설정과 서킷 브레이커 `outlierDetection` 설정을 함께 점검해보자.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: my-service
spec:
  host: my-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: DEFAULT
        http1MaxPendingRequests: 1024
        http2MaxRequests: 1024
    outlierDetection:
      consecutive5xxErrors: 3
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 30
```

여기서 한 가지 의문이 생긴다. 서킷 브레이커가 문제를 해결하는 건지, 아니면 다른 문제를 만드는 건지? `outlierDetection`이 너무 민감하게 설정되면 일시적 에러에도 인스턴스가 퇴출되어 남은 인스턴스에 부하가 집중되고, 연쇄적으로 더 많은 503이 발생할 수 있다. 연구에 따르면 서킷 브레이커가 장애 전파를 60% 감소시킬 수 있지만, 그것은 임계값이 적절하게 설정되었을 때의 이야기다.

`maxEjectionPercent`를 반드시 설정하자. 기본값은 10%인데, 인스턴스가 적은 환경에서 10%는 인스턴스 하나가 퇴출되는 것을 의미할 수 있고, 그 하나가 빠지면서 나머지에 부하가 몰리는 도미노가 시작된다. 30~50% 정도로 설정하되, 전체 인스턴스 수를 고려해서 최소 유지 인스턴스를 보장하는 편이 낫다.

### RST 패킷과 keep-alive 타임아웃

간헐적으로 503이 발생하는데 위의 원인에 해당하지 않는다면, TCP keep-alive 타임아웃 불일치를 의심해보자. Envoy의 기본 idle timeout과 업스트림 서비스의 keep-alive 설정이 다르면, 한쪽에서 연결을 끊었는데 다른 쪽에서는 아직 열려 있다고 판단하여 RST 패킷을 주고받게 된다. 이때 503이 발생하는데, 트래픽이 적은 시간대에 더 자주 나타난다는 특징이 있다. 트래픽이 뜸하면 연결이 idle 상태로 오래 유지되니 타임아웃에 걸릴 확률이 높아지기 때문이다.

해결책은 Envoy의 idle timeout을 업스트림 서비스의 keep-alive timeout보다 짧게 설정하는 것이다. Envoy가 먼저 연결을 정리하면 RST 패킷이 발생하지 않는다.

### 503 진단 플로차트

503을 만났을 때 어디부터 볼 것인가? 다음 순서로 진단해보자.

1. **시점 확인**: 파드 시작 직후인가? → `holdApplicationUntilProxyStarts` 설정 점검
2. **배포 중인가?**: Rolling update 중이라면 → `preStop` 훅과 `terminationGracePeriodSeconds` 점검
3. **간헐적인가?**: 트래픽이 적은 시간대에 발생하면 → TCP keep-alive 타임아웃 불일치 의심
4. **Envoy 로그의 response_flags 확인**:
   - `UH`(no healthy upstream) → 서킷 브레이커에 의한 퇴출 가능성. `outlierDetection` 설정 확인
   - `UF`(upstream connection failure) → 네트워크 연결 자체의 문제. 업스트림 파드 상태 확인
   - `URX`(upstream retry limit exceeded) → 재시도 정책 점검
   - `NR`(no route configured) → VirtualService 또는 DestinationRule 설정 확인
   - `UC`(upstream connection termination) → RST 패킷, 업스트림 서비스의 비정상 종료
5. **proxy-status 확인**: `istioctl proxy-status`로 설정 동기화 상태 점검. `STALE`이면 istiod와 통신 문제
6. **mTLS 모드 확인**: PeerAuthentication과 DestinationRule의 TLS 모드 불일치 여부 점검

이 순서를 따르면 대부분의 503은 15분 안에 원인을 특정할 수 있다. 4번의 response_flags가 핵심이다 — 같은 503이라도 플래그가 다르면 완전히 다른 문제다.

## 포트 이름 규칙 — 하루를 날릴 수 있는 함정

커뮤니티에서 "포트 이름 하나로 하루를 날렸다"는 경험담이 반복적으로 올라온다. 과장이 아니다. Istio는 Kubernetes Service의 포트 이름에서 프로토콜을 판별하는데, 이 규칙을 모르면 온갖 이상한 증상에 시달리게 된다.

규칙은 단순하다.

- HTTP 서비스: `http-*` 또는 `http2-*` (예: `http-web`, `http2-api`)
- gRPC 서비스: `grpc-*` (예: `grpc-api`)
- TCP 서비스: `tcp-*` (예: `tcp-db`)

`appProtocol` 필드를 사용하는 방법도 있다. Kubernetes 1.19+에서 지원하며, 포트 이름보다 명시적이다.

```yaml
# 방법 1: 포트 이름으로 프로토콜 지정
apiVersion: v1
kind: Service
spec:
  ports:
  - name: http-web
    port: 80
  - name: grpc-api
    port: 9090

# 방법 2: appProtocol 필드 사용
spec:
  ports:
  - name: web
    port: 80
    appProtocol: http
  - name: api
    port: 9090
    appProtocol: grpc
```

포트 이름이 규칙을 따르지 않으면 Istio는 해당 트래픽을 일반 TCP로 취급한다. 그러면 어떤 일이 벌어질까?

**HTTP 기반 기능이 전부 비활성화된다.** 가중치 기반 라우팅, 헤더 매칭, 재시도, 타임아웃 — VirtualService에서 설정한 모든 L7 기능이 무시된다. 설정은 분명히 있는데 동작하지 않으니 찜찜하기 그지없다.

**메트릭이 빈약해진다.** Envoy가 HTTP 트래픽으로 인식해야 요청 수, 응답 코드 분포, 레이턴시 같은 L7 메트릭을 수집한다. TCP로 인식되면 바이트 수와 연결 수 정도만 기록된다. Kiali의 서비스 그래프에서 해당 서비스로의 트래픽이 "TCP" 라벨로 표시되면 이 문제를 의심하자.

**JWT 인증이 조용히 실패한다.** 이 부분이 가장 아찔하다. RequestAuthentication 정책은 HTTP 레이어에서 동작하는데, Istio가 트래픽을 TCP로 인식하면 JWT 검증 자체가 건너뛰어진다. 인증이 걸려 있다고 믿었는데 사실은 무방비 상태였던 셈이다. 보안 감사에서 이 문제가 발견되면 정말 끔찍한 일이다.

이 문제를 사전에 방지하려면 `istioctl analyze`를 활용하자.

```bash
istioctl analyze -n my-namespace
```

포트 이름 규칙을 위반한 Service가 있으면 경고를 출력해준다. CI/CD 파이프라인에 이 명령을 넣어두면 배포 전에 잡을 수 있다.

잊지 말자. Kubernetes Service를 작성할 때 포트 이름을 규칙에 맞추는 것은 Istio 환경에서 선택이 아니라 생존 규칙이다.

## mTLS 디버깅 — 충돌의 미로

PeerAuthentication에서 STRICT 모드를 설정했는데 통신이 안 된다. 혹은 반대로, STRICT로 설정했는데도 평문 트래픽이 통과한다. 이런 상황을 마주치면 정말 찜찜하다. 어딘가 설정이 꼬여 있다는 뜻인데, 어디를 봐야 할지 모르겠다.

mTLS 문제의 근본 원인은 대부분 PeerAuthentication과 DestinationRule의 TLS 설정 불일치에 있다. 왜 두 곳에서 TLS를 설정해야 하는 걸까? PeerAuthentication은 서버 측에서 "어떤 TLS 모드를 수용할지"를 정의하고, DestinationRule의 `trafficPolicy.tls.mode`는 클라이언트 측에서 "어떤 TLS 모드로 연결할지"를 정의한다. 서버와 클라이언트가 합의하지 않으면 통신이 실패한다.

### PeerAuthentication 우선순위 체계

PeerAuthentication은 세 가지 범위로 적용된다.

1. **메시 전체**: `istio-system` 네임스페이스에 `selector` 없이 생성
2. **네임스페이스**: 특정 네임스페이스에 `selector` 없이 생성
3. **워크로드**: `selector`로 특정 파드 지정

좁은 범위가 넓은 범위를 덮어쓴다. 여기까지는 직관적이다. 문제는 여러 레벨에 PeerAuthentication이 존재할 때, 어떤 것이 실제로 적용되는지 한눈에 파악하기 어렵다는 점이다.

예를 들어보자. 메시 레벨에서 STRICT를 설정하고, 특정 네임스페이스에서 PERMISSIVE를 설정하고, 그 네임스페이스 안의 특정 워크로드에 다시 STRICT를 설정했다면? 해당 워크로드에는 STRICT가 적용된다. 같은 네임스페이스의 다른 워크로드에는 PERMISSIVE가 적용된다. 다른 네임스페이스의 워크로드에는 메시 레벨 STRICT가 적용된다.

이 계층 구조를 머릿속으로 추적하기 어렵다면, 다음 명령으로 실제 적용된 정책을 확인하자.

```bash
# 특정 파드에 적용된 인증 정책 확인
istioctl authn tls-check <pod-name> -n <namespace>
```

### PeerAuthentication과 DestinationRule의 충돌

진짜 난감한 상황은 PeerAuthentication과 DestinationRule이 서로 모순될 때다.

```yaml
# 서버 측: mTLS만 수용
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: strict-mtls
  namespace: backend
spec:
  mtls:
    mode: STRICT
---
# 클라이언트 측: TLS 비활성화 (실수!)
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: backend-dr
  namespace: frontend
spec:
  host: backend-service.backend.svc.cluster.local
  trafficPolicy:
    tls:
      mode: DISABLE
```

서버는 mTLS만 받겠다고 하고, 클라이언트는 평문으로 보내겠다고 한다. 결과는 503이다. 이 패턴이 특히 위험한 이유는, DestinationRule을 작성하는 팀과 PeerAuthentication을 관리하는 팀이 다른 경우가 많기 때문이다. 서로의 설정을 모르고 있으면 충돌을 발견하기까지 시간이 걸린다.

진단 순서를 정리해보자.

```bash
# 1. 서버 측 PeerAuthentication 확인
kubectl get peerauthentication -n <server-namespace> -o yaml

# 2. 클라이언트 측 DestinationRule 확인
kubectl get destinationrule --all-namespaces -o yaml | grep -A10 <service-name>

# 3. 실제 적용된 TLS 설정 확인 (핵심!)
istioctl proxy-config cluster <client-pod> --fqdn <service-fqdn> -o json | grep -A5 transportSocket
```

세 번째 명령이 가장 중요하다. YAML을 아무리 들여다봐도 실제 Envoy에 적용된 설정과 다를 수 있으니, 반드시 `proxy-config`로 확인하자. `transportSocket`이 비어 있으면 평문 연결이고, `tls` 정보가 들어 있으면 mTLS가 활성화된 것이다.

### 이중 암호화 함정

또 하나 주의할 점이 있다. 애플리케이션이 자체적으로 TLS를 처리하고 있는데, Istio의 mTLS까지 활성화하면 이중 암호화가 발생한다. 요청 하나가 두 번 암호화되고 두 번 복호화되니 성능 저하는 당연하다. 연구에 따르면 사이드카 모드에서 mTLS의 레이턴시 오버헤드가 166%에 달하는데, 이중 암호화까지 더해지면 체감 성능은 더욱 나빠진다.

더 번거로운 것은 디버깅이다. 애플리케이션 레벨 TLS에서 문제가 생긴 건지, Istio mTLS에서 문제가 생긴 건지 구분하기가 매우 어렵다. 두 계층의 인증서가 다르고, 만료 시점이 다르고, 갱신 메커니즘이 다르니 관리 포인트도 두 배가 된다.

해결 방향은 하나를 선택하는 것이다. 애플리케이션 레벨 TLS를 걷어내고 mTLS에 위임하든, 해당 포트를 mTLS에서 제외하든 하나만 유지하는 편이 낫다. 대부분의 경우 Istio mTLS에 위임하는 것이 더 간편하다 — 인증서 관리를 Istio가 자동으로 해주니까.

## Sidecar 리소스로 메모리 절감

Envoy 사이드카는 기본적으로 메시 내 모든 서비스의 엔드포인트 정보를 가지고 있다. 서비스가 10개일 때는 문제가 되지 않지만, 100개, 500개로 늘어나면 이야기가 달라진다. 각 사이드카가 수백 개 서비스의 라우팅 정보 — Listener, Route, Cluster, Endpoint — 를 메모리에 올려두니, 파드 하나당 메모리 사용량이 수십 MB에서 수백 MB까지 치솟을 수 있다. 파드가 수백 개라면 사이드카 메모리만으로 수십 GB의 클러스터 자원이 낭비되는 셈이다. 커뮤니티에서 "사이드카 리소스 폭탄"이라 부르는 현상이다.

그런데 생각해보자. 프론트엔드 서비스가 데이터베이스 프록시의 라우팅 정보를 알아야 할까? 결제 서비스가 로깅 서비스의 엔드포인트를 가지고 있어야 할까? 대부분의 서비스는 메시 내 모든 서비스와 통신하지 않는다. 자기가 실제로 호출하는 서비스의 정보만 있으면 충분하다.

해결책은 Sidecar 리소스(대문자 S)다. Istio의 Sidecar CRD를 사용해 각 사이드카가 알아야 할 서비스의 범위를 명시적으로 제한한다.

```yaml
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: default
  namespace: my-namespace
spec:
  egress:
  - hosts:
    - "./*"                    # 같은 네임스페이스의 서비스
    - "istio-system/*"         # Istio 시스템 서비스
    - "logging/log-collector.logging.svc.cluster.local"  # 로깅 서비스
    - "auth/auth-service.auth.svc.cluster.local"         # 인증 서비스
```

네임스페이스의 기본(default) Sidecar 리소스를 설정하면, 해당 네임스페이스의 모든 사이드카에 적용된다. 특정 워크로드에만 다른 범위를 지정하고 싶다면 `workloadSelector`를 추가하면 된다.

```yaml
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: payment-sidecar
  namespace: my-namespace
spec:
  workloadSelector:
    labels:
      app: payment
  egress:
  - hosts:
    - "./*"
    - "istio-system/*"
    - "billing/*"
```

이 설정 하나로 메모리 사용량을 50% 이상 줄일 수 있다. 서비스 수가 많은 클러스터라면 반드시 적용하자.

다만 주의할 점이 있다. 접근해야 할 서비스를 빠뜨리면 해당 통신이 실패한다. 그리고 에러 메시지가 친절하지 않다 — "no healthy upstream" 같은 503이 나오니 Sidecar 리소스의 설정 누락인지 다른 문제인지 헷갈릴 수 있다. 서비스 간 의존성을 먼저 정리하고 적용하는 것이 안전하다. 6장에서 다룬 Kiali의 서비스 그래프가 의존성 파악에 유용하다.

## istioctl 진단 도구 활용법

문제가 발생했을 때 가장 먼저 손이 가는 도구가 `kubectl`이라면, Istio 환경에서는 `istioctl`이 그 자리를 차지한다. 세 가지 핵심 명령을 기억해두자.

### istioctl analyze

클러스터 전체 또는 특정 네임스페이스의 설정 오류를 정적으로 분석한다. 코드 리뷰에서 린터가 하는 역할을 Istio 설정에 대해 수행한다고 생각하면 된다.

```bash
# 전체 클러스터 분석
istioctl analyze

# 특정 네임스페이스
istioctl analyze -n my-namespace

# 적용 전 YAML 파일 분석 (배포 전 검증!)
istioctl analyze my-config.yaml
```

잡아주는 문제의 예를 들어보자.

- 포트 이름 규칙을 위반한 Service
- 존재하지 않는 호스트를 참조하는 VirtualService
- 충돌하는 DestinationRule
- Gateway 없이 사용된 VirtualService
- PeerAuthentication과 DestinationRule의 TLS 모드 불일치

CI/CD 파이프라인에 `istioctl analyze`를 넣어두면 많은 사고를 미연에 방지할 수 있다. `--output-threshold Error`를 붙이면 경고는 무시하고 에러만 검출할 수 있으니, 파이프라인의 게이트로 활용하기 좋다.

### istioctl proxy-status

모든 사이드카의 설정 동기화 상태를 한눈에 보여준다.

```bash
istioctl proxy-status
```

출력에서 각 프록시의 CDS, LDS, EDS, RDS 동기화 상태를 확인할 수 있다.

- `SYNCED`: 정상. istiod와 프록시의 설정이 일치
- `STALE`: istiod가 설정을 보냈지만 Envoy가 확인 응답을 하지 않음. 네트워크 문제이거나 Envoy가 과부하 상태일 수 있다
- `NOT SENT`: 해당 설정이 아직 전송되지 않음. istiod 자체의 문제일 가능성이 높다

`STALE`이나 `NOT SENT`가 보이면 istiod의 로그를 확인하자. istiod에 리소스가 부족하거나, 너무 많은 설정 변경이 동시에 밀려들어 처리가 지연될 수 있다.

### istioctl proxy-config

특정 파드의 Envoy 설정을 세밀하게 들여다본다. 문제의 핵심을 파고들 때 가장 많이 쓰는 명령이다.

```bash
# 리스너 설정 확인 — 어떤 포트에서 트래픽을 수신하는가
istioctl proxy-config listener <pod-name> -n <namespace>

# 클러스터(업스트림) 설정 확인 — 어디로 트래픽을 보내는가
istioctl proxy-config cluster <pod-name> -n <namespace>

# 라우트 설정 확인 — 어떤 규칙으로 라우팅하는가
istioctl proxy-config route <pod-name> -n <namespace>

# 엔드포인트 확인 — 실제 목적지 IP는 무엇인가
istioctl proxy-config endpoint <pod-name> -n <namespace> \
  --cluster "outbound|80||my-service.default.svc.cluster.local"
```

503이 발생하면 먼저 `proxy-config endpoint`로 업스트림 엔드포인트가 실제로 존재하는지 확인하자. 엔드포인트 목록이 비어 있다면 서비스 디스커버리 문제이고, 엔드포인트는 있지만 `UNHEALTHY` 상태라면 헬스체크나 서킷 브레이커 설정을 점검해야 한다.

`-o json` 플래그를 붙이면 전체 설정을 JSON으로 출력한다. 양이 방대하니 `jq`와 함께 쓰는 것을 추천한다.

```bash
# 특정 서비스의 TLS 설정만 추출
istioctl proxy-config cluster <pod-name> -n <namespace> \
  --fqdn my-service.default.svc.cluster.local -o json | jq '.[].transportSocket'
```

## 관측 데이터 기반 진단 워크플로

개별 도구를 아는 것과 문제를 체계적으로 추적하는 것은 다른 이야기다. 실전에서는 메트릭, 트레이스, 로그를 결합해야 원인을 특정할 수 있다. 어떤 순서로 접근하면 좋을까?

### 1단계: 메트릭으로 범위 좁히기

가장 먼저 Prometheus 메트릭으로 문제의 범위를 좁힌다. Istio가 자동으로 수집하는 `istio_requests_total` 메트릭이 출발점이다.

```promql
# 503 에러가 발생하는 서비스 찾기
sum(rate(istio_requests_total{response_code="503"}[5m])) by (destination_service_name, source_workload)
```

이 쿼리로 어떤 서비스에서 503이 발생하는지, 어떤 클라이언트가 영향을 받는지 파악한다. `response_flags` 레이블을 추가하면 더 구체적인 원인을 알 수 있다.

```promql
# response_flags로 원인 분류
sum(rate(istio_requests_total{response_code="503"}[5m])) by (response_flags, destination_service_name)
```

주요 response_flags 값을 다시 정리한다 — 이것은 외워둘 만하다.

| 플래그 | 의미 | 의심할 원인 |
|--------|------|------------|
| `UH` | 업스트림에 건강한 호스트 없음 | 서킷 브레이커, 엔드포인트 미등록 |
| `UF` | 업스트림 연결 실패 | 네트워크 문제, 파드 비정상 |
| `URX` | 재시도 횟수 초과 | 재시도 정책이 너무 적거나, 업스트림이 지속적 실패 |
| `NR` | 매칭되는 라우트 없음 | VirtualService 설정 오류, 포트 이름 규칙 위반 |
| `UC` | 업스트림 연결 종료 | RST 패킷, graceful shutdown 미설정 |
| `DC` | 다운스트림 연결 종료 | 클라이언트 타임아웃 |

### 2단계: 트레이스로 경로 추적

메트릭으로 문제 서비스를 특정했다면, 분산 트레이스로 요청의 전체 경로를 추적한다. 여기서 중요한 점을 잊지 말자 — 6장에서 다뤘듯이, 트레이싱 헤더 전파는 애플리케이션 코드에서 해야 한다. 전파가 제대로 되어 있다면, Jaeger에서 실패한 요청의 스팬을 따라가며 어느 구간에서 지연이나 에러가 발생했는지 확인할 수 있다.

트레이스에서 주목할 패턴을 살펴보자.

- **클라이언트 Envoy 스팬은 정상인데 서버 Envoy 스팬이 없음** → 네트워크 레벨 문제이거나 서버 측 사이드카가 주입되지 않은 경우
- **서버 Envoy 스팬은 있는데 애플리케이션 스팬이 없음** → 애플리케이션이 응답 전에 크래시했거나, 트레이싱 헤더를 전파하지 않은 경우
- **두 Envoy 스팬 사이 시간 차이가 비정상적으로 큼** → 네트워크 지연 또는 mTLS 핸드셰이크 문제
- **특정 인스턴스에서만 에러 스팬이 집중** → 해당 인스턴스의 헬스 문제, 서킷 브레이커로 퇴출 필요

샘플링 레이트도 기억하자. 기본 1%에서는 에러가 발생해도 해당 요청의 트레이스가 수집되지 않을 가능성이 높다. 문제 진단 시에는 해당 서비스의 샘플링 레이트를 일시적으로 높이는 것이 효과적이다. 물론 프로덕션에서 100% 샘플링은 비현실적이니, 10~20% 정도로 올리고 문제 해결 후 원복하자.

### 3단계: 로그로 마무리

메트릭과 트레이스로 범위를 좁혔다면, Envoy 액세스 로그에서 최종 확인한다.

```bash
kubectl logs <pod-name> -c istio-proxy --tail=100 | grep "503"
```

기본 로그 포맷은 공백으로 구분된 텍스트인데, 읽기 어렵다. JSON 포맷으로 변경해두면 파싱이 훨씬 수월하다. IstioOperator나 Telemetry 리소스에서 설정할 수 있다.

```yaml
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  accessLogging:
  - providers:
    - name: envoy
    filter:
      expression: "response.code >= 400"
```

이 설정은 400 이상의 응답 코드에 대해서만 로그를 남기니, 로그 볼륨을 관리하면서도 에러는 놓치지 않을 수 있다.

Envoy 로그의 `RESPONSE_FLAGS` 필드가 메트릭의 response_flags와 동일한 값을 보여주니, 앞서 분석한 내용과 대조하며 최종 원인을 확정하자.

이 세 단계 — 메트릭으로 범위를 좁히고, 트레이스로 경로를 추적하고, 로그로 확정하는 흐름을 체화해두면 대부분의 Istio 문제를 체계적으로 진단할 수 있다. 처음에는 이 과정이 번거롭게 느껴질 수 있다. 하지만 몇 번 반복하면 자연스러운 근육 기억이 된다.

## 마무리

트러블슈팅은 도구를 아는 것보다 진단 순서를 체화하는 것이 중요하다. 503을 만나면 당황하지 말고 시점부터 확인하자. 포트 이름 규칙은 외워두자. mTLS 문제는 PeerAuthentication과 DestinationRule을 반드시 쌍으로 확인하자. Sidecar 리소스로 메모리를 절감하고, `istioctl`은 손에 익을 때까지 반복해서 써보자. 그리고 메트릭 → 트레이스 → 로그의 진단 흐름을 몸에 배게 하자.

기억해두자 — 이 장의 레시피들은 한 번 읽고 끝낼 내용이 아니다. 실제 문제를 만났을 때 다시 꺼내 보는 용도로 만들었으니, 책갈피를 끼워두는 것도 좋겠다.

다음 장에서는 시선을 바꿔, 사이드카라는 모델 자체에 의문을 던져보자. Ambient 모드 — 사이드카 없이도 서비스 메시가 가능하다면, 우리가 지금까지 겪어온 사이드카의 고통은 정말 필요한 것이었을까?
