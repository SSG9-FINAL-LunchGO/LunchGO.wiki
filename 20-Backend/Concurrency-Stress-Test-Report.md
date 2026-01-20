# 동시성 제어 관련 부하테스트 수행 내역 정리

* 예약 동시성 제어 관련 실제 부하테스트 수행 내역 기록용
* 부하테스트 당시 사용한 입력값 및 실제 콘솔창에 출력된 테스트 결과만 정리
* [관련 노션 링크: 부하 테스트 수행 기록 - 예약 생성](https://www.notion.so/2e9f68be603780698feacd2f48e8a6fc?source=copy_link)

## 동시성 테스트 1 - 다수의 사용자가 로그인+동시 예약 진행

* 지정한 인원수만큼의 사용자들이 로그인부터 예약 요청까지 작업을 동시다발적으로 진행했을 때의 성능을 측정
    * 로그인, 예약 처리 모두 테스트 대상에 포함한 상태로 테스트 진행


### 초기 테스트: 동시 예약 사용자 수 증가 시 응답 시간의 추이 확인

* 동시 예약 사용자 수 증가에 따른 응답 시간의 추이를 확인하기 위해 진행

<details>

  <summary>100명</summary>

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

<details>

  <summary>200명</summary>

```bash
root@ssg-team1-bastion-host:~# docker run --rm -i grafana/k6 run - \
    -e BASE_URL=http://10.0.2.6:8080 \
    -e EMAIL_PREFIX=loadtest.user \
    -e EMAIL_DOMAIN=example.com \
    -e PASSWORD='Passw0rd!123' \
    -e RESTAURANT_ID=67 \
    -e SLOT_DATE=2026-01-17 \
    -e SLOT_TIME=11:00 \
    -e PARTY_SIZE=4 \
    -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
    -e LOAD_VUS=200 \
    -e LOAD_DURATION=30s \
    < /root/k6_reservation_loadtest_once.js

         /\      Grafana   /‾‾/  
    /\  /  \     |\  __   /  /   
   /  \/    \    | |/ /  /   ‾‾\ 
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/ 

     execution: local
        script: -
        output: -

     scenarios: (100.00%) 1 scenario, 200 max VUs, 1m0s max duration (incl. graceful stop):
              * reservations: 1 iterations for each of 200 VUs (maxDuration: 30s, gracefulStop: 30s)


running (0m01.0s), 200/200 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 200 VUs  01.0s/30s  000/200 iters, 1 per VU

running (0m02.0s), 200/200 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 200 VUs  02.0s/30s  000/200 iters, 1 per VU

running (0m03.0s), 198/200 VUs, 2 complete and 0 interrupted iterations
reservations   [   1% ] 200 VUs  03.0s/30s  002/200 iters, 1 per VU

running (0m04.0s), 194/200 VUs, 6 complete and 0 interrupted iterations
reservations   [   3% ] 200 VUs  04.0s/30s  006/200 iters, 1 per VU

running (0m05.0s), 190/200 VUs, 10 complete and 0 interrupted iterations
reservations   [   5% ] 200 VUs  05.0s/30s  010/200 iters, 1 per VU

running (0m06.0s), 183/200 VUs, 17 complete and 0 interrupted iterations
reservations   [   8% ] 200 VUs  06.0s/30s  017/200 iters, 1 per VU

running (0m07.0s), 179/200 VUs, 21 complete and 0 interrupted iterations
reservations   [  10% ] 200 VUs  07.0s/30s  021/200 iters, 1 per VU

running (0m08.0s), 153/200 VUs, 47 complete and 0 interrupted iterations
reservations   [  24% ] 200 VUs  08.0s/30s  047/200 iters, 1 per VU

running (0m09.0s), 123/200 VUs, 77 complete and 0 interrupted iterations
reservations   [  38% ] 200 VUs  09.0s/30s  077/200 iters, 1 per VU

running (0m10.0s), 001/200 VUs, 199 complete and 0 interrupted iterations
reservations   [ 100% ] 200 VUs  10.0s/30s  199/200 iters, 1 per VU


  █ TOTAL RESULTS 

    checks_total.......: 400     40.127152/s
    checks_succeeded...: 100.00% 400 out of 400
    checks_failed......: 0.00%   0 out of 400

    ✓ login status 200
    ✓ reservation status 2xx/4xx

    HTTP
    http_req_duration..............: avg=4.27s min=523.46ms med=3.92s max=8.04s p(90)=7.56s p(95)=7.91s
      { expected_response:true }...: avg=5.25s min=523.46ms med=5.56s max=8.04s p(90)=7.91s p(95)=7.98s
    http_req_failed................: 47.50% 190 out of 400
    http_reqs......................: 400    40.127152/s

    EXECUTION
    iteration_duration.............: avg=8.55s min=2.31s    med=9.21s max=9.94s p(90)=9.87s p(95)=9.9s 
    iterations.....................: 200    20.063576/s
    vus............................: 1      min=1          max=200
    vus_max........................: 200    min=200        max=200

    NETWORK
    data_received..................: 302 kB 30 kB/s
    data_sent......................: 174 kB 18 kB/s




running (0m10.0s), 000/200 VUs, 200 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 200 VUs  10.0s/30s  200/200 iters, 1 per VU
root@ssg-team1-bastion-host:~# 

```

</details>

<details>

  <summary>400명</summary>

```bash
root@ssg-team1-bastion-host:~# docker run --rm -i grafana/k6 run - \
    -e BASE_URL=http://10.0.2.6:8080 \
    -e EMAIL_PREFIX=loadtest.user \
    -e EMAIL_DOMAIN=example.com \
    -e PASSWORD='Passw0rd!123' \
    -e RESTAURANT_ID=115 \
    -e SLOT_DATE=2026-01-17 \
    -e SLOT_TIME=11:00 \
    -e PARTY_SIZE=4 \
    -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
    -e LOAD_VUS=400 \
    -e LOAD_DURATION=30s \
    < /root/k6_reservation_loadtest_once.js

         /\      Grafana   /‾‾/  
    /\  /  \     |\  __   /  /   
   /  \/    \    | |/ /  /   ‾‾\ 
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/ 

     execution: local
        script: -
        output: -

     scenarios: (100.00%) 1 scenario, 400 max VUs, 1m0s max duration (incl. graceful stop):
              * reservations: 1 iterations for each of 400 VUs (maxDuration: 30s, gracefulStop: 30s)


running (0m00.9s), 400/400 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 400 VUs  00.9s/30s  000/400 iters, 1 per VU

running (0m01.9s), 400/400 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 400 VUs  01.9s/30s  000/400 iters, 1 per VU

running (0m02.9s), 398/400 VUs, 2 complete and 0 interrupted iterations
reservations   [   0% ] 400 VUs  02.9s/30s  002/400 iters, 1 per VU

running (0m03.9s), 393/400 VUs, 7 complete and 0 interrupted iterations
reservations   [   2% ] 400 VUs  03.9s/30s  007/400 iters, 1 per VU

running (0m04.9s), 387/400 VUs, 13 complete and 0 interrupted iterations
reservations   [   3% ] 400 VUs  04.9s/30s  013/400 iters, 1 per VU

running (0m05.9s), 382/400 VUs, 18 complete and 0 interrupted iterations
reservations   [   4% ] 400 VUs  05.9s/30s  018/400 iters, 1 per VU

running (0m06.9s), 379/400 VUs, 21 complete and 0 interrupted iterations
reservations   [   5% ] 400 VUs  06.9s/30s  021/400 iters, 1 per VU

running (0m07.9s), 374/400 VUs, 26 complete and 0 interrupted iterations
reservations   [   6% ] 400 VUs  07.9s/30s  026/400 iters, 1 per VU

running (0m08.9s), 372/400 VUs, 28 complete and 0 interrupted iterations
reservations   [   7% ] 400 VUs  08.9s/30s  028/400 iters, 1 per VU

running (0m09.9s), 371/400 VUs, 29 complete and 0 interrupted iterations
reservations   [   7% ] 400 VUs  09.9s/30s  029/400 iters, 1 per VU

running (0m10.9s), 365/400 VUs, 35 complete and 0 interrupted iterations
reservations   [   9% ] 400 VUs  10.9s/30s  035/400 iters, 1 per VU

running (0m11.9s), 365/400 VUs, 35 complete and 0 interrupted iterations
reservations   [   9% ] 400 VUs  11.9s/30s  035/400 iters, 1 per VU

running (0m12.9s), 356/400 VUs, 44 complete and 0 interrupted iterations
reservations   [  11% ] 400 VUs  12.9s/30s  044/400 iters, 1 per VU

running (0m13.9s), 341/400 VUs, 59 complete and 0 interrupted iterations
reservations   [  15% ] 400 VUs  13.9s/30s  059/400 iters, 1 per VU

running (0m14.9s), 333/400 VUs, 67 complete and 0 interrupted iterations
reservations   [  17% ] 400 VUs  14.9s/30s  067/400 iters, 1 per VU

running (0m15.9s), 302/400 VUs, 98 complete and 0 interrupted iterations
reservations   [  24% ] 400 VUs  15.9s/30s  098/400 iters, 1 per VU

running (0m16.9s), 253/400 VUs, 147 complete and 0 interrupted iterations
reservations   [  37% ] 400 VUs  16.9s/30s  147/400 iters, 1 per VU

running (0m17.9s), 029/400 VUs, 371 complete and 0 interrupted iterations
reservations   [  93% ] 400 VUs  17.9s/30s  371/400 iters, 1 per VU


  █ TOTAL RESULTS 

    checks_total.......: 800     44.392485/s
    checks_succeeded...: 100.00% 800 out of 800
    checks_failed......: 0.00%   0 out of 800

    ✓ login status 200
    ✓ reservation status 2xx/4xx

    HTTP
    http_req_duration..............: avg=7.93s  min=388.13ms med=6.72s  max=16.52s p(90)=15.45s p(95)=15.84s
      { expected_response:true }...: avg=10.01s min=489.99ms med=10.43s max=16.52s p(90)=15.84s p(95)=16.16s
    http_req_failed................: 49.25% 394 out of 800
    http_reqs......................: 800    44.392485/s

    EXECUTION
    iteration_duration.............: avg=15.91s min=2.52s    med=17.31s max=18.01s p(90)=17.88s p(95)=17.94s
    iterations.....................: 400    22.196242/s
    vus............................: 29     min=29         max=400
    vus_max........................: 400    min=400        max=400

    NETWORK
    data_received..................: 590 kB 33 kB/s
    data_sent......................: 349 kB 19 kB/s




running (0m18.0s), 000/400 VUs, 400 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 400 VUs  18.0s/30s  400/400 iters, 1 per VU
root@ssg-team1-bastion-host:~# 

```

</details>

<details>

  <summary>800명</summary>

```bash
root@ssg-team1-bastion-host:~# # 동시성 테스트(여러 명이 1개의 식당에 몰림)
docker run --rm -i grafana/k6 run - \
    -e BASE_URL=http://10.0.2.6:8080 \
    -e EMAIL_PREFIX=loadtest.user \
    -e EMAIL_DOMAIN=example.com \
    -e PASSWORD='Passw0rd!123' \
    -e RESTAURANT_ID=67 \
    -e SLOT_DATE=2026-01-17 \
    -e SLOT_TIME=11:00 \
    -e PARTY_SIZE=4 \
    -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
    -e LOAD_VUS=800 \
    -e LOAD_DURATION=30s \
    < /root/k6_reservation_loadtest_once.js

         /\      Grafana   /‾‾/  
    /\  /  \     |\  __   /  /   
   /  \/    \    | |/ /  /   ‾‾\ 
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/ 

     execution: local
        script: -
        output: -

     scenarios: (100.00%) 1 scenario, 800 max VUs, 1m0s max duration (incl. graceful stop):
              * reservations: 1 iterations for each of 800 VUs (maxDuration: 30s, gracefulStop: 30s)


running (0m00.9s), 800/800 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  00.9s/30s  000/800 iters, 1 per VU

running (0m01.9s), 800/800 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  01.9s/30s  000/800 iters, 1 per VU

running (0m02.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  02.9s/30s  001/800 iters, 1 per VU

running (0m03.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  03.9s/30s  001/800 iters, 1 per VU

running (0m04.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  04.9s/30s  001/800 iters, 1 per VU

running (0m05.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  05.9s/30s  001/800 iters, 1 per VU

running (0m06.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  06.9s/30s  001/800 iters, 1 per VU

running (0m07.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  07.9s/30s  001/800 iters, 1 per VU

running (0m08.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  08.9s/30s  001/800 iters, 1 per VU

running (0m09.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  09.9s/30s  001/800 iters, 1 per VU

running (0m10.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  10.9s/30s  001/800 iters, 1 per VU

running (0m11.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  11.9s/30s  001/800 iters, 1 per VU

running (0m12.9s), 799/800 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  12.9s/30s  001/800 iters, 1 per VU

running (0m13.9s), 798/800 VUs, 2 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  13.9s/30s  002/800 iters, 1 per VU

running (0m14.9s), 797/800 VUs, 3 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  14.9s/30s  003/800 iters, 1 per VU

running (0m15.9s), 797/800 VUs, 3 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  15.9s/30s  003/800 iters, 1 per VU

running (0m16.9s), 796/800 VUs, 4 complete and 0 interrupted iterations
reservations   [   0% ] 800 VUs  16.9s/30s  004/800 iters, 1 per VU

running (0m17.9s), 795/800 VUs, 5 complete and 0 interrupted iterations
reservations   [   1% ] 800 VUs  17.9s/30s  005/800 iters, 1 per VU

running (0m18.9s), 795/800 VUs, 5 complete and 0 interrupted iterations
reservations   [   1% ] 800 VUs  18.9s/30s  005/800 iters, 1 per VU

running (0m19.9s), 793/800 VUs, 7 complete and 0 interrupted iterations
reservations   [   1% ] 800 VUs  19.9s/30s  007/800 iters, 1 per VU

running (0m20.9s), 793/800 VUs, 7 complete and 0 interrupted iterations
reservations   [   1% ] 800 VUs  20.9s/30s  007/800 iters, 1 per VU

running (0m21.9s), 793/800 VUs, 7 complete and 0 interrupted iterations
reservations   [   1% ] 800 VUs  21.9s/30s  007/800 iters, 1 per VU

running (0m22.9s), 791/800 VUs, 9 complete and 0 interrupted iterations
reservations   [   1% ] 800 VUs  22.9s/30s  009/800 iters, 1 per VU

running (0m23.9s), 788/800 VUs, 12 complete and 0 interrupted iterations
reservations   [   2% ] 800 VUs  23.9s/30s  012/800 iters, 1 per VU

running (0m24.9s), 788/800 VUs, 12 complete and 0 interrupted iterations
reservations   [   2% ] 800 VUs  24.9s/30s  012/800 iters, 1 per VU

running (0m25.9s), 786/800 VUs, 14 complete and 0 interrupted iterations
reservations   [   2% ] 800 VUs  25.9s/30s  014/800 iters, 1 per VU

running (0m26.9s), 783/800 VUs, 17 complete and 0 interrupted iterations
reservations   [   2% ] 800 VUs  26.9s/30s  017/800 iters, 1 per VU

running (0m27.9s), 783/800 VUs, 17 complete and 0 interrupted iterations
reservations   [   2% ] 800 VUs  27.9s/30s  017/800 iters, 1 per VU

running (0m28.9s), 776/800 VUs, 24 complete and 0 interrupted iterations
reservations   [   3% ] 800 VUs  28.9s/30s  024/800 iters, 1 per VU

running (0m29.9s), 770/800 VUs, 30 complete and 0 interrupted iterations
reservations   [   4% ] 800 VUs  29.9s/30s  030/800 iters, 1 per VU

running (0m30.9s), 758/800 VUs, 42 complete and 0 interrupted iterations
reservations ↓ [ 100% ] 800 VUs  30s  030/800 iters, 1 per VU

running (0m31.9s), 729/800 VUs, 71 complete and 0 interrupted iterations
reservations ↓ [ 100% ] 800 VUs  30s  030/800 iters, 1 per VU

running (0m32.9s), 634/800 VUs, 166 complete and 0 interrupted iterations
reservations ↓ [ 100% ] 800 VUs  30s  030/800 iters, 1 per VU

running (0m33.9s), 420/800 VUs, 380 complete and 0 interrupted iterations
reservations ↓ [ 100% ] 800 VUs  30s  030/800 iters, 1 per VU

running (0m34.9s), 221/800 VUs, 579 complete and 0 interrupted iterations
reservations ↓ [ 100% ] 800 VUs  30s  030/800 iters, 1 per VU


  █ TOTAL RESULTS 

    checks_total.......: 1600    44.842317/s
    checks_succeeded...: 100.00% 1600 out of 1600
    checks_failed......: 0.00%   0 out of 1600

    ✓ login status 200
    ✓ reservation status 2xx/4xx

    HTTP
    http_req_duration..............: avg=16.74s min=309.85ms med=16.72s max=32.5s  p(90)=29.63s p(95)=31.26s
      { expected_response:true }...: avg=18.04s min=309.85ms med=18.19s max=32.5s  p(90)=31.14s p(95)=31.76s
    http_req_failed................: 49.37% 790 out of 1600
    http_reqs......................: 1600   44.842317/s

    EXECUTION
    iteration_duration.............: avg=33.53s min=2.04s    med=33.88s max=35.61s p(90)=35.36s p(95)=35.48s
    iterations.....................: 800    22.421158/s
    vus............................: 221    min=221         max=800
    vus_max........................: 800    min=800         max=800

    NETWORK
    data_received..................: 1.2 MB 33 kB/s
    data_sent......................: 697 kB 20 kB/s




running (0m35.7s), 000/800 VUs, 800 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 800 VUs  30s  800/800 iters, 1 per VU
root@ssg-team1-bastion-host:~# 

```

</details>


### Facade를 활용한 락 적용 범위 축소 + 선주문/선결제 쿼리 최적화 내용 반영

- 동시성 제어 관련 개선사항 반영 전후의 지표 차이 확인용 
- 지정한 인원수의 사용자들이 로그인부터 예약 요청까지의 작업을 동시다발적으로 진행했을 때의 성능을 종합적으로 측정
  - 로그인, 예약 동시성 처리 모두 테스트 대상에 포함됨

<details>

  <summary>100명</summary>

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
    -e SLOT_DATE=2026-01-17 \
    -e SLOT_TIME=11:00 \
    -e PARTY_SIZE=4 \
    -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
    -e LOAD_VUS=100 \
    -e LOAD_DURATION=30s \
    < /root/k6_reservation_loadtest_once.js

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

running (0m03.0s), 097/100 VUs, 3 complete and 0 interrupted iterations
reservations   [   3% ] 100 VUs  03.0s/30s  003/100 iters, 1 per VU

running (0m04.0s), 073/100 VUs, 27 complete and 0 interrupted iterations
reservations   [  27% ] 100 VUs  04.0s/30s  027/100 iters, 1 per VU


  █ TOTAL RESULTS 

    checks_total.......: 200     44.379964/s
    checks_succeeded...: 100.00% 200 out of 200
    checks_failed......: 0.00%   0 out of 200

    ✓ login status 200
    ✓ reservation status 2xx/4xx

    HTTP
    http_req_duration..............: avg=2.04s min=98.77ms med=1.96s max=3.9s  p(90)=3.65s p(95)=3.76s
      { expected_response:true }...: avg=3.21s min=2.06s   med=3.29s max=3.9s  p(90)=3.76s p(95)=3.82s
    http_req_failed................: 50.00% 100 out of 200
    http_reqs......................: 200    44.379964/s

    EXECUTION
    iteration_duration.............: avg=4.08s min=2.63s   med=4.16s max=4.49s p(90)=4.4s  p(95)=4.45s
    iterations.....................: 100    22.189982/s
    vus............................: 73     min=73         max=100
    vus_max........................: 100    min=100        max=100

    NETWORK
    data_received..................: 146 kB 33 kB/s
    data_sent......................: 87 kB  19 kB/s




running (0m04.5s), 000/100 VUs, 100 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 100 VUs  04.5s/30s  100/100 iters, 1 per VU
root@ssg-team1-bastion-host:~# 

```

</details>

<details>

  <summary>100명 - 테스트 2</summary>

```bash
root@ssg-team1-bastion-host:~# docker run --rm -i grafana/k6 run - \
    -e BASE_URL=http://10.0.2.6:8080 \
    -e EMAIL_PREFIX=loadtest.user \
    -e EMAIL_DOMAIN=example.com \
    -e PASSWORD='Passw0rd!123' \
    -e RESTAURANT_ID=67 \
    -e SLOT_DATE=2026-01-17 \
    -e SLOT_TIME=11:00 \
    -e PARTY_SIZE=4 \
    -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
    -e LOAD_VUS=100 \
    -e LOAD_DURATION=30s \
    < /root/k6_reservation_loadtest_once.js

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

running (0m03.0s), 095/100 VUs, 5 complete and 0 interrupted iterations
reservations   [   5% ] 100 VUs  03.0s/30s  005/100 iters, 1 per VU

running (0m04.0s), 043/100 VUs, 57 complete and 0 interrupted iterations
reservations   [  57% ] 100 VUs  04.0s/30s  057/100 iters, 1 per VU


  █ TOTAL RESULTS 

    checks_total.......: 200     48.208777/s
    checks_succeeded...: 100.00% 200 out of 200
    checks_failed......: 0.00%   0 out of 200

    ✓ login status 200
    ✓ reservation status 2xx/4xx

    HTTP
    http_req_duration..............: avg=1.91s min=48.18ms  med=1.72s max=3.86s p(90)=3.72s p(95)=3.79s
      { expected_response:true }...: avg=2.75s min=693.99ms med=2.87s max=3.86s p(90)=3.79s p(95)=3.84s
    http_req_failed................: 45.00% 90 out of 200
    http_reqs......................: 200    48.208777/s

    EXECUTION
    iteration_duration.............: avg=3.84s min=2.36s    med=3.94s max=4.14s p(90)=4.1s  p(95)=4.11s
    iterations.....................: 100    24.104389/s
    vus............................: 43     min=43        max=100
    vus_max........................: 100    min=100       max=100

    NETWORK
    data_received..................: 148 kB 36 kB/s
    data_sent......................: 87 kB  21 kB/s




running (0m04.1s), 000/100 VUs, 100 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 100 VUs  04.1s/30s  100/100 iters, 1 per VU

```

</details>

<details>

  <summary>400명</summary>

```bash
root@ssg-team1-bastion-host:~# docker run --rm -i grafana/k6 run - \
    -e BASE_URL=http://10.0.2.6:8080 \
    -e EMAIL_PREFIX=loadtest.user \
    -e EMAIL_DOMAIN=example.com \
    -e PASSWORD='Passw0rd!123' \
    -e RESTAURANT_ID=67 \
    -e SLOT_DATE=2026-01-17 \
    -e SLOT_TIME=11:00 \
    -e PARTY_SIZE=4 \
    -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
    -e LOAD_VUS=400 \
    -e LOAD_DURATION=30s \
    < /root/k6_reservation_loadtest_once.js

         /\      Grafana   /‾‾/  
    /\  /  \     |\  __   /  /   
   /  \/    \    | |/ /  /   ‾‾\ 
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/ 

     execution: local
        script: -
        output: -

     scenarios: (100.00%) 1 scenario, 400 max VUs, 1m0s max duration (incl. graceful stop):
              * reservations: 1 iterations for each of 400 VUs (maxDuration: 30s, gracefulStop: 30s)


running (0m00.9s), 400/400 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 400 VUs  00.9s/30s  000/400 iters, 1 per VU

running (0m01.9s), 400/400 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 400 VUs  01.9s/30s  000/400 iters, 1 per VU

running (0m02.9s), 399/400 VUs, 1 complete and 0 interrupted iterations
reservations   [   0% ] 400 VUs  02.9s/30s  001/400 iters, 1 per VU

running (0m03.9s), 398/400 VUs, 2 complete and 0 interrupted iterations
reservations   [   0% ] 400 VUs  03.9s/30s  002/400 iters, 1 per VU

running (0m04.9s), 398/400 VUs, 2 complete and 0 interrupted iterations
reservations   [   0% ] 400 VUs  04.9s/30s  002/400 iters, 1 per VU

running (0m05.9s), 395/400 VUs, 5 complete and 0 interrupted iterations
reservations   [   1% ] 400 VUs  05.9s/30s  005/400 iters, 1 per VU

running (0m06.9s), 385/400 VUs, 15 complete and 0 interrupted iterations
reservations   [   4% ] 400 VUs  06.9s/30s  015/400 iters, 1 per VU

running (0m07.9s), 374/400 VUs, 26 complete and 0 interrupted iterations
reservations   [   6% ] 400 VUs  07.9s/30s  026/400 iters, 1 per VU

running (0m08.9s), 367/400 VUs, 33 complete and 0 interrupted iterations
reservations   [   8% ] 400 VUs  08.9s/30s  033/400 iters, 1 per VU

running (0m09.9s), 359/400 VUs, 41 complete and 0 interrupted iterations
reservations   [  10% ] 400 VUs  09.9s/30s  041/400 iters, 1 per VU

running (0m10.9s), 354/400 VUs, 46 complete and 0 interrupted iterations
reservations   [  12% ] 400 VUs  10.9s/30s  046/400 iters, 1 per VU

running (0m11.9s), 349/400 VUs, 51 complete and 0 interrupted iterations
reservations   [  13% ] 400 VUs  11.9s/30s  051/400 iters, 1 per VU

running (0m12.9s), 341/400 VUs, 59 complete and 0 interrupted iterations
reservations   [  15% ] 400 VUs  12.9s/30s  059/400 iters, 1 per VU

running (0m13.9s), 280/400 VUs, 120 complete and 0 interrupted iterations
reservations   [  30% ] 400 VUs  13.9s/30s  120/400 iters, 1 per VU

running (0m14.9s), 227/400 VUs, 173 complete and 0 interrupted iterations
reservations   [  43% ] 400 VUs  14.9s/30s  173/400 iters, 1 per VU

running (0m15.9s), 153/400 VUs, 247 complete and 0 interrupted iterations
reservations   [  62% ] 400 VUs  15.9s/30s  247/400 iters, 1 per VU

running (0m16.9s), 001/400 VUs, 399 complete and 0 interrupted iterations
reservations   [ 100% ] 400 VUs  16.9s/30s  399/400 iters, 1 per VU


  █ TOTAL RESULTS 

    checks_total.......: 714    41.389241/s
    checks_succeeded...: 87.95% 628 out of 714
    checks_failed......: 12.04% 86 out of 714

    ✗ login status 200
      ↳  78% — ✓ 314 / ✗ 86
    ✓ reservation status 2xx/4xx

    HTTP
    http_req_duration..............: avg=8.02s  min=63.38ms  med=7.26s  max=15.92s p(90)=13.57s p(95)=14.56s
      { expected_response:true }...: avg=7.8s   min=687.51ms med=6.74s  max=15.92s p(90)=13.1s  p(95)=14.57s
    http_req_failed................: 54.62% 390 out of 714
    http_reqs......................: 714    41.389241/s

    EXECUTION
    iteration_duration.............: avg=14.35s min=2.61s    med=15.52s max=17.22s p(90)=16.4s  p(95)=16.47s
    iterations.....................: 400    23.18725/s
    vus............................: 1      min=1          max=400
    vus_max........................: 400    min=400        max=400

    NETWORK
    data_received..................: 530 kB 31 kB/s
    data_sent......................: 292 kB 17 kB/s




running (0m17.3s), 000/400 VUs, 400 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 400 VUs  17.3s/30s  400/400 iters, 1 per VU
root@ssg-team1-bastion-host:~# 

```

</details>


---

## 동시성 테스트 2 - 예약 동시성 제어+중복 예약 차단

### 테스트 시나리오

- 로그인은 테스트 대상에서 제외 → 예약 처리 성능 및 중복 예약 차단만 테스트
  - 로그인에 소요되는 시간으로 인해 예약 동시성 처리에 관한 정확한 성능 파악이 어렵다는 문제 존재
  - 테스트 시작 전 지정한 인원수만큼의 사용자들을 미리 로그인시키는 사전 준비 작업 수행
  - 지정한 인원수만큼의 사용자를 로그인시킨 후 예약에 관한 부하테스트 진행
- 동시에 예약을 진행하는 환경에서 중복 예약 차단이 정상적으로 수행되는지 확인
- 최초 1회의 예약 요청은 유효, 그 이후의 중복된 예약 요청은 차단

### 테스트 2-1: 락 적용 범위 축소+쿼리 최적화

* 락 적용 범위 축소 및 예약 생성 관련 쿼리 최적화 수행 전후의 결과를 비교

<details>

  <summary>테스트 입력값</summary>

  - 2000명의 사용자가 식당 한 곳을 예약하려고 시도하고, 이 과정에서 중복된 예약 요청을 3회 전송
  - 모든 사용자는 미리 로그인한 상태에서 동시에 예약 신청을 전송
  - 예약 1건당 예약인원은 4명으로 통일
    - 예약할 식당의 예약 가능 정원은 40명이므로, 잔여석 처리 및 중복 예약 차단이 정상적으로 이루어진다면 10건의 예약 요청만 접수되어야 함.

```bash
docker run --rm -i grafana/k6 run - \
    -e BASE_URL=http://10.0.2.6:8080 \
    -e EMAIL_PREFIX=loadtest.user \
    -e EMAIL_DOMAIN=example.com \
    -e PASSWORD='Passw0rd!123' \
    -e RESTAURANT_ID=117 \
    -e SLOT_DATE=2026-01-17 \
    -e SLOT_TIME=11:00 \
    -e PARTY_SIZE=4 \
    -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
    -e LOAD_VUS=2000 \
    -e LOAD_DURATION=30s \
    < /root/k6_reservation_loadtest_idempotence.js
```

</details>

<details>

  <summary>Facade 클래스 수정 이전</summary>

```bash
running (2m13.0s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  01.3s/30s  0000/6000 iters, 3 per VU

running (2m14.0s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  02.2s/30s  0000/6000 iters, 3 per VU

running (2m15.0s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  03.3s/30s  0000/6000 iters, 3 per VU

running (2m15.7s), 2000/2000 VUs, 52 complete and 0 interrupted iterations
reservations   [   1% ] 2000 VUs  03.9s/30s  0052/6000 iters, 3 per VU

running (2m16.7s), 2000/2000 VUs, 378 complete and 0 interrupted iterations
reservations   [   6% ] 2000 VUs  04.9s/30s  0378/6000 iters, 3 per VU

running (2m17.7s), 1999/2000 VUs, 762 complete and 0 interrupted iterations
reservations   [  13% ] 2000 VUs  05.9s/30s  0762/6000 iters, 3 per VU

running (2m18.7s), 1999/2000 VUs, 1133 complete and 0 interrupted iterations
reservations   [  19% ] 2000 VUs  06.9s/30s  1133/6000 iters, 3 per VU

running (2m19.7s), 1999/2000 VUs, 1565 complete and 0 interrupted iterations
reservations   [  26% ] 2000 VUs  07.9s/30s  1565/6000 iters, 3 per VU

running (2m20.7s), 1999/2000 VUs, 1907 complete and 0 interrupted iterations
reservations   [  32% ] 2000 VUs  08.9s/30s  1907/6000 iters, 3 per VU

running (2m21.7s), 1993/2000 VUs, 2367 complete and 0 interrupted iterations
reservations   [  39% ] 2000 VUs  09.9s/30s  2367/6000 iters, 3 per VU

running (2m22.7s), 1959/2000 VUs, 2891 complete and 0 interrupted iterations
reservations   [  48% ] 2000 VUs  10.9s/30s  2891/6000 iters, 3 per VU

running (2m23.7s), 1901/2000 VUs, 3694 complete and 0 interrupted iterations
reservations   [  62% ] 2000 VUs  11.9s/30s  3694/6000 iters, 3 per VU

running (2m24.7s), 1591/2000 VUs, 4395 complete and 0 interrupted iterations
reservations   [  73% ] 2000 VUs  12.9s/30s  4395/6000 iters, 3 per VU

running (2m25.7s), 1114/2000 VUs, 4886 complete and 0 interrupted iterations
reservations   [  81% ] 2000 VUs  13.9s/30s  4886/6000 iters, 3 per VU

running (2m26.7s), 0664/2000 VUs, 5336 complete and 0 interrupted iterations
reservations   [  89% ] 2000 VUs  14.9s/30s  5336/6000 iters, 3 per VU

running (2m27.7s), 0226/2000 VUs, 5774 complete and 0 interrupted iterations
reservations   [  96% ] 2000 VUs  15.9s/30s  5774/6000 iters, 3 per VU


  █ THRESHOLDS 

    http_req_failed
    ✗ 'rate<0.01' rate=74.87%


  █ TOTAL RESULTS 

    checks_total.......: 12000   81.002342/s
    checks_succeeded...: 100.00% 12000 out of 12000
    checks_failed......: 0.00%   0 out of 12000

    ✓ first request is 2xx or 4xx
    ✓ subsequent requests are blocked (4xx)

    HTTP
    http_req_duration..............: avg=2.63s  min=3.18ms  med=3.1s    max=6.98s p(90)=4.99s   p(95)=5.22s  
      { expected_response:true }...: avg=79.2ms min=64.09ms med=65.38ms max=3.17s p(90)=67.11ms p(95)=67.71ms
    http_req_failed................: 74.87% 5990 out of 8000
    http_reqs......................: 8000   54.001561/s

    EXECUTION
    iteration_duration.............: avg=4.08s  min=3.25ms  med=3.93s   max=9.03s p(90)=5.54s   p(95)=6.06s  
    iterations.....................: 6000   40.501171/s
    vus............................: 226    min=0            max=2000
    vus_max........................: 2000   min=2000         max=2000

    NETWORK
    data_received..................: 5.2 MB 35 kB/s
    data_sent......................: 3.5 MB 24 kB/s




running (2m28.1s), 0000/2000 VUs, 6000 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 2000 VUs  16.4s/30s  6000/6000 iters, 3 per VU
time="2026-01-16T01:27:24Z" level=error msg="thresholds on metrics 'http_req_failed' have been crossed"
root@ssg-team1-bastion-host:~# 

```

</details>

<details>

  <summary>Facade 클래스 수정 및 선주문/선결제 관련 쿼리 개선 이후</summary>

* ReservationFacade 클래스의 `@Transactional` 어노테이션 삭제 및 
* 선주문/선결제 주문 금액 계산 및 주문 정보 일괄 등록 쿼리 개선 사항이 적용된 시점
* 그러나, 테스트의 일관성을 유지하기 위해, 테스트를 진행할 때는 사용자가 선주문/선결제가 아닌 예약금 지불 방식을 선택했다고 가정하고 테스트 진행

```bash
running (2m20.7s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  0m00.5s/3m0s  0000/6000 iters, 3 per VU

running (2m21.7s), 1935/2000 VUs, 744 complete and 0 interrupted iterations
reservations   [  12% ] 2000 VUs  0m01.5s/3m0s  0744/6000 iters, 3 per VU

running (2m22.7s), 1732/2000 VUs, 1569 complete and 0 interrupted iterations
reservations   [  26% ] 2000 VUs  0m02.5s/3m0s  1569/6000 iters, 3 per VU

running (2m23.7s), 1487/2000 VUs, 2440 complete and 0 interrupted iterations
reservations   [  41% ] 2000 VUs  0m03.5s/3m0s  2440/6000 iters, 3 per VU

running (2m24.7s), 1278/2000 VUs, 3307 complete and 0 interrupted iterations
reservations   [  55% ] 2000 VUs  0m04.5s/3m0s  3308/6000 iters, 3 per VU

running (2m25.7s), 1118/2000 VUs, 4145 complete and 0 interrupted iterations
reservations   [  69% ] 2000 VUs  0m05.5s/3m0s  4145/6000 iters, 3 per VU

running (2m26.7s), 0781/2000 VUs, 5029 complete and 0 interrupted iterations
reservations   [  84% ] 2000 VUs  0m06.5s/3m0s  5029/6000 iters, 3 per VU

running (2m27.7s), 0045/2000 VUs, 5954 complete and 0 interrupted iterations
reservations   [  99% ] 2000 VUs  0m07.5s/3m0s  5954/6000 iters, 3 per VU


  █ THRESHOLDS 

    http_req_failed
    ✗ 'rate<0.01' rate=59.90%


  █ TOTAL RESULTS 

    checks_total.......: 14000   94.773806/s
    checks_succeeded...: 100.00% 14000 out of 14000
    checks_failed......: 0.00%   0 out of 14000

    ✓ login status 200
    ✓ first request is 2xx or 4xx
    ✓ subsequent requests are blocked (4xx)

    HTTP
    http_req_duration..............: avg=640.94ms min=1.42ms med=581.87ms max=2.87s   p(90)=1.5s    p(95)=1.66s  
      { expected_response:true }...: avg=35.13ms  min=1.42ms med=65.69ms  max=246.6ms p(90)=67.86ms p(95)=68.88ms
    http_req_failed................: 59.90% 5990 out of 10000
    http_reqs......................: 10000  67.695576/s

    EXECUTION
    iteration_duration.............: avg=1.05s    min=5.51ms med=1.07s    max=2.87s   p(90)=1.62s   p(95)=1.76s  
    iterations.....................: 6000   40.617345/s
    vus............................: 45     min=0             max=2000
    vus_max........................: 2000   min=2000          max=2000

    NETWORK
    data_received..................: 6.2 MB 42 kB/s
    data_sent......................: 4.3 MB 29 kB/s




running (2m27.7s), 0000/2000 VUs, 6000 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 2000 VUs  0m07.6s/3m0s  6000/6000 iters, 3 per VU
time="2026-01-17T04:07:43Z" level=error msg="thresholds on metrics 'http_req_failed' have been crossed"
root@ssg-team1-bastion-host:~# 
```

</details>

### 테스트 2-2: Redis 기반 잔여석 사전 확인 기능 추가

* 실제 예약 생성 트랜잭션(락 적용 범위) 진입 전 예약 가능 여부를 미리 파악하여 필터링하기 위해, Redis에 잔여석 데이터를 캐싱하는 기능을 ReservationFacade에 추가한 이후의 처리량을 테스트

<details>

  <summary>테스트 입력값</summary>

```bash
docker run --rm -i grafana/k6 run - \
    -e BASE_URL=http://10.0.2.6:8080 \
    -e EMAIL_PREFIX=loadtest.user \
    -e EMAIL_DOMAIN=example.com \
    -e PASSWORD='Passw0rd!123' \
    -e RESTAURANT_ID=117 \
    -e SLOT_DATE=2026-01-23 \
    -e SLOT_TIME=12:00 \
    -e PARTY_SIZE=4 \
    -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
    -e LOAD_VUS=2000 \
    -e LOAD_DURATION=30s \
    < /root/k6_reservation_loadtest_idempotence.js
```

</details>

<details>

  <summary>테스트 결과</summary>

```bash
running (2m13.7s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  00.1s/30s  0000/6000 iters, 3 per VU

running (2m14.7s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  01.1s/30s  0000/6000 iters, 3 per VU

running (2m15.7s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  02.1s/30s  0000/6000 iters, 3 per VU

running (2m16.7s), 2000/2000 VUs, 38 complete and 0 interrupted iterations
reservations   [   1% ] 2000 VUs  03.1s/30s  0038/6000 iters, 3 per VU

running (2m17.7s), 1997/2000 VUs, 611 complete and 0 interrupted iterations
reservations   [  10% ] 2000 VUs  04.1s/30s  0611/6000 iters, 3 per VU

running (2m18.7s), 1976/2000 VUs, 1260 complete and 0 interrupted iterations
reservations   [  21% ] 2000 VUs  05.1s/30s  1260/6000 iters, 3 per VU

running (2m19.7s), 1904/2000 VUs, 1997 complete and 0 interrupted iterations
reservations   [  33% ] 2000 VUs  06.1s/30s  1997/6000 iters, 3 per VU

running (2m20.7s), 1877/2000 VUs, 2758 complete and 0 interrupted iterations
reservations   [  46% ] 2000 VUs  07.1s/30s  2758/6000 iters, 3 per VU

running (2m21.7s), 1710/2000 VUs, 3408 complete and 0 interrupted iterations
reservations   [  57% ] 2000 VUs  08.1s/30s  3408/6000 iters, 3 per VU

running (2m22.7s), 1477/2000 VUs, 4217 complete and 0 interrupted iterations
reservations   [  70% ] 2000 VUs  09.1s/30s  4217/6000 iters, 3 per VU

running (2m23.7s), 1082/2000 VUs, 4901 complete and 0 interrupted iterations
reservations   [  82% ] 2000 VUs  10.1s/30s  4901/6000 iters, 3 per VU

running (2m24.7s), 0335/2000 VUs, 5665 complete and 0 interrupted iterations
reservations   [  94% ] 2000 VUs  11.1s/30s  5665/6000 iters, 3 per VU


  █ THRESHOLDS 

    http_req_failed
    ✗ 'rate<0.01' rate=74.87%


  █ TOTAL RESULTS 

    checks_total.......: 14000   96.598202/s
    checks_succeeded...: 100.00% 14000 out of 14000
    checks_failed......: 0.00%   0 out of 14000

    ✓ login status 200
    ✓ first request is 2xx or 4xx
    ✓ subsequent requests are blocked (4xx)

    HTTP
    http_req_duration..............: avg=1.62s   min=13.89ms med=1.9s    max=4.29s p(90)=2.96s   p(95)=3.13s  
      { expected_response:true }...: avg=78.44ms min=64.7ms  med=66.25ms max=3.12s p(90)=67.91ms p(95)=68.62ms
    http_req_failed................: 74.87% 5990 out of 8000
    http_reqs......................: 8000   55.198973/s

    EXECUTION
    iteration_duration.............: avg=2.65s   min=13.98ms med=2.55s   max=7.43s p(90)=4.75s   p(95)=5.27s  
    iterations.....................: 6000   41.399229/s
    vus............................: 338    min=0            max=2000
    vus_max........................: 2000   min=2000         max=2000

    NETWORK
    data_received..................: 5.1 MB 36 kB/s
    data_sent......................: 3.5 MB 24 kB/s




running (2m24.9s), 0000/2000 VUs, 6000 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 2000 VUs  11.4s/30s  6000/6000 iters, 3 per VU
time="2026-01-19T08:38:06Z" level=error msg="thresholds on metrics 'http_req_failed' have been crossed"
root@ssg-team1-bastion-host:~# 
```

</details>

### 테스트 2-3: Redis 기반 잔여석 캐싱 및 사전 확인 기능 수정

- ReservationFacade의 Redis 잔여석 캐싱 관련 전처리 수행 순서 조정
  - **변경 이전의 진행 순서:**
    1) Redis 키 유무에 관계없이 DB에서 식당 최대 예약 정원을 조회
    2) Redis 잔여석 키 생성 -> 잔여석 데이터 캐싱
    3) 생성한 키를 Redis에 추가
  - **변경 이후의 진행 순서:**
    1) DB에서 식당 최대 예약 정원을 조회(생성된 Redis 키가 없을 때만 수행)
    2) Redis 신규 잔여석 키 생성 -> 잔여석 데이터 캐싱

<details>

  <summary>테스트 입력값</summary>

```bash
docker run --rm -i grafana/k6 run - \
    -e BASE_URL=http://10.0.2.6:8080 \
    -e EMAIL_PREFIX=loadtest.user \
    -e EMAIL_DOMAIN=example.com \
    -e PASSWORD='Passw0rd!123' \
    -e RESTAURANT_ID=117 \
    -e SLOT_DATE=2026-01-23 \
    -e SLOT_TIME=12:00 \
    -e PARTY_SIZE=4 \
    -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
    -e LOAD_VUS=2000 \
    -e LOAD_DURATION=30s \
    < /root/k6_reservation_loadtest_idempotence.js
```

</details>

<details>

  <summary>테스트 결과</summary>

```bash
running (2m13.7s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  00.9s/30s  0000/6000 iters, 3 per VU

running (2m14.7s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  01.9s/30s  0000/6000 iters, 3 per VU

running (2m16.1s), 2000/2000 VUs, 0 complete and 0 interrupted iterations
reservations   [   0% ] 2000 VUs  03.3s/30s  0000/6000 iters, 3 per VU

running (2m16.7s), 2000/2000 VUs, 246 complete and 0 interrupted iterations
reservations   [   4% ] 2000 VUs  03.9s/30s  0246/6000 iters, 3 per VU

running (2m17.7s), 1998/2000 VUs, 1156 complete and 0 interrupted iterations
reservations   [  19% ] 2000 VUs  04.9s/30s  1156/6000 iters, 3 per VU

running (2m18.7s), 1929/2000 VUs, 2139 complete and 0 interrupted iterations
reservations   [  36% ] 2000 VUs  05.9s/30s  2139/6000 iters, 3 per VU

running (2m19.7s), 1799/2000 VUs, 3144 complete and 0 interrupted iterations
reservations   [  52% ] 2000 VUs  06.9s/30s  3144/6000 iters, 3 per VU

running (2m20.7s), 1559/2000 VUs, 4249 complete and 0 interrupted iterations
reservations   [  71% ] 2000 VUs  07.9s/30s  4249/6000 iters, 3 per VU

running (2m21.7s), 0691/2000 VUs, 5306 complete and 0 interrupted iterations
reservations   [  88% ] 2000 VUs  08.9s/30s  5306/6000 iters, 3 per VU


  █ THRESHOLDS 

    http_req_failed
    ✗ 'rate<0.01' rate=74.87%


  █ TOTAL RESULTS 

    checks_total.......: 14000   98.392934/s
    checks_succeeded...: 100.00% 14000 out of 14000
    checks_failed......: 0.00%   0 out of 14000

    ✓ login status 200
    ✓ first request is 2xx or 4xx
    ✓ subsequent requests are blocked (4xx)

    HTTP
    http_req_duration..............: avg=1.17s   min=7.83ms  med=1.45s   max=3.41s p(90)=2.13s   p(95)=2.3s   
      { expected_response:true }...: avg=78.51ms min=64.52ms med=65.77ms max=3.21s p(90)=67.64ms p(95)=68.49ms
    http_req_failed................: 74.87% 5990 out of 8000
    http_reqs......................: 8000   56.224534/s

    EXECUTION
    iteration_duration.............: avg=2.15s   min=7.92ms  med=1.93s   max=6.46s p(90)=3.44s   p(95)=3.83s  
    iterations.....................: 6000   42.1684/s
    vus............................: 690    min=0            max=2000
    vus_max........................: 2000   min=2000         max=2000

    NETWORK
    data_received..................: 5.1 MB 36 kB/s
    data_sent......................: 3.5 MB 25 kB/s




running (2m22.3s), 0000/2000 VUs, 6000 complete and 0 interrupted iterations
reservations ✓ [ 100% ] 2000 VUs  09.5s/30s  6000/6000 iters, 3 per VU
time="2026-01-19T10:50:56Z" level=error msg="thresholds on metrics 'http_req_failed' have been crossed"
root@ssg-team1-bastion-host:~# 
```

</details>
