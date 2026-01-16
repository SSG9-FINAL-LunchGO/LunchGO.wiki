# Lang Chain 정리 및 적용 방안

## 0. 참고 문서


- [https://blog.naver.com/cjc07/223422620650](https://blog.naver.com/cjc07/223422620650)
- https://velog.io/@j2982477/LangChain

## 1. Lang Chain이란?


**LLM(대형 언어 모델)** 기반 애플리케이션을 쉽고 빠르게 구축할 수 있도록 도와주는 프레임워크

<aside>

**Lang Chain이 제공하는 기능**

- 메모리 관리
- 프롬포트 최적화
- 출력 파싱
- 벡터 검색
</aside>

→ 하나의 통합된 프레임워크로 제공하여 개발자가 간단한 코드만으로 LLM을 활용한 서비스를 구축할 수 있도록 도와줌

### 1-1. Chain 기능

여러 개의 **모듈과 모델**을 순차적으로 연결하여 **연속적인 작업 수행** 가능

- 아래의 형태로 파이프라인을 자동 구성할 수 있음

<aside>

- 프롬포트 → 모델 → 출력 파싱
- LLM 출력 → 외부 데이터 검색 → 최종 답변 생성
</aside>

### 1-2. 외부 데이터 연동

기존 LLM이 학습한 데이터 외에도 **실시간 검색** 및 **외부 데이터베이스 연동** 가능

LLM의 한계를 Lang Chain을 통해 RAG를 이용하여 극복한다고 볼 수 있음 

→ 벡터 검색을 활용한 RAG 기법도 구현 가능

### 1-3. 메모리 기능

이전 대화 및 작업 기록을 저장하여 연속적인 대화 및 컨텍스트 유지 가능

→ LLM이 문맥을 유지하면서 자연스럽게 대화할 수 있도록 지원

## 2. Lang Chain의 구성 요소

---

<img width="1260" height="1068" alt="LangChain1" src="https://github.com/user-attachments/assets/96dee840-5add-4e73-b86f-f4557bb43d6f" />

### 2-1. Prompts

LLM이 더 효과적으로 작동할 수 있도록 프롬포트 템플릿을 제공

→ 사용자가 직접 쿼리를 작성하지 않아도 구조화된 프롬포트를 생성하여 활용 가능

### 2-2. Indexes (인덱스)

LLM이 학습한 데이터 이외에도 외부 데이터 검색 가능

→ 외부 DB와 연결하여 검색 기능을 추가하는 역할

**Document Loaders**

RAG 기법을 이용하여 외부 데이터를 불러오는 기능

**Text Splitters**

긴 문서를 작은 조각으로 나누어 저장하여 검색 효율 향상

**Vector DB**

텍스트를 벡터로 변환하여 의미 기반 검색이 가능하도록 저장

### 2-3. Models

GPT-4, Claude, Cohere 등 70개 이상의 LLM 모델과 연동 가능

**다양한 모델을 조합하여 사용 가능**

- 별도의 프롬포트 설정, 메모리 조정 필요 없이 모델만 변경하여 사용 가능

### 2-4. Tools

LLM이 외부 API, DB 등을 활용할 수 있도록 지원

<aside>

- SQL 데이터베이스에서 쿼리를 실행하여 데이터 조회
- Pandas를 활용해 데이터 분석
- Google 검색을 활용하여 최신 정보 조회
</aside>

### 2-5. Output Parsers

LLM이 출력 결과를 구조화된 형식(JSON, 리스트, 키-값 쌍 등)으로 변환

<img width="701" height="243" alt="LangChain2" src="https://github.com/user-attachments/assets/88b334c7-dfb9-477c-be1b-bdc72249e06e" />

## 3. Lang Chain 적용 방안


### 3-1. 흐름

- **DB → 통계 요약 → LLM 요약 → PDF 생성 → (프론트) 파일 다운로드** 흐름으로 구성
- LLM은 LangChain4j(OpenAI 등)로 텍스트 요약/분석
- PDF는 PDFBox(또는 iText)로 생성
- 출력은 application/pdf로 내려주거나 S3 저장 후 링크 반환

### 3-2. 권장 구조 (LunchGo에 추가 구현)

- **report 패키지** 신규 생성
    - ReportController : 다운로드 엔드포인트
    - ReportService : DB 집계 + LLM 요약 + PDF 생성
    - ReportRepository/Mapper : 예약/매출 집계 쿼리
    - dto : 보고서 기간/타입/출력 형식

### 3-3. 처리 흐름 예시

1. **요청 파라미터**: 기간, 매장/사용자 ID, 보고서 타입(예약, 매출, 요약)
2. **DB 집계**
    - 예약: 기간별 예약수, 취소율, 평균 인원
    - 매출: 결제금액 합계/일별/결제수단/상태별
3. **LangChain4j 요약**
    - 집계 결과를 텍스트로 요약(“이번 달 매출 증가/감소 요인” 등)
4. **PDF 생성**
    - 제목/요약/표/차트 이미지(옵션) 구성
5. **다운로드**
    - application/pdf로 응답하거나 스토리지에 저장 후 URL 반환
    

### 3-4 . 기술 선택

- **`LLM`**: LangChain4j + OpenAI (또는 클라우드 LLM)
- **`PDF`**: PDFBox (가볍고 라이선스 단순), iText(기능 강력)
- **`chart`**: 필요하면 JFreeChart로 PNG 만들어 PDF에 삽입

### 3-5. 구현 시 주의점

- 보안: 보고서 생성은 관리자/사업자만 허용
- 성능: 큰 기간은 집계 쿼리 최적화 + 비동기 생성(큐/스케줄)
- 프롬프트: DB 집계값만 넣고 PII는 제외
- 응답 크기: PDF가 크면 스트리밍 응답 사용

### 3-6. 엔드포인트 설계 예시

- GET /api/reports/reservations?from=2025-01-01&to=2025-01-31&restaurantId=...
- GET /api/reports/revenue?from=...&to=...&restaurantId=...
- GET /api/reports/summary?from=...&to=...&ownerId=...

## 4. LunchGo에서의 실제 구현

---

**대상 클래스**

- **`BusinessRestaurantController`**
- **`RestaurantStatsService`**
- **`AiChatService`**
- **`OpenAiConfig`** (Gemini용 ChatLanguageModel 구성)

### 4-1. 전체 처리 흐름 및 핵심 코드

1. 환경 설정
- **`build.gradle`**

```java
//langchain 이용한 AI insights
	implementation 'dev.langchain4j:langchain4j:0.34.0'
	implementation 'dev.langchain4j:langchain4j-google-ai-gemini:0.34.0'
	implementation 'org.apache.pdfbox:pdfbox:3.0.2'
```

- **`application-secret.properties`**

```java
# OpenAPI Key
gemini.api-key=
gemini.model=gemini-2.5-flash-lite

pdf.korean-font-path=C:/Windows/Fonts/malgun.ttf
//pdf를 한글로 출력하려면 폰트 설정 필수
```

1. 사업자가 식당 ID를 기준으로 해당 식당의 일주일 치 예약 리스트 요청 (전체 예약 요청 후 필터링)

```java
public List<BusinessReservationItemResponse> getList(Long restaurantId) {
        List<BusinessReservationListRow> rows = reservationMapper.selectBusinessReservationList(restaurantId);
        return rows.stream()
                .map(row -> BusinessReservationItemResponse.builder()
                        .id(row.getId())
                        .name(row.getName())
                        .phone(row.getPhone())
                        .datetime(row.getDatetime())
                        .guests(row.getGuests())
                        .amount(row.getAmount())
                        .status(row.getStatus())
                        .build())
                .toList();
    }
```

1. 최근 7일 예약 및 재무 통계 데이터 수집
- **`DailyRestaurantStats`**

```java
package com.example.LunchGo.restaurant.entity;

import jakarta.persistence.Column;
import jakarta.persistence.EmbeddedId;
import jakarta.persistence.Entity;
import jakarta.persistence.Table;
import java.io.Serializable;
import java.time.LocalDate;
import lombok.AccessLevel;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.EqualsAndHashCode;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Entity
@Table(name = "daily_restaurant_stats")
@Getter
@Setter
@Builder
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor
public class DailyRestaurantStats {

    @EmbeddedId
    private DailyRestaurantStatsId id;

    @Column(name = "view_count")
    private Integer viewCount;

    @Column(name = "try_count")
    private Integer tryCount;

    @Column(name = "confirm_count")
    private Integer confirmCount;

    @Column(name = "visit_count")
    private Integer visitCount;

    @Column(name = "defended_noshow_cnt")
    private Integer defendedNoshowCnt;

    @Column(name = "penalty_stl_amt")
    private Integer penaltyStlAmt;

    @Column(name = "revenue_total")
    private Long revenueTotal;

    @Getter
    @Setter
    @NoArgsConstructor
    @AllArgsConstructor
    @EqualsAndHashCode
    @Builder
    @jakarta.persistence.Embeddable
    public static class DailyRestaurantStatsId implements Serializable {

        @Column(name = "stat_date", nullable = false)
        private LocalDate statDate;

        @Column(name = "restaurant_id", nullable = false)
        private Long restaurantId;
    }
}

```

- **`DailyRestaurantStatsRepository`**

```java
package com.example.LunchGo.restaurant.repository;

import com.example.LunchGo.restaurant.entity.DailyRestaurantStats;
import com.example.LunchGo.restaurant.entity.DailyRestaurantStats.DailyRestaurantStatsId;
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface DailyRestaurantStatsRepository extends JpaRepository<DailyRestaurantStats, DailyRestaurantStatsId> {
    @Query(
        value = """
            SELECT
              stat_date,
              restaurant_id,
              view_count,
              try_count,
              confirm_count,
              visit_count,
              defended_noshow_cnt,
              penalty_stl_amt,
              revenue_total
            FROM daily_restaurant_stats
            WHERE restaurant_id = :restaurantId
              AND stat_date BETWEEN CURDATE() - INTERVAL 6 DAY AND CURDATE()
            ORDER BY stat_date ASC
            """,
        nativeQuery = true
    )
    List<DailyRestaurantStats> findLast7DaysByRestaurantId(@Param("restaurantId") Long restaurantId);
}

```

1. AI 요약 요청 (Gemini) 및 해당 응답 PDF 본문으로 변환
- **`RestaurantStatsService`**

```java
package com.example.LunchGo.restaurant.service;

import com.example.LunchGo.ai.service.AiChatService;
import com.example.LunchGo.reservation.dto.BusinessReservationItemResponse;
import com.example.LunchGo.reservation.service.BusinessReservationQueryService;
import com.example.LunchGo.restaurant.entity.DailyRestaurantStats;
import com.example.LunchGo.restaurant.repository.DailyRestaurantStatsRepository;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.net.SocketTimeoutException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Comparator;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.TreeMap;
import lombok.extern.log4j.Log4j2;
import lombok.RequiredArgsConstructor;
import java.awt.Color;
import org.apache.pdfbox.pdmodel.PDDocument;
import org.apache.pdfbox.pdmodel.PDPage;
import org.apache.pdfbox.pdmodel.PDPageContentStream;
import org.apache.pdfbox.pdmodel.common.PDRectangle;
import org.apache.pdfbox.pdmodel.font.PDType0Font;
import org.springframework.http.HttpStatus;
import org.springframework.web.server.ResponseStatusException;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
@Log4j2
public class RestaurantStatsService {
    private final BusinessReservationQueryService businessReservationQueryService;
    private final DailyRestaurantStatsRepository dailyRestaurantStatsRepository;
    private final AiChatService aiChatService;
    @Value("${pdf.korean-font-path:}")
    private String koreanFontPath;

    public byte[] generateWeeklyStatsPdf(Long restaurantId) {
        try {
            List<BusinessReservationItemResponse> allReservations =
                businessReservationQueryService.getList(restaurantId);

            LocalDate end = LocalDate.now();
            LocalDate start = end.minusDays(6);

            List<BusinessReservationItemResponse> weeklyReservations = allReservations.stream()
                .filter(item -> isWithinLast7Days(item.getDatetime(), start, end))
                .toList();

            List<DailyRestaurantStats> dailyStats =
                dailyRestaurantStatsRepository.findLast7DaysByRestaurantId(restaurantId);

            String prompt = buildPrompt(restaurantId, start, end, weeklyReservations, dailyStats);
            String aiSummary = aiChatService.chat(prompt);

            return buildPdf(restaurantId, start, end, weeklyReservations, dailyStats, aiSummary);
        } catch (ResponseStatusException e) {
            throw e;
        } catch (RuntimeException e) {
            log.error("AI request failed for restaurantId={}", restaurantId, e);
            String message = e.getMessage() == null ? "" : e.getMessage();
            if (message.contains("RESOURCE_EXHAUSTED") || message.contains("quota")) {
                throw new ResponseStatusException(HttpStatus.TOO_MANY_REQUESTS, "ai_quota_exceeded", e);
            }
            if (message.contains("NOT_FOUND")) {
                throw new ResponseStatusException(HttpStatus.BAD_GATEWAY, "ai_model_not_found", e);
            }
            if (message.contains("timeout")) {
                throw new ResponseStatusException(HttpStatus.GATEWAY_TIMEOUT, "ai_timeout", e);
            }
            throw new ResponseStatusException(HttpStatus.BAD_GATEWAY, "ai_error", e);
        } catch (Exception e) {
            log.error("Weekly stats PDF generation failed for restaurantId={}", restaurantId, e);
            throw new ResponseStatusException(HttpStatus.INTERNAL_SERVER_ERROR, "stats_pdf_failed", e);
        }
    }

    private boolean isWithinLast7Days(String datetime, LocalDate start, LocalDate end) {
        if (datetime == null || datetime.isBlank()) {
            return false;
        }
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm", Locale.US);
        LocalDate date = LocalDateTime.parse(datetime, formatter).toLocalDate();
        return !date.isBefore(start) && !date.isAfter(end);
    }

        private String buildPrompt(
        Long restaurantId,
        LocalDate start,
        LocalDate end,
        List<BusinessReservationItemResponse> reservations,
        List<DailyRestaurantStats> dailyStats
    ) {
        Map<LocalDate, Integer> reservationCounts = new TreeMap<>();
        Map<LocalDate, Integer> reservationAmounts = new TreeMap<>();

        for (BusinessReservationItemResponse item : reservations) {
            LocalDate date = LocalDate.parse(item.getDatetime().substring(0, 10));
            reservationCounts.merge(date, 1, Integer::sum);
            int amount = item.getAmount() == null ? 0 : item.getAmount();
            reservationAmounts.merge(date, amount, Integer::sum);
        }

        StringBuilder builder = new StringBuilder();
        builder.append("다음 데이터를 기반으로 주간 통계 요약을 한국어로 작성해 주세요.");
        builder.append("반드시 아래 섹션 제목을 그대로 포함하세요: ");
        builder.append("## 핵심 요약 ");
        builder.append("## 상세 분석 ");
        builder.append("## 통합 분석 및 추천 ");

        builder.append("일자별 예약 요약 (건수, 합계금액): ");
        for (Map.Entry<LocalDate, Integer> entry : reservationCounts.entrySet()) {
            int amount = reservationAmounts.getOrDefault(entry.getKey(), 0);
            builder.append(entry.getKey()).append(" => ")
                .append(entry.getValue()).append(", ")
                .append(amount).append(" ");
        }

        builder.append("일자별 식당 통계: ");
        dailyStats.stream()
            .sorted(Comparator.comparing(stats -> stats.getId().getStatDate()))
            .forEach(stats -> builder.append(stats.getId().getStatDate()).append(" | ")
                .append("view=").append(nullToZero(stats.getViewCount())).append(", ")
                .append("try=").append(nullToZero(stats.getTryCount())).append(", ")
                .append("confirm=").append(nullToZero(stats.getConfirmCount())).append(", ")
                .append("visit=").append(nullToZero(stats.getVisitCount())).append(", ")
                .append("noshow=").append(nullToZero(stats.getDefendedNoshowCnt())).append(", ")
                .append("penalty=").append(nullToZero(stats.getPenaltyStlAmt())).append(", ")
                .append("revenue=").append(nullToZeroLong(stats.getRevenueTotal()))
                .append(" "));

        builder.append("응답은 반드시 한국어로 작성하세요. 일자별 예약 요약과 일자별 식당 통계는 참고만 하고 작성하지 않아도 됩니다.");
        return builder.toString();
    }

private byte[] buildPdf(
        Long restaurantId,
        LocalDate start,
        LocalDate end,
        List<BusinessReservationItemResponse> reservations,
        List<DailyRestaurantStats> dailyStats,
        String aiSummary
    ) {
        try (PDDocument document = new PDDocument();
             ByteArrayOutputStream outputStream = new ByteArrayOutputStream()) {
            PDType0Font font = loadKoreanFont(document);
            PDPage page = new PDPage();
            document.addPage(page);
            PDRectangle mediaBox = page.getMediaBox();
            float margin = 48f;
            float contentWidth = mediaBox.getWidth() - (margin * 2);
            float y = mediaBox.getHeight() - margin;

            PdfCursor cursor = new PdfCursor(document, page, y, margin, margin);
            PDPageContentStream content = null;
            try {
                content = new PDPageContentStream(document, page);
                cursor.setContent(content);
                cursor.setY(drawHeader(content, font, mediaBox, margin, cursor.getY(), restaurantId, start, end));
                cursor.setY(cursor.getY() - 8);
                cursor.setY(drawMarkdownSection(cursor, font, aiSummary, contentWidth, 14));
            } finally {
                if (cursor.getContent() != null) {
                    cursor.getContent().close();
                }
            }

            document.save(outputStream);
            return outputStream.toByteArray();
        } catch (IOException e) {
            throw new IllegalStateException("Failed to generate PDF", e);
        }
    }
   } //이후 생략..
```

- **`AiChatService`**

```java
package com.example.LunchGo.ai.service;

import dev.langchain4j.model.chat.ChatLanguageModel;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class AiChatService {

    private final ChatLanguageModel chatLanguageModel;

    public String chat(String prompt) {
        if (prompt == null || prompt.isBlank()) {
            return "";
        }
        return chatLanguageModel.generate(prompt);
    }
}

```

- ***설명***
    
    **`ChatLanguageModel.generate(prompt)`** 로 AI 요약 호출결과 문자열을 그대로 반환
    
    → 비즈니스 로직은 서비스에 집중, AI 호출 책임만 분리하여 향후 모델 교체나 프롬포트 개선 시 service 영향 범위 최소화화
    

- **`OpenAiConfig`**

```java
package com.example.LunchGo.common.config;

import dev.langchain4j.model.chat.ChatLanguageModel;
import dev.langchain4j.model.googleai.GoogleAiGeminiChatModel;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.time.Duration;

@Configuration
public class OpenAiConfig {

    @Bean
    public ChatLanguageModel chatLanguageModel(
            @Value("${gemini.api-key}") String apiKey,
            @Value("${gemini.model}") String model
    ) {
        return GoogleAiGeminiChatModel.builder()
                .apiKey(apiKey)
                .modelName(model)
                .build();
    }
    //이후 서비스에서 ChatLanguageModel을 주입받아 사용할 수 있음
}
```

- ***설명***
    
    실제 구현을 gemini 기반으로 함 → 추후 OpenAI/Anthropic 등으로 전환 시 파일에서 교체 가능능
    

1. PDF 파일 다운로드 응답 반환
- **`BusinessRestaurantController`**

```java
@PreAuthorize("hasAuthority('ROLE_OWNER')")
    @GetMapping("/restaurants/{id}/stats/weekly.pdf")
    public ResponseEntity<byte[]> downloadWeeklyStatsPdf(
            @PathVariable("id") Long id,
            @AuthenticationPrincipal CustomUserDetails userDetails
    ) {
        Optional<Long> restaurantId = businessRestaurantService.findRestaurantIdByOwnerId(userDetails.getId());
        if (restaurantId.isEmpty()) {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build(); //사용자 찾을 수 없음
        }
        if (!restaurantId.get().equals(id)) {
            return ResponseEntity.status(HttpStatus.FORBIDDEN).build(); //접근 금지
        }

        byte[] pdf = restaurantStatsService.generateWeeklyStatsPdf(id);
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_PDF);
        headers.setContentDispositionFormData("attachment", "weekly-stats-" + id + ".pdf");
        headers.setContentLength(pdf.length);
        return new ResponseEntity<>(pdf, headers, HttpStatus.OK);
    }
```

### 4-2. API 엔드 포인트

`GET /api/business/restaurants/{id}/stats/weekly.pdf`

- 권한 및 검증: **`ROLE_OWNER`** 권한 필요 및 로그인 사용자와 식당 소유자 일치 확인
- 응답 헤더

<aside>

Content-Type: application/pdf

Content-Disposition: attachment; filename=weekly-stats-{id}.pdf

Content-Length: {pdfBytes}

</aside>

- 예외 처리

<aside>

로그인 정보 없음 → **401**

식당 없음 → **404**

본인 소유 식당이 아님 → **403**

쿼터 초과 → **429**

AI 모델 없음 → **502**

타임아웃 → **504**

기타 AI 오류 → **502**

PDF 생성 오류 → **500**

</aside>

### 4-3. 프론트엔드 호출

**`BusinessReservationsPage.vue`**

<aside>

GET /api/business/restaurants/{id}/stats/weekly.pdf

responseType: 'blob'

</aside>