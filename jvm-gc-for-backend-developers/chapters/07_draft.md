# 7장. Kubernetes/MSA 환경의 JVM

새벽 3시, PagerDuty 알림이 울린다. "Pod OOMKilled — container memory limit exceeded." 대시보드를 열어보니 해당 Pod의 힙 사용량은 `-Xmx`의 70%도 안 된다. 힙은 멀쩡한데 왜 죽었을까? kubectl describe pod를 치면 이런 출력이 나온다.

```
State:          Terminated
  Reason:       OOMKilled
  Exit Code:    137
Last State:     Terminated
  Reason:       OOMKilled
  Exit Code:    137
```

Exit Code 137은 SIGKILL(128+9)이다. 커널의 OOM Killer가 프로세스를 강제 종료시킨 것이다. JVM의 OutOfMemoryError와는 전혀 다른 메커니즘이다. JVM은 자기가 왜 죽었는지도 모른다 — heap dump도, 에러 로그도 남기지 못한다. 이것이 컨테이너 위 JVM의 첫 번째 난관이다.

## UseContainerSupport: 함정의 역사

JDK 8u191 이전의 JVM은 컨테이너를 모른다. `/proc/meminfo`에서 호스트 전체 메모리를 읽고, 그 1/4을 기본 힙 크기로 잡는다. 호스트가 64GB이고 컨테이너 limit이 2GB라면? JVM은 16GB 힙을 잡으려 하고, 즉시 OOMKilled된다.

JDK 10에서 `-XX:+UseContainerSupport`가 도입되어 기본 활성화되었다(JDK-8146115). cgroup v1의 `memory.limit_in_bytes`를 읽어 컨테이너 메모리 제한을 인식한다. JDK 8u191에 백포트되면서 대부분의 환경에서 이 문제는 해결되었다.

하지만 2026년 현재, 새로운 함정이 있다. cgroup v2다. JDK 15부터 cgroup v2를 지원하지만, 일부 구형 JDK 11 마이너 버전에서는 cgroup v2 환경을 인식하지 못한다. Kubernetes 1.25 이상은 기본적으로 cgroup v2를 사용하므로, JDK 버전이 cgroup v2를 지원하는지 반드시 확인해야 한다. JDK 21을 쓴다면 걱정할 필요 없다.

그렇다면 UseContainerSupport만 믿으면 되는 걸까? 아니다. 이 옵션은 "호스트 전체 메모리 대신 컨테이너 limit을 본다"는 것일 뿐, 힙을 적절한 크기로 잡아주는 건 아니다. 기본 동작은 여전히 인식된 메모리의 1/4을 힙으로 잡는 것이다. 2GB limit이면 약 512MB. 이 크기가 서비스에 적절한지는 개발자가 판단해야 한다.

## 컨테이너 메모리 공식: -Xmx를 어떻게 잡을 것인가

JVM 프로세스가 사용하는 메모리는 힙만이 아니다. 컨테이너 limit을 설정할 때 반드시 아래 공식을 기억해두자.

```
Container Limit ≥ Heap(-Xmx)
                 + Metaspace(~256MB)
                 + Code Cache(~256MB)
                 + Thread Stacks(스레드 수 × 1MB)
                 + Direct Buffers(~256MB)
                 + GC/JVM Overhead(~512MB)
```

구체적인 예를 들어보자. Spring Boot 서비스가 Tomcat 기본 스레드 200개를 쓰고, `-Xmx`를 1GB로 잡았다면:

| 영역 | 크기 |
|------|------|
| Heap (-Xmx) | 1,024 MB |
| Metaspace | 200 MB |
| Code Cache | 200 MB |
| Thread Stacks (200 × 1MB) | 200 MB |
| Direct Buffers | 128 MB |
| GC/JVM Overhead | 248 MB |
| **합계** | **~2,000 MB** |

이 표에서 주목할 점은 힙 1GB를 쓰려면 컨테이너 limit이 최소 2GB는 되어야 한다는 것이다. `-Xmx`가 컨테이너 limit의 절반 정도를 차지한다. 이것이 "container_limit x 0.6~0.7 = -Xmx"라는 경험칙의 근거다. 2GB limit이면 `-Xmx`는 1.2~1.4GB가 안전하고, 위 예시처럼 스레드가 많으면 1GB 이하로 내려야 할 수도 있다.

