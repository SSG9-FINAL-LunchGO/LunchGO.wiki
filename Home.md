# 🥗 LunchGO Wiki

LunchGO는 직장인 회식을 위한 식당 예약 및 추천 플랫폼입니다.

## 문서 바로가기

아래 섹션은 접었다 펼칠 수 있습니다.

<details>
<summary>👋 Onboarding</summary>

- [[프로젝트 개요|Project-Overview]]
- [[개발 환경 셋팅|Setup-Guide]]
- [[깃 협업 전략|Git-Collaborative-Strategy]]
- [[코딩 컨벤션|Convention]]

</details>

<details>
<summary>🏗 System</summary>

- [[시스템 아키텍처|System-Architecture]]
- [[Scouter APM 설치 및 현황|apm-scouter-setup]]
- [[Scouter 선택 기술적 의사결정 요약|scouter-technical-decision]]
- [[Scouter Setup 트러블슈팅|scouter-setup-troobleshooting]]
- [[Scouter Slack 알림 연동 가이드|scouter-slack-alerting]]
- [[DB 모니터링 기술적 의사결정 요약|db-monitoring-technical-decision]]
- [[DB 모니터링 구현 (Prometheus + Grafana)|db-monitoring-implementation]]
- [[서버 장애 알림 옵션 정리|server-incident-alerting-options]]
- [[서버 로그 정책 및 구현|server-logging-policy-implementation]]
- [[LunchGO 성능 최적화 정리|lunchgo-performance-optimization-summary]]
- [[Nginx 설정 개선|nginx-conf-improvement]]
- [[DB 설계 (ERD)|ERD]]

</details>

<details>
<summary>☕ Backend (Spring)</summary>

- [[API 설계 원칙|API-Rules]]
- [[DB 인덱스 락|DB-Index-And-Pessimistic-Lock]]
- [[로그인 대기열 구현 정리|login-queue-implementation]]
- [[SpringBoot를 이용한 이메일 전송 로직|SpringBoot-Email-Authentication]]
- [[CoolSMS를 이용한 문자 인증번호 전송 로직|CoolSMS-Authentication]]
- [[Redis 기본 개요|Redis-Summary-1]]
- [[Naver Clova Chatbot을 이용한 고객센터 CS|Naver-Clova-Chatbot]]
- [[금칙어 처리 구현 방안|forbidden-word-implementation]]
- [[즐겨찾기 공유 구현|bookmark-share-implementation]]
- [[즐겨찾기 공유 트러블슈팅 기록|bookmark-share-troubleshooting]]
- [[즐겨찾기 연동 구현 문서|bookmark-linkage-implementation]]
- [[일별 통계 비동기 집계|daily-stats-async-aggregation]]

</details>

<details>
<summary>🧵 동시성 제어</summary>

- [[동시성 제어 전략|Concurrency-Control]]
- [[동시성 제어 - 잔여석 처리|Concurrency-Reservation-Seat-Calculation]]
- [[동시성 제어 - 중복 예약 방지|Concurrency-Reservation-Idempotence]]
- [[동시성 제어 - 예약 대기열 구현|Concurrency-Reservation-Queue-By-Redisson]]
- [[동시성 제어 - 예약 생성 기능 개선|Concurrency-Reservation-Improvement]]

</details>

<details>
<summary>📈 부하 테스트</summary>

- [[부하 테스트 시 주요 고려사항|Stress-Test-Preview]]
- [[부하 테스트 주요 지표 정리 & 수행 예시|Stress-Test-Preview-Report-Example]]
- [[동시성 제어 부하 테스트 수행 내역(통합본)|Concurrency-Stress-Test-Report]]
- [[로컬 부하 테스트 진행 가이드|Stress-Test-Local-Setting-Guide]]
- [[예약 부하 테스트(로컬) 관련 트러블슈팅|Stress-Testing-Locally]]
- [[로그인 부하 테스트 가이드 (Baseline)|login-loadtest-baseline]]
- [[로그인 전용 k6 부하 테스트|login-loadtest-implementation]]
- [[로그인 부하 테스트 요약 (발표용)|login-loadtest-summary]]

</details>

<details>
<summary>🪣 Object Storage</summary>

- [[네이버 클라우드 Object Storage 연동방법|Naver-Cloud-Object-Storage-Manual]]
- [[Naver Object Storage 연동 매뉴얼 (LunchGO)|object-storage-manual]]
- [[이미지 업로드 트러블슈팅 (NCP VPC)|image-upload-troobleshooting]]

</details>

<details>
<summary>🧠 AI 인사이트</summary>

- [[Lang Chain을 이용한 AI Insights|AI-insights-Summary]]
- [[사업자 AI 인사이트 개선 설계|owner-ai-insights-improvement]]
- [[사업자 AI 인사이트 프롬프트 개선 계획|owner-ai-insights-prompt-improvement]]

</details>

<details>
<summary>🤖 추천</summary>

- [[트렌딩 추천 구현|trending-recommend-implementation]]
- [[구내식당 대체 추천 구현|cafeteria-recommend-implementation]]
- [[구내식당 대체 추천 트러블슈팅 기록|cafeteria-recommend-troubleshooting]]
- [[취향 맞춤 추천 구현 및 최적화|Tag-Mapping-Recommendation-Summary]]

</details>

<details>
<summary>💳 결제</summary>

- [[결제 구현|payment-implementation]]
- [[결제 리다이렉션 트러블슈팅|payment-redirection-troobleshooting]]
- [[결제 트러블슈팅 (PortOne 배포)|payment-troobleshooting]]
- [[예약/결제 데드락 트러블슈팅|deadlock-reservation-payment-troobleshooting]]

</details>

<details>
<summary>📝 리뷰</summary>

- [[리뷰 블라인드 처리 구현|review-blind-implementation]]
- [[리뷰 조회 쿼리 최적화|review-query-optimization]]
- [[리뷰 CRUD Troubleshooting|review-crud-trooleshooting]]
- [[리뷰 태그 스타일 적용 파일 목록|review-tag-style-usage]]
- [[리뷰 비즈니스 쿼리 최적화|review-business-query-optimization]]

</details>

<details>
<summary>🎨 Frontend (Vue)</summary>

- [[사업자등록번호 권위확인 API 이용방법|Business-Register-Confirmation]]
- [[홈 지도 트러블슈팅 기록|home-map-troubleshooting]]
- [[Kakao Map API 사용 정리|kakao-map-api]]

</details>

<details>
<summary>📝 Archives</summary>

- [팀 노션](https://www.notion.so/LunchGo-2bc48507a0fd80fe8e79ed66f2478214)

</details>

## 운영 메모
- 최신 문서 업데이트: 2025-12-29
- 담당: 추천 시스템/결제/통계 (모듈별 문서 참고)
