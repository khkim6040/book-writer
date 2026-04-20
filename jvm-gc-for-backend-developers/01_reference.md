# 리서치 종합 레퍼런스: 백엔드 개발자가 알아야 할 JVM과 GC

> 웹 리서치, 학술 논문, 커뮤니티 리서치를 종합한 문서. 책의 각 Part별로 그룹핑.

---

## Part 1. 왜 GC를 알아야 하는가

### 실전 장애 포스트모템 (공개 사례)

**사례 1: Uber — 대규모 힙 JVM 튜닝**
- 출처: https://www.uber.com/en-MT/blog/jvm-tuning-garbage-collection/ (2023)
- HDFS NameNode(160GB 힙): Young Gen 7.4GB→16GB 확대 → Max GC time 22초→1.5초, 처리량 50% 향상
- Hive Metastore(50GB 힙): 메트릭 데몬 1ms backoff → 400Mbps 가비지 생성 → GC 횟수 2,258→143
- Presto Coordinator(200GB 힙): String Deduplication 비활성화 → GC pause 6.59%→3%, 에러율 2.5%→0.73%
- G1 GC는 200GB 힙에서 ~150GB off-heap 추가 요구 → CMS보다 성능 열위
- 핵심 인용: "When GC pauses exceeds 100 milliseconds frequently, performance suffers and GC tuning is usually needed"

**사례 2: Netflix — jvmquake (GC spiral of death 탐지)**
- 출처: https://netflixtechblog.medium.com/introducing-jvmquake-ec944c60ba70 (2019)
- OOM은 아니지만 GC에 과도한 시간 소비하는 "grey failure" 상태 탐지
- 30초 임계값, SIGKILL 전 의도적 OOM으로 heap dump 수집
- Cassandra/Elasticsearch 클러스터에서 수십 건 장애를 수 분 내 완화
- 핵심 인용: "For any given workload, a JVM should spend a significant fraction of its time running program code, not pausing for GC"

**사례 3: Discord — Java→Go 마이그레이션 (GC 원인)**
- 출처: Discord Engineering Blog (2020)
- Read States 서비스에서 2분마다 2~5분 latency spike → G1GC major collection이 원인
- GC가 비즈니스 의사결정(언어 전환)까지 영향을 미친 사례

**사례 4: LinkedIn — CMS→G1 전환**
- 출처: https://engineering.linkedin.com/blog/2016/01/tuning_espresso_jvm (2016)
- 평균 pause time 150ms→50ms, CMS fragmentation 문제 해결

### 커뮤니티 인사이트
- Reddit r/java: "G1 vs ZGC" 논쟁이 가장 활발한 주제. 2024년부터 ZGC 쪽으로 기울어지는 추세
- 핵심 인용: "The best GC tuning is no GC tuning — until it isn't." (r/java, 2024)
- 한국 커뮤니티(velog): "G1GC 튜닝 삽질기" 시리즈 다수 — MaxGCPauseMillis만 건드리다가 throughput 저하, Region size 잘못 설정으로 humongous allocation 폭증

### 학술적 기초
- Ungar 1984 "Generation Scavenging" — "대부분의 객체는 젊은 나이에 죽는다" 실증
- Lieberman & Hewitt 1983 — 세대별 가설 최초 공식 제안, inter-generational reference 추적 기법

---

## Part 2. 힙의 구조는 왜 이렇게 생겼나

### Generational Hypothesis 유효성
- **학술 근거**: Blackburn et al. 2004 "The Measured Cost of Copying GC" — Java 벤치마크에서 객체 수명 분포 정밀 측정. 가설이 깨지는 워크로드: 대용량 캐시, 장수명 세션 객체
- **커뮤니티 관점**: 대부분의 Spring Boot 서비스에서는 여전히 유효. 하지만 in-memory cache(Caffeine, Hazelcast)를 많이 쓰면 Old Gen 압박

