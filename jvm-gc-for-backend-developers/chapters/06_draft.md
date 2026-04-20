# 6장. 실전 장애 디버깅 플레이북

이론을 알아도 장애 현장에서 머리가 하얘지는 경험은 누구나 한다. GC 로그를 읽을 줄 알고, 도구도 조합할 수 있게 되었다. 그런데 새벽 3시에 슬랙 알림이 울리고 대시보드가 빨갛게 물들면, "그래서 뭐부터 하지?"라는 질문 앞에서 멈칫하게 된다. 이 장에서는 다섯 가지 대표적인 장애 패턴을 가져와 "증상을 보고, 무엇을 의심하고, 어떤 도구로 확인하고, 어떻게 조치하는가"의 순서를 밟아보자.

---

## 사례 A: 특정 시간대 응답 지연 스파이크

### 상황

모니터링 대시보드에서 p99 레이턴시가 주기적으로 급등한다. 평소 30ms 수준인 API 응답이 5분~10분 간격으로 300ms까지 치솟는다. 사용자 트래픽이 특별히 늘어난 것도 아닌데 스파이크가 반복된다면, GC pause를 의심할 때다.

### 플레이북

| 단계 | 행동 | 세부 |
|------|------|------|
| 증상 | p99 레이턴시 주기적 급등 | APM 대시보드에서 시간대 패턴 확인 |
| 의심 | GC pause가 응답 지연의 원인 | Mixed GC 또는 Full GC 타이밍 일치 여부 |
| 확인 도구 | GC 로그 타임스탬프 + APM 스파이크 시간대 대조 | `-Xlog:gc*:time` 출력의 타임스탬프와 APM 그래프 오버레이 |
| 조치 | Old Gen occupancy 확인 → Mixed GC 빈도 조정 또는 힙 증설 | `-XX:InitiatingHeapOccupancyPercent` 조정, 할당률 감소 |

### 해석

GC 로그의 타임스탬프와 APM 레이턴시 스파이크가 정확히 겹치면 범인은 확정이다. 여기서 한 발 더 나아가야 한다. Mixed GC가 과다하다면 Old Gen에 승격되는 객체가 많다는 뜻이고, 이는 Young Gen이 너무 작거나 장수명 객체의 할당이 급증했음을 가리킨다.

Netflix의 jvmquake 프로젝트는 이보다 더 교활한 패턴을 다룬다. GC가 OOM을 던지지는 않지만 전체 실행 시간의 대부분을 GC에 소비하는 "grey failure" 상태다. 서비스는 살아 있는 것처럼 보이지만 실질적으로 요청을 처리하지 못한다. Health check는 통과하지만 실제 비즈니스 로직은 멈춰 있는, 난감한 상태다. jvmquake는 GC 시간이 누적 임계값(기본 30초)을 초과하면 의도적으로 OOM을 유발해 heap dump를 남기고 프로세스를 종료시킨다(Netflix Tech Blog, 2019). 이런 grey failure를 탐지하려면 단순히 GC pause 한 번의 길이가 아니라, GC overhead(전체 시간 대비 GC 소요 비율)를 모니터링해야 한다.

---

## 사례 B: 컨테이너 OOMKilled

### 상황

Kubernetes Pod가 재시작되고, `kubectl describe pod`에 exit code 137이 찍혀 있다. 힙 사용량 그래프를 보면 `-Xmx`에 한참 여유가 있는데 왜 죽었을까? "힙은 여유 있는데 왜 죽지?" — 컨테이너 환경에서 가장 빈번한 고충이다.

### OOMKilled 이벤트 로그 예시

```
$ kubectl describe pod payment-service-7d4f8b9c6-x2k5p
...
State:          Running
Last State:     Terminated
  Reason:       OOMKilled
  Exit Code:    137
  Started:      Sat, 15 Mar 2026 02:13:44 +0900
  Finished:     Sat, 15 Mar 2026 03:47:22 +0900

$ dmesg | grep -i "killed process"
[Sat Mar 15 03:47:22 2026] Memory cgroup out of memory: Killed process 1847 (java)
  total-vm:4521340kB, anon-rss:2097152kB, file-rss:45632kB
```

### 플레이북

