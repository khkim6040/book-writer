# 5장. 관찰 도구 조합

GC 로그를 봤더니 Full GC가 1시간에 3번 발생한다. 이제 무엇을 해야 할까? 곧바로 힙 덤프를 떠야 할까, 아니면 먼저 확인할 것이 있을까?

힙 덤프는 강력한 도구지만 비용이 크다. 수 GB 힙을 덤프하는 동안 애플리케이션이 멈추고, 분석에도 시간이 걸린다. 무엇보다, "무엇을 찾으러 가는지" 모른 채 힙 덤프를 열면 수백만 개의 객체 앞에서 막막해진다. 그보다는 가벼운 도구로 범위를 좁힌 뒤, 마지막에 힙 덤프로 확인 사격을 하는 편이 낫다.

이 장에서는 GC 로그 너머로 파고들 때 쓸 수 있는 도구들을 "어떤 순서로, 왜 그 도구를" 쓰는지 기준으로 정리한다.

## jstat — 할당률이라는 숫자를 손에 쥐기

가장 먼저 꺼낼 도구는 `jstat`이다. JDK에 기본 포함되어 있고, 실행 중인 JVM에 즉시 붙을 수 있다. 재시작이 필요 없다.

```
$ jstat -gcutil <pid> 5000
  S0     S1     E      O      M     CCS    YGC     YGCT    FGC    FGCT     GCT
  0.00  47.32  62.18  71.05  94.12  91.87   1842   12.431    3    4.208   16.639
  0.00  47.32  84.51  71.05  94.12  91.87   1842   12.431    3    4.208   16.639
  52.11   0.00  11.23  71.38  94.12  91.87   1843   12.438    3    4.208   16.646
  52.11   0.00  39.87  71.38  94.12  91.87   1843   12.438    3    4.208   16.646
  52.11   0.00  68.44  71.38  94.12  91.87   1843   12.438    3    4.208   16.646
  0.00  49.05  05.12  71.52  94.12  91.87   1844   12.445    3    4.208   16.653
```

이 출력에서 읽어야 할 것은 두 가지다.

**첫째, 할당률(Allocation Rate) 계산.** E(Eden) 열을 5초 간격으로 관찰하면 Eden이 얼마나 빠르게 차는지 보인다. 위 출력에서 두 번째 줄(84.51%)과 세 번째 줄(11.23%) 사이에 Young GC가 발생했다. Eden이 100%까지 차는 데 약 10~15초가 걸린다면, Eden 크기가 256MB일 때 할당률은 대략 초당 17~25MB다. 이 숫자가 초당 수백 MB에 달하면 과도한 할당이 의심된다.

**둘째, Old Generation 증가 추세.** O 열이 71.05 → 71.38 → 71.52로 소폭 증가하고 있다. 이 수치가 GC 후에도 계속 올라간다면 메모리 누수를 의심해야 한다. 반면 일정 수준에서 안정된다면 정상적인 Long-lived 객체의 안착이다.

jstat의 한계도 분명하다. "무엇이" 할당되는지는 알 수 없다. 할당률이 높다는 사실만 확인되면, 다음 도구로 넘어가야 한다.

## jcmd VM.native_memory — Off-heap의 지도를 그리기

앞 장에서 다룬 "힙은 정상인데 RSS가 높다" 문제를 만났다면, `jcmd`의 Native Memory Tracking이 필수다. 단, 사전 조건이 있다. JVM 시작 시 `-XX:NativeMemoryTracking=summary` 플래그가 있어야 한다. 오버헤드는 5~10% 수준이므로, 프로덕션에서 장애 대비용으로 미리 켜두는 편이 낫다.

```
$ jcmd <pid> VM.native_memory summary

Native Memory Tracking:
Total: reserved=4521987KB, committed=2847123KB
-                 Java Heap (reserved=2097152KB, committed=2097152KB)
                            (mmap: reserved=2097152KB, committed=2097152KB)
-                     Class (reserved=1103456KB, committed=72384KB)
                            (classes #12847)
                            (  instance classes #11923, array classes #924)
-                    Thread (reserved=215432KB, committed=215432KB)
                            (thread #209)
                            (stack: reserved=214200KB, committed=214200KB)
-                      Code (reserved=253812KB, committed=68924KB)
                            (malloc=6124KB #18942)
                            (mmap: reserved=247688KB, committed=62800KB)
-                        GC (reserved=412580KB, committed=168276KB)
-                  Internal (reserved=31204KB, committed=31204KB)
-                    Symbol (reserved=15632KB, committed=15632KB)
-    Native Memory Tracking (reserved=5248KB, committed=5248KB)
-           Direct Buffers (reserved=287432KB, committed=287432KB)
```