### Region 기반 설계 (G1)
- **핵심 논문**: Detlefs et al. 2004 "Garbage-First Garbage Collection" (ISMM 2004)
  - Region 기반 힙 레이아웃 → 유연한 수집 대상 선택
  - "Garbage-First" 전략: 가비지 비율 최고 region 우선 수집
  - Pause-time 목표 기반 수집 (soft real-time goal)
  - 목표 pause time 대비 실제 달성률 90%+

### Metaspace vs PermGen
- JEP 387 (Elastic Metaspace, JDK 16): Buddy allocation 기반, OS에 즉시 메모리 반환
- 기존 PermGen: 고정 크기, 클래스 언로드 후에도 가상 메모리 미반환
- **커뮤니티 합의**: `-XX:MaxMetaspaceSize`를 반드시 설정 (기본값 무제한 → Native memory 고갈 위험). 256MB~512MB 권장

### Direct Memory
- Netty pooled direct ByteBuf: `release()` 미호출 시 누수. heap dump에 나타나지 않음
- `-Dio.netty.leakDetection.level=paranoid`로 개발 중 탐지 (성능 영향 큼)
- JEP 393 (Foreign Memory Access API): Unsafe 대체, GC 밖 메모리 안전 접근

---

## Part 3. GC 알고리즘 — "언제 쓰는가" 기준

### 알고리즘별 트레이드오프 (학술+실측 종합)

| GC | Max Pause | Throughput 오버헤드 | 메모리 오버헤드 | 적합 시나리오 |
|---|---|---|---|---|
| Serial | 수 초 | 0% | 최소 | 소형 앱, 테스트 |
| Parallel | 수백ms~수초 | 기준(0%) | 기준(0%) | 배치, 높은 처리량 |
| CMS (deprecated) | 50~200ms | 5~10% | 10~15% | — |
| G1 | 50~200ms | 5~10% | 10~20% | 범용, 중간 레이턴시 |
| ZGC | <1ms | 5~15% | 15~25% | 저지연, 대용량 힙 |
| Shenandoah | <10ms | 5~15% | 10~20% | 저지연, Red Hat 환경 |

### ZGC 설계 원리
- **Colored Pointers**: 포인터 상위 비트에 GC 메타데이터 인코딩 (marked0, marked1, remapped, finalizable)
- **Load Barrier**: STW 없이 객체 이동 (concurrent relocation)
- **JEP 376** (JDK 16): Thread stack scanning을 concurrent로 → STW pause O(1)
- 힙 크기 무관 일정 pause: 8MB~16TB 지원

### Generational ZGC (JEP 439, JDK 21)
- Young/Old 세대 분리 → allocation stall 대폭 감소
- 단일 세대 ZGC 대비 throughput ~10% 향상, CPU ~10% 절감
- **Netflix 사례**: 핵심 스트리밍 서비스 절반+ 전환, "명시적 튜닝 없이" pause 거의 0 달성
  - 핵심 인용: "No explicit tuning has been required to achieve these results"
- JDK 23부터 기본값

### Shenandoah 설계
- **Brooks Pointer**: 모든 객체 앞 forwarding pointer → 동시 이동 중 올바른 위치 참조
- **Connection Matrix**: inter-region reference 추적
- ZGC와 달리 OS virtual memory 기능에 비의존 (이식성 우수)
- Oracle JDK에 미포함 → 인지도 낮음

### "G1이면 되나, ZGC로 갈 때인가" 판단 기준 (커뮤니티 합의 2024~2025)
- p99 레이턴시가 비즈니스 요구사항이고 힙 4GB+ → ZGC 고려
- G1 튜닝에 쏟는 엔지니어링 시간 vs ZGC 무튜닝 비교
- JDK 21+ Generational ZGC가 게임 체인저

