# 8장. Kotlin/Spring 맥락의 할당 패턴

Kotlin의 data class는 편리하다. `copy(name = "new")`로 불변 객체를 우아하게 다룰 수 있다. 그런데 이 `copy()`가 초당 수만 번 호출되는 API 핸들러 안에 있다면? 매 호출마다 새 객체가 힙에 생기고, Young Generation을 빠르게 채우며, GC 빈도를 끌어올린다. 편리함의 비용을 모르고 쓰면 난감한 상황이 온다.

이 장에서는 Kotlin과 Spring 생태계에서 흔히 마주치는 할당 패턴을 살펴본다. GC 알고리즘을 바꾸거나 힙 크기를 키우기 전에, 코드 수준에서 할당을 줄이는 것이 종종 더 효과적이라는 점을 확인해보자.

## data class copy() — 우아함의 비용

Kotlin data class의 `copy()`는 모든 프로퍼티를 복사한 새 인스턴스를 생성한다. 불변성을 유지하면서 일부 값만 바꾸는 관용적 패턴이다.

```kotlin
data class OrderLine(
    val productId: String,
    val quantity: Int,
    val price: BigDecimal,
    val discount: BigDecimal = BigDecimal.ZERO
)

// 할인 적용 — 매번 새 객체 생성
fun applyDiscount(lines: List<OrderLine>, rate: BigDecimal): List<OrderLine> {
    return lines.map { it.copy(discount = it.price * rate) }
}
```

주문 하나에 상품이 20개, 초당 요청이 500건이라면? 초당 10,000개의 `OrderLine` 객체가 생성되고 즉시 버려진다. 이 객체들은 대부분 Young GC 한 번이면 수거되므로 pause time에 미치는 영향은 크지 않다. 하지만 할당률(Allocation Rate) 자체가 높아지면 Young GC 빈도가 올라가고, 누적된 GC 시간이 throughput을 갉아먹는다.

그렇다면 `copy()`를 쓰지 말아야 할까? 그건 아니다. 판단 기준은 "루프 내부에서 대량으로 호출되는가"다. 단건 요청 처리에서 한두 번 `copy()`를 호출하는 것은 문제가 되지 않는다. 문제는 배치 처리나 스트리밍 파이프라인 안에서 수만~수십만 회 반복되는 경우다.

**대안: @JvmInline value class로 boxing 줄이기**

성능에 민감한 핫패스에서는 value class를 고려할 수 있다.

```kotlin
@JvmInline
value class ProductId(val value: String)

@JvmInline
value class Money(val cents: Long)
```

value class는 컴파일 타임에 래퍼가 제거되어 힙 할당이 발생하지 않는다. 단, 주의할 조건이 있다. Generics의 타입 파라미터로 사용되거나(`List<Money>`), nullable로 선언되면(`Money?`) boxing이 발생해 힙 할당이 다시 생긴다. 즉, value class의 이점을 누리려면 해당 타입이 generic collection에 담기지 않아야 한다. 실무에서 이 조건을 만족하는 경우는 ID 타입이나 단위 타입(금액, 시간) 정도로 제한적이다.

Escape Analysis가 `copy()`로 생성된 객체를 스택에 할당해주지 않을까? 이론적으로 가능하지만, JVM의 Escape Analysis는 보수적으로 동작한다. 메서드 경계를 넘어가거나, 컬렉션에 담기거나, 인라이닝 깊이가 한계를 넘으면 스칼라 치환이 포기된다. 대규모 컬렉션 변환에서는 Escape Analysis에 기대하지 않는 편이 안전하다.

## Coroutine Continuation — 10만 동시 실행의 그림자

suspend 함수를 호출하면 Kotlin 컴파일러는 `ContinuationImpl`이라는 상태 머신 객체를 생성한다. 이 객체가 코루틴의 "중단 지점"과 로컬 변수를 보관한다.

```kotlin
// 이 함수가 컴파일되면 ContinuationImpl이 생성된다
suspend fun fetchOrder(id: String): Order {
    val user = userService.getUser(id)       // suspension point 1
    val items = itemService.getItems(id)     // suspension point 2
    return Order(user, items)
}
```

