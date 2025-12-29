# 프로젝트 개요

LunchGO는 직장인 회식을 위한 식당 예약 및 추천 플랫폼입니다.

## 목표

- 팀 회식 예약을 쉽고 빠르게 진행
- 회사 근처 기반 추천 제공
- 구내식당 메뉴 OCR 기반 대체 추천 제공

## 주요 기능

- 식당 검색/예약/결제
- 리뷰/평점/태그 기반 식당 정보 제공
- 구내식당 메뉴 OCR 업로드 및 대체 추천
- 트렌딩(인기순) 식당 추천

## 기술 스택

- Backend: Spring Boot 3.5, JPA, MyBatis
- Frontend: Vue3, TailwindCSS
- DB: MySQL, Redis
- Infra: Naver Cloud Object Storage

## 레포 구조 요약

- `frontend/`: Vue3 프론트엔드
- `src/`: Spring Boot 백엔드
- `docs/`: 구현/정책 문서
- `docker/`: 로컬 DB/Redis 구성

## 문서 바로가기

- [[개발 환경 셋팅|Setup-Guide]]
- [[시스템 아키텍처|System-Architecture]]
- [[구내식당 대체 추천 구현|cafeteria-recommend-implementation]]
- [[트렌딩 추천 구현|trending-recommend-implementation]]
- [[결제 구현|payment-implementation]]
