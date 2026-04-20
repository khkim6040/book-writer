# 웹 리서치: 백엔드 개발자가 알아야 할 JVM과 GC

## Part 1: 실전 GC 장애 포스트모템

### 자료 1: Uber — Tricks of the Trade: Tuning JVM Memory for Large-scale Services
- 출처: https://www.uber.com/en-MT/blog/jvm-tuning-garbage-collection/
- 저자/날짜: Uber Engineering, 2023
- 핵심 주장:
  - HDFS NameNode(160GB 힙)에서 Young Gen을 7.4GB→16GB로 늘리자 Max GC time이 22초→1.5초로 감소, 처리량 50% 향상
  - Hive Metastore(50GB 힙)에서 잘못된 메트릭 데몬(1ms backoff)이 400Mbps 속도로 가비지를 생성, GC 횟수 2,258→143으로 감소
  - Presto Coordinator(200GB 힙)에서 String Deduplication 비활성화 후 GC pause time이 6.59%→3%로 절반 감소, 에러율 2.5%→0.73%
  - G1 GC는 200GB 힙에서 약 150GB의 off-heap 메모리를 추가로 요구하여 CMS보다 성능이 떨어짐
  - C4(Zing)는 650GB 힙에서도 대부분 3ms 미만 pause, CMS/G1은 300-450GB에서 고전
- 인용 가능한 구절:
  - "When GC pauses exceeds 100 milliseconds frequently, performance suffers and GC tuning is usually needed"
  - "ParNew GC time increases significantly when the Old Generation size increases"
  - Young Generation은 "20 to 50 percent of the total heap size"를 권장
- 관련 섹션: GC 튜닝 의사결정 프레임워크, G1 vs 대안 GC 비교

### 자료 2: Netflix — Introducing jvmquake (Garbage Collecting Unhealthy JVMs)
- 출처: https://netflixtechblog.medium.com/introducing-jvmquake-ec944c60ba70
- 저자/날짜: Netflix Technology Blog, 2019
- 핵심 주장:
  - JVM이 OOM은 아니지만 GC에 과도한 시간을 소비하는 "grey failure" 상태를 탐지
  - GC spiral of death: GC를 반복하지만 유용한 작업은 거의 수행하지 않는 상태
  - 30초 기본 임계값으로 GC 불안정 감지, SIGKILL 전에 의도적으로 heap을 OOM시켜 heap dump 수집 가능
  - Netflix의 대규모 Cassandra/Elasticsearch 클러스터에서 수십 건의 장애를 수 분 내 완화
  - runtime_weight 파라미터로 throughput 목표 조정 가능 (weight=2이면 33% throughput 목표)
- 인용 가능한 구절:
  - "For any given workload, a JVM should spend a significant fraction of its time running program code, not pausing for GC"
  - jvmquake는 "GC spirals of death" 감지 알고리즘을 추가한 것이 핵심 혁신
- 관련 섹션: K8s 환경 GC 문제, OOMKilled 패턴, 프로덕션 운영 전략

### 자료 3: Netflix — Bending Pause Times with Generational ZGC
- 출처: https://netflixtechblog.com/bending-pause-times-to-your-will-with-generational-zgc-256629c9386b
- 저자/날짜: Netflix Technology Blog, 2024년 5월
- 핵심 주장:
  - Netflix 핵심 스트리밍 서비스 절반 이상이 JDK 21 + Generational ZGC로 전환
  - GRPC/DGS Framework 서비스에서 GC pause가 거의 0에 수렴, 타임아웃 에러율 눈에 띄게 감소
  - 비세대별 ZGC 대비 CPU 활용률 약 10% 개선
  - Array pooling 우회책 제거로 수백 MB 메모리 절약
  - 명시적 튜닝 없이 이 결과를 달성 — allocation stall은 드물며 G1 평균 pause보다 짧음
- 인용 가능한 구절:
  - "Pause times dropped to near-zero, even under heavy load"
  - "No explicit tuning has been required to achieve these results"
  - "Removing pauses as a concern allowed Netflix to remove array pooling mitigations"
- 관련 섹션: ZGC 실전 적용, GC 선택 의사결정, JDK 21 마이그레이션

