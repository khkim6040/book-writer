# 백엔드 개발자가 알아야 할 JVM과 GC — 저술 계획

## 제목 후보

1. **GC 로그부터 읽자 — 백엔드 개발자를 위한 JVM GC 실전 가이드** — 톤: 실용주의, 행동 지향적. 포지셔닝: "이론서가 아닌 현장 매뉴얼"임을 즉각 전달
2. **힙이 말하는 것들 — Spring Boot 개발자의 JVM GC 해석법** — 톤: 지적 호기심 자극, 탐색적. 포지셔닝: 기존 지식 위에 "해석 능력"을 쌓아준다는 메시지
3. **OOM은 답이 아니다 — JVM GC 장애 디버깅 플레이북** — 톤: 문제 해결 중심, 직설적. 포지셔닝: 장애 대응 실무자가 즉시 펼쳐볼 레퍼런스

**추천:** 1번 "GC 로그부터 읽자" — 독자 행동을 제목에 담아 "이 책을 읽으면 뭘 할 수 있는지"가 명확하고, 검색 키워드(GC 로그, JVM, 백엔드)가 자연스럽게 포함됨

## 책 특성

- **장르:** 실무 기술서 (에세이형 도입 + 플레이북형 본문)
- **분량:** 60페이지 / 약 54,000~60,000자 (한글 기준, 페이지당 900~1,000자)
- **난이도:** 중급 (3~5년 차 백엔드 개발자 대상)
- **독자 여정:** `-Xmx2g` 옵션을 상속받아 쓰는 개발자 → GC 로그를 줄 단위로 해석하고, OOMKilled Pod의 원인을 체계적으로 좁혀가며, GC 선택과 튜닝에 근거 있는 판단을 내리는 개발자

## 내러티브 아크

이 책은 "왜 알아야 하는가"에서 출발해 "무엇을 보는가"를 거쳐 "어떻게 대응하는가"로 수렴하는 3막 구조를 따른다.

**1막 (Part 1~3): 기반 다지기** — 실제 장애 사례로 GC의 비즈니스 영향을 체감시킨 뒤, 힙 구조와 GC 알고리즘의 설계 동기를 "왜 이렇게 생겼나" 관점에서 풀어간다. 단순 지식 나열이 아니라 "이 설계가 해결하려는 문제"를 중심으로 서술해 독자가 알고리즘 선택의 근거를 스스로 세울 수 있도록 한다.

**2막 (Part 4~5): 관찰 능력 장착** — GC 로그 줄 단위 해석이 이 책의 핵심이다. Part 4에서 로그를 읽는 눈을 기르고, Part 5에서 추가 도구(jcmd, async-profiler, JFR)를 조합하는 법을 익힌다. 1막의 이론이 여기서 "아, 그래서 이 숫자가 이 의미구나"로 연결된다.

**3막 (Part 6~9): 실전 적용** — Part 6은 5가지 장애 시나리오 플레이북으로 2막의 관찰 능력을 실전에 투입한다. Part 7~8은 독자의 실제 환경(K8s, Kotlin/Spring)에 맞춰 맥락을 좁히고, Part 9는 "튜닝할지 말지"의 의사결정 프레임워크로 책 전체를 마무리한다. 마지막 장을 읽고 나면 독자는 "측정 → 판단 → 조치 → 검증"이라는 반복 가능한 사고 루프를 갖게 된다.

**챕터 간 연결 고리:** 각 Part 도입부에서 이전 Part의 핵심 개념을 한 문장으로 환기하고, 해당 Part에서 답할 새로운 질문으로 전환한다. Part 4의 로그 해석에서 등장하는 용어(To-space exhausted, humongous allocation 등)는 Part 2~3에서 미리 설계 동기와 함께 도입되므로 독자가 로그를 볼 때 맥락이 살아 있다.

## 챕터 목록

### Part 1. 왜 GC를 알아야 하는가
- **핵심 질문:** GC가 비즈니스에 어떤 영향을 미치며, 개발자가 개입할 수 있는 레이어는 어디인가?
- **주요 내용:**
  - Uber HDFS NameNode 사례: Young Gen 크기 변경으로 GC pause 22초→1.5초
  - Netflix jvmquake: GC spiral of death가 OOM 아닌 "회색 장애"로 드러나는 패턴
  - Discord: GC 문제가 언어 전환 결정까지 이끈 사례
  - "GC는 JVM이 알아서 한다"가 깨지는 3가지 조건 (대형 힙, 레이턴시 SLA, 컨테이너 메모리 제한)
  - 개발자 개입 레이어: 할당 패턴 → GC 선택 → 힙 설정 → 모니터링 → 장애 대응
