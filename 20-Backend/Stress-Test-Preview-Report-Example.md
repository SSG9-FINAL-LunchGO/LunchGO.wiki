# 부하 테스트 주요 지표 정리 & 수행 예시

## 부하테스트의 주요 지표

### 1. 사용자 정의 검증 (Custom Checks)

테스트 스크립트 내에서 `check()` 함수를 사용하여 검증한 항목들입니다.

- **checks_total**: 수행된 전체 검증 횟수입니다.
- **checks_succeeded**: 성공한 검증의 비율과 개수입니다.
- **checks_failed**: 실패한 검증의 비율과 개수입니다.
- **login status 200 / reservation status 2xx/4xx**
    - 스크립트 작성자가 정의한 구체적인 검증 항목입니다.
        예: 로그인이 200 OK였는지, 예약 응답이 200번대 혹은 400번대였는지 확인
        

### 2. HTTP 지표 (HTTP Metrics) - **가장 중요한 부분**

실제 서버와 통신한 HTTP 요청들에 대한 성능 데이터입니다.

- **http_req_duration**: **요청을 보낸 순간부터 응답을 완전히 받을 때까지 걸린 전체 시간**입니다.(대기 시간 + 수신 시간 등 포함)
    - `avg`: 평균 응답 시간
    - `min`: 가장 빨랐던 응답 시간
    - `med`: 중앙값 (모든 기록을 줄 세웠을 때 딱 중간에 있는 값)
    - `max`: 가장 느렸던 응답 시간
    - **`p(90)`**: **상위 90%**의 요청이 이 시간 이내에 완료됨을 의미합니다. (느린 10%를 제외한 대다수 사용자의 체감 속도)
    - **`p(95)`**: **상위 95%**의 요청이 이 시간 이내에 완료됨을 의미합니다. (튀는 값(Outlier)을 제외한 보수적인 성능 지표로 자주 사용됨)
- **{ expected_response:true }**: 개발자가 '정상'이라고 정의한 응답(주로 200 OK 등)들에 대해서만 측정한 `http_req_duration` 통계입니다. 에러 응답을 제외한 순수 성공 케이스의 속도를 볼 때 유용합니다.
- **http_req_failed**: 실패한 요청의 비율과 개수입니다. (일반적으로 HTTP 상태 코드가 200~399가 아니면 실패로 간주하지만, 스크립트 설정에 따라 다를 수 있습니다.)
- **http_reqs**: 전체 HTTP 요청 횟수와 초당 처리 건수(RPS, Requests Per Second)입니다.

### 3. 실행 지표 (EXECUTION)

테스트 시나리오의 실행 흐름에 관한 데이터입니다.

- **iteration_duration**: 시나리오의 **1회 반복(Iteration)을 완료하는 데 걸린 시간**입니다. (HTTP 요청 시간뿐만 아니라, 스크립트 내의 `sleep` 시간이나 연산 시간 등이 모두 포함됩니다.)
- **iterations**: 시나리오가 처음부터 끝까지 몇 번이나 완전히 실행되었는지를 나타냅니다.
- **vus**: 현재 활성화된 가상 사용자(Virtual Users) 수입니다.
- **vus_max**: 테스트 설정상 최대로 할당된 가상 사용자 수입니다.

### 4. 네트워크 지표 (NETWORK)

- **data_received**: 서버로부터 받은 데이터의 총량과 전송 속도입니다.
- **data_sent**: 서버로 보낸 데이터의 총량과 전송 속도입니다.

---

## 부하테스트 실행 결과 예시

* 100명이 동시에 로그인 및 특정 식당 예약 요청을 진행하는 상황을 가정하고 부하테스트를 진행한 결과
* 부하테스트 실행 결과 예시

