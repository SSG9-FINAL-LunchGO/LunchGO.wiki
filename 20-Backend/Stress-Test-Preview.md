# 부하 테스트 시 주요 고려사항

부하 테스트(Load Testing)는 단순히 시스템이 "죽느냐 사느냐"를 확인하는 것이 아니라, **병목 구간(Bottleneck)을 식별**하고 **최대 처리량(Capacity)**을 검증하는 과정입니다.

성공적인 부하 테스트를 위해 확인해야 할 핵심 점검 항목을 4가지 주요 영역으로 나누어 정리해 드립니다.

---

### 1. 서비스 성능 지표 (Service Performance)

사용자가 직접적으로 체감하는 성능 지표입니다. 가장 기본적이면서 중요한 항목입니다.

- **TPS (Transactions Per Second) / RPS (Requests Per Second)**
    - 목표한 동시 접속자 수에서 시스템이 초당 몇 건의 요청을 처리하는지 확인합니다.
    - 사용자 수가 늘어남에 따라 TPS가 비례해서 증가하다가, 어느 순간 유지되거나 꺾이는 지점(임계점)을 찾아야 합니다.
- **응답 시간 (Response Time / Latency)**
    - **평균(Average)보다는 p95, p99 지표**를 봐야 합니다. (하위 95%, 99%의 요청이 처리되는 시간)
    - 평균은 튀는 값(Spike)을 숨길 수 있기 때문에, 대다수 사용자가 겪는 지연 시간을 보려면 p95 이상을 확인해야 합니다.
- **오류율 (Error Rate)**
    - 부하가 높아질 때 HTTP 500, 502(Bad Gateway), 503(Service Unavailable), 504(Gateway Timeout) 에러가 발생하는지 확인합니다.
    - 통상적으로 에러율은 **1% 미만**을 목표로 합니다.

### 2. 시스템 리소스 (System Resources)

서버(인프라)가 뻗지 않고 잘 견디는지 확인하는 항목입니다.

- **CPU 사용률 (CPU Usage)**
    - **User Time vs System Time:** 애플리케이션 로직 처리에 쓰이는지(User), OS 커널 작업(I/O 대기 등)에 쓰이는지(System) 구분해야 합니다. System Time이 높다면 I/O 병목일 가능성이 큽니다.
    - 임계치(예: 70~80%)를 넘기면 Scale-out(서버 증설)을 고려해야 합니다.
- **메모리 (Memory)**
    - **메모리 누수(Leak):** 테스트가 지속됨에 따라 메모리 사용량이 계속 우상향하는지 확인해야 합니다.
    - **Swap 사용 여부:** 물리 메모리가 부족하여 디스크 Swap을 사용하면 성능이 급격히 저하됩니다.
- **Disk I/O 및 Network**
    - 로그 기록이나 DB 쓰기 작업으로 인해 Disk I/O 대기열(Wait Queue)이 발생하는지 확인합니다.
    - 네트워크 대역폭(Bandwidth)이 포화 상태인지 점검합니다.

### 3. 미들웨어 및 애플리케이션 (Middleware & App)

Java/Spring 환경을 가정할 때 특히 주의 깊게 봐야 할 항목입니다.

- **JVM 상태 (Java 사용 시)**
    - **GC (Garbage Collection):** Full GC가 빈번하게 발생하여 시스템이 멈추는 시간(Stop-the-world)이 긴지 확인합니다.
    - **Heap Memory:** 힙 메모리가 적절히 회수되고 있는지 패턴을 분석합니다.
- **Thread Pool (Tomcat/Web Server)**
    - 사용 가능한 스레드가 고갈되어 요청이 대기열(Queue)에 쌓이고 있는지(Pending) 확인합니다.
    - Blocked 상태의 스레드가 많은지(Deadlock 의심) 점검합니다.
- **DB Connection Pool (HikariCP 등)**
    - 애플리케이션이 DB 연결을 얻기 위해 기다리는 시간(Connection Wait Time)이 길어지는지 봅니다.
    - Active Connection이 Max치에 도달해 병목이 생기는지 확인합니다.

### 4. 데이터베이스 (Database)

대부분의 웹 서비스 병목은 DB에서 발생합니다.

- **Slow Query:** 부하가 걸렸을 때 실행 시간이 급격히 늘어나는 쿼리를 식별해야 합니다.
- **Lock & Deadlock:** 트랜잭션 충돌로 인한 락 대기 시간(Lock Wait Time) 증가나 데드락 발생 여부를 확인합니다.
- **DB 서버 리소스:** DB 서버 자체의 CPU, 메모리가 한계에 도달했는지 확인합니다.