- **인용 사례:** Uber 2023, Netflix jvmquake 2019, Discord 2020, LinkedIn 2016
- **독자가 얻는 것:** "GC를 왜 공부해야 하는지"에 대한 확신과 학습 동기
- **예상 분량:** 5페이지

### Part 2. 힙의 구조는 왜 이렇게 생겼나
- **핵심 질문:** Young/Old 분리, Region 기반 설계, Metaspace 각각이 해결하려는 문제는 무엇인가?
- **주요 내용:**
  - Generational Hypothesis: Ungar(1984) 실증과 가설이 깨지는 워크로드 (in-memory cache, 장수명 세션)
  - Young/Old 분리가 없으면 발생하는 문제 → G1 Region 기반 설계의 동기 (Detlefs et al. 2004)
  - Metaspace vs PermGen: JEP 387 Elastic Metaspace, `-XX:MaxMetaspaceSize` 미설정의 위험
  - Heap vs Off-heap 경계 개요 (Direct Memory 상세는 Part 8에서 Netty/WebFlux 맥락과 함께 다룸)
  - 각 영역의 OOM 시 증상 차이 요약표
- **인용 사례:** Ungar 1984, Detlefs et al. 2004 (ISMM), JEP 387
- **독자가 얻는 것:** 힙 구조를 "왜 이렇게 나뉘어 있는가" 관점으로 설명할 수 있는 능력
- **예상 분량:** 6페이지

### Part 3. GC 알고리즘을 "언제 쓰는가" 기준으로
- **핵심 질문:** G1, ZGC, Shenandoah 중 내 서비스에 맞는 GC를 어떤 기준으로 고르는가?
- **주요 내용:**
  - 도입: "모든 GC는 tracing과 reference counting의 스펙트럼 위에 있다" (Bacon et al. 2004) — 알고리즘을 하나의 축 위에 놓는 프레이밍
  - Serial→Parallel→CMS→G1: 각 단계가 해결하려 한 "하나의 문제"로 1페이지 압축 (연대기 나열 아님). CMS deprecated 맥락 + LinkedIn CMS→G1 전환 사례
  - 알고리즘별 트레이드오프 비교표 (pause time / throughput / footprint)
  - ZGC: Colored Pointers + Load Barrier → STW O(1) 원리
  - Generational ZGC (JEP 439, JDK 21): Netflix "명시적 튜닝 없이" pause 0 달성
  - "G1이면 되나, ZGC로 갈 때인가" 실전 판단 기준 3가지
  - Shenandoah: Brooks Pointer, Oracle JDK 미포함이 선택에 미치는 영향
- **인용 사례:** Bacon et al. 2004, LinkedIn CMS→G1 2016, Netflix Generational ZGC 2024, JEP 439, Dijkstra tri-color marking 1978, Yuasa SATB 1990
- **독자가 얻는 것:** GC 선택에 대해 "상황에 따라 다릅니다" 대신 구체적 판단 기준을 제시할 수 있음
- **예상 분량:** 7페이지

### Part 4. GC 로그 읽기 — 핵심 챕터
- **핵심 질문:** GC 로그 한 덩어리를 보고 "정상인지 비정상인지, 비정상이면 무엇이 문제인지"를 어떻게 판별하는가?
- **주요 내용:**
  - G1 GC 로그 샘플: Young GC, Mixed GC, Full GC 각각 줄 단위 주석
  - Eden/Survivor/Heap 변화량 읽기, "To-space exhausted" 의미
  - ZGC 로그 포맷 차이: Unified logging 태그 필터링
  - `-Xlog:gc*` 옵션 조합: 로컬 개발 vs 프로덕션 설정
  - "지표 → 임계값 → 의심 → 확인 도구" 휴리스틱 표
  - 커뮤니티 빈번한 오해 5가지와 교정
- **인용 사례:** LinkedIn GC 로그 I/O 사례, 커뮤니티 합의 "항상 켜둬라"
- **독자가 얻는 것:** GC 로그를 열었을 때 무엇을 먼저 볼지, 어떤 숫자가 비정상인지 판단하는 실무 눈
- **예상 분량:** 8페이지

### Part 5. 관찰 도구 조합
- **핵심 질문:** GC 로그 너머로 더 깊이 파고들 때 어떤 도구를 어떤 순서로 쓰는가?
- **주요 내용:**
  - jstat, jcmd, jmap, jstack 각각의 용도와 출력 해석 (최소 5개 예시)
  - jcmd VM.native_memory로 off-heap 분해
  - async-profiler: wall-clock 모드(분산 시스템 우선), alloc 모드(할당 핫스팟)
  - JFR: 프로덕션 상시 가동, 1% 미만 오버헤드
  - 힙 덤프 분석: "무엇을 찾으러 갈지 먼저 정하기" — Dominator Tree, retained size
  - APM(Pinpoint, Grafana) GC 지표의 신뢰도와 한계
  - Grafana/Prometheus 계측: Micrometer → `/actuator/metrics/jvm.gc.pause` → 대시보드 설정 (Part 4에서 분리 이동)
