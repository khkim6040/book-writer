# 2장. 힙의 구조는 왜 이렇게 생겼나

Spring Boot 앱에 `-Xmx2g`를 설정했다. 그런데 `top` 명령어로 보면 RSS가 3GB를 넘는다. 2GB를 줬는데 왜 3GB를 쓰는 걸까? 혹시 메모리 누수인가 싶어 힙 덤프를 떠보면 힙 사용량은 정상이다. 그렇다면 나머지 1GB는 대체 어디에 있는 걸까?

이 질문에 답하려면 JVM이 메모리를 어떻게 나눠 쓰는지부터 알아야 한다. 그리고 그 구조가 "왜" 이렇게 생겼는지를 이해하면, 장애 상황에서 어디를 먼저 의심해야 하는지가 자연스럽게 따라온다.

## 대부분의 객체는 금방 죽는다 — Generational Hypothesis

1984년, David Ungar는 "Generation Scavenging"이라는 논문에서 하나의 관찰 결과를 실증했다. 대부분의 객체는 생성된 직후 곧바로 쓸모없어진다는 것이다. HTTP 요청을 처리하는 Spring MVC 컨트롤러를 생각해보자. 요청이 들어오면 DTO를 만들고, 서비스 로직을 타고, 응답 객체를 조립한 뒤 반환한다. 이 과정에서 생성된 객체 대부분은 응답이 나가는 순간 더 이상 참조되지 않는다. 수명이 수십 밀리초에 불과하다.

이 관찰이 왜 중요할까? 만약 전체 힙을 한 번에 스캔해서 죽은 객체를 찾아야 한다면, 2GB 힙 전체를 매번 뒤져야 한다. 하지만 "대부분이 금방 죽는다"는 사실을 알고 있다면, 최근에 생성된 객체들만 모아두고 그 영역만 자주 청소하는 편이 훨씬 효율적이다. 이것이 Young Generation과 Old Generation을 분리하는 근본 동기다.

그렇다면 이 가설이 항상 성립할까? 그렇지 않다. In-memory 캐시를 대량으로 사용하는 서비스를 생각해보자. Caffeine 캐시에 수십만 개의 엔트리를 올려두면, 이 객체들은 애플리케이션이 살아 있는 한 계속 살아남는다. 장수명 세션 객체도 마찬가지다. WebSocket 기반 채팅 서비스에서 사용자별 세션 객체를 유지하면, 이 객체들은 Young Generation을 빠르게 졸업하고 Old Generation에 쌓인다. 이런 워크로드에서는 Old Generation이 빠르게 차오르고, 결국 전체 힙을 대상으로 하는 수집(Full GC)이 빈번해진다.

가설이 깨지는 워크로드라고 해서 Generational 구조가 무의미한 것은 아니다. 캐시 엔트리를 많이 쓰더라도 요청 처리 과정에서 생기는 단명 객체는 여전히 대다수를 차지한다. 다만, Old Generation의 크기를 넉넉히 잡아야 한다는 판단 기준이 달라질 뿐이다.

## Region 기반 설계 — G1이 힙을 격자로 나눈 이유

Young/Old 분리만으로는 해결되지 않는 문제가 있다. Old Generation이 수 GB로 커지면, 그 안에서 죽은 객체를 찾아 정리하는 데 수 초가 걸릴 수 있다. CMS(Concurrent Mark-Sweep)는 이 문제를 동시 마킹으로 완화했지만, 메모리 단편화라는 새로운 골칫거리를 안겨줬다. LinkedIn 엔지니어링 팀이 2016년 CMS에서 G1으로 전환한 사례에서 보듯, CMS의 단편화 문제는 결국 Full GC를 유발하며 평균 pause time 150ms를 기록하게 만들었다.

Detlefs 등이 2004년 ISMM에서 발표한 "Garbage-First Garbage Collection" 논문은 다른 접근을 제안했다. 힙을 고정된 Young/Old 영역으로 나누는 대신, 동일한 크기의 Region으로 격자처럼 쪼개는 것이다. 각 Region은 상황에 따라 Eden이 되기도 하고, Survivor가 되기도 하고, Old가 되기도 한다.

이 설계의 핵심 이점은 무엇일까? 가비지 비율이 가장 높은 Region을 골라서 우선 수집할 수 있다는 점이다. 전체 Old Generation을 한 번에 청소하는 대신, "쓰레기가 많이 쌓인 방"부터 치우는 셈이다. 이것이 "Garbage-First"라는 이름의 유래다. 그 결과, pause time 목표(기본 200ms)를 설정하면 GC가 그 시간 안에 수집할 수 있는 만큼만 Region을 선택해 처리한다.

이 구조 때문에 생기는 장애 패턴도 있다. Region 크기의 절반을 넘는 객체는 "Humongous Object"로 분류되어 별도 처리된다. 기본 Region 크기가 4MB라면 2MB를 넘는 배열 하나가 Humongous 할당을 유발한다. Microsoft의 2023년 사례에서 80GB 힙, 32MB Region 환경에서 14.4GB 분량의 데이터가 Humongous 할당으로 인해 25.6GB를 점유한 일이 보고되었다. 11.2GB가 Region 내부 단편화로 낭비된 것이다. 이런 상황에서는 `-XX:G1HeapRegionSize`를 키우거나, 애플리케이션에서 대형 객체 할당을 줄이는 쪽이 근본적 해결이다.

## Metaspace — PermGen이 사라진 이유