| 단계 | 행동 | 세부 |
|------|------|------|
| 증상 | Pod 재시작, exit code 137 | `kubectl describe pod`로 OOMKilled 확인 |
| 의심 | cgroup memory limit < JVM 실제 RSS | off-heap 영역이 계산에서 누락 |
| 확인 도구 | `kubectl top pod` + `jcmd <pid> VM.native_memory summary` | RSS vs -Xmx 차이 확인 |
| 조치 | 메모리 공식 기반으로 container limit 재설정 또는 -Xmx 축소 | 아래 공식 참조 |

### JVM 메모리 공식

```
Container Limit ≥ Xmx + Metaspace + Code Cache + (Threads × Stack Size) + Direct Buffers + GC Overhead

구체적으로:
Container Limit ≥ Xmx + 256MB(metaspace) + 256MB(code cache)
                + (threads × 1MB) + 256MB(direct buffers) + 512MB(overhead)
```

실무에서는 이 공식을 매번 정밀하게 계산하기 어렵다. 경험칙으로 `container_limit × 0.6~0.7 = -Xmx`를 적용하는 편이 낫다. 예를 들어 container limit이 4GB라면 `-Xmx`는 2.4GB~2.8GB로 설정한다.

왜 이렇게 많은 여유가 필요할까? JVM의 메모리 사용은 힙만이 아니다. Metaspace(클래스 메타데이터), Code Cache(JIT 컴파일 코드), 스레드 스택(스레드 수 × 1MB), Direct Buffer(Netty 등 NIO), GC 자체의 내부 구조체 — 이 모든 것이 힙 바깥에서 RSS를 점유한다. `-Xmx`를 container limit에 거의 맞춰버리면 off-heap이 자랄 공간이 없어 OOMKilled가 발생한다.

---

## 사례 C: 힙 사용량 계단식 증가 (Memory Leak)

### 상황

Old Gen 사용량 그래프가 톱니 모양이 아니라 계단 형태다. Full GC가 발생해도 사용량이 이전 수준으로 돌아가지 않고, 조금씩 올라간다. 전형적인 메모리 누수 패턴이다.

### 플레이북

| 단계 | 행동 | 세부 |
|------|------|------|
| 증상 | Old Gen 사용량이 Full GC 후에도 감소하지 않음 | Grafana에서 `jvm.memory.used{area="heap", id="Old Gen"}` 추이 |
| 의심 | 특정 객체가 해제되지 않고 누적 | GC Root에서 도달 가능한 경로가 남아 있음 |
| 확인 도구 | 시점 A/B heap dump 비교 → MAT retention path | `jcmd <pid> GC.heap_dump /tmp/heapA.hprof` (시간차 2회) |
| 조치 | retention path에서 의도치 않은 참조 제거 | close() 호출 누락, static 컬렉션 정리, WeakReference 전환 |

### 실제 사례와 교훈

**Freshworks 사례(2024):** JobExecutor의 `close()` 미호출이 원인이었다. 트래픽에 비례해 서서히 증가하는 패턴이라 초기에는 "트래픽이 늘어서 그런가?"로 넘어가기 쉬웠다. heap dump에서 retention path를 추적하자 JobExecutor 인스턴스가 GC Root로부터 끊어지지 않고 있었다.

**GetYourGuide 사례(2024):** heap snapshot 비교에서 메모리 증가의 주범이 스레드 과다 생성이었다. 메모리 누수가 아니라 스레드 스택(off-heap)이 문제였지만, 증상은 동일하게 "메모리가 계속 오른다"로 나타났다. 이 사례는 heap dump만 보면 오진할 수 있음을 보여준다. Old Gen이 아닌 Native Memory 영역을 `jcmd VM.native_memory`로 함께 확인하는 습관이 중요하다.

기억해두자. 계단식 증가를 보면 곧바로 "leak"이라 단정하지 말고, 먼저 증가하는 영역이 힙인지 off-heap인지를 구분하는 것이 첫 번째 분기점이다.

---

## 사례 D: Metaspace OOM

### 상황

```
java.lang.OutOfMemoryError: Metaspace
```

애플리케이션 로그에 이 메시지가 뜬다. 힙은 여유가 있는데 Metaspace가 한계에 도달했다. 원인은 크게 두 갈래다 — classloader leak과 constant pool 비정상 증가. 이 둘은 진단 방법이 다르므로 구분이 중요하다.

### 플레이북