- **인용 사례:** Slusarski async-profiler 2022, Mitchell & Sevitsky LeakBot 2003
- **독자가 얻는 것:** 장애 상황에서 "다음에 무엇을 할지" 도구 선택의 판단력
- **예상 분량:** 8페이지

### Part 6. 실전 장애 디버깅 플레이북
- **핵심 질문:** 실제 장애 증상이 주어졌을 때 "증상 → 의심 → 확인 → 조치" 순서를 어떻게 밟는가?
- **주요 내용:**
  - 사례 A: 응답 지연 스파이크 → GC pause 시간대 대조 → Mixed GC 과다 판별
  - 사례 B: K8s OOMKilled → cgroup limit vs -Xmx vs RSS 공식, container_limit×0.6~0.7 경험칙
  - 사례 C: 계단식 힙 증가 → 시점 A/B heap dump 비교 → MAT retention path
  - 사례 D: Metaspace OOM → classloader leak vs constant pool 증가 구분
  - 사례 E: Full GC 반복 → humongous allocation 탐지 → Region size 조정 vs 애플리케이션 변경
  - 각 사례마다 "증상 → 의심 → 확인 도구 → 조치" 플레이북 표
- **인용 사례:** Freshworks 2024, GetYourGuide 2024, Bempel Metaspace 2023, Slusarski humongous 2020, Microsoft 2023
- **독자가 얻는 것:** 5가지 대표 장애 패턴에 대한 체계적 대응 능력
- **예상 분량:** 9페이지

### Part 7. Kubernetes/MSA 환경의 JVM
- **핵심 질문:** K8s 컨테이너 위에서 JVM을 돌릴 때 어떤 고유한 문제가 생기고 어떻게 방어하는가?
- **주요 내용:**
  - UseContainerSupport 역사: JDK 8u191 이전의 함정, cgroup v1/v2 인식
  - Requests/Limits와 -Xmx 관계: MaxRAMPercentage 찬반 논쟁, 명시적 설정의 안전성
  - Liveness probe와 GC pause 상호작용: 안티패턴과 해결책 (startup/readiness 분리)
  - 수평 확장 vs 수직 튜닝: 실용적 의사결정 기준
  - `-Xms = -Xmx` 설정의 근거: RSS 예측 가능성, GC 힙 축소/확장 비용 제거
- **인용 사례:** JDK-8146115, Datadog JVM 컨테이너 가이드, 한국 커뮤니티 블랙프라이데이 장애 회고
- **독자가 얻는 것:** K8s에서 OOMKilled가 난 Pod의 원인을 순서대로 좁혀가는 체계
- **예상 분량:** 6페이지

### Part 8. Kotlin/Spring 맥락의 할당 패턴
- **핵심 질문:** 내가 작성하는 Kotlin/Spring 코드가 GC에 어떤 부담을 주며, 어디를 주의해야 하는가?
- **주요 내용:**
  - data class copy(), value class boxing 조건, Escape Analysis의 한계
  - Coroutine continuation 할당: 10만 동시 코루틴의 Young GC 영향
  - WebFlux vs MVC heap profile: Tomcat thread stack off-heap vs Netty direct buffer
  - Direct Memory 심화: Netty pooled ByteBuf 누수 패턴, heap dump에 안 잡히는 이유, `io.netty.leakDetection.level=paranoid` (Part 2에서 이동)
  - Micrometer cardinality 폭주: 고유 tag → Meter 수 폭발 → OOM 경로
  - 할당 패턴 개선이 GC 튜닝보다 효과적인 경우
- **인용 사례:** Micrometer #7184 classloader leak, Netty leak detection, Reactor Netty #3274
- **독자가 얻는 것:** 코드 레벨에서 GC 부담을 줄이는 실천적 판단 기준
- **예상 분량:** 7페이지

### Part 9. 튜닝 의사결정 프레임워크
- **핵심 질문:** "튜닝해야 하나 말아야 하나"를 어떻게 판단하고, 튜닝한다면 효과를 어떻게 검증하는가?
- **주요 내용:**
  - "튜닝하지 말라"가 정답인 경우 구분법: over-tuning의 부작용
  - 튜닝 전 반드시 측정할 3가지 지표: pause time(p50/p99/max), GC overhead, allocation rate
  - 주요 옵션별 효과와 부작용: -Xmx, MaxGCPauseMillis, G1HeapRegionSize, G1ReservePercent
  - A/B 검증 절차: Georges et al. 2007 기반, 워밍업 배제, 신뢰구간, 한 번에 하나씩 변경
  - "측정 → 판단 → 조치 → 검증" 루프 정리 — 책 전체의 사고 모델 요약
