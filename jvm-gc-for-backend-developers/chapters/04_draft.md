# 4장. GC 로그 읽기

APM에서 p99 레이턴시가 200ms를 넘었다는 알림이 왔다. 힙 사용률은 60%대로 여유가 있어 보인다. CPU도 정상이다. 네트워크 지연? DB 슬로우 쿼리? 다 확인했는데 원인이 안 보인다. 이때 가장 먼저 열어봐야 할 것은 GC 로그다.

GC 로그는 JVM이 남기는 가장 저비용, 가장 고밀도의 진단 정보다. 오버헤드가 거의 없어서 프로덕션에서 항상 켜둘 수 있고, 문제가 발생한 시점의 메모리 상태를 초 단위로 기록한다. 그런데 많은 개발자가 GC 로그를 켜두고도 읽지 않는다. 형식이 낯설기 때문이다. 이번 장에서 그 낯섦을 걷어내보자.

## JDK 21 Unified Logging 설정

GC 로그를 읽기 전에, 먼저 어떻게 켜는지부터 정리하자. JDK 9부터 도입된 Unified Logging(`-Xlog`)이 표준이다.

**프로덕션 상시 수집용:**

```
-Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=100m
```

이 설정의 의미를 분해하면:
- `gc*` — GC 관련 모든 태그 출력
- `file=...` — 파일로 기록 (stdout 대신)
- `time,uptime,level,tags` — 타임스탬프, 가동 시간, 로그 레벨, 태그 포함
- `filecount=5,filesize=100m` — 100MB 파일 5개 순환 (총 500MB)

**로컬 개발용 (더 상세하게):**

```
-Xlog:gc*,gc+heap=debug,gc+phases=debug:file=gc-debug.log:time,uptime,level,tags
```

한 가지 주의할 점이 있다. LinkedIn 엔지니어링 팀은 GC 로그의 디스크 I/O가 STW pause를 연장시킨 사례를 보고한 바 있다. 느린 디스크(NFS 마운트 등)에 GC 로그를 쓰면 11초 이상의 pause가 발생할 수 있다. 로컬 SSD나 tmpfs에 쓰는 편이 안전하다.

그럼에도 커뮤니티의 합의는 명확하다 — "오버헤드 무시 가능, 항상 켜둬라." GC 로그 없이 GC 문제를 진단하는 건, 로그 없이 버그를 잡는 것과 같다.

## G1 GC 로그: Young GC

가장 흔하게 볼 로그부터 시작하자. G1GC의 Young GC(Evacuation Pause)다.

```
[2024-01-15T14:23:01.234+0900][12.456s][info][gc,start    ] GC(142) Pause Young (Normal) (G1 Evacuation Pause)
[2024-01-15T14:23:01.234+0900][12.456s][info][gc,task     ] GC(142) Using 8 workers of 8 for evacuation
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,phases   ] GC(142)   Pre Evacuate Collection Set: 0.2ms
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,phases   ] GC(142)   Merge Heap Roots: 0.3ms
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,phases   ] GC(142)   Evacuate Collection Set: 18.4ms
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,phases   ] GC(142)   Post Evacuate Collection Set: 2.1ms
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,phases   ] GC(142)   Other: 1.0ms
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,heap     ] GC(142) Eden regions: 120->0(124)
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,heap     ] GC(142) Survivor regions: 4->6(16)
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,heap     ] GC(142) Old regions: 87->87
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,heap     ] GC(142) Humongous regions: 2->2
[2024-01-15T14:23:01.256+0900][12.478s][info][gc,metaspace] GC(142) Metaspace: 98234K(99072K)->98234K(99072K) NonClass: 86521K(87040K)->86521K(87040K) Class: 11713K(12032K)->11713K(12032K)
[2024-01-15T14:23:01.256+0900][12.478s][info][gc          ] GC(142) Pause Young (Normal) (G1 Evacuation Pause) 852M->372M(2048M) 22.012ms
```

줄 단위로 해석해보자.

**첫째 줄** — `Pause Young (Normal)`: 정상적인 Young GC. Eden이 가득 차서 트리거됨. `(Concurrent Start)`였다면 Old Gen 점유율이 임계값(IHOP)을 넘겨서 Concurrent Marking을 시작하는 시점이다.

**`Using 8 workers of 8`** — GC 스레드 8개를 모두 사용. `-XX:ParallelGCThreads`로 설정한 값이다. 컨테이너에서 CPU limit이 4코어인데 이 값이 호스트 기준으로 잡혀 있다면 문제가 될 수 있다.

