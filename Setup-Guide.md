# 개발 환경 셋팅 (초안)

## 사전 준비

- JDK 17 이상
- Node.js 18 이상
- Docker / Docker Compose
- MySQL 8, Redis 7 (로컬 또는 Docker)

## 레포 클론

```bash
# 예시
# git clone <repo>
# cd LunchGO
```

## 백엔드 실행 (Spring Boot)

```bash
./gradlew bootRun
```

### 환경 설정

- `src/main/resources/application-secret.properties`에 로컬 환경 변수/키 설정
- 필수 항목 상세
  - DB
    - `spring.datasource.url` (예: `jdbc:mysql://localhost:3307/lunchgo?useSSL=false&serverTimezone=Asia/Seoul&allowPublicKeyRetrieval=true&characterEncoding=UTF-8`)
    - `spring.datasource.username`
    - `spring.datasource.password`
    - `spring.datasource.driver-class-name`
  - Redis
    - `spring.data.redis.host`
    - `spring.data.redis.port`
    - `spring.data.redis.password`
  - OCR (Naver Clova)
    - `naver.clova.ocr.secret`
    - `naver.clova.ocr.invoke-url`
    - `naver.clova.ocr.general.secret`
    - `naver.clova.ocr.general.invoke-url`
  - Object Storage (NCP)
    - `ncp.object-storage.access-key`
    - `ncp.object-storage.secret-key`
    - `ncp.object-storage.endpoint`
    - `ncp.object-storage.bucket`
    - `ncp.object-storage.region`
    - `ncp.object-storage.public-read` (true/false)
    - `ncp.object-storage.max-size-bytes`
    - `ncp.object-storage.allowed-content-types`
  - 결제(Portone)
    - `portone.store-id`
    - `portone.channel-key`
    - `portone.api-base`
    - `portone.api-secret`
    - `portone.webhook-secret`
  - SMS (CoolSMS)
    - `coolsms.apiKey`
    - `coolsms.secretkey`
    - `coolsms.from`
  - Email (SMTP)
    - `spring.mail.host`
    - `spring.mail.port`
    - `spring.mail.username`
    - `spring.mail.password`
    - `spring.mail.properties.mail.smtp.auth`
    - `spring.mail.properties.mail.smtp.starttls.enable`
    - `spring.mail.properties.mail.smtp.starttls.required`
    - `spring.mail.properties.mail.smtp.connectiontimeout`
    - `spring.mail.properties.mail.smtp.timeout`
    - `spring.mail.properties.mail.smtp.writetimeout`
    - `mail.auth-code-expiration-millis`

## 프론트엔드 실행 (Vue)

```bash
cd frontend
npm install
npm run dev
```

## 로컬 DB/Redis (Docker)

```bash
# docker/ 폴더 내 compose 사용
# docker-compose up -d
```

## 확인 포인트

- API 기본 경로: `/api/*`
- 프론트 기본 포트: Vite 기본값(보통 5173)
- 백엔드 기본 포트: 8080
- 로컬 DB 포트(예시): 3307
- 로컬 Redis 포트(예시): 6379

## 참고

- 결제/문자/메일 등 외부 연동은 로컬 테스트 환경에 맞게 키를 세팅해야 합니다.
- 자세한 흐름은 문서 참고: [[결제 구현|payment-implementation]]
