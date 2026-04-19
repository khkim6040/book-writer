# 6장. 관측 가능성 — 메트릭, 트레이싱, 그리고 현실

월요일 아침, 슬랙에 알림이 뜬다. "주문 API 응답이 느려요." 당신은 대시보드를 열어본다. 평소보다 레이턴시가 3배쯤 높다. 하지만 주문 서비스 자체의 CPU와 메모리는 정상이다. 그렇다면 어디가 병목일까? 주문 서비스가 호출하는 결제 서비스? 재고 서비스? 아니면 그 사이 어딘가?

마이크로서비스 환경에서 "느려요"라는 한마디는 수십 개의 서비스 중 어디가 문제인지 찾아야 한다는 뜻이다. 모놀리스라면 프로파일러 하나로 추적할 수 있었을 문제가, 서비스가 나뉘는 순간 미로 찾기가 된다.

Istio는 이 문제에 대한 답으로 "관측 가능성을 자동으로 제공한다"고 말한다. 앱 코드를 수정하지 않아도 메트릭, 트레이스, 로그가 수집된다고. 매력적인 약속이다. 하지만 정말 그럴까? "자동"이라는 단어 뒤에 숨은 전제 조건과 한계를 함께 살펴보자.

## 3대 관측 축 — 메트릭, 트레이싱, 서비스 그래프

Istio의 관측 가능성은 세 가지 축으로 구성된다. 각각이 보여주는 것이 다르고, 각각의 한계도 다르다.

### Prometheus 메트릭 — 숫자로 보는 건강 상태

Envoy 사이드카는 모든 요청에 대해 메트릭을 자동으로 생성한다. 이 메트릭은 Prometheus가 수집하고, Grafana 같은 도구로 시각화할 수 있다. 별도의 계측 코드 없이 얻을 수 있는 대표적인 메트릭은 이렇다.

| 메트릭 | 의미 |
|--------|------|
| `istio_requests_total` | 총 요청 수 (응답 코드, 소스/대상 서비스 레이블 포함) |
| `istio_request_duration_milliseconds` | 요청 처리 시간 (히스토그램) |
| `istio_request_bytes` | 요청 크기 |
| `istio_response_bytes` | 응답 크기 |
| `istio_tcp_connections_opened_total` | TCP 연결 수 |

이 메트릭들이 강력한 이유는 소스와 대상 서비스의 정보가 레이블로 포함되어 있기 때문이다. 단순히 "주문 서비스의 요청 수"가 아니라, "주문 서비스에서 결제 서비스로 가는 요청 중 5xx 비율"을 바로 쿼리할 수 있다.

```promql
# 결제 서비스의 5xx 에러 비율
sum(rate(istio_requests_total{
  destination_service="payment.default.svc.cluster.local",
  response_code=~"5.*"
}[5m])) /
sum(rate(istio_requests_total{
  destination_service="payment.default.svc.cluster.local"
}[5m]))
```

이 쿼리 하나로 결제 서비스의 에러율을 즉시 확인할 수 있다. 앱 코드에 메트릭 수집 로직을 심지 않아도 된다. 이것이 서비스 메시가 제공하는 관측 가능성의 핵심 가치다.

하지만 한 가지 기억해두자. Envoy가 수집하는 메트릭은 네트워크 레벨의 메트릭이다. "요청이 몇 번 왔고, 얼마나 걸렸고, 성공/실패했는지"는 알 수 있지만, "주문 처리 로직에서 DB 쿼리가 3초 걸렸다"는 알 수 없다. 비즈니스 로직 수준의 메트릭은 여전히 앱에서 직접 수집해야 한다. Istio의 "자동 수집"은 네트워크 경계에서의 관측이지, 앱 내부의 관측이 아니다.

### Jaeger/Zipkin 분산 트레이싱 — 요청의 여정을 따라가다

메트릭이 "무엇이 얼마나"를 보여준다면, 트레이싱은 "하나의 요청이 어떤 경로로 흘러갔는가"를 보여준다. 사용자의 한 번의 클릭이 서비스 A → B → C → D를 거치며, 각 구간에서 얼마나 걸렸는지를 시각화한다.

Istio는 Envoy 사이드카가 트레이싱 스팬(span)을 자동으로 생성한다고 한다. 맞다, 그런데 절반만 맞다.

Envoy는 요청이 들어올 때 인바운드 스팬을, 다른 서비스를 호출할 때 아웃바운드 스팬을 생성한다. 하지만 이 스팬들이 하나의 트레이스로 연결되려면 트레이싱 헤더가 요청을 따라 전파되어야 한다.

문제는 여기다. **트레이싱 헤더 전파는 앱 코드에서 해야 한다.**

Envoy가 인바운드 요청에서 트레이싱 헤더를 읽고, 아웃바운드 요청에 새 스팬 정보를 추가하는 것까지는 자동이다. 하지만 앱이 서비스 B를 호출할 때, 원래 들어온 요청의 트레이싱 헤더를 나가는 요청에 복사해주지 않으면 스팬이 끊어진다.

전파해야 하는 헤더 목록은 이렇다.