**Phase 분해** — 총 22ms 중 `Evacuate Collection Set`이 18.4ms로 대부분을 차지한다. 이 단계는 살아있는 객체를 Eden/Survivor에서 새 Region으로 복사하는 작업이다. 이 시간이 길다면 살아남는 객체가 많다는 뜻 — 즉 Young Gen의 객체가 예상보다 오래 살고 있다.

**Eden regions: 120->0(124)** — Eden을 구성하는 Region 120개가 모두 비워졌고, 다음 사이클에서는 124개로 약간 늘어났다. G1은 pause time 목표에 맞춰 Eden 크기를 동적으로 조정한다.

**Survivor regions: 4->6(16)** — Survivor가 4에서 6으로 늘었다. 최대 16개. Survivor가 계속 증가하는 추세라면 객체가 Old Gen으로 승격되기 전에 Survivor에서 오래 머물고 있다는 신호다.

**마지막 줄** — `852M->372M(2048M) 22.012ms`: 힙 전체 사용량이 852MB에서 372MB로 줄었다. 전체 힙 크기는 2048MB. 22ms에 480MB를 회수했다. 이 정도면 정상적인 Young GC다.

## G1 GC 로그: Mixed GC

Mixed GC는 Young Region과 함께 Old Region 일부를 선별적으로 수집한다. Concurrent Marking이 완료된 후 발생한다.

```
[2024-01-15T14:25:33.891+0900][165.113s][info][gc,start    ] GC(187) Pause Young (Mixed) (G1 Evacuation Pause)
[2024-01-15T14:25:33.891+0900][165.113s][info][gc,task     ] GC(187) Using 8 workers of 8 for evacuation
[2024-01-15T14:25:33.938+0900][165.160s][info][gc,phases   ] GC(187)   Pre Evacuate Collection Set: 0.3ms
[2024-01-15T14:25:33.938+0900][165.160s][info][gc,phases   ] GC(187)   Merge Heap Roots: 0.8ms
[2024-01-15T14:25:33.938+0900][165.160s][info][gc,phases   ] GC(187)   Evacuate Collection Set: 42.7ms
[2024-01-15T14:25:33.938+0900][165.160s][info][gc,phases   ] GC(187)   Post Evacuate Collection Set: 3.1ms
[2024-01-15T14:25:33.938+0900][165.160s][info][gc,phases   ] GC(187)   Other: 0.8ms
[2024-01-15T14:25:33.938+0900][165.160s][info][gc,heap     ] GC(187) Eden regions: 124->0(120)
[2024-01-15T14:25:33.938+0900][165.160s][info][gc,heap     ] GC(187) Survivor regions: 6->4(16)
[2024-01-15T14:25:33.938+0900][165.160s][info][gc,heap     ] GC(187) Old regions: 312->298
[2024-01-15T14:25:33.938+0900][165.160s][info][gc,heap     ] GC(187) Humongous regions: 2->1
[2024-01-15T14:25:33.938+0900][165.160s][info][gc          ] GC(187) Pause Young (Mixed) (G1 Evacuation Pause) 1776M->1214M(2048M) 47.712ms
```

Young GC와의 차이점을 살펴보자.

**`Pause Young (Mixed)`** — "Mixed"가 핵심이다. Young Region만 수집하는 게 아니라 Old Region도 함께 수집한다.

**`Evacuate Collection Set: 42.7ms`** — Young GC의 18.4ms보다 두 배 이상 길다. Old Region의 살아있는 객체까지 복사해야 하기 때문이다.

**`Old regions: 312->298`** — Old Region이 14개 줄었다. G1은 가비지가 가장 많은 Old Region부터 수집한다(Garbage-First라는 이름의 유래). 한 번의 Mixed GC에서 모든 Old Region을 수집하지 않는다. pause time 목표 내에서 수집할 수 있는 만큼만 처리한다.

**전체 pause 47ms** — G1의 기본 MaxGCPauseMillis가 200ms이므로 목표 내에 있다. 하지만 이 Mixed GC가 반복적으로 발생하면서 pause가 점점 길어진다면, Old Gen에 가비지가 아닌 살아있는 객체가 너무 많다는 뜻이다. 메모리 누수를 의심해볼 시점이다.

## G1 GC 로그: Full GC — 끔찍한 일이 벌어졌다

Full GC는 G1에서 "최후의 수단"이다. 정상 운영 중에는 나오지 않아야 한다.