이 출력을 해석해보자.

- **Java Heap**: 2GB committed — `-Xmx2g`와 `-Xms2g`를 동일하게 설정한 경우다.
- **Class(Metaspace)**: 약 70MB committed. 12,847개 클래스가 로드되어 있다.
- **Thread**: 209개 스레드 × 약 1MB = 약 210MB. Tomcat 기본 설정이라면 정상 범위.
- **GC**: 약 164MB. G1의 Remembered Set과 기타 내부 구조가 차지하는 공간이다.
- **Direct Buffers**: 약 280MB. Netty나 NIO를 쓴다면 여기가 클 수 있다.

합산하면 Heap 2GB + Off-heap 약 830MB = 약 2.8GB. 여기에 JVM 자체 구조와 매핑되지 않은 영역을 더하면 RSS 3GB가 설명된다. 이제 "어디서 메모리를 쓰는지"가 보인다. Direct Buffers가 예상보다 크다면 Netty 버퍼 누수를, Thread가 과도하다면 스레드풀 설정을, GC 오버헤드가 크다면 힙 크기와 GC 알고리즘 선택을 재검토하면 된다.

## jcmd JFR.start — 재시작 없이 프로파일링 시작하기

Java Flight Recorder(JFR)는 JDK 11부터 오픈소스로 풀린 프로파일링 도구다. 가장 큰 장점은 프로덕션 상시 가동이 가능하다는 점이다. 오버헤드가 1% 미만으로 설계되어 있어, 항공기의 블랙박스처럼 항상 켜두는 것이 권장된다.

문제가 발생한 시점에 JFR이 이미 돌고 있지 않더라도 괜찮다. `jcmd`로 즉시 시작할 수 있다.

```
# 녹화 시작 (60초 동안, 디스크에 저장)
$ jcmd <pid> JFR.start name=diagnosis duration=60s filename=/tmp/diagnosis.jfr

# 이미 실행 중인 녹화를 즉시 덤프
$ jcmd <pid> JFR.dump name=continuous filename=/tmp/snapshot.jfr

# 녹화 목록 확인
$ jcmd <pid> JFR.check
```

녹화된 `.jfr` 파일은 JDK Mission Control(JMC)로 열어 분석한다. GC 관점에서 주목할 이벤트들은 다음과 같다.

- `jdk.GarbageCollection`: 각 GC 이벤트의 원인, 소요 시간, 수집된 바이트
- `jdk.GCPhasePause`: STW pause의 정확한 duration
- `jdk.ObjectAllocationInNewTLAB` / `jdk.ObjectAllocationOutsideTLAB`: 할당 핫스팟 식별
- `jdk.OldObjectSample`: 오래 살아남은 객체의 할당 스택트레이스

JFR의 가치는 "사후 분석"에 있다. 장애가 발생한 시점의 녹화를 나중에 꺼내 볼 수 있으므로, "재현이 안 되는" 간헐적 문제에 특히 강하다. 2024년 현재 실무에서의 합의는 "JFR 상시 + 문제 발생 시 async-profiler로 deep dive"라는 조합이다.

## async-profiler — 할당의 범인을 찾아내기

GC 로그와 jstat으로 "할당이 과도하다"는 사실을 확인했다면, 이제 "누가 할당하는가"를 알아야 한다. async-profiler는 이 질문에 가장 정확하게 답하는 도구다.

Piotr Slusarski는 async-profiler 활용법을 정리하며 이렇게 표현했다. "항공 산업에는 flight recorder가 있고, JVM에는 async-profiler가 있다." 이 도구가 특별한 이유는 safepoint bias 없이 프로파일링한다는 점이다. JVM의 일반적인 프로파일링은 safepoint에서만 스택을 수집하므로 편향이 생기지만, async-profiler는 OS 시그널 기반으로 동작해 이 문제를 피한다.

단, 정확한 스택트레이스를 얻으려면 JVM 옵션이 필요하다.

```
-XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints
```

이 플래그 없이도 동작하지만, 프레임이 누락되거나 부정확해질 수 있다. 프로덕션에서 장애 대비용으로 미리 설정해두자.

**alloc 모드 — GC 압박의 원인 추적:**

```
$ ./profiler.sh -e alloc -d 30 -f /tmp/alloc-flamegraph.html <pid>
```