### 자료 4: LinkedIn — Tuning Espresso's JVM Performance
- 출처: https://engineering.linkedin.com/blog/2016/01/tuning_espresso_jvm
- 저자/날짜: LinkedIn Engineering, 2016
- 핵심 주장:
  - CMS에서 G1으로 전환하여 평균 pause time 150ms→50ms로 감소
  - 피크 트래픽 시 데이터 라우팅 레이어에서 GC 성능 문제 해결
  - CMS의 fragmentation 문제를 G1이 해결
  - front-end latency spike 사건이 유의미하게 감소
- 관련 섹션: G1 GC 특성과 튜닝, CMS→G1 마이그레이션 사례

### 자료 5: Discord — Java에서 Go 마이그레이션 (GC 원인)
- 출처: SystemDR Substack (원본: Discord Engineering Blog, 2020)
- 저자/날짜: Discord Engineering, 2020
- 핵심 주장:
  - Java 기반 Read States 서비스에서 2분마다 2-5분간 latency spike 발생
  - G1GC major collection이 원인
  - 결국 Go로 마이그레이션하여 문제 해결
- 관련 섹션: GC가 비즈니스에 미치는 영향, GC 선택의 한계

---

## Part 2: G1 GC / ZGC 로그 해석

### 자료 6: GCeasy — Understanding G1 GC Log Format
- 출처: https://blog.gceasy.io/understanding-g1-gc-log-format/
- 저자/날짜: GCeasy Blog
- 핵심 주장:
  - Young GC 로그 예시: `[GC pause (G1 Evacuation Pause) (young), 0.02 secs]`
  - Eden/Survivor/Heap 변화량 읽는 법: `Eden: 12.0M(12.0M)->0.0B(14.0M)`
  - Full GC Allocation Failure: `real=9.74 secs`는 심각한 pause
  - Metaspace 라인: `2776K->2776K(1056768K)` — 안정적이면 문제 없음
  - 권장 로깅 옵션: `-Xloggc:/path/gc.log -XX:+PrintGCDetails -XX:+PrintGCDateStamps` (JDK 8), `-Xlog:gc*` (JDK 9+)
- 인용 가능한 구절:
  - "G1 GC log has lot of gory details" — 전용 분석 도구(GCeasy 등) 사용 권장
  - 타임스탬프는 "JVM startup 이후 경과 시간"을 나타냄
- 관련 섹션: GC 로그 읽기 실습, 트러블슈팅 방법론

### 자료 7: Sematext / Last9 — Java GC Logs Analysis
- 출처: https://sematext.com/blog/java-garbage-collection-logs/ / https://last9.io/blog/java-gc-logs/
- 저자/날짜: 2024
- 핵심 주장:
  - JDK 9+ unified logging: `-Xlog:gc*:file=gc.log:time,uptime,level,tags`
  - 태그 기반 필터링: `gc`, `gc,start`, `gc,heap`, `gc,phases` 등
  - GC 로그 디스크 I/O가 STW pause를 연장할 수 있음 (LinkedIn 사례: 11초+ pause)
  - 로그 파일 로테이션 설정 필수: `-Xlog:gc*:file=gc.log::filecount=10,filesize=10m`
- 관련 섹션: GC 로그 설정, 프로덕션 로깅 best practice

---

## Part 3: JDK 21 GC 개선사항

### 자료 8: kstefanj — JDK 21: The GCs Keep Getting Better
- 출처: https://kstefanj.github.io/2023/12/13/jdk-21-the-gcs-keep-getting-better.html
- 저자/날짜: Stefan Johansson (Oracle GC Team), 2023년 12월
- 핵심 주장:
  - Generational ZGC는 단일 세대 ZGC(JDK 17) 대비 throughput 약 10% 향상
  - G1/Parallel은 JDK 17→21 간 소폭 개선 ("a few milliseconds" pause 절감)
  - JDK 8→17 간의 대폭 개선에 비해 17→21은 점진적 — "pretty well oiled by now"
  - G1의 JDK 20 최적화: marking bitmap을 2개→1개로 줄여 "significant" 메모리 절약