### MaxRAMPercentage: 편리하지만 찜찜하다

`-XX:MaxRAMPercentage=75.0`을 쓰면 컨테이너 limit의 75%를 힙으로 잡는다. 편리해 보인다. 하지만 반대 의견도 만만치 않다.

**찬성 논거:** 컨테이너 limit을 바꾸면 힙도 자동으로 따라간다. 환경별(dev/staging/prod) limit이 다를 때 하나의 JVM 옵션으로 통일 가능.

**반대 논거:** limit 변경의 부수효과를 예측하기 어렵다. limit을 4GB에서 8GB로 올렸을 때 힙이 3GB에서 6GB로 뛰면, GC 특성이 완전히 달라진다. Full GC 시간이 두 배로 늘어날 수 있다. Datadog의 JVM 컨테이너 가이드도 `-Xmx`와 `-Xms`를 명시적으로 설정할 때 MaxRAMPercentage가 무시된다고 경고한다.

판단 기준을 제시하자. 서비스가 안정 궤도에 올라 limit을 자주 바꾸지 않는다면, 명시적 `-Xmx`가 안전하다. 아직 적정 크기를 탐색 중이고 limit을 자주 조정한다면, MaxRAMPercentage로 시작하되 안정화 후 명시적 값으로 전환하는 편이 낫다.

## -Xms = -Xmx: 왜 같게 잡는가

컨테이너 환경에서는 `-Xms`와 `-Xmx`를 동일하게 설정하는 것이 권장된다. 이유는 두 가지다.

**첫째, RSS 예측 가능성.** `-Xms`가 작으면 JVM은 필요할 때마다 OS에 메모리를 요청한다. 이 과정에서 RSS(Resident Set Size)가 불규칙하게 변동하고, Kubernetes의 리소스 모니터링이 혼란스러워진다. `-Xms = -Xmx`로 설정하면 시작 시점에 전체 힙을 확보하므로 RSS가 일정하다.

**둘째, GC 힙 축소/확장 비용 제거.** GC가 힙을 확장하거나 축소할 때 추가적인 시스템 콜과 메모리 매핑이 필요하다. 트래픽이 요동치는 서비스에서 힙이 줄었다 늘었다를 반복하면 GC pause에 추가 지연이 끼어든다. 처음부터 최대 크기로 확보해두면 이 비용이 사라진다.

물론 단점도 있다. 시작 즉시 전체 메모리를 점유하므로 노드의 다른 Pod과 리소스 경합이 생길 수 있다. 하지만 Kubernetes에서 requests = limits로 설정하는 Guaranteed QoS 클래스를 쓴다면 이 문제는 스케줄링 단계에서 해결된다.

## Liveness Probe와 GC Pause: 연쇄 장애의 시작

이제 가장 끔찍한 안티패턴을 살펴보자. GC pause가 liveness probe timeout보다 길어지는 상황이다.

시나리오를 상상해보자. G1GC Mixed GC가 300ms 걸린다. Liveness probe의 `timeoutSeconds`가 1초, `failureThreshold`가 3이다. 정상 상태에서는 문제없다. 하지만 트래픽 급증으로 Mixed GC가 연속 발생하면서 1.5초간 응답이 불가능해진다. 3초(1초 x 3회) 안에 정상 응답을 돌려주지 못하면 kubelet이 Pod을 재시작한다.

재시작된 Pod은 cold start 상태다. JIT 컴파일이 안 되어 있고, 캐시도 비었다. 처리 능력이 낮은 상태에서 기존 트래픽이 몰려오면 GC 압박이 더 심해진다. 다시 liveness probe 실패. 다시 재시작. 이것이 연쇄 장애다.

한국 개발자 커뮤니티에서도 블랙프라이데이, 수능 성적 발표 등 트래픽 피크 시점에 이 패턴으로 대규모 장애를 겪었다는 회고가 여럿 공유된 바 있다.

**해결책은 probe를 역할별로 분리하는 것이다:**

```yaml
# startup probe: 초기 구동 보호 (최대 5분 허용)
startupProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 60

# liveness probe: deadlock 감지용으로만 (관대하게)
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 5

# readiness probe: 트래픽 제어 (엄격하게)
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 3
```