### 동시 GC 이론적 기초
- **Dijkstra et al. 1978**: Tri-color marking 최초 형식 정의. Write barrier 필요성 증명
- **Yuasa 1990**: SATB (Snapshot-At-The-Beginning) write barrier. G1과 Shenandoah가 채택
- **Bacon et al. 2004**: "A Unified Theory of GC" — Tracing과 Reference Counting이 수학적 듀얼 관계

---

## Part 4. GC 로그 읽기

### G1 GC 로그 해석
- Young GC: `[GC pause (G1 Evacuation Pause) (young), 0.02 secs]`
- Eden/Survivor/Heap 변화량: `Eden: 12.0M(12.0M)->0.0B(14.0M)`
- Full GC Allocation Failure: `real=9.74 secs` → 심각한 pause
- **커뮤니티 빈번한 오해**:
  - "Full GC 한 번이라도 나오면 문제" (가끔은 정상)
  - "GC pause 50ms면 양호" (레이턴시 민감 서비스에선 치명적)
  - Mixed GC vs Young GC 차이 모름
  - "To-space exhausted" 의미 모름 (G1에서 심각한 경고)

### ZGC 로그 차이
- Unified logging 기반, 태그 필터링: `gc`, `gc,start`, `gc,heap`, `gc,phases`

### `-Xlog:gc*` 옵션 조합
- **프로덕션 필수**:
  ```
  -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=100m
  ```
- GC 로그 디스크 I/O가 STW pause를 연장할 수 있음 (LinkedIn 사례: 11초+ pause)
- 커뮤니티 합의: "오버헤드 무시 가능, 항상 켜둬라"

### Grafana/Prometheus 계측
- Micrometer + Prometheus + Grafana 조합: 한국 스타트업 사실상 표준
- `/actuator/metrics/jvm.gc.pause`, `jvm.memory.used` → Prometheus 노출
- `jvm.gc.overhead` 10% 초과 시 경고 알림 설정

### 휴리스틱 표 (커뮤니티+실무 종합)
| 지표 | 임계값 | 의심 | 확인 도구 |
|------|--------|------|-----------|
| Young GC 빈도 | >10회/초 | 과도한 할당률 | async-profiler alloc 모드 |
| GC pause | >200ms (G1) | Mixed GC 지연, humongous | GC 로그 상세 분석 |
| Full GC 발생 | 1회 이상/시간 | Old Gen 부족, leak | heap dump, jstat |
| GC overhead | >10% | 전반적 GC 압박 | JFR, Micrometer |
| To-space exhausted | 발생 시 | Region 부족, 할당 급증 | GC 로그, Region size 조정 |

---

## Part 5. 관찰 도구 조합

### jstat, jcmd, jmap, jstack
- `jcmd <PID> JFR.start`: 재시작 없이 on-demand 프로파일링
- `jcmd <pid> VM.native_memory summary`: off-heap 영역 분해
- `-XX:NativeMemoryTracking=summary` (오버헤드 5~10%): 장애 전 미리 활성화

### async-profiler vs JFR
- **async-profiler**: wall-clock 모드(I/O wait 포함), alloc 모드(GC 압박 원인), flame graph 출력
  - 핵심: "분산 시스템이면 CPU 모드보다 wall-clock 모드를 먼저" (Slusarski)
  - 필수 플래그: `-XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints`
  - 연속 프로파일링: `./profiler.sh -e wall --loop 1m -f profile-%t.jfr <pid>`
- **JFR**: JDK 내장, 1% 미만 오버헤드, JMC와 통합, 프로덕션 항시 가동
- **2024 트렌드**: 둘 다 쓰기 — JFR 상시, 문제 시 async-profiler deep dive

### Heap Dump 분석 — "무엇을 찾으러 갈지 먼저 정하기"
- **학술 기반**: Mitchell & Sevitsky 2003 "LeakBot" — 힙 스냅샷 간 차이 분석, "성장하는 데이터 구조" 자동 탐지
- **Dominator Tree**: Lengauer & Tarjan 1979 — MAT에서 retained size 계산의 핵심 알고리즘
- **도구 선호도** (커뮤니티):
  - MAT: 파워풀, UI 구식, 대형 덤프 시 자체 OOM 위험
  - VisualVM: 빠른 훑어보기, 깊은 분석 한계
  - YourKit: 유료, 가장 완성도 높음
  - IntelliJ Profiler: IDE 통합 최고, 대형 덤프 느림