- 인용 가능한 구절:
  - "The gain since JDK 17 is not that big, but still a slight increase"
  - Generational ZGC의 "biggest advantage is that it significantly reduces allocation stalls"
- 관련 섹션: JDK 버전별 GC 비교, 마이그레이션 의사결정

### 자료 9: Thomas Schatzl — JDK 21 G1/Parallel/Serial GC Changes
- 출처: https://tschatzl.github.io/2023/08/04/jdk21-g1-parallel-gc-changes.html
- 저자/날짜: Thomas Schatzl (Oracle), 2023년 8월
- 핵심 주장:
  - Full GC 시 humongous object 이동 가능 — 단편화로 인한 OOM 방지 (이전에는 불가)
  - Hot Card Cache 제거 — Java 힙 크기의 약 0.2% native memory 절약
  - 수천 스레드 앱에서 TLAB teardown/setup 병렬화로 pause time 감소
  - Preventive GC 완전 제거
  - JDK 21에서 총 약 250건의 Hotspot GC 변경사항 반영
- 인용 가능한 구절:
  - "While JDK 20 and below strictly never moved humongous objects, this restriction has been lifted for last-ditch full collections"
- 관련 섹션: G1 내부 동작 변화, humongous object 처리, JDK 21 마이그레이션 가이드

### 자료 10: OpenJDK — JEP 439: Generational ZGC
- 출처: https://openjdk.org/jeps/439
- 저자/날짜: OpenJDK, 2023
- 핵심 주장:
  - Young/Old 세대 분리로 young object를 더 빈번하게 수집
  - Allocation stall(할당 지연) 발생 가능성을 크게 줄임
  - 활성화: `-XX:+UseZGC -XX:+ZGenerational` (JDK 21), JDK 23부터 기본값
  - 전체 힙을 매번 고려하지 않아 CPU 자원 절약
- 관련 섹션: ZGC 아키텍처, GC 선택 가이드

---

## Part 4: 컨테이너/K8s와 JVM 상호작용

### 자료 11: Datadog — Java on Containers: A Guide to Efficient Deployment
- 출처: https://www.datadoghq.com/blog/java-on-containers/
- 저자/날짜: Datadog Blog, 2024
- 핵심 주장:
  - `-XX:+UseContainerSupport`는 JDK 10부터 기본 활성화, pod limit을 JVM이 인식
  - `-XX:MaxRAMPercentage`는 컨테이너 가용 메모리의 백분율로 힙 크기 설정
  - `-Xmx`와 `-Xms` 설정 시 MaxRAMPercentage가 무시됨 — 혼용 주의
  - JVM 메모리 = Heap + Metaspace + Code Cache + Thread Stacks + Direct Buffers + GC overhead
  - 컨테이너 limit은 -Xmx보다 반드시 크게 설정해야 OOMKilled 방지
- 관련 섹션: 컨테이너 환경 JVM 설정, 메모리 산정 공식

### 자료 12: 컨테이너 메모리 오버헤드 계산 공식
- 출처: https://oneuptime.com/blog/post/2026-02-09-container-memory-overhead-java-kubernetes/view / https://www.atamanroman.dev/jvm-memory-settings-container-environment/
- 저자/날짜: 2024-2026
- 핵심 주장:
  - 공식: `Container Limit = Xmx + 256MB(metaspace) + 256MB(code cache) + (threads x 1MB) + 256MB(buffers) + 512MB(overhead)`
  - 일반적으로 힙의 25-50% 여유분(headroom) 권장
  - MaxRAMPercentage 사용 시 75%가 안전한 상한선 (나머지 25%를 native memory에 할당)
  - RSS는 JVM이 페이지를 처음 터치할 때 증가 — minor fault로 가상→물리 매핑
  - cgroup limit 초과 = OOMKill (Java OOM과 별개)
- 인용 가능한 구절:
  - "Leaving not enough space for native memory will result in cgroups OOMKill"
  - "Off-heap usage includes metaspace, threads, GC collector, modules loading, shared libraries"
- 관련 섹션: 컨테이너 메모리 설정 실전 가이드, OOMKilled 디버깅

