# 코딩 컨벤션

본 문서는 현재 LunchGO 코드베이스와 도구 설정을 기준으로 작성된 코딩 컨벤션입니다.

## 공통

- 파일/폴더/클래스/컴포넌트 이름은 역할이 명확하게 드러나도록 작성합니다.
- 중복 로직은 공통 유틸/컴포저블/서비스로 분리합니다.
- 에러 메시지는 사용자 메시지와 개발 로그를 분리합니다.
- 문서/주석은 한국어 우선, 필요한 경우 영어 병기합니다.

## Git/커밋

- 커밋 컨벤션은 `@commitlint/config-conventional` 기반입니다.
- 상세 규칙은 `00-Onboarding/Git-Collaborative-Strategy.md` 참고.

## Backend (Spring Boot)

### 패키지 구조

- 도메인 기준으로 패키지를 나눕니다.
- 기본 구조: `controller`, `service`, `repository`, `entity`, `dto`, `mapper`.

#### 예시 폴더 구조

```
src/main/java/com/example/LunchGo/
├─ cafeteria/
│  ├─ controller/
│  ├─ dto/
│  ├─ entity/
│  ├─ repository/
│  └─ service/
├─ restaurant/
│  ├─ controller/
│  ├─ dto/
│  ├─ entity/
│  ├─ repository/
│  └─ service/
└─ member/
   ├─ controller/
   ├─ dto/
   ├─ entity/
   ├─ mapper/
   ├─ repository/
   └─ service/
```

#### 예시 코드

```java
// 컨트롤러는 요청/응답만 처리하고, 로직은 서비스로 위임한다.
@RestController
@RequestMapping("/api/cafeteria")
@RequiredArgsConstructor
public class CafeteriaMenuController {
    private final CafeteriaMenuService cafeteriaMenuService;

    @PostMapping("/menus/confirm")
    public ResponseEntity<CafeteriaMenuWeekResponse> confirmMenus(
        @RequestBody CafeteriaMenuConfirmRequest request
    ) {
        return ResponseEntity.ok(cafeteriaMenuService.saveWeeklyMenus(request));
    }
}
```

#### 좋은 예시 / 나쁜 예시

**좋은 예시**
```java
// 서비스에 비즈니스 로직을 위임하여 컨트롤러는 얇게 유지
@PostMapping("/menus/confirm")
public ResponseEntity<CafeteriaMenuWeekResponse> confirmMenus(
    @RequestBody CafeteriaMenuConfirmRequest request
) {
    return ResponseEntity.ok(cafeteriaMenuService.saveWeeklyMenus(request));
}
```

**나쁜 예시**
```java
// 컨트롤러에서 직접 DB 접근/비즈니스 로직 처리 (권장하지 않음)
@PostMapping("/menus/confirm")
public ResponseEntity<CafeteriaMenuWeekResponse> confirmMenus(
    @RequestBody CafeteriaMenuConfirmRequest request
) {
    // repository.save(...) 직접 호출, 복잡한 로직 포함
    return ResponseEntity.ok(new CafeteriaMenuWeekResponse(null, List.of()));
}
```

### 네이밍

- 클래스: `PascalCase` (예: `CafeteriaMenuService`)
- 메서드/변수: `camelCase` (예: `getWeeklyMenus`)
- 상수: `UPPER_SNAKE_CASE`

### API

- RESTful URI 사용, 동사는 지양합니다.
- 컨트롤러는 얇게, 로직은 서비스에 배치합니다.
- DTO는 요청/응답 목적에 맞게 분리합니다.

### 프로젝트 특화 규칙

- 신규 기능은 `domain 단위 패키지`에 추가합니다. (예: `cafeteria`, `recommendation`)\n
- 이미지 업로드는 `ObjectStorageService` 도메인 키(`reviews`, `receipts`, `cafeteria`)만 사용합니다.\n
- 추천 응답 포맷은 프론트 샘플 구조와 동일하게 유지합니다.\n
- OCR 결과는 `raw_text`와 `main_menu_names` 모두 저장합니다.\n
- `MemberMapper.selectUser`는 `ACTIVE` 사용자만 조회하므로 테스트 계정 상태를 확인합니다.\n

### DB/SQL

- MyBatis XML은 SQL 목적을 주석으로 명확히 표기합니다.
- 컬럼 스네이크 케이스, 자바는 카멜 케이스 매핑 사용.

### 예외/로깅

- 예외는 `common` 패키지의 예외 정책을 따릅니다.
- 로그는 `info`(흐름), `warn`(예상 가능한 문제), `error`(실패) 기준.

## Frontend (Vue + Tailwind)

### 컴포넌트

- 컴포넌트는 `PascalCase` 파일명을 사용합니다.
- 템플릿에서는 `kebab-case`로 사용합니다.
- 재사용 로직은 `composables`에 분리합니다.

#### 예시 폴더 구조

```
frontend/src/
├─ components/
│  ├─ ui/
│  │  ├─ CafeteriaMenuUploadModal.vue
│  │  └─ CafeteriaRecommendationSection.vue
├─ composables/
│  └─ useCafeteriaRecommendation.js
└─ views/
   └─ HomeView.vue
```

#### 예시 코드

```vue
<template>
  <CafeteriaRecommendationSection
    :recommendations="cafeteriaRecommendations"
    :onConfirm="handleCafeteriaConfirm"
  />
</template>

<script setup>
import { useCafeteriaRecommendation } from "@/composables/useCafeteriaRecommendation";
import CafeteriaRecommendationSection from "@/components/ui/CafeteriaRecommendationSection.vue";

const { cafeteriaRecommendations, handleCafeteriaConfirm } =
  useCafeteriaRecommendation({ userId: 2 });
</script>
```

#### 좋은 예시 / 나쁜 예시

**좋은 예시**
```vue
<script setup>
// 화면 상태와 API 호출을 composable로 분리
import { useCafeteriaRecommendation } from "@/composables/useCafeteriaRecommendation";
const { handleCafeteriaOcr } = useCafeteriaRecommendation({ userId: 2 });
</script>
```

**나쁜 예시**
```vue
<script setup>
// 컴포넌트 내부에 모든 API/상태 로직을 몰아넣음 (권장하지 않음)
import axios from "axios";
const handleCafeteriaOcr = async () => {
  await axios.post("/api/cafeteria/menus/ocr", formData);
};
</script>
```

### 네이밍

- 변수/함수: `camelCase`
- 이벤트: `kebab-case` (예: `@file-change`)

### 스타일

- Tailwind 유틸 클래스 우선.
- 색상/간격 등 공통 스타일은 기존 디자인 토큰 사용.

### 상태/데이터

- API 호출 로직은 composable로 분리합니다.
- 화면 상태는 `ref/ computed`로 명확히 분리합니다.

### 프로젝트 특화 규칙

- 홈 화면 로직은 섹션 컴포넌트 + composable로 분리합니다.\n
- OCR/추천 플로우는 `CafeteriaRecommendationSection`을 통해 관리합니다.\n
- 트렌딩/구내식당 추천 UI는 동일 카드 구성으로 유지합니다.\n

## 문서

- 구현 문서는 `docs/`에, wiki에는 요약/허브 문서로 정리합니다.
- 변경 이력 및 트러블슈팅은 전용 문서로 기록합니다.