코루틴 하나당 Continuation 객체 하나. 10만 개의 동시 코루틴이 실행 중이라면 10만 개의 Continuation이 힙에 존재한다. 이것이 GC에 부담을 줄까?

답은 "Young GC 빈도는 올라가지만, pause는 짧다"이다. Continuation 객체는 대부분 단명(short-lived)이다. 코루틴이 완료되면 즉시 참조가 사라진다. 따라서 Young Generation에서 빠르게 수거된다. 10만 동시 코루틴 환경에서 Young GC가 초당 2~3회에서 5~6회로 늘어날 수 있지만, 각 GC의 pause는 수 밀리초 수준으로 짧게 유지된다.

찜찜해지는 경우는 따로 있다. 코루틴이 완료되지 않고 장시간 대기하는 패턴이다. 예를 들어 WebSocket 연결마다 코루틴을 유지하면서 `delay()`로 heartbeat를 보내는 구조에서는, Continuation 객체가 Old Generation으로 승격된다. 이때 연결 수가 수만 개라면 Old Gen에 상당한 압박이 가해질 수 있다. 이런 패턴에서는 코루틴 수 자체를 제한하거나, heartbeat를 별도 스케줄러로 분리하는 설계가 필요하다.

## WebFlux vs MVC — 힙 프로파일의 차이

같은 API를 Spring MVC(Tomcat)와 Spring WebFlux(Netty)로 구현했을 때, 메모리 사용 양상이 상당히 다르다.

**Tomcat (Spring MVC):**
- 기본 200개 스레드 × 스레드당 약 1MB 스택 = 약 200MB Off-heap
- 요청당 thread-local 객체 할당 → Heap에 단명 객체 대량 생성
- 스레드가 블로킹되므로 동시 요청 수 = 스레드 수로 제한

**Netty (Spring WebFlux):**
- Event loop 스레드 소수(CPU 코어 수) → Off-heap 스레드 스택 최소
- Direct Buffer를 대량 사용 → Heap이 아닌 네이티브 메모리 점유
- Mono/Flux 연산자 체인 → 각 단계에서 소규모 객체 할당

표면적으로 WebFlux가 힙 사용량이 적어 보이지만, Direct Buffer 관리라는 새로운 복잡성을 안게 된다. "WebFlux로 전환하면 메모리가 줄어든다"는 기대는 힙에 한해서만 맞다. 전체 RSS로 보면 Direct Buffer가 Tomcat의 스레드 스택만큼 차지할 수 있다.

## Direct Memory 심화 — 힙 덤프에 안 잡히는 누수

Netty의 pooled Direct ByteBuf가 `release()` 없이 버려지면 어떻게 될까? 참조 카운트가 0이 되지 않아 풀에 반환되지 않고, 새로운 버퍼가 계속 할당된다. 그런데 이 메모리는 힙 바깥에 있으므로 힙 덤프를 아무리 분석해도 보이지 않는다. 난감한 상황이다.

Reactor Netty 이슈 #3274에서 보고된 패턴이 전형적이다. WebClient로 대용량 응답을 받으면서 body를 소비하지 않고 버리면, 내부 ByteBuf가 해제되지 않는다. 시간이 지나면 `OutOfMemoryError: Direct buffer memory`가 발생한다.

탐지 방법은 개발 환경에서 Netty의 leak detection을 활성화하는 것이다.

```
-Dio.netty.leakDetection.level=paranoid
```

이 설정은 모든 ByteBuf 할당에 대해 추적을 수행하므로 성능 영향이 크다. 프로덕션에서는 `simple`(기본값) 또는 `advanced`까지만 사용하고, 로컬/스테이징에서 `paranoid`로 누수를 잡아야 한다.

프로덕션에서 Direct Memory 사용량을 모니터링하려면 Part 5에서 다룬 `jcmd VM.native_memory summary`의 "Direct Buffers" 항목을 지속적으로 추적하는 것이 핵심이다. 이 값이 시간에 따라 단조 증가하면 누수를 의심해야 한다.

## Micrometer Cardinality 폭주 — 메트릭이 메모리를 먹는다

예상치 못한 방향에서 OOM이 찾아오는 경우를 살펴보자. Micrometer로 메트릭을 수집할 때, 태그(tag)에 높은 카디널리티 값을 넣으면 어떻게 될까?