### 자료 13: Liveness Probe와 GC Pause 충돌
- 출처: https://www.javacodegeeks.com/2025/01/optimizing-java-in-kubernetes-resource-management-scaling.html / https://xebia.com/blog/guide-kubernetes-jvm-integration/
- 저자/날짜: 2024-2025
- 핵심 주장:
  - GC pause가 liveness/readiness probe timeout을 초과하면 pod 재시작 루프 발생
  - 해결: `failureThreshold`를 5 이상으로, `timeoutSeconds` 증가
  - G1 Full GC나 ZGC allocation stall이 probe 실패 원인이 될 수 있음
  - 대안: startup probe 활용, initialDelaySeconds 충분히 설정
- 관련 섹션: K8s 운영 트러블슈팅, GC pause와 인프라 상호작용

---

## Part 5: Kotlin/Spring 특화 할당 패턴

### 자료 14: Kotlin Coroutine Continuation 할당과 메모리
- 출처: https://discuss.kotlinlang.org/t/coroutine-memory-management-issue/10089 / https://github.com/Kotlin/kotlinx.coroutines/issues/2564
- 저자/날짜: Kotlin Discussions, 2020-2023
- 핵심 주장:
  - suspend 함수는 ContinuationImpl 상태 머신을 생성, 속성으로 객체 참조를 보유
  - 프로파일러에서 `suspendImpl` 변형이나 `kotlin.coroutines` 패키지 익명 클래스로 나타남
  - Dispatchers.Default에서 blocking I/O 수행 시 스레드 고갈 → 간접적 메모리 압박
  - coroutine 1.4.x에서 메모리 누수 버그 보고 (이후 수정)
- 관련 섹션: Kotlin 코루틴 힙 영향, WebFlux 환경 프로파일링

### 자료 15: Kotlin Data Class vs Inline Value Class 할당 오버헤드
- 출처: https://medium.com/@sachinmalik413/boosting-performance-in-kotlin-inline-value-classes-vs-data-classes-and-extension-functions-8631b39ccff4 / https://docs.bswen.com/blog/2026-02-22-kotlin-value-class-boxing/
- 저자/날짜: 2024-2026
- 핵심 주장:
  - data class의 `copy()`는 매번 새 객체 생성 — 루프 내 과도한 copy시 GC 압박
  - inline value class는 boxing 없으면 힙 할당 제로, 하지만 generics/nullable/polymorphism 시 boxing 발생
  - 대량 컬렉션에서 data class 인스턴스화는 유의미한 메모리 사용 + 빈번한 GC 유발
  - value class erasure는 boxing이 발생하기 전까지만 zero-cost
- 관련 섹션: Kotlin 특화 할당 패턴, 성능 최적화 기법

### 자료 16: Micrometer Cardinality Explosion OOM
- 출처: https://github.com/micrometer-metrics/micrometer/issues/3038 / https://docs.micrometer.io/micrometer/reference/concepts/high-cardinality-tags-detector.html
- 저자/날짜: Micrometer GitHub Issues, 2022-2024
- 핵심 주장:
  - 요청마다 고유한 tag(userID, requestID 등) 사용 시 Meter 수 폭발 → OOM
  - `MeterFilter#maximumAllowableTags`로 태그 상한 설정 가능
  - Observation API에서 `lowCardinalityKeyValue`(metrics용)와 `highCardinalityKeyValue`(span용) 분리가 핵심
  - High Cardinality Tags Detector로 사전 감지 가능
  - Spring Integration + Micrometer 조합에서 dynamic flow로 인한 메모리 누수 보고
- 인용 가능한 구절:
  - "If you have tag values that are unique for every request, with every request new metrics are created...eventually results in OutOfMemory"
- 관련 섹션: Spring Boot 메트릭 설정, Observability와 GC의 관계

---

## Part 6: GC 튜닝 의사결정 프레임워크