### APM 신뢰도
- Pinpoint(네이버), Scouter: 한국 커뮤니티 활발
- Datadog, New Relic, Elastic APM: 글로벌
- GC 메트릭은 Prometheus + Grafana (JMX exporter)가 가장 정밀

---

## Part 6. 실전 장애 디버깅 플레이북

### 사례 A: 응답 지연 스파이크 → GC pause 판별
- GC 로그 타임스탬프와 APM 레이턴시 스파이크 시간대 대조
- Netflix jvmquake 접근: "grey failure" 탐지 알고리즘

### 사례 B: 컨테이너 OOMKilled → cgroup vs -Xmx vs RSS
- **가장 빈번한 커뮤니티 고충**: "힙은 여유 있는데 왜 죽지?"
- 메모리 공식: `Container Limit = Xmx + 256MB(metaspace) + 256MB(code cache) + (threads×1MB) + 256MB(buffers) + 512MB(overhead)`
- 경험칙: container_limit × 0.6~0.7 = -Xmx
- `-Xms = -Xmx` 설정: GC 힙 축소/확장 비용 제거, RSS 예측 가능성

### 사례 C: 계단식 힙 증가 → leak 후보 좁히기
- **Freshworks 사례**: JobExecutor close() 미호출, 트래픽 비례 서서히 증가
- **Reactor Netty**: pooled direct ByteBuf release() 미호출, heap dump에 미표시
- **GetYourGuide**: heap snapshot 비교 → 스레드 과다 생성이 원인 (메모리 누수 아님)
- 진단: 시점 A vs B heap dump 비교 → MAT retention path 분석

### 사례 D: Metaspace OOM
- **Bempel 사례**: `Instrumentation.retransformClasses()` + constant pool 선형 증가
  - 클래스 수 안정적 → 전형적 classloader leak과 다른 패턴
  - 진단: `jcmd <pid> VM.metaspace`, JFR, `-Xlog:redefine*`
- **Spring DevTools**: 빈번한 재배포 사이클에서 classloader 누적
- **Dynamic Proxy**: Hibernate, Spring AOP 런타임 클래스 생성
- **ThreadLocal + static**: classloader leak 흔한 원인
- **Micrometer #7184**: static ThreadLocal in DoubleFormat → classloader leak

### 사례 E: Full GC 반복 → Humongous allocation
- **Slusarski 사례**: Region 4MB→8MB 확대해도 72개 region spike가 635/640 점유 → Full GC
  - 해결: 애플리케이션 변경 (Hazelcast 교체, 40MB 업로드 분리, Hibernate EAGER→SELECT, 100MB 응답 chunked)
  - 핵심 인용: "Change our application to work better with GC — instead of tuning GC for the application"
- **Microsoft 사례**: 80GB 힙/32MB region → 14.4GB 데이터가 25.6GB 점유 (11.2GB 낭비)

---

## Part 7. Kubernetes/MSA 환경의 JVM

### UseContainerSupport 역사
- JDK 8u191 이전: 호스트 전체 메모리 기준 힙 설정 → OOMKill
- JDK 10+: cgroup v1 자동 인식, `-XX:+UseContainerSupport` 기본 활성화
- JDK 15+: cgroup v2 지원
- JDK-8146115: "Improve docker container detection and resource configuration usage"

### Requests/Limits와 -Xmx 관계
- `-Xmx = Limit`을 설정하면 안 되는 이유: off-heap(Metaspace, Code Cache, Thread Stacks, Direct Buffers, GC overhead) 누락
- **MaxRAMPercentage 논쟁**:
  - 찬성: `-XX:MaxRAMPercentage=75.0`으로 컨테이너 감지에 맡기기
  - 반대: "limit 변경 시 예상 못한 동작. 명시적 -Xmx가 안전"