```
x-request-id
x-b3-traceid
x-b3-spanid
x-b3-parentspanid
x-b3-sampled
x-b3-flags
b3
traceparent
tracestate
```

Java의 Spring Boot라면 이렇게 전파할 수 있다.

```java
@RestController
public class OrderController {
    
    @Autowired
    private RestTemplate restTemplate;
    
    @GetMapping("/order/{id}")
    public Order getOrder(@PathVariable String id, 
                          HttpServletRequest request) {
        // 트레이싱 헤더를 추출
        HttpHeaders headers = new HttpHeaders();
        for (String headerName : TRACING_HEADERS) {
            String value = request.getHeader(headerName);
            if (value != null) {
                headers.set(headerName, value);
            }
        }
        
        // 다음 서비스 호출 시 헤더 포함
        HttpEntity<Void> entity = new HttpEntity<>(headers);
        PaymentResult payment = restTemplate.exchange(
            "http://payment:8080/pay", 
            HttpMethod.POST, entity, 
            PaymentResult.class).getBody();
        
        // ...
    }
    
    private static final List<String> TRACING_HEADERS = List.of(
        "x-request-id", "x-b3-traceid", "x-b3-spanid",
        "x-b3-parentspanid", "x-b3-sampled", "x-b3-flags",
        "b3", "traceparent", "tracestate"
    );
}
```

이 코드가 없으면 Jaeger에서 트레이스를 열었을 때 각 서비스의 스팬이 따로따로 나타난다. 하나의 요청 흐름이 아니라 독립적인 조각들로 보인다. "자동 트레이싱"을 믿고 앱 코드를 수정하지 않았는데 트레이스가 끊겨 있다면, 십중팔구 헤더 전파를 하지 않은 것이다.

이것이 Istio 관측 가능성에서 가장 흔한 착각이다. "서비스 메시니까 트레이싱이 자동 아니야?"라는 기대와 현실의 간극. 잊지 말자 — 스팬 생성은 자동이지만, 스팬 연결은 앱의 몫이다.

### Kiali — 서비스 토폴로지를 한눈에

Kiali는 Istio의 관측 데이터를 모아서 서비스 간의 관계를 그래프로 보여주는 도구다. 어떤 서비스가 어떤 서비스를 호출하는지, 트래픽량은 얼마인지, 에러율은 어떤지를 시각적으로 확인할 수 있다.

Kiali가 특히 유용한 순간은 서비스 메시를 처음 도입했을 때다. "우리 시스템에서 서비스 간 호출 관계가 실제로 어떻게 되어 있지?" — 문서화된 아키텍처 다이어그램과 실제 트래픽 흐름은 놀라울 정도로 다른 경우가 많다. Kiali는 실제 트래픽 기반의 서비스 맵을 보여주므로, 숨겨진 의존성이나 예상치 못한 호출 경로를 발견하는 데 큰 도움이 된다.

다만 Kiali의 데이터도 결국 Envoy 메트릭에서 오는 것이므로, Envoy가 볼 수 없는 것(앱 내부 로직, 비메시 외부 호출)은 Kiali에도 나타나지 않는다.

## 샘플링 레이트의 함정 — 기본 1%가 의미하는 것

Istio의 트레이싱 기본 샘플링 레이트는 1%다. 이 말은 100개의 요청 중 1개만 트레이싱된다는 뜻이다.

왜 100%가 아닐까? 모든 요청을 트레이싱하면 트레이싱 백엔드(Jaeger, Zipkin)의 저장 공간과 처리 능력이 감당하지 못한다. 프로덕션 환경에서 100% 트레이싱은 비현실적이라는 것이 업계의 사실상 합의다.

하지만 1%는 개발 초기에 아찔한 함정이 된다. "트레이싱을 설정했는데 Jaeger에 아무것도 안 보여요" — 이 문제의 원인이 샘플링인 경우가 허다하다. 요청을 10번 보내봤자 트레이스가 0개일 수 있다. 최소 100번 이상 보내야 첫 트레이스를 볼 수 있다.

개발 환경에서는 샘플링 레이트를 올리자.

```yaml
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  tracing:
  - randomSamplingPercentage: 100.0
```

프로덕션에서는 부하를 고려해 1~10% 사이가 적당하다. 서비스 규모와 트레이싱 백엔드의 용량에 맞춰 조정하면 된다.

여기서 한 가지 더. 샘플링 결정은 트레이스의 시작점(보통 인그레스 게이트웨이)에서 이루어진다. 한번 샘플링에 포함된 요청은 전체 호출 체인을 따라 모든 서비스에서 트레이싱된다. 반대로, 샘플링에서 제외된 요청은 어떤 서비스에서도 트레이싱되지 않는다. 이렇게 해야 "요청의 앞부분은 있는데 뒷부분은 없는" 불완전한 트레이스가 방지된다.

## Envoy 액세스 로그 — 마지막 방어선

메트릭은 집계된 수치를, 트레이싱은 요청의 흐름을 보여준다. 하지만 특정 요청이 왜 503으로 실패했는지, 어떤 업스트림으로 라우팅되었는지를 알려면 로그가 필요하다.