<details>
  <summary>100명이 몰릴 때 - 테스트 시나리오 및 결과</summary>

  - 100명이 몰릴 때
    - 현재 로그인한 이용자 100명이 100건의 예약을 식당 한 곳에 요청
    - 각각의 예약에서는 예약할 인원수를 모두 4명으로 설정
    - restaurant_id = 67인 식당의 최대 예약 정원은 40명 → 식당은 100건의 예약 중 10건만 접수 가능
    
    ```bash
    root@ssg-team1-bastion-host:~# docker run --rm -i grafana/k6 run - \
        -e BASE_URL=http://10.0.2.6:8080 \
        -e EMAIL_PREFIX=loadtest.user \
        -e EMAIL_DOMAIN=example.com \
        -e PASSWORD='Passw0rd!123' \
        -e RESTAURANT_ID=67 \
        -e SLOT_DATE=2026-01-16 \
        -e SLOT_TIME=11:00 \
        -e PARTY_SIZE=4 \
        -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
        -e LOAD_VUS=100 \
        -e LOAD_DURATION=30s \
        < /root/k6_reservation_loadtest_once.js
    Unable to find image 'grafana/k6:latest' locally
    latest: Pulling from grafana/k6
    4f4fb700ef54: Pull complete 
    2d35ebdb57d9: Pull complete 
    adbcfc91cb0c: Pull complete 
    565823fb7931: Pull complete 
    6c50e25f00d2: Download complete 
    Digest: sha256:a7c79af2b374c9a3afa8b0fae9ec2899277d066612029b7b0fcd2fcb724ba86f
    Status: Downloaded newer image for grafana/k6:latest
    
             /\      Grafana   /‾‾/  
        /\  /  \     |\  __   /  /   
       /  \/    \    | |/ /  /   ‾‾\ 
      /          \   |   (  |  (‾)  |
     / __________ \  |_|\_\  \_____/ 
    
         execution: local
            script: -
            output: -
    
         scenarios: (100.00%) 1 scenario, 100 max VUs, 1m0s max duration (incl. graceful stop):
                  * reservations: 1 iterations for each of 100 VUs (maxDuration: 30s, gracefulStop: 30s)
    
    running (0m01.0s), 100/100 VUs, 0 complete and 0 interrupted iterations
    reservations   [   0% ] 100 VUs  01.0s/30s  000/100 iters, 1 per VU
    
    running (0m02.0s), 100/100 VUs, 0 complete and 0 interrupted iterations
    reservations   [   0% ] 100 VUs  02.0s/30s  000/100 iters, 1 per VU
    
    running (0m03.0s), 100/100 VUs, 0 complete and 0 interrupted iterations
    reservations   [   0% ] 100 VUs  03.0s/30s  000/100 iters, 1 per VU
    
    running (0m04.0s), 100/100 VUs, 0 complete and 0 interrupted iterations
    reservations   [   0% ] 100 VUs  04.0s/30s  000/100 iters, 1 per VU
    
    running (0m05.0s), 100/100 VUs, 0 complete and 0 interrupted iterations
    reservations   [   0% ] 100 VUs  05.0s/30s  000/100 iters, 1 per VU
    
    running (0m06.0s), 044/100 VUs, 56 complete and 0 interrupted iterations
    reservations   [  56% ] 100 VUs  06.0s/30s  056/100 iters, 1 per VU
    
      █ TOTAL RESULTS 
    
        checks_total.......: 200     32.171856/s
        checks_succeeded...: 100.00% 200 out of 200
        checks_failed......: 0.00%   0 out of 200
    
        ✓ login status 200
        ✓ reservation status 2xx/4xx
    
        HTTP
        http_req_duration..............: avg=2.95s min=535.25ms med=3.09s max=5.12s p(90)=4.97s p(95)=5s   
          { expected_response:true }...: avg=4.39s min=535.25ms med=4.71s max=5.12s p(90)=5s    p(95)=5.05s
        http_req_failed................: 45.00% 90 out of 200
        http_reqs......................: 200    32.171856/s
    
        EXECUTION
        iteration_duration.............: avg=5.91s min=5.48s    med=5.95s max=6.21s p(90)=6.15s p(95)=6.18s
        iterations.....................: 100    16.085928/s
        vus............................: 44     min=44        max=100
        vus_max........................: 100    min=100       max=100
    
        NETWORK
        data_received..................: 148 kB 24 kB/s
        data_sent......................: 87 kB  14 kB/s
    
    running (0m06.2s), 000/100 VUs, 100 complete and 0 interrupted iterations
    reservations ✓ [ 100% ] 100 VUs  06.2s/30s  100/100 iters, 1 per VU
    root@ssg-team1-bastion-host:~# 
    
    ```

</details>


## 부하테스트 실행 결과 분석