### 자료 17: GCeasy — Simple & Effective G1 GC Tuning Tips
- 출처: https://blog.gceasy.io/simple-effective-g1-gc-tuning-tips/
- 저자/날짜: GCeasy Blog
- 핵심 주장:
  - 대부분의 경우 `-XX:MaxGCPauseMillis=200` 하나로 충분
  - MaxGCPauseMillis는 soft goal — 너무 공격적으로 설정하면 빈번한 수집 또는 Full GC 유발
  - 먼저 GC 로깅 활성화 → 기준선 측정 → 필요시에만 튜닝
  - 외부 요인(더 많은 RAM, 빠른 CPU, 새 JVM 버전) 먼저 고려
  - over-tuning(너무 많은 플래그)이 오히려 성능 저하 유발 가능
- 인용 가능한 구절:
  - "Setting MaxGCPauseMillis too aggressively can lead to more frequent collections or even full GC cycles"
- 관련 섹션: 튜닝 판단 기준, "튜닝하지 않을 때" 가이드

### 자료 18: 실전 GC 튜닝 검증 방법론
- 출처: https://prgrmmng.com/tuning-garbage-collectors-for-throughput-vs-latency / https://developersvoice.com/blog/java/java-performance-tuning-playbook-jvm-gc-jit/
- 저자/날짜: 2024-2025
- 핵심 주장:
  - Throughput vs Latency 트레이드오프를 명확히 정의한 후 튜닝
  - 합성 벤치마크가 아닌 실제 워크로드로 검증 필수
  - 통계적 유의성 검정으로 실제 개선과 랜덤 변동 구분
  - 24시간 프로덕션 JFR 녹화로 다양한 부하 단계에서의 안정성 확인
  - 기본값(default)으로 시작, 측정 결과에 따라 한 번에 하나씩 변경
- 관련 섹션: A/B 테스트 방법론, 튜닝 워크플로우

---

## Part 7: Observability 도구

### 자료 19: Krzysztof Slusarski — Async-profiler Manual by Use Cases
- 출처: https://krzysztofslusarski.github.io/2022/12/12/async-manual.html
- 저자/날짜: Krzysztof Slusarski, 2022년 12월
- 핵심 주장:
  - 기본 명령: `./profiler.sh -e <event> -d <duration> -f <output> <pid>`
  - wall-clock 모드: 분산 시스템에서 I/O wait 포함 전체 시간 측정 — CPU 모드보다 먼저 사용할 것
  - alloc 모드: GC 압박 원인 식별에 핵심
  - 연속 프로파일링: `./profiler.sh -e wall --loop 1m -f profile-%t.jfr <pid>`
  - JVM attach 시 JDK-8212155 크래시 위험 존재
  - 필수 플래그: `-XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints`
  - Flame graph에서 "top methods"가 실제 리소스 소비자
- 인용 가능한 구절:
  - "If your goal is to optimize time, and you use external systems...start with wall-clock mode"
  - "The aviation business has a flight recorder on every plane" — 연속 프로파일링의 비유
- 관련 섹션: 프로파일링 도구 실전 사용법, Flame graph 해석

### 자료 20: jcmd / JFR 프로덕션 활용
- 출처: https://access.redhat.com/solutions/662203 / https://copyprogramming.com/howto/profiling-a-running-java-application-in-command-line
- 저자/날짜: Red Hat / 2024-2026
- 핵심 주장:
  - `jcmd <PID> JFR.start`로 재시작 없이 on-demand 프로파일링 가능
  - JFR은 JDK에 내장, 추가 도구 설치 불필요
  - jstat으로 GC 통계 모니터링: 세대별 사용량, GC 횟수/시간
  - JDK Mission Control(JMC)로 JFR 녹화 분석
  - async-profiler JFR 출력은 JMC와 완전 호환
- 관련 섹션: 모니터링 도구 체인, 프로덕션 진단 워크플로우

---

## Part 8: Metaspace / Native Memory OOM