- Datadog 가이드: `-Xmx`와 `-Xms` 동시 설정 시 MaxRAMPercentage 무시됨

### Liveness Probe vs GC Pause
- **핵심 안티패턴**: GC pause > liveness probe timeout → Pod 재시작 → cold start → 더 큰 GC → 연쇄 장애
- **한국 커뮤니티**: 블랙프라이데이 트래픽에서 이 패턴으로 대규모 장애 회고 다수
- **해결**:
  - liveness probe는 deadlock 감지용으로만
  - readiness probe로 traffic 제어
  - startup probe로 초기 구동 보호
  - `failureThreshold` 5+, `timeoutSeconds` 증가

### 수평 확장 vs 수직 튜닝
- 커뮤니티 합의: "일단 -Xmx 늘려서 시간 벌고, 동시에 근본 원인 조사" — 실용적 중간파

---

## Part 8. Kotlin/Spring 맥락의 할당 패턴

### data class, 람다, 시퀀스
- `copy()`: 매번 새 객체 생성, 루프 내 과도한 사용 시 GC 압박
- `@JvmInline value class`: boxing 없으면 힙 할당 제로, 하지만 generics/nullable 시 boxing
- Escape analysis가 대부분 최적화하지만 대규모 컬렉션 copy는 문제

### Coroutine continuation
- suspend 함수 → ContinuationImpl 상태 머신 생성
- 10만 동시 코루틴: Young GC 빈도 증가, 하지만 pause 짧음 (단명 객체)
- 일반적 사용에서는 문제 없음. 초고빈도 생성/소멸에서만 주의

### WebFlux vs MVC heap profile
- Tomcat: 기본 200 thread × 1MB stack = 200MB off-heap
- WebFlux(Netty): Direct buffer leak 위험, `io.netty.maxDirectMemory` 설정 필수
- 논쟁: "WebFlux 전환 시 메모리 감소" vs "Direct buffer leak으로 고생"

### Micrometer cardinality 폭주
- 요청마다 고유 tag(userID, requestID) → Meter 수 폭발 → OOM
- `MeterFilter#maximumAllowableTags`로 상한 설정
- `lowCardinalityKeyValue`(metrics용) vs `highCardinalityKeyValue`(span용) 분리 필수
- 핵심 인용: "If you have tag values that are unique for every request...eventually results in OutOfMemory"

---

## Part 9. 튜닝 의사결정 프레임워크

### "튜닝하지 말라"가 정답인 경우
- GCeasy: "대부분 `-XX:MaxGCPauseMillis=200` 하나로 충분"
- MaxGCPauseMillis 과도하게 낮추면 → 빈번한 수집 또는 Full GC 유발
- Over-tuning(플래그 남발)이 오히려 성능 저하
- 먼저: GC 로깅 활성화 → 기준선 측정 → 외부 요인(RAM, CPU, JVM 버전) → 필요시에만 튜닝

### 측정해야 할 3가지 지표
1. GC pause time (p50, p99, max)
2. GC overhead (전체 시간 대비 GC 시간 비율)
3. 할당률 (allocation rate)

### 주요 옵션 효과와 부작용
- `-Xmx`: 힙 크기. 늘리면 Full GC 시간도 비례 증가
- `-XX:MaxGCPauseMillis`: soft goal. 공격적 설정 → throughput 저하
- `-XX:G1HeapRegionSize`: humongous 임계값 결정. 대형 객체 많으면 키워야
- `-XX:G1ReservePercent`: evacuation 실패 방지 여유분