```
[2024-01-15T14:30:12.445+0900][441.667s][info][gc,start     ] GC(231) Pause Full (G1 Evacuation Pause)
[2024-01-15T14:30:12.445+0900][441.667s][info][gc,phases,start] GC(231) Phase 1: Mark live objects
[2024-01-15T14:30:15.234+0900][444.456s][info][gc,phases    ] GC(231) Phase 1: Mark live objects 2789.3ms
[2024-01-15T14:30:15.234+0900][444.456s][info][gc,phases,start] GC(231) Phase 2: Prepare for compaction
[2024-01-15T14:30:15.876+0900][445.098s][info][gc,phases    ] GC(231) Phase 2: Prepare for compaction 641.8ms
[2024-01-15T14:30:15.876+0900][445.098s][info][gc,phases,start] GC(231) Phase 3: Adjust pointers
[2024-01-15T14:30:17.123+0900][446.345s][info][gc,phases    ] GC(231) Phase 3: Adjust pointers 1247.2ms
[2024-01-15T14:30:17.123+0900][446.345s][info][gc,phases,start] GC(231) Phase 4: Compact heap
[2024-01-15T14:30:18.891+0900][448.113s][info][gc,phases    ] GC(231) Phase 4: Compact heap 1767.9ms
[2024-01-15T14:30:18.891+0900][448.113s][info][gc,heap      ] GC(231) Eden regions: 0->0(124)
[2024-01-15T14:30:18.891+0900][448.113s][info][gc,heap      ] GC(231) Survivor regions: 0->0(0)
[2024-01-15T14:30:18.891+0900][448.113s][info][gc,heap      ] GC(231) Old regions: 489->487
[2024-01-15T14:30:18.891+0900][448.113s][info][gc,heap      ] GC(231) Humongous regions: 23->21
[2024-01-15T14:30:18.891+0900][448.113s][info][gc           ] GC(231) Pause Full (G1 Evacuation Pause) 2012M->1978M(2048M) 6446.231ms
```

이 로그는 난감하다. 6.4초 동안 애플리케이션이 완전히 멈췄다.

**`Pause Full (G1 Evacuation Pause)`** — Evacuation 실패(To-space exhausted)로 인한 Full GC다. 객체를 복사할 빈 Region을 찾지 못해 전체 힙을 대상으로 compaction을 수행한다.

**Phase별 시간** — 4개 단계 모두 Single-threaded(JDK 10부터는 multi-threaded Full GC 가능하지만, 여전히 STW). Mark에 2.8초, Compact에 1.8초. 힙이 클수록 이 시간은 비례해서 늘어난다.

**`2012M->1978M(2048M)`** — 2048MB 힙에서 2012MB를 쓰고 있었는데, Full GC 후에도 1978MB다. 겨우 34MB를 회수했을 뿐이다. 이건 힙이 거의 전부 살아있는 객체로 채워져 있다는 뜻이다. 메모리 누수가 확실하거나, 힙 크기가 워크로드 대비 절대적으로 부족하다.

**`Old regions: 489->487`** — 2개밖에 줄지 않았다. 전체 Region 수가 512개(2048M / 4M)라면, Old만 489개를 차지하고 있으니 Eden에 할당할 공간이 거의 없는 상태다.

**진단 포인트:** Full GC 후 힙 회수량이 10% 미만이면 → 메모리 누수 가능성 높음. Full GC 후에도 여유가 생기면 → 힙 크기 부족 또는 promotion rate가 너무 높은 것. Full GC가 주기적으로 발생하면 → Humongous allocation이나 Concurrent Marking이 수집 속도를 따라잡지 못하는 상황을 의심해야 한다.

## To-space Exhausted: G1의 위험 신호

```
[2024-01-15T14:28:45.678+0900][324.900s][info][gc           ] GC(215) To-space exhausted
```

이 한 줄이 GC 로그에 나타나면 즉각 주의를 기울여야 한다. To-space exhausted는 G1이 객체를 evacuate(복사)하려 했는데 목적지 Region을 찾지 못했다는 뜻이다. 이 상태가 계속되면 Full GC로 이어진다.

원인은 크게 세 가지다:
1. **힙이 거의 가득 찬 상태에서 할당이 급증** — Old Gen이 힙의 대부분을 차지하고, Mixed GC가 공간을 충분히 확보하지 못함
2. **Humongous allocation** — Region 크기의 50% 이상인 객체가 연속 Region을 점유하며 단편화 유발
3. **G1ReservePercent 부족** — evacuation 실패 방지용 예비 공간(기본 10%)이 모자람

