# 로컬 부하 테스트 진행 가이드

## 사전 준비 - 공통

### Redis 설치 or Docker 이미지 활용

- 로컬 환경에서 실행 시, 현재 프로젝트는 Redis가 없으면 실행 불가능
- 따라서, 다음 2가지 방법 중 택1
  - 로컬 기기에 직접 Redis 설치 후 실행
  - Docker 이미지 활용 → 로컬 기기에 Redis를 별도로 설치할 필요 없이 진행 가능

### k6 설치 - Windows 기준

1. Powershell을 관리자 권한으로 실행
2. Chocolatey 패키지 매니저 설치 및 확인
    - Chocolatey: 윈도우용 오픈소스 시스템 패키지 매니저
    - 아래의 명령어들을 순서대로 실행
    
    ```bash
    # chocolatey 설치
    Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
    
    # chocolatey 설치 확인
    choco
    ```
    
    - powershell 또는 cmd에서 `choco` 입력 시, 아래와 같이 출력되면 정상적으로 설치 완료된 것
    
    <img width="822" height="127" alt="stress-test-local-1" src="https://github.com/user-attachments/assets/c7cf4604-a8ed-4937-90f2-144ec3635dbe" />

    
3. k6 설치 및 확인
    
    ```bash
    # k6 설치
    choco install k6 [--version 원하는_버전]
    
    # k6 설치 확인
    k6
    ```
    
    - powershell 또는 cmd에서 `k6` 입력 시 아래와 같이 출력되면 정상적으로 설치 완료된 것
    
    <img width="779" height="520" alt="stress-test-local-2" src="https://github.com/user-attachments/assets/26f98581-8984-49e9-b22f-276766bec6dc" />


cf) Mac에서는 터미널에서 `brew install k6`를 입력하는 것으로 간편하게 수행 가능 

### k6 테스트 코드 수정

- 예약 부하 테스트를 진행할 때를 기준으로 작성
- 프로젝트 폴더 내 `scripts/k6_reservation_loadtest_idempotence.js` 에서 상수 `baseUrl` 의 기본값을 원격 private 서버의 IP에서 [`http://127.0.0.1:8080`](http://127.0.0.1:8080) 으로 변경
    
    ```jsx
    import http from "k6/http";
    import { check, sleep } from "k6";
    
    const baseUrl = __ENV.BASE_URL || "http://127.0.0.1:8080";
    
    ... 코드 생략
    ```
    

## 사전 준비 - 예약 부하 테스트

### 인텔리제이 설정 수정

1. 인텔리제이 화면 상단에서 `Edit Configuration` 클릭
2. `Run/Debug Configuration`에서 Environment variable의 값으로 `LOGIN_QUEUE_ENABLED=false` 추가
    - 바로 Environment variable 입력창이 보이지 않을 경우, `Modify options` 클릭 후 `Operating System` 의 하위 항목 중 `Environment variable` 클릭
    
    <img width="780" height="520" alt="stress-test-local-3" src="https://github.com/user-attachments/assets/fe94e881-e180-484e-8550-8c124f835a45" />
    

### 테스트 입력값 수정

- Windows를 기준으로 작성
- 백엔드 서버 실행 후, 인텔리제이 터미널에서 아래의 명령어를 실행
    - 윈도우에서는 git bash가 `/scripts`와 같은 경로를 `C:/Program Files/Git/scripts`로 자동 변환 → `MSYS_NO_PATHCONV=1` 옵션을 사용하여 자동 변환을 방지
    - Mac 사용자일 경우, 아래 명령어에서 `MSYS_NO_PATHCONV=1` 옵션만 삭제하고 실행
    
    ```bash
    MSYS_NO_PATHCONV=1 docker run --rm -i \
        -v "/$(pwd)/scripts:/scripts" \
        --network="host" \
        grafana/k6 run /scripts/k6_reservation_loadtest_idempotence.js \
        -e BASE_URL=http://host.docker.internal:8080 \
        -e EMAIL_PREFIX=loadtest.user \
        -e EMAIL_DOMAIN=example.com \
        -e PASSWORD='Passw0rd!123' \
        -e RESTAURANT_ID=67 \
        -e SLOT_DATE=2026-01-29 \
        -e SLOT_TIME=11:00 \
        -e PARTY_SIZE=4 \
        -e RESERVATION_TYPE=RESERVATION_DEPOSIT \
        -e LOAD_VUS=2000 \
        -e USE_LOGIN_QUEUE=true \
        -e LOGIN_QUEUE_POLL_MS=1000 \
        -e LOGIN_QUEUE_MAX_WAIT_MS=180000 \
        -e SETUP_TIMEOUT=30m \
        -e LOAD_DURATION=30s
    ```