* 위와 같이 콘솔창에 출력된 부하테스트 결과를 분석할 때는 제미나이를 활용
  * 진행한 부하테스트의 입력값, 테스트 시나리오(혹은 테스트 코드)에 관한 정보도 함께 제공

<details>
  <summary>100명 몰릴 때 - 분석 내용 정리</summary>

  - 100명 몰릴 때 - 분석 내용 정리
    
    제공해주신 k6 테스트 결과 로그를 바탕으로 분석한 내용을 정리해 드립니다.
    
    이번 테스트는 **"선착순 예약(Race Condition)"** 상황을 가정한 시나리오로, **동시성 제어(Concurrency Control)가 제대로 동작하는지**, 그리고 **그때의 성능은 어떤지**를 확인하는 아주 중요한 테스트입니다.
    
    ### 📋 시나리오 요약 및 결과 매핑
    
    - **상황:** 40석 식당 / 4인 예약 / 100명 동시 시도
    - **기대 결과:** 이론적으로 **10명(40석 ÷ 4명)**만 성공하고, 나머지 **90명**은 실패해야 함.
    - **로그 데이터 분석:**
        - 총 요청 수 (`http_reqs`): 200건 (로그인 100건 + 예약 100건)
        - 실패 요청 수 (`http_req_failed`): 90건 (45%)
        - 성공 요청 수: 110건 (200 - 90)
        - **성공 상세 추론:** 로그인 100건(성공) + 예약 10건(성공) = 110건
        - **실패 상세 추론:** 예약 90건(실패)
    
    ---
    
    ### 📊 상세 분석 결과
    
    ### 1. 비즈니스 로직 및 동시성 (합격 ✅)
    
    가장 우려했던 **초과 예약(Overbooking) 문제는 발생하지 않았습니다.**
    
    - 수치상으로 정확히 **10건의 예약만 성공**했고, 나머지 90건은 실패 처리되었습니다.
    - `checks_succeeded: 100.00%`로 나온 것은 스크립트 상에서 "예약 성공(2xx)" 뿐만 아니라 "매진으로 인한 거절(4xx)"도 의도된 결과로 판단하여 Pass 처리했기 때문으로 보입니다.
    - **결론:** 데이터 무결성은 지켜졌습니다. DB 락(Lock)이나 동시성 제어 로직이 정상 작동하고 있습니다.
    
    ### 2. 응답 시간 / Latency (주의 필요 ⚠️)
    
    성능 측면에서는 개선의 여지가 분명하게 보입니다.
    
    - **p(95) 응답 시간:** `5.05s`
    - **평균(avg) 응답 시간:** `2.95s`
    - **분석:** 사용자가 "예약하기" 버튼을 누르고 결과를 보기까지 **최대 5초**가 걸렸습니다. 이는 선착순 이벤트치고는 상당히 느린 편입니다.
    - **원인 추정:**
        - **DB Lock 대기:** 동시성 제어를 위해 비관적 락(Pessimistic Lock, `SELECT ... FOR UPDATE`)을 사용했다면, 100명의 트랜잭션이 줄을 서서(Serial) 처리되느라 뒤쪽 순번의 사용자는 앞사람의 처리가 끝날 때까지 대기했을 확률이 매우 높습니다.
        - **Connection Pool:** 만약 HikariCP의 `maximum-pool-size`가 작게 설정되어 있다면, DB 커넥션을 얻기 위해 대기한 시간(Connection Wait Time)이 포함되었을 수 있습니다.
    
    ### 3. 처리량 (Throughput)
    
    - 테스트 전체 소요 시간: 약 6.2초
    - 100명의 동시 요청을 처리하는 데 6초가 걸렸습니다. 단순 계산으로 초당 약 16건의 트랜잭션을 처리한 셈입니다.
    - 트래픽이 더 몰릴 경우(예: 1,000명), 대기 시간은 5초가 아니라 수십 초로 늘어나 **타임아웃(Timeout)** 오류가 발생할 가능성이 큽니다.
    
    ---
    
    ### 🛠️ 개선 제안 및 다음 점검 항목
    
    **1. 병목 구간 확인 (Slow Query Log & Lock)**
    
    - 가장 시급한 것은 **"왜 5초나 걸렸는가?"**입니다.
    - DB(MySQL)에서 **Lock Wait Timeout**이 발생하진 않았는지, 혹은 데드락 로그가 없는지 확인해 보세요.
    - 현재 구현이 Java/Spring 환경에서 JPA의 `@Lock(LockModeType.PESSIMISTIC_WRITE)`를 사용 중이라면, 락의 범위를 최소화하거나 Redis를 이용한 분산 락(Redisson) 도입을 고려해 볼 시점입니다. (Redis는 인메모리라 훨씬 빠릅니다.)
    
    **2. 에러 응답 코드 확인**
    
    - `http_req_failed`가 90건 발생했는데, 이 응답 코드가 **409 (Conflict)**, **400 (Bad Request)** 등 의도된 에러인지, 아니면 **500 (Internal Server Error)**인지 확인이 필요합니다.
    - 로그의 `✓ reservation status 2xx/4xx` 체크 항목을 볼 때 400번대 에러(매진)로 잘 떨어진 것으로 보입니다만, 정확한 확인이 필요합니다.
    
    **3. JVM 및 DB 리소스 모니터링**
    
    - 테스트 수행 중 DB의 **CPU 사용률**이 급증했는지 확인해 보세요. 락 경합이 심하면 CPU 사용률이 튈 수 있습니다.
    
    ---
    
    **한 줄 요약:**
    
    > "동시성 제어 로직은 완벽하게 작동하여 정원을 지켰으나(기능 합격), 트랜잭션 락 대기로 인해 응답 속도가 5초까지 지연됨(성능 개선 필요)."
    > 