## ZGC 로그: 다른 세계

ZGC의 로그 형식은 G1과 꽤 다르다. STW pause가 O(1)이므로, 관심사도 다르다.

```
[2024-01-15T14:23:05.123+0900][8.234s][info][gc,start ] GC(7) Garbage Collection (Allocation Rate)
[2024-01-15T14:23:05.123+0900][8.234s][info][gc,phases] GC(7) Pause Mark Start 0.021ms
[2024-01-15T14:23:05.234+0900][8.345s][info][gc,phases] GC(7) Concurrent Mark 110.567ms
[2024-01-15T14:23:05.234+0900][8.345s][info][gc,phases] GC(7) Pause Mark End 0.018ms
[2024-01-15T14:23:05.245+0900][8.356s][info][gc,phases] GC(7) Concurrent Mark Free 0.001ms
[2024-01-15T14:23:05.345+0900][8.456s][info][gc,phases] GC(7) Concurrent Process Non-Strong References 12.345ms
[2024-01-15T14:23:05.345+0900][8.456s][info][gc,phases] GC(7) Concurrent Reset Relocation Set 0.234ms
[2024-01-15T14:23:05.456+0900][8.567s][info][gc,phases] GC(7) Concurrent Select Relocation Set 3.456ms
[2024-01-15T14:23:05.456+0900][8.567s][info][gc,phases] GC(7) Pause Relocate Start 0.015ms
[2024-01-15T14:23:05.567+0900][8.678s][info][gc,phases] GC(7) Concurrent Relocate 98.765ms
[2024-01-15T14:23:05.567+0900][8.678s][info][gc,heap  ] GC(7) Min Capacity: 2048M(100%)
[2024-01-15T14:23:05.567+0900][8.678s][info][gc,heap  ] GC(7)   Mark Start: 1234M / 2048M
[2024-01-15T14:23:05.567+0900][8.678s][info][gc,heap  ] GC(7)   Mark End:   1456M / 2048M
[2024-01-15T14:23:05.567+0900][8.678s][info][gc,heap  ] GC(7)   Relocate Start: 1456M / 2048M
[2024-01-15T14:23:05.567+0900][8.678s][info][gc,heap  ] GC(7)   Relocate End:   678M / 2048M
[2024-01-15T14:23:05.567+0900][8.678s][info][gc       ] GC(7) Garbage Collection (Allocation Rate) 1234M->678M(2048M) 225.456ms
```

G1 로그와 비교하며 읽어보자.

**STW pause가 세 번 나온다** — `Pause Mark Start`(0.021ms), `Pause Mark End`(0.018ms), `Pause Relocate Start`(0.015ms). 전부 합쳐도 0.054ms다. G1의 22ms와는 차원이 다르다. ZGC의 STW pause는 힙 크기와 무관하게 일정하다.

**대부분의 시간이 Concurrent** — `Concurrent Mark`(110ms), `Concurrent Relocate`(98ms). 이 시간 동안 애플리케이션 스레드는 정상 동작한다. 총 GC 시간(225ms)이 길어 보여도 애플리케이션에 영향을 주는 STW는 0.05ms에 불과하다.

**`Garbage Collection (Allocation Rate)`** — 트리거 이유가 명시된다. 할당 속도가 빨라서 수집이 시작됨. 다른 트리거로는 `Allocation Stall`(할당이 수집을 따라잡지 못함), `Proactive`(여유로울 때 미리 수집) 등이 있다. `Allocation Stall`이 빈번하면 힙이 부족하다는 신호다.

**힙 변화** — Mark Start 시점 1234MB에서 Relocate End 시점 678MB로 감소. 556MB 회수. ZGC에서는 G1처럼 Eden/Survivor/Old 구분이 로그에 나오지 않는다. Generational ZGC(JDK 21 기본)에서는 Young/Old 구분이 있지만, 로그 형식은 위와 유사하게 phase 중심이다.

## 휴리스틱 표: 언제 문제라고 판단하는가

GC 로그에서 숫자를 읽을 수 있게 되었다면, 다음 질문은 "이 숫자가 정상인가?"다. 아래 표는 실무에서 검증된 임계값이다.