### 자료 21: Jean-Philippe Bempel — Chasing a Metaspace Leak
- 출처: https://jpbempel.github.io/2023/12/01/metaspaceleak.html
- 저자/날짜: Jean-Philippe Bempel, 2023년 12월
- 핵심 주장:
  - 원인: `Instrumentation.retransformClasses()` + `catch (Throwable t)` 조합에서 constant pool 항목이 retransform마다 2개씩 증가
  - 진단 도구: `jcmd <pid> VM.metaspace`, JFR, `-Xlog:redefine*`
  - 로그에서 `old_cp_len=3871...merge_cp_len=3873, index_map_len=2`로 선형 증가 확인
  - 클래스 수는 안정적이어서 전형적 classloader leak과는 다른 패턴
  - 수정: constant pool 비교/병합 시 Throwable 클래스를 unresolved로 처리
  - `-XX:MaxMetaspaceSize=128M`으로 제한하여 빠른 실패 유도 가능
- 인용 가능한 구절:
  - "Class count remained stable, ruling out classloader leaks"
  - constant pool merge에서 "pre-resolved Throwable entry wouldn't match unresolved entries"
- 관련 섹션: Metaspace OOM 디버깅, APM 에이전트와 JVM 상호작용

### 자료 22: Classloader Leak 패턴과 Spring DevTools
- 출처: https://blog.heaphero.io/the-dreaded-classloader-leak-when-dynamic-code-loading-goes-wrong/ / https://github.com/spring-projects/spring-boot/issues/27987
- 저자/날짜: HeapHero / Spring Boot GitHub, 2022-2023
- 핵심 주장:
  - 하나의 live object가 child class의 변수를 참조하면 해당 classloader 전체가 GC 불가
  - Spring DevTools: 빈번한 재배포 사이클에서 classloader 누적
  - Dynamic proxy(Hibernate, Spring AOP): 런타임 클래스 생성이 Metaspace 압박
  - WAR 배포 in standalone Tomcat에서 Metaspace 누수 보고 (Spring Boot #27987)
  - ThreadLocal + static 조합이 classloader leak의 흔한 원인
  - Micrometer 이슈 #7184: static ThreadLocal in DoubleFormat으로 classloader leak 발생
- 관련 섹션: Metaspace OOM 원인 분류, 개발환경 vs 프로덕션 차이

---

## Part 9: G1 Humongous Allocation과 단편화

### 자료 23: Krzysztof Slusarski — To Tune or Not to Tune? G1GC vs Humongous Allocation
- 출처: https://krzysztofslusarski.github.io/2020/11/10/humongous.html
- 저자/날짜: Krzysztof Slusarski, 2020
- 핵심 주장:
  - Humongous = region 크기의 절반 초과 객체 (주로 대형 배열)
  - Region size를 4MB→8MB로 늘려도 72개 region spike가 640개 중 635개를 점유 → Full GC 유발
  - GC 튜닝보다 애플리케이션 변경을 권장: "change our application to work better with GC"
  - 실전 수정: Hazelcast 캐시 교체, 40MB 파일 업로드를 별도 서비스로, Hibernate FetchType.EAGER→SELECT, 100MB 응답을 chunked 전송으로
  - 탐지: async-profiler 2.0+나 JFR로 할당 소스 스택 트레이스 추적
- 인용 가능한 구절:
  - "Change our application to work better with GC — instead of tuning GC for the application"
  - "Application changes require deployment but provide lasting solutions"
- 관련 섹션: Humongous 할당 패턴, 애플리케이션 레벨 최적화

### 자료 24: Microsoft — What's the Deal with Humongous Objects in Java?
- 출처: https://devblogs.microsoft.com/java/whats-the-deal-with-humongous-objects-in-java/
- 저자/날짜: Microsoft Java Team, 2023
- 핵심 주장:
  - 80GB 힙/32MB region → 16MB 초과 객체가 humongous
  - Humongous region은 평균 56.25%만 사용, 나머지는 낭비
  - 실측: 14.4GB 데이터가 25.6GB 힙 공간 점유 (11.2GB 낭비)
  - 극단 사례: 60GB 실제 데이터에 112.94GB 필요 → 즉시 OOM
  - 진단 GC 로그 옵션: `-Xlog:gc*,gc+ref=debug,gc+phases=debug,gc+age=trace,safepoint`
  - 완화: 객체 크기 축소, region size 조정(`-XX:G1HeapRegionSize=`), 대안 GC 고려
- 인용 가능한 구절:
  - "G1 considers all objects bigger than one-half of a memory region to be humongous objects"
  - "14.4 GB of data in humongous objects occupies 25.6 GB of heap space, with 11.2 GB of unusable space"
- 관련 섹션: G1 메모리 낭비 패턴, Humongous 임계값 계산

---

## Part 10: Heap Leak 디버깅

### 자료 25: Freshworks — Debugging a Memory Leak in Production
- 출처: https://medium.com/freshworks-engineering-blog/debugging-a-memory-leak-in-production-215a28173750
- 저자/날짜: Freshworks Engineering, 2024
- 핵심 주장:
  - JobExecutor를 Spring-managed에서 runtime 인스턴스화로 리팩토링 후 close() 미호출 → 누수
  - 느린 요청 기반 누수: 트래픽 양에 비례하여 서서히 증가
  - Heap dump 비교(시점 A vs B)로 누적 객체 식별
  - Eclipse MAT(Memory Analyzer Tool)로 retention path 분석
- 관련 섹션: 메모리 누수 디버깅 워크플로우, 프로덕션 heap dump 분석

### 자료 26: Spring Cloud Gateway / Reactor Netty 메모리 누수
- 출처: https://github.com/spring-cloud/spring-cloud-gateway/issues/171 / https://github.com/reactor/reactor-netty/issues/3274
- 저자/날짜: GitHub Issues, 2018-2024
- 핵심 주장:
  - Netty의 pooled direct ByteBuf에서 release() 미호출 → 누수
  - `io.netty.leakDetection.level=paranoid` 활성화로 누수 지점 추적 (성능 영향 큼)
  - Spring Cloud Gateway(Netty 기반)에서 반복적으로 보고된 문제
  - Direct memory 누수는 heap dump에 나타나지 않음 — Native Memory Tracking 필요
  - Spring Boot Actuator `/heapdump` 엔드포인트로 간편 수집 가능
- 인용 가능한 구절:
  - "ByteBuf.release() was not called before the buffer was garbage-collected"
- 관련 섹션: Direct Memory OOM, Netty/WebFlux 환경 트러블슈팅

### 자료 27: GetYourGuide — How We Find and Fix OOM and Memory Leaks
- 출처: https://www.getyourguide.careers/posts/find-and-fix-oom-and-memory-leaks-in-java-services
- 저자/날짜: GetYourGuide Engineering, 2024
- 핵심 주장:
  - Heap snapshot 비교로 문제가 메모리 누수가 아닌 과도한 스레드 수였음을 발견
  - Spring Boot의 스레드 생성 패턴이 예상 외 메모리 소비 원인
  - OOM과 메모리 누수를 구분하는 진단 프로세스의 중요성
  - `-XX:+HeapDumpOnOutOfMemoryError`로 사후 분석용 dump 자동 생성
- 관련 섹션: OOM 원인 분류, 스레드와 메모리의 관계

---

## 추가 참고 자료

### 한국어 자료
- 기계인간 John Grib — JVM 메모리 구조와 GC: https://johngrib.github.io/wiki/jvm-memory/
- 기계인간 John Grib — Java GC 튜닝: https://johngrib.github.io/wiki/java/gc/tuning-guide/
- velog — JVM으로 시작해 GC 그리고 GC 튜닝까지: https://velog.io/@akfls221/JVM%EC%9C%BC%EB%A1%9C-%EC%8B%9C%EC%9E%91%ED%95%B4-GC-%EA%B7%B8%EB%A6%AC%EA%B3%A0-GC-%ED%8A%9C%EB%8B%9D%EA%B9%8C%EC%A7%80
- F-Lab — JVM 튜닝과 GC 최적화 실무 문제 해결 사례: https://f-lab.ai/en/insight/jvm-tuning-and-gc-optimization-20250412

### 공식 문서
- Oracle JDK 17 GC Tuning Guide: https://docs.oracle.com/en/java/javase/17/gctuning/garbage-first-g1-garbage-collector1.html
- OpenJDK JEP 439 (Generational ZGC): https://openjdk.org/jeps/439
- Micrometer High Cardinality Tags Detector: https://docs.micrometer.io/micrometer/reference/concepts/high-cardinality-tags-detector.html
