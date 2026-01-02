LunchGO는 직장인 회식을 위한 식당 예약 및 추천 플랫폼입니다.

## 빠른 링크

- [[프로젝트 개요|Project-Overview]]
- [[개발 환경 셋팅|Setup-Guide]]
- [[시스템 아키텍처|System-Architecture]]
- [[DB 설계 (ERD)|ERD]]

## 핵심 흐름

- 구내식당 OCR → 메뉴 확정 → 대체 추천 제공
- 트렌딩 식당 추천 → 실시간 인기 흐름 제공
- 결제 요청/완료/웹훅 처리

## 다이어그램

- [[구내식당 추천 플로우|cafeteria-recommend-implementation#-플로우-다이어그램]]
- [[구내식당 데이터 흐름|cafeteria-recommend-implementation#-데이터-흐름-다이어그램]]
- [[결제 시퀀스 다이어그램|payment-implementation#-0-전체-시퀀스-다이어그램-한눈에-보기]]

## Recommendation

- [[트렌딩 추천 구현|trending-recommend-implementation]]
- [[구내식당 대체 추천 구현|cafeteria-recommend-implementation]]

## Feature Docs

- [[금칙어 처리 구현 방안|forbidden-word-implementation]]
- [[즐겨찾기 공유 구현|bookmark-share-implementation]]

## Payment

- [[결제 구현|payment-implementation]]

## Stats

- [[일별 통계 비동기 집계|daily-stats-async-aggregation]]

## 운영 메모

- 최신 문서 업데이트: 2025-12-29
- 담당: 추천 시스템/결제/통계 (모듈별 문서 참고)

## Archives

- [팀 노션](https://www.notion.so/LunchGo-2bc48507a0fd80fe8e79ed66f2478214)