| 지표 | 임계값 | 의심할 문제 | 다음 확인 도구 |
|------|--------|-------------|---------------|
| Young GC 빈도 | > 10회/초 | 과도한 할당률 | async-profiler alloc 모드 |
| Young GC pause | > 50ms (G1) | 살아남는 객체 과다, Survivor 넘침 | GC 로그 Survivor 추이 |
| Mixed GC pause | > 200ms | Old Region 과다, 살아있는 객체 많음 | heap dump (시점 비교) |
| Full GC 발생 | 1회 이상/시간 | Old Gen 부족, 누수 가능성 | heap dump, jstat -gcutil |
| GC overhead | > 10% | 전반적 GC 압박 | JFR, Micrometer jvm.gc.overhead |
| To-space exhausted | 1회라도 발생 | Region 부족, humongous, 단편화 | GC 로그 Region 크기, humongous 빈도 |
| Allocation Stall (ZGC) | 1회라도 발생 | 힙 부족, 수집 속도 < 할당 속도 | 힙 증설 또는 할당률 감소 |

이 표에서 주목할 점은 "절대적인 정답"이 없다는 것이다. Young GC pause 50ms가 배치 서비스에서는 문제 없지만, 실시간 거래 서비스에서는 SLA 위반이다. 임계값은 서비스의 레이턴시 요구사항에 맞춰 조정해야 한다. 다만 Full GC 발생과 To-space exhausted는 서비스 종류와 무관하게 즉시 조사해야 할 신호다.

## 커뮤니티에서 흔한 오해 5가지

GC 로그를 해석할 때 자주 보이는 오해를 교정하자.

### 오해 1: "Full GC가 한 번이라도 나오면 심각한 문제다"

꼭 그렇지 않다. JVM 시작 직후 Metaspace 확장 과정에서 Full GC가 1~2회 발생하는 건 정상이다. `System.gc()` 호출(NIO direct buffer 정리 등)도 Full GC를 유발한다. 문제는 "운영 중 반복적으로" 발생할 때다. 시작 후 안정 상태에서 Full GC가 보이면 그때 의심하자.

### 오해 2: "GC pause 50ms면 괜찮다"

서비스에 따라 다르다 — 가 아니라, 판단 기준을 명확히 하자. API 서버의 p99 SLA가 100ms라면, GC pause 50ms는 요청 처리 시간의 절반을 GC가 먹는다는 뜻이다. 반면 분 단위 배치 작업이라면 50ms는 무의미하다. 기준은 "서비스의 p99 SLA 대비 GC pause가 차지하는 비율"이다. 10%를 넘으면 개선 대상으로 봐야 한다.

### 오해 3: "Mixed GC와 Young GC는 비슷한 거 아닌가"

전혀 다르다. Young GC는 Eden만 수집한다. Mixed GC는 Young + Old의 일부를 함께 수집한다. Mixed GC에서 pause가 길다면 Old Region에 살아있는 객체가 많다는 의미이므로, 근본 원인이 완전히 다른 방향(메모리 누수, 캐시 과다)을 가리킨다.

### 오해 4: "힙 사용률이 낮으면 GC 문제는 아니다"

위에서 본 Netflix의 grey failure 사례를 기억하자. 힙 사용률 60%여도 GC가 과도하게 자주 돌 수 있다. 할당률이 극단적으로 높으면 Young GC가 초당 수십 회 발생하고, 각 GC의 오버헤드가 누적되어 전체 처리량이 급감한다. GC overhead(전체 시간 대비 GC 시간 비율)를 반드시 함께 봐야 한다.

### 오해 5: "GC 로그를 켜면 성능이 떨어진다"

JDK 21 기준으로 `-Xlog:gc*` 수준의 로깅은 측정 불가능할 정도로 낮은 오버헤드를 가진다. debug/trace 레벨까지 켜면 약간의 영향이 있을 수 있지만, info 레벨은 프로덕션에서 항상 켜두는 것이 커뮤니티의 합의다. 장애가 터진 후 "그때 GC 로그가 없어서..."라는 상황이 GC 로그 오버헤드보다 훨씬 비싸다.

## 마무리

GC 로그를 읽는 눈을 길렀다면, 다음 단계는 "GC 로그만으로 부족할 때 무엇을 쓰는가"다. GC 로그는 "무슨 일이 일어났는지"를 알려주지만, "왜 일어났는지"를 알려면 추가 도구가 필요하다. jcmd로 Native Memory를 분해하고, async-profiler로 할당 핫스팟을 찾고, JFR로 시계열 데이터를 수집하는 방법을 다음 장에서 살펴보자.