핵심 원칙을 정리하자:
- **Liveness probe는 관대하게** — "이 프로세스가 완전히 죽었는가(deadlock)"만 판단. GC pause 때문에 재시작되면 안 된다. `failureThreshold` 5 이상, `timeoutSeconds` 5초 이상.
- **Readiness probe는 엄격하게** — "지금 트래픽을 받을 수 있는 상태인가"를 판단. 실패하면 Pod은 살아있지만 Service endpoint에서 빠진다. 트래픽이 줄면 GC 압박도 줄어 자연 회복된다.
- **Startup probe로 초기 구동 보호** — Spring Boot 대형 애플리케이션은 시작에 1~2분 걸릴 수 있다. startup probe가 성공하기 전에는 liveness/readiness가 작동하지 않는다.

## OOMKilled 디버깅 순서도

Pod이 OOMKilled되었을 때, 아래 순서로 원인을 좁혀가자.

```
1. cgroup limit 확인
   └─ kubectl describe pod → resources.limits.memory
   └─ 값이 너무 작은가? → limit 증설 검토

2. JVM 힙 확인
   └─ -Xmx 값이 limit과 같거나 가까운가?
   └─ 그렇다면 → off-heap 공간 부족. -Xmx를 limit × 0.6~0.7로 낮추기

3. Off-heap 분해
   └─ jcmd <pid> VM.native_memory summary (사전에 -XX:NativeMemoryTracking=summary 필요)
   └─ Metaspace가 비정상 증가? → classloader leak 의심 (Part 6 사례 D 참조)
   └─ Thread 수가 비정상? → 스레드풀 설정 확인
   └─ Direct Buffer가 큰가? → Netty ByteBuf leak 의심

4. Native Memory 확인
   └─ JNI, Unsafe, mmap 등 JVM 관리 밖 메모리
   └─ pmap <pid> 또는 /proc/<pid>/smaps로 매핑 확인
```

실제 dmesg 출력 예시도 확인해보자:

```
[Thu Jan 15 14:30:12 2024] Memory cgroup out of memory: Killed process 1234 (java)
  total-vm:4521984kB, anon-rss:2097152kB, file-rss:45678kB
```

`anon-rss`가 2,097,152KB = 2GB로 정확히 컨테이너 limit에 도달했다. JVM 프로세스의 anonymous RSS(힙 + off-heap)가 limit을 넘긴 것이다.

## 수평 확장 vs 수직 튜닝: 판단 기준

GC 문제를 만났을 때, "Pod을 더 띄울까(수평 확장)" 아니면 "메모리를 더 줄까(수직 튜닝)" 고민이 된다. 판단 기준을 제시하자.

**수평 확장이 먼저인 경우:**
- 장애가 현재 진행 중이고 즉각적인 완화가 필요할 때
- GC 문제의 근본 원인을 아직 모를 때 (시간을 벌어야 할 때)
- 워크로드가 stateless이고 Pod 추가가 쉬울 때

**수직 튜닝이 먼저인 경우:**
- 메모리 누수가 확인되어 Pod을 늘려도 언젠가 같은 문제가 반복될 때
- 비용 제약으로 Pod 수를 늘리기 어려울 때
- 힙 크기가 이미 충분한데 GC 설정이 최적이 아닐 때

커뮤니티의 실용적 합의는 이렇다: "일단 수평 확장으로 시간을 벌고, 동시에 근본 원인을 조사한다." 장애 상황에서 튜닝을 시도하는 건 불타는 건물 안에서 배선을 고치는 격이다. 먼저 불을 끄고, 그 다음에 원인을 찾자.

하지만 수평 확장만으로는 해결되지 않는 문제가 있다. 메모리 누수라면 Pod을 100개로 늘려도 각각이 시간이 지나면 OOMKilled된다. 근본 원인 조사를 병행하지 않으면 "Pod 재시작 빈도가 좀 줄어든 것 같은데..."라는 착각 속에 문제가 커질 수 있다.

## 마무리

Kubernetes 위의 JVM은 "JVM이 알아서 해준다"의 범위가 확연히 줄어드는 환경이다. 컨테이너 메모리 공식을 기억하고, probe를 역할별로 분리하고, OOMKilled가 나면 순서도를 따라 원인을 좁혀가자.

다음 장에서는 코드 레벨로 내려간다. Kotlin의 data class copy(), Coroutine continuation, Spring WebFlux의 Direct Buffer 등 — 개발자가 작성하는 코드가 GC에 어떤 부담을 주는지, 어디를 주의해야 하는지를 살펴보자.
