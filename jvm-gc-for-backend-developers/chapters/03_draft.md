# 3장. GC 알고리즘을 "언제 쓰는가" 기준으로

팀 리더가 묻는다. "G1이 기본값인데 ZGC로 바꿔야 할 이유가 있어?" 이 질문에 "상황에 따라 다릅니다"로 답하는 순간, 논의는 거기서 끝난다. 근거 있는 답을 하려면 각 GC가 어떤 문제를 풀기 위해 설계되었는지, 그리고 그 설계가 어떤 대가를 치르는지를 알아야 한다.

## 모든 GC는 하나의 스펙트럼 위에 있다

Bacon et al.(2004)은 "A Unified Theory of Garbage Collection"에서 tracing GC와 reference counting이 수학적 듀얼 관계임을 증명했다. 이 관점에서 보면 Serial부터 ZGC까지 모든 GC는 "얼마나 자주, 얼마나 오래 멈출 것인가"라는 하나의 축 위에 놓인다. 처리량을 극대화하려면 한꺼번에 오래 멈추는 편이 효율적이고, 멈춤을 최소화하려면 애플리케이션과 동시에 돌면서 CPU를 더 소비해야 한다.

이 트레이드오프를 머릿속에 깔고 가자. GC 알고리즘의 진화를 연대기로 나열하는 것은 의미가 없다. 각 단계가 "앞선 세대의 어떤 하나의 문제"를 풀려 했는지만 짚으면 충분하다.

## 네 세대가 풀려 한 "하나의 문제"

**Serial** — 단순함. 단일 스레드로 STW(Stop-The-World) 수집한다. 멀티코어 시대에 CPU를 놀리는 게 문제였다.

**Parallel** — Serial의 문제를 풀었다. 여러 스레드가 동시에 수집하니 처리량은 높다. 그러나 STW 시간 자체는 힙 크기에 비례해서 커진다. 배치 처리에는 여전히 최선이지만, 수백 밀리초~수 초의 정지는 API 서버에 난감하다.

**CMS(Concurrent Mark-Sweep)** — Parallel의 문제를 풀었다. 마킹을 애플리케이션과 동시에 수행해 pause를 50~200ms로 줄였다. 대신 Compaction이 없어 메모리 단편화가 누적되고, 결국 Full GC로 회귀하는 시한폭탄을 안고 있었다. JDK 9에서 deprecated, JDK 14에서 제거되었다.

**G1(Garbage-First)** — CMS의 단편화 문제를 풀었다. Region 기반 힙 레이아웃으로 부분 Compaction이 가능해졌고, pause-time 목표를 설정하면 그 안에서 가장 가비지가 많은 Region부터 수집한다(Detlefs et al. 2004). LinkedIn 엔지니어링 팀은 2016년 CMS에서 G1으로 전환하며 평균 pause를 150ms에서 50ms로 줄이고, CMS의 고질적 단편화 장애에서 벗어났다(LinkedIn Engineering Blog, 2016).

그렇다면 G1이면 모든 게 해결되었을까? 그렇지 않다. G1도 Mixed GC 단계에서 수십~수백 밀리초의 pause가 발생한다. p99 레이턴시가 10ms 미만이어야 하는 서비스에게 이 수치는 여전히 찜찜하다.

## 알고리즘별 트레이드오프 비교

| GC | Max Pause | Throughput 오버헤드 | 메모리 오버헤드 | 적합 시나리오 |
|---|---|---|---|---|
| Parallel | 수백ms~수초 | 기준(0%) | 기준(0%) | 배치 처리, 높은 처리량 우선 |
| G1 | 50~200ms | 5~10% | 10~20% | 범용 API 서버, 중간 레이턴시 |
| ZGC | <1ms | 5~15% | 15~25% | 저지연 필수, 대용량 힙 |
| Shenandoah | <10ms | 5~15% | 10~20% | 저지연, Red Hat/OpenJDK 환경 |

**이 표에서 주목할 점:** pause time과 메모리 오버헤드는 반비례 관계다. ZGC가 pause를 1ms 미만으로 잡아주는 대가로 15~25%의 추가 메모리를 요구한다. 4GB 힙이라면 약 600MB~1GB를 GC 메타데이터에 양보하는 셈이다. 반대로 Parallel GC는 추가 메모리를 거의 쓰지 않지만, 대형 힙에서 수 초의 정지를 감수해야 한다. "공짜 점심은 없다"는 사실을 이 표가 보여준다.

## ZGC: 힙 크기와 무관한 O(1) Pause

ZGC의 핵심 설계는 두 가지다.

**Colored Pointers** — 64비트 포인터의 상위 비트에 GC 메타데이터(marked0, marked1, remapped, finalizable)를 인코딩한다. 객체를 이동시켜도 포인터 색상만 바꾸면 되므로, 모든 참조를 한꺼번에 갱신할 필요가 없다.

**Load Barrier** — 애플리케이션이 참조를 읽을 때(load) 배리어가 개입해, 해당 참조가 올바른 위치를 가리키는지 확인하고 필요하면 교정한다. Write barrier가 아닌 load barrier를 선택함으로써 STW 없이 객체 이동(concurrent relocation)이 가능해졌다.

JEP 376(JDK 16)은 마지막 남은 STW 작업이던 thread stack scanning마저 concurrent로 전환했다. 이로써 ZGC의 pause는 힙이 8MB든 16TB든 O(1) — 수백 마이크로초 수준으로 일정해졌다.