JDK 8 이전에는 클래스 메타데이터를 PermGen(Permanent Generation)이라는 고정 크기 힙 영역에 저장했다. 크기가 고정이니 클래스를 많이 로드하면 `java.lang.OutOfMemoryError: PermGen space`가 터졌다. 특히 Spring처럼 동적 프록시를 대량 생성하는 프레임워크에서 이 문제가 빈번했다.

JDK 8부터 PermGen은 사라지고 Metaspace가 등장했다. Metaspace는 힙이 아닌 네이티브 메모리에 위치한다. 여기서 한 가지 난감한 점이 생긴다. 기본값이 무제한이라는 것이다. `-XX:MaxMetaspaceSize`를 설정하지 않으면 Metaspace는 OS가 허용하는 만큼 계속 자란다. 컨테이너 환경에서 이것은 치명적이다. cgroup 메모리 제한에 걸려 Pod가 OOMKilled되는데, 힙 덤프를 봐도 아무 이상이 없는 상황이 벌어진다.

JDK 16에서 도입된 JEP 387 "Elastic Metaspace"는 이 영역의 메모리 관리를 한 단계 개선했다. Buddy allocation 기법을 적용해 클래스가 언로드되면 해당 메모리를 OS에 즉시 반환한다. 이전에는 가상 메모리 주소 공간을 계속 붙잡고 있어 RSS가 줄지 않는 문제가 있었다.

실무에서의 권장은 명확하다. `-XX:MaxMetaspaceSize=256m` 정도로 상한을 걸어두는 편이 낫다. 이 값을 넘기면 `OutOfMemoryError: Metaspace`가 발생하지만, 적어도 문제의 원인이 Metaspace라는 것을 즉시 알 수 있다. 상한 없이 조용히 메모리를 먹다가 컨테이너가 죽는 것보다 훨씬 디버깅하기 쉽다.

## Heap과 Off-heap — 보이는 것과 보이지 않는 것

글 서두의 질문으로 돌아가보자. `-Xmx2g`를 설정했는데 RSS가 3GB를 넘는 이유는, JVM이 힙 바깥에서도 상당한 메모리를 사용하기 때문이다. JVM의 메모리 구조를 전체적으로 보면 다음과 같다.

- **Heap**: Young Generation + Old Generation. `-Xmx`로 상한을 제어한다.
- **Metaspace**: 클래스 메타데이터. 네이티브 메모리에 위치.
- **Code Cache**: JIT 컴파일된 네이티브 코드 저장소. 기본 약 240MB.
- **Thread Stacks**: 스레드당 기본 1MB. Tomcat 200스레드면 200MB.
- **Direct Memory**: `ByteBuffer.allocateDirect()`로 할당. Netty가 대량 사용.
- **GC 자체 오버헤드**: G1의 Remembered Set, Card Table 등. 힙의 10~20% 추가 소모.

이 중 힙 덤프에 잡히는 것은 Heap뿐이다. 나머지는 `jcmd <pid> VM.native_memory summary`로 확인해야 한다. Direct Memory의 상세는 Part 8에서 Netty/WebFlux 맥락과 함께 다루겠지만, 핵심을 기억해두자. "힙이 정상인데 메모리가 부족하다"는 보고를 받으면, Off-heap을 의심해야 한다.

## 각 영역 OOM 시 증상 차이

| OOM 유형 | 에러 메시지 | 힙 덤프에 보이는가 | 1차 확인 도구 | 흔한 원인 |
|----------|------------|-------------------|--------------|-----------|
| Heap (Java heap space) | `OutOfMemoryError: Java heap space` | 보임 | 힙 덤프 + MAT | 메모리 누수, 대형 컬렉션, 캐시 과다 |
| Metaspace | `OutOfMemoryError: Metaspace` | 안 보임 | `jcmd VM.metaspace` | Classloader leak, 동적 프록시 폭주 |
| Direct Memory | `OutOfMemoryError: Direct buffer memory` | 안 보임 | `jcmd VM.native_memory` | Netty ByteBuf 미반환, NIO 버퍼 누수 |
| Thread Stack | `OutOfMemoryError: unable to create native thread` | 안 보임 | `jstack`, ulimit 확인 | 스레드 과다 생성, OS 제한 |
| GC Overhead | `OutOfMemoryError: GC overhead limit exceeded` | 보임 | GC 로그, JFR | 힙 거의 가득 + 수집 효과 미미 |

**이 표에서 주목할 점:** "힙 덤프에 보이는가" 열이다. 5가지 OOM 중 힙 덤프로 원인을 찾을 수 있는 것은 2가지뿐이다. 나머지 3가지는 힙 덤프를 아무리 분석해도 원인이 나오지 않는다. 장애 상황에서 무조건 힙 덤프부터 뜨는 습관이 있다면, 먼저 에러 메시지를 정확히 확인하는 것이 순서다. 에러 메시지가 "Java heap space"가 아니라면, 힙 덤프 대신 `VM.native_memory`부터 확인하는 편이 시간을 절약한다.

## 마무리

힙 구조는 취향이나 관습으로 만들어진 것이 아니다. Young/Old 분리는 "대부분의 객체가 금방 죽는다"는 실증적 관찰에서, Region 기반 설계는 "전체를 한 번에 청소하면 너무 오래 걸린다"는 문제에서, Metaspace 분리는 "고정 크기 PermGen이 실무에서 계속 터진다"는 고통에서 비롯되었다. 각 구조가 해결하려는 문제를 알면, 그 구조 때문에 생기는 장애 패턴도 예측할 수 있다.

다음 장에서는 이 구조 위에서 동작하는 GC 알고리즘들을 살펴본다. "어떤 GC를 쓸 것인가"라는 질문에 "상황에 따라 다르다" 대신 구체적 판단 기준을 세워보자.