```kotlin
// 안티패턴: 사용자 ID를 태그로 사용
registry.counter("api.request", "userId", request.userId).increment()
```

사용자가 100만 명이면 Counter 인스턴스가 100만 개 생성된다. 각 Meter 인스턴스가 메모리를 차지하므로, 태그 조합이 무한히 늘어나면 결국 OOM에 도달한다. Micrometer 공식 문서에서도 경고한다. "If you have tag values that are unique for every request... eventually results in OutOfMemory."

이 문제가 찜찜한 이유는, 힙 덤프를 분석해도 원인을 찾기 어렵다는 점이다. Meter 객체 하나하나는 작아서 상위 클래스 목록에 잘 드러나지 않는다. 수십만 개가 분산되어 있으면 Dominator Tree에서도 눈에 띄지 않을 수 있다.

**방어 방법:**

```kotlin
// 1. 태그 상한 설정
registry.config().meterFilter(
    MeterFilter.maximumAllowableTags("api.request", "userId", 100, MeterFilter.deny())
)

// 2. 카디널리티 분리 원칙
// metrics → lowCardinalityKeyValue (집계용, 태그 조합 수천 이하)
// traces/spans → highCardinalityKeyValue (개별 추적용, 제한 없음)
```

`lowCardinalityKeyValue`는 Prometheus 메트릭용으로 태그 조합 수가 적어야 하고, `highCardinalityKeyValue`는 분산 추적(span)에 사용하며 카디널리티 제한이 없다. 이 구분을 무시하고 모든 것을 메트릭 태그에 넣으면 메모리 폭탄이 된다.

## 할당 패턴 개선 vs GC 튜닝 — 어느 쪽이 먼저인가

Slusarski의 Humongous allocation 사례(Part 6에서 상세히 다룸)에서 핵심 교훈은 이것이었다. "애플리케이션이 GC와 잘 동작하도록 바꾸는 것이, GC를 애플리케이션에 맞추려고 튜닝하는 것보다 낫다." 이 원칙은 Kotlin/Spring 맥락에서도 동일하게 적용된다.

GC 튜닝이 먼저인 경우:
- 코드 변경 없이 `-XX:MaxGCPauseMillis`나 힙 크기 조정으로 SLA를 만족할 수 있을 때
- 할당 패턴이 이미 합리적이지만, 워크로드 특성상 GC 전략이 맞지 않을 때 (예: G1 → ZGC 전환)

할당 패턴 개선이 먼저인 경우:
- async-profiler alloc 모드에서 명확한 핫스팟이 보일 때
- 루프 내 불필요한 `copy()`, 과도한 중간 컬렉션 생성, 카디널리티 폭주 같은 코드 레벨 문제가 식별될 때
- GC 튜닝으로는 할당률 자체를 줄일 수 없을 때

실무에서는 두 가지를 동시에 진행하되, 순서를 정하는 기준이 필요하다. 판단 기준은 이것이다. async-profiler alloc flame graph에서 상위 3개 프레임이 전체 할당의 50% 이상을 차지한다면, 코드 수정이 GC 튜닝보다 효과적일 가능성이 높다. 반면, 할당이 고르게 분포되어 있고 특정 핫스팟이 없다면, GC 설정 조정이 현실적인 선택이다.

## 마무리

Kotlin의 편의 기능과 Spring의 추상화 레이어는 개발 생산성을 높여주지만, 그 뒤에서 일어나는 힙 할당을 가려주기도 한다. `copy()`의 객체 생성, Continuation의 상태 머신, Direct Buffer의 네이티브 메모리 점유, Micrometer의 태그 폭주 — 이것들은 GC 로그만 봐서는 원인이 드러나지 않는 문제들이다.

기억해두자. GC 튜닝의 첫 번째 선택지는 "GC를 건드리지 않는 것"이다. 할당 자체를 줄이면 어떤 GC를 쓰든 부담이 줄어든다. 다음 장에서는 이 모든 판단을 체계화한 "튜닝 의사결정 프레임워크"를 정리한다. "튜닝해야 하나 말아야 하나"부터 "했다면 효과를 어떻게 검증하나"까지, 반복 가능한 사고 루프를 완성해보자.