| 단계 | 행동 | 세부 |
|------|------|------|
| 증상 | `OutOfMemoryError: Metaspace` | 애플리케이션 로그 확인 |
| 의심 | classloader leak 또는 constant pool 비정상 증가 | 클래스 수 증가 여부로 1차 분기 |
| 확인 도구 | `jcmd <pid> VM.metaspace` + JFR + `-Xlog:class+load` | 클래스 수 안정적이면 constant pool, 증가하면 classloader leak |
| 조치 | 원인별 대응 (아래 참조) | classloader: 재배포 방식 수정, constant pool: 계측 도구 점검 |

### Classloader Leak 재현 코드

```java
// Spring DevTools 스타일 classloader 누적 재현
@Component
public class LeakyClassLoaderDemo {

    private final List<ClassLoader> leakedLoaders = new ArrayList<>();

    @Scheduled(fixedRate = 5000)
    public void simulateHotReload() {
        // 새 ClassLoader를 만들면서 이전 것을 해제하지 않음
        URLClassLoader loader = new URLClassLoader(
            new URL[]{getPluginJarUrl()},
            this.getClass().getClassLoader()
        );
        try {
            Class<?> plugin = loader.loadClass("com.example.Plugin");
            plugin.getDeclaredConstructor().newInstance();
            // loader.close()를 호출하지 않고 참조를 유지
            leakedLoaders.add(loader);  // GC Root에서 도달 가능 → 언로드 불가
        } catch (Exception e) {
            log.error("Plugin load failed", e);
        }
    }
}
```

이 패턴에서 `leakedLoaders` 리스트가 ClassLoader 참조를 잡고 있으므로, 해당 ClassLoader가 적재한 모든 클래스의 메타데이터가 Metaspace에서 해제되지 않는다. Spring DevTools의 restart 기능이 반복적으로 ClassLoader를 생성하는 환경에서, ThreadLocal이나 static 필드가 이전 ClassLoader를 참조하면 동일한 문제가 발생한다.

### Constant Pool 증가 — Bempel 사례(2023)

Bempel이 보고한 사례는 더 교활하다. 클래스 수는 안정적인데 Metaspace가 계속 증가한다. 범인은 `Instrumentation.retransformClasses()`였다. APM 에이전트가 클래스를 반복적으로 재변환(retransform)할 때마다 constant pool이 선형적으로 증가했다. 전형적인 classloader leak과 다른 패턴이므로 `jcmd <pid> VM.metaspace`로 클래스 수와 Metaspace 사용량을 분리해서 관찰해야 한다. 클래스 수가 안정적인데 Metaspace만 오르면, 계측(instrumentation) 도구를 의심하자.

### 진단 명령어

```bash
# Metaspace 상세 현황
jcmd <pid> VM.metaspace

# 클래스 로딩 이력 추적
-Xlog:class+load=info:file=classload.log:time,uptime

# JFR로 클래스 로딩 이벤트 수집
jcmd <pid> JFR.start name=metaspace settings=profile duration=5m \
  filename=/tmp/metaspace.jfr
```

---

## 사례 E: Full GC 반복

### 상황

GC 로그에 Full GC가 반복적으로 나타나고, 한 번에 수 초씩 멈춘다. G1을 쓰고 있는데 왜 Full GC가 발생할까? G1에서 Full GC는 "최후의 수단"이다. 정상적인 운영에서는 Young GC와 Mixed GC로 충분해야 한다. Full GC가 반복된다면 evacuation failure가 발생하고 있을 가능성이 높고, 그 배후에는 humongous allocation이 있는 경우가 많다.

### 플레이북

| 단계 | 행동 | 세부 |
|------|------|------|
| 증상 | GC 로그에 Full GC 반복, pause 수 초 | `[Full GC (Allocation Failure)]` 또는 `to-space exhausted` |
| 의심 | Humongous allocation으로 Region 고갈 | G1 Region 크기의 절반(50%) 초과 객체 |
| 확인 도구 | GC 로그에서 `humongous` 키워드 검색 + `jcmd <pid> GC.heap_info` | humongous region 점유 비율 확인 |
| 조치 | Region size 증가 시도 → 효과 없으면 애플리케이션 변경 | `-XX:G1HeapRegionSize` 증가 또는 대형 객체 할당 제거 |

### Humongous Allocation 재현 코드