이 명령은 30초 동안 할당 이벤트를 수집해 flame graph로 출력한다. flame graph를 열면 x축이 스택 프레임, y축이 호출 깊이, 너비가 해당 프레임에서의 할당 크기 비율을 나타낸다.

실제로 이 flame graph를 해석하는 방법을 살펴보자. 너비가 가장 넓은 상위 프레임이 할당의 핫스팟이다. 예를 들어 `com.example.OrderService.processOrder` 아래에 `java.util.Arrays.copyOf`가 넓게 나타난다면, ArrayList의 동적 확장이 대량 할당을 유발하고 있다는 뜻이다. 초기 capacity를 적절히 설정하면 할당을 줄일 수 있다.

**wall-clock 모드 — 분산 시스템이라면 이쪽부터:**

```
$ ./profiler.sh -e wall -d 30 -f /tmp/wall-flamegraph.html <pid>
```

Slusarski가 강조한 것처럼, 분산 시스템에서는 CPU 모드보다 wall-clock 모드를 먼저 쓰는 편이 낫다. CPU 모드는 CPU를 점유하는 시간만 측정하므로, 네트워크 I/O나 lock 대기처럼 "아무것도 안 하면서 시간을 쓰는" 구간이 보이지 않는다. GC pause 자체도 wall-clock 모드에서 명확히 드러난다.

## jmap -histo — 가볍게 한 번 훑어보기

힙 덤프를 뜨기 전, 빠르게 "어떤 클래스의 인스턴스가 많은가"를 확인하고 싶을 때 `jmap -histo`를 쓴다.

```
$ jmap -histo <pid> | head -15

 num     #instances         #bytes  class name (module)
-------------------------------------------------------
   1:       2847123      182215872  [B (java.base)
   2:       2103847       67323104  java.lang.String (java.base)
   3:        984521       47257008  java.util.HashMap$Node (java.base)
   4:        723456       34725888  com.example.dto.OrderItemDto
   5:        651234       26049360  java.util.ArrayList (java.base)
   6:        512345       20493800  [Ljava.lang.Object; (java.base)
   7:        498234       15943488  java.util.concurrent.ConcurrentHashMap$Node
   8:        432156       13828992  com.example.cache.ProductEntry
   9:        312456        9998592  java.util.LinkedList$Node (java.base)
  10:        287654        9204928  com.example.event.AuditEvent
```

이 출력에서 주목할 점은 비즈니스 클래스의 등장이다. `[B`(byte 배열)나 `String`이 상위에 있는 것은 정상이다. 하지만 `OrderItemDto`가 72만 개, `ProductEntry`가 43만 개 존재한다면 의문을 가져야 한다. 요청 처리용 DTO가 이렇게 많이 동시에 살아 있는 것은 어딘가에서 참조를 붙잡고 있다는 신호일 수 있다.

`jmap -histo`는 힙 덤프보다 훨씬 가볍지만, 주의할 점이 있다. 실행 순간 STW가 발생할 수 있다. 그리고 "누가 참조하는지"는 알 수 없다. 참조 체인을 추적하려면 결국 힙 덤프가 필요하다.

## 힙 덤프 분석 — 무엇을 찾으러 갈지 먼저 정하기

이제 앞선 도구들로 범위를 좁혔다고 가정하자. "OrderItemDto가 비정상적으로 많다", "Old Gen이 계속 증가한다" 같은 가설이 세워진 상태에서 힙 덤프를 뜬다.

Mitchell과 Sevitsky가 2003년 ECOOP에서 발표한 LeakBot 논문의 핵심 아이디어는 이것이다. 두 시점의 힙 스냅샷을 비교해 "성장하는 데이터 구조"를 자동으로 찾아낸다. Eclipse MAT(Memory Analyzer Tool)의 Dominator Tree는 이 원리를 활용한다.

**Dominator Tree와 Retained Size 이해하기:**

Retained Size란 "이 객체를 제거하면 함께 해제되는 메모리의 총합"이다. Lengauer와 Tarjan이 1979년에 제안한 Dominator 알고리즘이 이 계산의 기반이다. MAT에서 Dominator Tree를 열면, Retained Size가 큰 순서대로 객체가 정렬된다. 이것이 "메모리를 가장 많이 붙잡고 있는 범인"의 후보 목록이다.

힙 덤프 분석의 순서를 정리하면 다음과 같다.