Envoy는 모든 요청에 대해 액세스 로그를 남긴다. 기본 형식은 한 줄짜리 텍스트다.

```
[2024-01-15T10:30:45.123Z] "GET /api/reviews HTTP/1.1" 200 - via_upstream - "-" 0 178 12 11 "-" "curl/7.81.0" "a]b1c2d3-..." "reviews.default.svc.cluster.local:8080" "10.244.0.15:8080" ...
```

이 형식은 사람이 읽기도, 로그 파서가 처리하기도 번거롭다. JSON 포맷으로 바꾸는 것이 실무에서 거의 필수적이다.

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: EnvoyFilter
metadata:
  name: access-log-json
  namespace: istio-system
spec:
  configPatches:
  - applyTo: NETWORK_FILTER
    match:
      listener:
        filterChain:
          filter:
            name: "envoy.filters.network.http_connection_manager"
    patch:
      operation: MERGE
      value:
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
          access_log:
          - name: envoy.access_loggers.file
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.access_loggers.file.v3.FileAccessLog
              path: /dev/stdout
              log_format:
                json_format:
                  timestamp: "%START_TIME%"
                  method: "%REQ(:METHOD)%"
                  path: "%REQ(X-ENVOY-ORIGINAL-PATH?:PATH)%"
                  protocol: "%PROTOCOL%"
                  response_code: "%RESPONSE_CODE%"
                  response_flags: "%RESPONSE_FLAGS%"
                  upstream_host: "%UPSTREAM_HOST%"
                  upstream_cluster: "%UPSTREAM_CLUSTER%"
                  duration: "%DURATION%"
                  request_id: "%REQ(X-REQUEST-ID)%"
                  authority: "%REQ(:AUTHORITY)%"
```

JSON으로 바꾸면 ELK 스택이나 Loki 같은 로그 수집 시스템에서 필드별 검색이 가능해진다. "response_code가 503이고 upstream_cluster가 payment인 요청"을 바로 필터링할 수 있다.

특히 `response_flags` 필드는 디버깅의 핵심이다. 이 필드가 왜 요청이 실패했는지를 Envoy의 관점에서 알려준다.

| 플래그 | 의미 |
|--------|------|
| `UH` | Upstream Healthy — 건강한 업스트림 없음 |
| `UF` | Upstream connection Failure |
| `UO` | Upstream Overflow — 서킷 브레이커 발동 |
| `NR` | No Route — 라우팅 규칙 매칭 실패 |
| `DC` | Downstream Connection termination |
| `UT` | Upstream request Timeout |
| `URX` | Upstream Retry limit exceeded |

7장에서 다룰 트러블슈팅에서 이 플래그들이 핵심적인 단서가 된다. 503 에러 하나를 보더라도 `UH`(건강한 인스턴스 없음)와 `UO`(서킷 브레이커)는 원인과 해결책이 완전히 다르다.

## "자동"의 진짜 의미 — 정리해보자

Istio의 관측 가능성에서 "자동"과 "수동"의 경계를 명확히 해두자.

| 영역 | 자동 | 수동 (앱에서 해야 함) |
|------|------|----------------------|
| 네트워크 메트릭 | 요청 수, 레이턴시, 에러율 | 비즈니스 메트릭 (주문 수, 결제 금액) |
| 트레이싱 | 스팬 생성 | 트레이싱 헤더 전파 |
| 서비스 그래프 | 서비스 간 호출 관계 | 앱 내부 의존성 |
| 로그 | Envoy 액세스 로그 | 앱 비즈니스 로그 |

Istio가 제공하는 관측 가능성은 "네트워크 경계에서의 자동 계측"이다. 서비스 사이의 통신을 투명하게 관찰할 수 있게 해주지만, 서비스 내부는 여전히 앱의 영역이다. 이 경계를 이해하고 있으면 "왜 트레이스가 안 보이지?", "왜 비즈니스 메트릭이 없지?" 같은 혼동을 피할 수 있다.

## 마무리

관측 가능성은 서비스 메시의 세 번째 기둥이다. Istio는 Envoy를 통해 네트워크 수준의 메트릭, 트레이싱 스팬, 액세스 로그를 앱 코드 수정 없이 수집한다. 하지만 "자동"이라는 단어에 속지 말자. 트레이싱 헤더 전파는 앱의 몫이고, 비즈니스 메트릭도 앱의 몫이다. 기본 샘플링 1%는 개발 환경에서 당신을 혼란에 빠뜨릴 수 있고, 기본 로그 포맷은 프로덕션에서 거의 쓸모가 없다.

이 세 가지를 기억해두자. 첫째, 트레이싱 헤더를 전파하자. 둘째, 개발 환경에서는 샘플링을 100%로 올리자. 셋째, 액세스 로그를 JSON으로 바꾸자. 이 세 가지만 해도 관측 가능성의 기반은 충분히 갖춰진다.

다음 장에서는 지금까지 배운 모든 것을 총동원해, 서비스 메시 환경에서 가장 흔하고 가장 고통스러운 문제들 — 503 에러, 사이드카 충돌, mTLS 설정 오류 — 을 진단하고 해결하는 레시피를 다룬다.