```java
@RestController
public class ReportController {

    @GetMapping("/export/full-report")
    public ResponseEntity<byte[]> exportFullReport() {
        // 실제 서비스에서 흔한 패턴: 대용량 데이터를 한 번에 메모리에 적재
        List<OrderDto> allOrders = orderRepository.findAllByDateRange(
            LocalDate.now().minusMonths(3), LocalDate.now()
        );

        // 수십MB 크기의 byte[] — G1 Region(기본 4MB~32MB)의 절반 초과
        byte[] excelBytes = excelExporter.toByteArray(allOrders);

        return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_TYPE, "application/vnd.ms-excel")
            .body(excelBytes);  // 이 byte[]가 humongous object
    }
}
```

Region 크기가 기본 4MB일 때, 2MB를 초과하는 객체는 humongous로 분류된다. 위 코드에서 3개월치 주문 데이터를 엑셀로 변환하면 수십 MB의 byte[]가 생성되고, 이것이 여러 Region을 연속으로 점유한다. 이런 요청이 동시에 여러 건 들어오면 Region이 고갈되어 Full GC로 이어진다.

### Slusarski 사례(2020): Region 크기 증가로는 부족하다

Slusarski가 보고한 사례에서는 Region을 4MB에서 8MB로 확대해도 문제가 해결되지 않았다. 72개 Region이 갑자기 할당되며 전체 640개 Region 중 635개를 점유하는 스파이크가 발생했다. 근본 원인을 추적하자 네 가지 요인이 복합적으로 작용하고 있었다.

1. Hazelcast 직렬화가 대형 byte[] 생성
2. 40MB 파일 업로드를 메모리에 통째로 버퍼링
3. Hibernate EAGER fetch로 연관 객체 대량 로딩
4. 100MB 이상 응답을 chunking 없이 한 번에 직렬화

결론은 명확했다. "GC를 애플리케이션에 맞추려 하지 말고, 애플리케이션을 GC와 잘 동작하도록 바꿔라(Change our application to work better with GC — instead of tuning GC for the application)." Region 크기를 키우는 것은 임계값을 올릴 뿐, 대형 객체 할당 자체를 제거하지는 못한다.

### Microsoft 사례(2023): 낭비되는 메모리의 규모

Microsoft 엔지니어링 팀은 80GB 힙에서 Region 크기 32MB 환경을 분석했다. 14.4GB의 실제 데이터가 25.6GB의 Region을 점유하고 있었다 — 11.2GB가 Region 내부 단편화로 낭비되고 있었다. Humongous 객체가 Region을 부분적으로만 사용하면서 나머지 공간이 버려지는 것이다. 이 수치는 humongous allocation이 메모리 효율에 미치는 영향을 적나라하게 보여준다.

---

## 다섯 사례를 관통하는 원칙

다섯 가지 사례를 돌아보면 공통 패턴이 보인다.

첫째, **증상과 원인 사이에 항상 한 단계 이상의 간접층이 있다.** 응답 지연의 원인이 GC이고, OOMKilled의 원인이 off-heap이고, 메모리 증가의 원인이 스레드 생성일 수 있다. 증상에서 곧바로 "이거겠지"라고 뛰어가면 오진한다.

둘째, **"무엇을 찾으러 가는지"를 먼저 정해야 한다.** heap dump를 떠놓고 이것저것 클릭하는 것은 시간 낭비다. "Old Gen에서 해제되지 않는 객체의 retention path를 찾겠다"처럼 구체적인 질문을 들고 도구에 접근하자.

셋째, **GC 튜닝보다 애플리케이션 변경이 근본 해결인 경우가 많다.** 사례 E에서 Region 크기를 키우는 것은 응급 처치일 뿐이다. 대형 객체 할당을 스트리밍으로 전환하거나, 불필요한 EAGER fetch를 제거하는 것이 지속 가능한 해결이다.

## 마무리

이 다섯 가지 플레이북이 모든 GC 장애를 커버하지는 않는다. 하지만 현장에서 마주치는 장애의 80% 이상은 이 다섯 패턴의 변형이다. "증상 → 의심 → 확인 → 조치"의 순서를 체화해두면, 새로운 변형을 만나더라도 당황하지 않고 첫 번째 단계를 밟을 수 있다.

다음 장에서는 이 사례들 중 다수가 발생하는 무대인 Kubernetes 환경에서 JVM이 갖는 고유한 문제들을 살펴보자.