### A/B 검증 방법론
- **학술 근거**: Georges et al. 2007 "Statistically Rigorous Java Performance Evaluation"
  - 단일 실행으로 판단 금지
  - JVM 워밍업 효과 배제하는 측정 프로토콜
  - 신뢰구간, 반복 횟수, 이상치 처리
  - 핵심 인용: "Not accounting for the non-determinism inherent in Java execution can lead to completely wrong conclusions."
- 실전: k6 + APM, 24시간 JFR 녹화, 한 번에 하나씩 변경

### GC 벤치마크 스위트 (학술)
- **DaCapo** (Blackburn et al. 2006): 14개 벤치마크, 다양한 할당 패턴
- **Renaissance** (Prokopec et al. 2019): 현대적 워크로드(reactive, streaming, ML)

---

## 참고문헌 종합

### 학술 논문
| # | 저자 | 제목 | 연도 | 발표처 |
|---|------|------|------|--------|
| 1 | Ungar | Generation Scavenging | 1984 | ACM SDE |
| 2 | Lieberman & Hewitt | Real-Time GC Based on Lifetimes | 1983 | CACM |
| 3 | Blackburn et al. | Measured Cost of Copying GC | 2004 | OOPSLA |
| 4 | Detlefs et al. | Garbage-First Garbage Collection | 2004 | ISMM |
| 5 | Dijkstra et al. | On-the-Fly Garbage Collection | 1978 | CACM |
| 6 | Yuasa | Snapshot-At-The-Beginning | 1990 | ACM SIGPLAN |
| 7 | Bacon et al. | Unified Theory of GC | 2004 | OOPSLA |
| 8 | Flood et al. | Shenandoah | 2016 | ISMM |
| 9 | Blackburn et al. | DaCapo Benchmarks | 2006 | OOPSLA |
| 10 | Prokopec et al. | Renaissance Benchmark Suite | 2019 | PLDI |
| 11 | Georges et al. | Statistically Rigorous Java Performance Evaluation | 2007 | OOPSLA |
| 12 | Mitchell & Sevitsky | LeakBot | 2003 | ECOOP |
| 13 | Lengauer & Tarjan | Fast Algorithm for Dominators | 1979 | TOPLAS |
| 14 | Printezis & Detlefs | Generational Mostly-Concurrent GC | 2000 | ISMM |
| 15 | Jones, Hosking, Moss | The GC Handbook | 2011/2023 | CRC Press |

### JEP 문서
| JEP | 제목 | JDK 버전 |
|-----|------|---------|
| 333 | ZGC: Scalable Low-Latency GC | 11 |
| 376 | ZGC: Concurrent Thread-Stack Processing | 16 |
| 387 | Elastic Metaspace | 16 |
| 393 | Foreign Memory Access API | 16 |
| 439 | Generational ZGC | 21 |

### 기업 기술 블로그
| 기업 | 제목 | 연도 |
|------|------|------|
| Uber | Tricks of the Trade: Tuning JVM Memory | 2023 |
| Netflix | Introducing jvmquake | 2019 |
| Netflix | Bending Pause Times with Generational ZGC | 2024 |
| LinkedIn | Tuning Espresso's JVM Performance | 2016 |
| Discord | Why Discord is switching from Go... (역사례) | 2020 |
| Freshworks | Debugging a Memory Leak in Production | 2024 |
| GetYourGuide | How We Find and Fix OOM and Memory Leaks | 2024 |
| Microsoft | What's the Deal with Humongous Objects | 2023 |
| Slusarski | To Tune or Not to Tune? G1GC vs Humongous | 2020 |
| Slusarski | Async-profiler Manual by Use Cases | 2022 |
| Bempel | Chasing a Metaspace Leak | 2023 |

### 수집 한계
- 커뮤니티 의견은 개인 경험 기반, 성능 수치는 환경에 따라 차이
- 한국 커뮤니티 토론은 공개 게시글 기준, 비공개 채널 미수집
- Reddit/HN은 영어권 중심, 한국 실무 환경(Spring Boot + MyBatis, 국내 클라우드)과 차이 가능