## Generational ZGC: 게임 체인저

JDK 21에서 정식 도입된 Generational ZGC(JEP 439)는 기존 단일 세대 ZGC에 Young/Old 분리를 추가했다. 단명 객체를 Young 영역에서 빠르게 회수하니, allocation stall이 대폭 감소하고 처리량이 약 10% 향상된다.

Netflix 엔지니어링 팀은 핵심 스트리밍 서비스의 절반 이상을 Generational ZGC로 전환하며 "명시적 튜닝 없이(no explicit tuning)" pause 거의 0ms, CPU 약 10% 절감을 달성했다고 보고했다(Netflix Tech Blog, 2024). JDK 23부터는 ZGC의 기본 모드가 Generational로 변경되었다.

이 사례가 의미하는 바는 명확하다. JDK 21 이상을 쓸 수 있는 환경이라면, ZGC는 더 이상 "실험적 선택지"가 아니라 "튜닝 비용을 줄이는 실용적 대안"이다.

## Shenandoah: 또 다른 선택지

Shenandoah는 ZGC와 유사한 목표(저지연)를 다른 메커니즘으로 달성한다.

**Brooks Pointer** — 모든 객체 헤더 앞에 forwarding pointer를 배치한다. 동시 이동 중에도 이 포인터를 통해 항상 올바른 위치를 참조할 수 있다.

**Connection Matrix** — Region 간 참조를 행렬로 추적해 독립적으로 수집 가능한 Region 집합을 효율적으로 결정한다.

ZGC가 OS의 virtual memory 매핑(multi-mapping)에 의존하는 반면, Shenandoah는 이런 OS 기능에 비의존적이어서 이식성이 우수하다. 그러나 Oracle JDK에 포함되지 않는다는 점이 채택의 가장 큰 장벽이다. Red Hat 계열 OpenJDK(Amazon Corretto, Azul Zulu 포함)를 사용하는 환경이 아니라면 선택지에서 빠지는 경우가 많다.

## "G1이면 되나, ZGC로 갈 때인가" — 판단 기준 3가지

GC 선택을 고민하는 상황이라고 해보자. 다음 세 가지 질문에 순서대로 답해보자.

**1. p99 레이턴시가 비즈니스 요구사항인가?**

SLA에 "p99 응답시간 50ms 이하" 같은 조건이 명시되어 있고, G1의 Mixed GC pause(50~200ms)가 이를 위반한다면 ZGC를 검토할 때다. 반대로 "평균 응답시간 200ms 이하"만 요구된다면 G1으로 충분하다.

**2. 힙이 4GB 이상인가?**

ZGC의 설계 이점은 힙이 클수록 두드러진다. 2GB 힙에서는 G1의 pause도 짧아서 체감 차이가 미미하다. 4GB 이상부터 ZGC의 O(1) pause가 의미 있는 차별점이 된다.

**3. G1 튜닝 엔지니어링 시간 vs ZGC 무튜닝 비용을 비교했는가?**

G1에서 MaxGCPauseMillis, G1HeapRegionSize, InitiatingHeapOccupancyPercent를 조합해 목표 pause를 맞추려면 상당한 실험과 모니터링이 필요하다. ZGC는 대부분의 경우 `-XX:+UseZGC -XX:+ZGenerational` 두 플래그만으로 동작한다. 튜닝에 투입할 엔지니어 시간 대비 ZGC 전환의 메모리 오버헤드(15~25%)를 비교해보자. 클라우드 환경에서 메모리 비용이 엔지니어 인건비보다 저렴한 경우가 대부분이다.

## GC 선택 의사결정 플로차트

```
[시작] p99 레이턴시가 비즈니스 SLA에 명시되어 있는가?
  │
  ├─ No → G1 (기본값) 유지. MaxGCPauseMillis=200 설정 후 모니터링.
  │
  └─ Yes → 힙 4GB 이상인가?
              │
              ├─ No → G1으로도 pause 충분히 짧음. G1 유지 후 측정.
              │
              └─ Yes → JDK 21+ 사용 가능한가?
                        │
                        ├─ No → G1 튜닝 또는 JDK 업그레이드 검토.
                        │
                        └─ Yes → Oracle JDK / OpenJDK 사용 환경인가?
                                  │
                                  ├─ Oracle JDK → ZGC (Generational)
                                  │
                                  └─ Red Hat 계열 OpenJDK → ZGC 또는 Shenandoah
                                     (Shenandoah: OS VM 비의존, ZGC: pause 더 짧음)
```

## 마무리

GC 선택은 "최신이 최선"이 아니다. Parallel GC가 배치 워크로드에 여전히 최적인 것처럼, 각 GC는 해결하려는 문제가 다르다. 핵심은 세 가지 질문 — p99 요구사항, 힙 크기, 튜닝 비용 — 에 근거해서 판단하는 것이다. "G1이 기본값이니까"라는 관성도, "ZGC가 최신이니까"라는 호기심도 판단 기준이 될 수 없다.

GC를 골랐다면 이제 그 GC가 내뱉는 로그를 읽을 차례다. 다음 장에서는 GC 로그 한 덩어리를 펼쳐놓고, "이 숫자가 정상인지 비정상인지"를 판별하는 눈을 길러보자.