- **인용 사례:** Georges et al. 2007 (OOPSLA), GCeasy 권고, DaCapo/Renaissance 벤치마크
- **독자가 얻는 것:** 반복 가능한 의사결정 프레임워크, "근거 없는 튜닝"에서 벗어나는 사고법
- **예상 분량:** 5페이지

## 실무 아티팩트 배치 계획

| 아티팩트 | 배치 챕터 | 설명 |
|----------|-----------|------|
| G1 GC 로그 샘플 + 줄 단위 주석 | Part 4 | Young GC, Mixed GC, Full GC 각 1개씩, 총 3개 로그 블록 |
| ZGC 로그 샘플 + 줄 단위 주석 | Part 4 | Generational ZGC 기준, G1과 대비되는 포맷 |
| jstat 출력 해석 예시 | Part 5 | `jstat -gcutil` 5초 간격 출력 → 할당률 계산 |
| jcmd VM.native_memory 출력 해석 | Part 5 | off-heap 영역별 크기 분해 |
| jcmd JFR.start 사용 예시 | Part 5 | on-demand 프로파일링 시작/덤프/분석 흐름 |
| async-profiler flame graph 해석 | Part 5 | alloc 모드 출력에서 할당 핫스팟 식별 |
| jmap histogram 출력 해석 | Part 5 | 상위 10개 클래스별 인스턴스 수/크기 |
| K8s Pod OOMKilled 이벤트 로그 | Part 7 | `kubectl describe pod` + `dmesg` 출력 |
| OOMKilled 디버깅 순서도 | Part 7 | cgroup limit 확인 → off-heap 계산 → -Xmx 검증 → native memory 확인 |
| "증상 → 의심 → 확인 도구 → 조치" 플레이북 표 | Part 6 | 사례 A~E 각각 1개, 총 5개 표 |
| "지표 → 임계값 → 의심 → 확인 도구" 휴리스틱 표 | Part 4 | Young GC 빈도, pause time, Full GC 발생, GC overhead, To-space exhausted |
| GC 시나리오 재현 코드 | Part 6 | humongous allocation 유발 코드, classloader leak 재현 코드 (오픈소스 프로젝트 기반) |
| GC 선택 의사결정 플로차트 | Part 3 | "p99 요구사항 있는가?" → "힙 4GB 이상인가?" → G1/ZGC/Shenandoah 분기 |
| 컨테이너 메모리 공식 | Part 7 | Container Limit = Xmx + Metaspace + Code Cache + Threads + Buffers + Overhead |
| 튜닝 A/B 검증 체크리스트 | Part 9 | 워밍업 배제, 반복 횟수, 한 변수 변경, 신뢰구간 확인 |

## 서술 가드레일 — 피해야 할 패턴과 대안

| 안티패턴 | 대신 이렇게 한다 |
|----------|-----------------|
| Young/Survivor/Old 박스 도식만 그리고 "promotion 됩니다"에서 멈춤 | 구조 도식은 최소한으로 두되, 반드시 "이 구조가 해결하는 문제"와 "이 구조 때문에 생기는 장애 패턴"을 후속 문단으로 연결한다 |
| GC 알고리즘 연대기 나열 (Serial→Parallel→CMS→G1→ZGC) | 각 알고리즘을 "해결하려 한 하나의 문제"로 1문장 정의, 시간순이 아닌 트레이드오프 축으로 배치한다 |
| Oracle JVM 튜닝 가이드를 번역·요약한 표현 | 공식 문서 참조 시 "이 옵션이 실제 서비스에서 어떤 효과/부작용을 냈는가"를 공개 사례와 함께 서술한다 |
| "상황에 따라 다릅니다"로 결론 회피 | 판단 기준을 명시한다. "A이면 X, B이면 Y, 판단할 수 없으면 이것을 먼저 측정하라" 형식 |
| Hello World 수준 코드로 GC 설명 | 실제 서비스 코드 패턴(Spring Boot controller, Netty handler, Coroutine scope)을 사용하며, 장애를 재현하는 최소 코드 제공 |
| 벤치마크 수치만 나열하고 해석 없는 표 | 모든 표에 "이 표에서 주목할 점" 후속 문단을 배치. 수치의 의미와 판단 기준을 해석한다 |
| 저자 1인칭 체험담 ("나는", "내가", "우리 팀에서") | 모든 사례를 3인칭으로 서술하고 출처를 명시한다. "Uber 엔지니어링 팀은~", "Netflix의 사례에서~" 형식 |