1. **가설 수립**: 앞선 도구들의 결과를 바탕으로 "무엇을 찾을지" 결정
2. **시점 A/B 비교**: 문제 발생 전후의 덤프 두 장을 비교 (MAT의 "Compare Baskets")
3. **Dominator Tree**: Retained Size 상위 객체에서 비정상적 크기를 식별
4. **GC Roots까지의 경로**: "누가 이 객체를 살려두는가"를 Shortest Paths to GC Roots로 추적
5. **원인 확정**: 코드에서 해당 참조를 붙잡는 지점을 찾아 수정

가설 없이 힙 덤프를 열면 찜찜한 상태로 시간만 흐른다. "jstat에서 Old Gen이 계속 올라갔고, jmap -histo에서 ProductEntry가 43만 개였으니, 이 클래스의 Retained Size와 참조 체인을 확인하겠다"처럼 목표가 있어야 분석이 수렴한다.

## APM과 Grafana — 상시 모니터링의 눈

개별 도구로 장애를 파고드는 것과 별개로, 상시 모니터링 체계가 필요하다. GC 문제는 서서히 악화되다가 임계점에서 폭발하는 경우가 많기 때문이다.

Spring Boot + Micrometer + Prometheus + Grafana 조합은 한국 스타트업에서 사실상 표준이 되었다. 설정은 간단하다.

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: prometheus, health
  metrics:
    tags:
      application: order-service
```

Micrometer가 자동으로 수집하는 GC 관련 지표들:

- `jvm.gc.pause`: GC 일시정지 시간 (cause, action 태그 포함)
- `jvm.gc.memory.promoted`: Old Gen으로 승격된 바이트
- `jvm.gc.memory.allocated`: Young Gen에 할당된 바이트
- `jvm.gc.overhead`: 전체 시간 대비 GC가 차지한 비율

Grafana 대시보드에서 설정할 알림 기준:

- `jvm.gc.overhead` > 10% 지속 5분 → 경고
- `jvm.gc.pause` p99 > 500ms → 경고
- `jvm.memory.used{area="heap"}` / `jvm.memory.max{area="heap"}` > 85% 지속 10분 → 경고

다만 APM의 한계도 인식해야 한다. Pinpoint나 Datadog 같은 APM은 GC 지표를 수집하지만, 샘플링 간격이 보통 10~60초다. 수십 밀리초짜리 GC pause는 이 간격 사이에 묻혀 평균값으로 희석된다. p99 레이턴시가 중요한 서비스라면 GC 로그 자체를 파싱하는 것이 가장 정밀하다. APM은 "이상 징후를 감지하는 1차 필터" 역할이고, 정밀 분석은 GC 로그와 이 장에서 다룬 도구들의 몫이다.

## 도구 선택의 순서 — 언제 무엇을 꺼내는가

정리하면, GC 문제 조사의 흐름은 다음과 같다.

1. **GC 로그** (Part 4): 문제의 존재와 유형을 확인한다
2. **jstat**: 할당률과 Old Gen 추세를 실시간으로 본다
3. **jcmd VM.native_memory**: Off-heap 문제인지 판별한다
4. **async-profiler alloc 모드**: 할당의 코드 레벨 범인을 찾는다
5. **jmap -histo**: 클래스별 인스턴스 분포를 빠르게 확인한다
6. **힙 덤프 + MAT**: 참조 체인을 추적해 누수 원인을 확정한다
7. **JFR**: 시간 축을 따라 이벤트를 상관 분석한다

이 순서가 절대적인 것은 아니지만, "가벼운 것부터 무거운 것으로" 진행한다는 원칙은 지키는 편이 낫다. 힙 덤프를 뜨는 순간 서비스에 영향이 가고, 분석에도 시간이 걸린다. 가벼운 도구로 가설을 충분히 좁힌 뒤에 무거운 도구를 꺼내야 효율적이다.

## 마무리

도구를 아는 것과 도구를 순서대로 쓸 줄 아는 것은 다른 능력이다. jstat, jcmd, async-profiler, JFR, jmap, 힙 덤프 — 각각은 특정 질문에 답하도록 설계되어 있다. "할당이 빠른가?"에는 jstat이, "어디서 할당하는가?"에는 async-profiler가, "누가 붙잡고 있는가?"에는 힙 덤프가 답한다. 질문이 명확하면 도구 선택도 명확해진다.

다음 장에서는 이 도구들을 실제 장애 시나리오에 투입한다. 5가지 대표적인 장애 패턴에서 "증상을 보고 → 도구를 골라 → 원인을 확정하는" 플레이북을 따라가 보자.
