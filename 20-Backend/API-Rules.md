# API 설계 원칙

이 문서는 LunchGO API의 공통 설계 원칙을 정의합니다. 상세 엔드포인트는 `api_specification.csv`가 단일 소스이며, 본 문서는 이를 해석/적용하는 기준을 제공합니다.

---

## 1) 기본 원칙

- **Source of Truth:** `api_specification.csv`를 기준으로 설계/변경/리뷰한다.
- **권한 명시:** 모든 엔드포인트는 권한(Any/User/Owner/Admin/System/로그인 사용자)을 명시한다.
- **일관된 응답 구조:** 동일 기능군은 동일한 응답 스키마를 유지한다.
- **안정적 에러 정책:** 4xx는 클라이언트, 5xx는 서버 오류로 구분한다.

---

## 2) URI/리소스 규칙

- 리소스는 **명사**로 작성하고 복수형을 사용한다.
- 계층 리소스는 상위 리소스 기준으로 구성한다.
  - 예: `/api/restaurants/{restaurantId}/reviews`
- 상태 변경은 HTTP Method로 표현한다.
  - 조회: `GET`, 생성: `POST`, 수정: `PUT/PATCH`, 삭제: `DELETE`

---

## 3) 권한 정의

- **Any:** 비로그인 접근 가능
- **로그인 사용자(User):** 일반 회원
- **Owner:** 사업자
- **Admin:** 관리자
- **System:** 외부 시스템/웹훅 등

> `api_specification.csv`의 "필요 권한" 컬럼을 그대로 사용한다.

---

## 4) 요청/응답 규칙

- **Request Body:** JSON 기본, 파일 업로드는 `Multipart`
- **Response Body:** 성공 시 명시된 스키마로 응답
- **Response Status:** `api_specification.csv`에 기재된 상태 코드를 따른다

### 예시

```text
GET /api/cafeteria/recommendations
[Query] userId=long, baseDate=yyyy-MM-dd, limit=2
200 Ok
```

---

## 5) 에러 응답 가이드

- **400 Bad Request:** 파라미터 누락, 타입 불일치, 유효성 실패
- **401 Unauthorized:** 인증 실패(토큰 누락/만료)
- **403 Forbidden:** 권한 부족
- **404 Not Found:** 리소스 없음
- **409 Conflict:** 상태 충돌(중복 요청 등)
- **500 Internal Server Error:** 내부 처리 실패

> 기능별로 필요한 상태 코드를 `api_specification.csv`에 반드시 반영한다.

---

## 6) 페이지네이션/정렬 규칙

- 목록 조회는 `page`, `size`, `sort`를 기본으로 사용한다.
- `sort`는 기능별로 허용 값을 명시한다.
  - 예: `sort=RECOMMEND|LATEST|RATING_DESC|RATING_ASC`

---

## 7) 날짜/시간 규칙

- 날짜: `yyyy-MM-dd`
- 날짜/시간: `yyyy-MM-ddTHH:mm:ss` 또는 명시된 포맷

---

## 8) 파일 업로드 규칙

- 업로드는 `/api/v1/images/upload/{domain}`을 사용한다.
- `domain`은 `reviews|receipts|cafeteria`로 제한한다.
- 응답은 `fileUrl`, `key`, `contentType`, `size`를 반환한다.

---

## 9) 변경 관리

1. 기능 변경 시 `api_specification.csv`를 먼저 수정한다.
2. 변경 이력을 PR에 반드시 포함한다.
3. 권한, 상태 코드, 요청/응답 스키마 누락은 병합 불가.

---

## 10) 참고

- API 상세 스펙: `api_specification.csv`