</details>
    

<details>

  <summary>병목 현상 발생 원인 및 대안 1 - 대기열 로직(공정성 > 효율성)</summary>

  ### 1. 🐢 성능 저하(5초 지연)의 주범: `FairLock`
    
  일반적인 `RLock`(Non-fair)은 락을 획득하려고 대기 중인 스레드들 중에서 운 좋은(타이밍이 맞는) 녀석이 락을 가져갑니다. 반면, 코드에서 사용하신 `getFairLock`은 **요청 순서를 엄격하게 지킵니다.**
  
  - **현상 분석:**
      1. 100명의 유저가 거의 동시에 들어왔습니다.
      2. Redis에 1번부터 100번까지 **대기열(Queue)**이 생성됩니다.
      3. **순차 처리 (Serial Processing):** 1번 유저가 `proceed()`(비즈니스 로직, DB 트랜잭션)를 수행하는 동안 2~100번은 꼼짝없이 기다립니다.
      4. **시간 계산:** 만약 `proceed()`(DB 예약 로직)가 **약 50ms** 걸린다면?
          - 1번째 유저: 대기 0ms + 처리 50ms = **0.05초 (성공)**
          - 50번째 유저: 대기 (49 * 50ms) + 처리 50ms = **2.5초**
          - 100번째 유저: 대기 (99 * 50ms) + 처리 50ms = **5.0초**
      5. **결과:** 테스트 결과의 `p95 = 5.05s`와 수학적으로 정확히 일치합니다.
    
  ### 2. 📡 네트워크 병목 (Redis RTT)
    
  현재 로직은 한 번의 요청(AOP) 내에서 Redis와 너무 많은 통신(Round Trip)을 하고 있습니다. 네트워크 레이턴시가 누적될 수 있는 구조입니다.
  
  1. `redisUtil.setIfAbsent` (개인 락 설정)
  2. `redisUtil.increment` (대기열 카운트 증가)
  3. `rLock.tryLock` (식당 락 시도 - Redisson 내부적으로도 여러 번 통신)
  4. `redisUtil.decrement` (대기열 카운트 감소 - `finally` 블록)
  5. `rLock.unlock` (식당 락 해제)
  
  **분석:** 요청 1건당 최소 **5~6번의 Redis 네트워크 호출**이 발생합니다. Redis가 아무리 빨라도 물리적인 네트워크 왕복 시간은 무시할 수 없습니다.
    
  ### 3. 코드 상세 리뷰 및 잠재적 문제점
    
  ### ✅ 잘한 점
    
  - **이중 락 구조 (Double Lock):** `userLockKey`(개인)와 `lockKey`(식당)를 분리하여, 한 유저가 광클(따닥)하는 것을 `Fail-Fast`로 막고, 실제 재고 처리는 줄을 세운 점은 아주 훌륭한 전략입니다.
  - **안전한 종료 (Finally):** 예외가 발생하더라도 `decrement`와 `unlock`을 보장하여 Deadlock이나 카운터 오류를 방지한 점이 좋습니다.
    
  ### ⚠️ 개선이 필요한 점 (Waiting Count)
  
  ```java
  `String waitingCountKey = "waiting_count:" + lockKey;
  // ...
  redisUtil.increment(waitingCountKey); // A
  boolean available = rLock.tryLock(...); // B`
  ```

  - **문제점:** `increment`(A)와 `tryLock`(B) 사이에는 **원자성(Atomicity)**이 없습니다.
  - **시나리오:** A를 실행하고 서버가 죽거나 스레드가 멈추면, `waiting_count`는 올라갔는데 실제 락 대기열에는 없는 **"유령 대기자"**가 생겨 카운트가 꼬일 수 있습니다. (물론 TTL을 걸어두면 해소되겠지만, 운영상 오해를 부를 수 있습니다.)
  - **Redisson 기능 활용:** Redisson의 Lock 객체 자체가 `getQueueLength()` 같은 메서드를 제공할 수 있으므로, 별도의 카운터 키를 관리하지 않는 것이 더 정확할 수 있습니다.
    
    ---
    
  ### 🚀 개선 제안 (튜닝 가이드)
    
  지금의 5초 지연을 줄이고 싶다면, 정책을 결정해야 합니다.
  
  **방안 1: "공정성보다는 처리량이다" (권장)**
  
  - `getFairLock` 대신 일반 **`getLock`*으로 변경하세요.
  - **효과:** 순서 보장 오버헤드가 사라져 Redis 부하가 줄어들고, 락 획득 속도가 빨라집니다. 물론 여전히 `proceed()`가 병목이지만, 락 자체의 오버헤드는 줄어듭니다.
  
  **방안 2: "트랜잭션 범위를 줄이자" (가장 확실함)**
  
  - 현재 `proceed()` 안에서 DB `INSERT/UPDATE`를 모두 수행하고 있을 것입니다.
  - **개선:** 락 안에서는 "유효성 검사"와 "Redis 재고 차감"만 수행하고, 실제 DB 저장은 **이벤트(Spring Event) 발행**이나 **메시지 큐(RabbitMQ)**로 비동기 처리하세요.
  - **효과:** `proceed()` 실행 시간이 50ms에서 5ms로 줄어들면, 100명이 줄을 서도 0.5초면 다 처리됩니다.
  
  **방안 3: "대기열 카운트 로직 제거"**
  
  - 단순 모니터링 용도라면 제거하거나, 꼭 필요하다면 Redisson Lock 객체의 상태를 조회하는 방식으로 변경하여 Redis 호출 횟수를 줄이세요.
    
  ### 💡 다음 단계 제안
    
  지금 코드에서 **`getFairLock`을 `getLock`으로만 바꿔서** 동일한 테스트를 한 번 더 돌려보시겠어요?
  p95 응답 시간이 얼마나 단축되는지, 그리고 "순서가 뒤바뀌는 현상"이 실제 서비스에 치명적인지 판단해 볼 수 있는 좋은 데이터가 될 것입니다.

</details>

<details>

  <summary>병목 현상 발생 원인 및 대안 2 - 반복적인 쿼리와 불필요한 UPDATE, SELECT문</summary>

  제공해주신 `create` 메서드 코드를 보니, 앞서 분석한 **"5초 지연"의 원인**이 더욱 명확해졌습니다.
    
  단순히 `FairLock`(줄 서기) 때문만이 아니라, **줄을 선 상태에서 처리해야 할 작업(DB 통신)이 너무 많습니다.**
  비유하자면, **은행 창구는 하나(Lock)인데, 손님 한 명(메서드)이 업무를 볼 때마다 창구 직원과 금고(DB)를 5~6번씩 왔다 갔다 하는 상황**입니다.
  
  이 메서드 내부에서 **Lock을 점유하고 있는 시간(Critical Section)**을 줄이기 위한 구체적인 분석과 최적화 포인트를 짚어드리겠습니다.
    
  ---
    
  ### 🕵️‍♂️ 코드 병목 구간 상세 분석 (Why So Slow?)
    
  이 메서드가 한 번 실행될 때 DB와 몇 번 통신(Round-trip)하는지 세어보겠습니다. (네트워크 지연의 주범)
  
  1. `reservationSlotService.getValidatedSlot` (1회 SELECT)
  2. `reservationMapper.countActiveReservation` (1회 SELECT)
  3. **[문제 구간 1]** `PREORDER_PREPAY`인 경우:
      - 메뉴가 5개면 `menuRepository.findByMenuId...`가 **5번 실행**됩니다. (N+1 문제)
  4. `reservationMapper.insertReservation` (1회 INSERT)
  5. **[문제 구간 2]** `PREORDER_PREPAY`인 경우:
      - 메뉴가 5개면 `reservationMapper.insertReservationMenuItem`이 **5번 실행**됩니다.
  6. `generateReservationCode` & `updateReservationCode` (1회 UPDATE)
      - INSERT 후 다시 UPDATE를 치는 비효율 발생.
  7. `reservationMapper.selectReservationCreateRow` (1회 SELECT)
      - 방금 넣은 데이터를 다시 조회함.
  
  **총합:** 메뉴 5개 주문 시 **최소 15~16번의 DB 쿼리**가 실행됩니다.
  AOP로 락이 걸려 있는 동안 이 모든 통신이 끝나야 다음 대기자가 들어올 수 있습니다. 이것이 병목의 핵심입니다.
    
  ---
    
  ### 🚀 최적화 솔루션 (To-Be)
  
  락 점유 시간을 획기적으로 줄이기 위해 아래 3가지 리팩토링을 제안합니다.
  
  ### 1. 반복 쿼리 제거 (Bulk 연산)
  
  `for` 문 안에서 DB를 호출하는 것은 성능에 치명적입니다.
  
  - **메뉴 조회:** 주문한 메뉴 ID 목록(`List<Long> menuIds`)을 추출하여 `WHERE menu_id IN (...)` 쿼리 **한 번**으로 조회하세요.
  - **메뉴 저장:** `INSERT INTO ... VALUES (...), (...), (...)` 형태의 **Bulk Insert** 쿼리 하나로 처리하세요. (MyBatis의 `<foreach>` 활용)
  
  ### 2. 불필요한 UPDATE 및 SELECT 제거
  
  - **예약 코드(ReservationCode):** INSERT 후에 생성해서 UPDATE 하지 말고, **INSERT 하기 전에 미리 생성**해서 `reservation` 객체에 담아 한 번에 저장하세요. (UPDATE 1회 제거)
  - **재조회(SelectRow):** `insertReservation` 시 `useGeneratedKeys="true"`를 사용하면 ID를 바로 얻을 수 있습니다. 이미 `reservation` 객체에 데이터가 다 있으므로, 굳이 DB에서 다시 `SELECT` 하지 말고 객체 데이터를 그대로 Response로 변환하세요. (SELECT 1회 제거)
    
  ### 3. 트랜잭션 범위와 락의 관계
    
  - 현재 `@Transactional`과 `@DistributedLock`이 같이 붙어 있습니다.
  - **Redis 쓰기 작업**(`redisUtil.setDataExpire`)은 데이터 정합성과는 관련이 적으므로, 가능하다면 트랜잭션 커밋 후나 비동기로 빼는 것이 좋지만, 현재 구조상 큰 영향은 없습니다. 다만, DB 작업이 최대한 빨리 끝나는 것이 중요합니다.

  - 향후 개선 방안: 트랜잭션의 범위 축소
    - Facade 패턴을 활용하여 동시성 제어/멱등성 처리용 락 설정이 필요없는 비즈니스 로직 중 먼저 처리 가능한 것을 락 설정 이전에 먼저 수행할 수 있도록 분리
    - 예약 요청이 들어올 때를 기준으로, 예약 요청은 Facade(유효성 검사, 락이 필요하지 않은 예약 관련 로직) -> AOP(동시성 락 관련 로직) -> 트랜잭션(예약 생성) 순으로 진행할 수 있도록 개선하는 방향으로 진행할 예정

</details>


[관련 노션 링크: 부하 테스트 수행 기록 - 예약 생성](https://www.notion.so/2e9f68be603780698feacd2f48e8a6fc?source=copy_link)