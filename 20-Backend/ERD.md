### 💾 데이터베이스 설계 (ERD) 문서

이 문서는 프로젝트의 데이터베이스 구조, 각 테이블의 역할 및 테이블 간의 관계를 설명합니다.

---

### 📈 ERD (Entity-Relationship Diagram)

아래 다이어그램은 전체 데이터베이스의 관계를 시각적으로 표현한 것입니다. 주요 도메인(사용자, 식당, 예약, 리뷰, 결제/정산)을 중심으로 테이블들이 어떻게 연결되어 있는지 확인할 수 있습니다.

```mermaid
erDiagram
    Users ||--o{ Bookmarks : "즐겨찾기"
    Users ||--o{ Reviews : "리뷰 작성"
    Users ||--o{ Restaurant_user_stats : "식당별 통계"
    Users ||--o{ Cafeteria_menus : "구내식당 메뉴 등록"
    Users ||--o{ Speciality_mappings : "전문분야 선택"
    Users {
        bigint user_id PK
        varchar email
        varchar name
        varchar nickname
        varchar phone
        varchar status
    }

    Owners ||--o{ Restaurants : "소유"
    Owners ||--o{ Staffs : "직원 관리"
    Owners {
        bigint owner_id PK
        varchar login_id
        varchar business_num
        varchar name
        varchar phone
    }

    Restaurants ||--o{ Menus : "메뉴 보유"
    Restaurants ||--o{ Restaurant_Images : "사진 보유"
    Restaurants ||--o{ Bookmarks : "즐겨찾기 대상"
    Restaurants ||--o{ Reviews : "리뷰 대상"
    Restaurants ||--o{ reservations : "예약 대상"
    Restaurants ||--o{ Regular_Holidays : "정기 휴무일"
    Restaurants ||--o{ Temporary_Holidays : "임시 휴무일"
    Restaurants ||--o{ restaurant_timeslot_capacities : "시간대별 예약 정원"
    Restaurants ||--o{ Restaurant_Tag_Mappings : "검색 태그"
    Restaurants ||--o{ Daily_restaurant_stats : "일일 통계"
    Restaurants ||--o{ Weekly_restaurant_stats : "주간 통계"
    Restaurants ||--o{ Daily_restaurant_finance : "일일 정산"
    Restaurants ||--o{ Settlements : "정산 내역"
    Restaurants ||--o{ Invoices : "청구서"
    Restaurants {
        bigint restaurant_id PK
        bigint owner_id FK
        varchar name
        varchar phone
        varchar road_address
        varchar status
    }

    reservations ||--o{ reservation_menu_items : "예약 메뉴"
    reservations ||--o{ payments : "결제"
    reservations ||--o{ Receipts : "영수증"
    reservations {
        bigint reservation_id PK
        bigint restaurant_id FK
        varchar status
        date reserved_date
        time reserved_time
        int party_size
    }

    Reviews ||--o{ Review_images : "리뷰 사진"
    Reviews ||--o{ Comments : "댓글"
    Reviews ||--o{ Review_tag_maps : "리뷰 태그"
    Reviews {
        bigint review_id PK
        bigint restaurant_id FK
        bigint user_id FK
        int rating
        text content
        varchar status
    }

    payments ||--o{ refunds : "환불"
    payments {
        bigint payment_id PK
        varchar reservation_id FK
        varchar type
        varchar status
        int amount
    }

    Invoices ||--o{ Invoice_payments : "청구서 결제"
    Invoices ||--o{ Invoice_snapshot : "청구서 스냅샷"
    Invoices {
        bigint invoice_id PK
        bigint restaurant_id FK
        varchar type
        varchar status
        int total_amount
    }

    Menus ||--o{ Menu_Images : "메뉴 사진"
    Menus ||--o{ Menu_Tag_Mappings : "메뉴 태그"
    Menus ||--o{ reservation_menu_items : "예약된 메뉴"

    Search_Tags ||--o{ Restaurant_Tag_Mappings : "식당 태그 매핑"
    Search_Tags ||--o{ Menu_Tag_Mappings : "메뉴 태그 매핑"
    Search_Tags ||--o{ weather_mappings : "날씨 태그 매핑"

    Review_tags ||--o{ Review_tag_maps : "리뷰 태그 매핑"

    Specialities ||--o{ Speciality_mappings : "사용자 전문분야 매핑"

    Receipts ||--o{ Receipt_items : "영수증 항목"
    Receipts }|--|| Reviews : "리뷰 작성 근거"
```

---

### 📚 테이블 상세 설명

#### 1. 사용자 도메인 (`Users`, `Owners`, `Staffs`, `Managers`)

사용자 관련 정보를 관리하며, 역할에 따라 일반 사용자, 점주, 직원, 관리자로 구분됩니다.

| 테이블명 | 설명 | 주요 컬럼 |
| :--- | :--- | :--- |
| **`Users`** | **일반 회원 정보** 테이블. 서비스의 핵심 주체. | `user_id`, `email`, `password`, `name`, `nickname`, `phone`, `status` |
| **`Owners`** | **점주 정보** 테이블. 식당을 소유하고 관리. | `owner_id`, `login_id`, `password`, `business_num`, `name`, `phone` |
| **`Staffs`** | 점주에 의해 고용된 **직원 정보** 테이블. | `staff_id`, `owner_id`, `email`, `password`, `name`, `role` |
| **`Managers`** | 서비스 운영을 위한 **관리자 정보** 테이블. | `manager_id`, `login_id`, `password`, `role` |

#### 2. 식당 도메인 (`Restaurants`, `Menus`, `*Holidays`, `*Images`, `*Tags`)

식당의 기본 정보, 메뉴, 운영 시간, 휴무일 등 식당과 관련된 모든 데이터를 관리합니다.

| 테이블명 | 설명 | 주요 컬럼 |
| :--- | :--- | :--- |
| **`Restaurants`** | **식당 기본 정보** 테이블. 식당 도메인의 중심. | `restaurant_id`, `owner_id`, `name`, `phone`, `road_address`, `status` |
| **`Menus`** | 식당에서 판매하는 **메뉴 정보**. | `menu_id`, `restaurant_id`, `name`, `category`, `price` |
| **`Restaurant_Images`** | 식당의 외관, 내부 등 **대표 이미지**. | `restaurant_image_id`, `restaurant_id`, `image_url` |
| **`Menu_Images`** | 개별 메뉴의 이미지. | `menu_image_id`, `menu_id`, `image_url` |
| **`Regular_Holidays`** | **정기 휴무일** 정보 (예: 매주 월요일). | `reg_holiday_id`, `restaurant_id`, `day_of_week` |
| **`Temporary_Holidays`** | 명절, 내부 수리 등 **임시 휴무일** 정보. | `temp_holiday_id`, `restaurant_id`, `start_date`, `end_date` |
| **`restaurant_timeslot_capacities`** | 시간대별 **예약 가능 인원** 설정. | `capacity_id`, `restaurant_id`, `slot_time`, `max_capacity` |
| **`Search_Tags`** | '분위기 좋은', '가성비' 등 **검색에 사용될 태그**. | `tag_id`, `content`, `category` |
| **`Restaurant_Tag_Mappings`** | **식당과 검색 태그를 연결**하는 매핑 테이블. | `restaurant_id`, `tag_id` |

#### 3. 예약 도메인 (`reservations`, `reservation_menu_items`)

사용자의 식당 예약 요청 및 관련 정보를 관리합니다.

| 테이블명 | 설명 | 주요 컬럼 |
| :--- | :--- | :--- |
| **`reservations`** | **예약 정보**의 핵심 테이블. | `reservation_id`, `restaurant_id`, `status`, `reserved_date`, `reserved_time`, `party_size` |
| **`reservation_menu_items`** | 예약 시 선주문한 **메뉴 항목**. | `reservation_menu_item_id`, `reservation_id`, `menu_id`, `quantity`, `total_price` |

#### 4. 리뷰 및 평가 도메인 (`Reviews`, `Review_images`, `Comments`, `Receipts`)

사용자가 식당 이용 후 작성하는 리뷰와 그에 따른 부가 정보를 관리합니다.

| 테이블명 | 설명 | 주요 컬럼 |
| :--- | :--- | :--- |
| **`Reviews`** | **사용자 리뷰** 정보. | `review_id`, `restaurant_id`, `user_id`, `rating`, `content`, `status` |
| **`Review_images`** | 리뷰에 첨부된 이미지. | `image_id`, `review_id`, `image_url` |
| **`Comments`** | 리뷰에 대해 점주나 관리자가 작성하는 **답글**. | `comment_id`, `review_id`, `content`, `writer_type` |
| **`Receipts`** | 리뷰 작성을 위해 인증된 **영수증 정보**. | `receipt_id`, `reservation_id`, `confirmed_amount`, `image_url` |
| **`Receipt_items`** | 영수증에 포함된 개별 구매 항목. | `receipt_item_id`, `receipt_id`, `menu_name`, `qty`, `total_price` |
| **`Review_tags`** | '맛', '서비스', '분위기' 등 **리뷰 전용 태그**. | `tag_id`, `name`, `category` |
| **`Review_tag_maps`** | **리뷰와 리뷰 태그를 연결**하는 매핑 테이블. | `review_id`, `tag_id` |

#### 5. 결제 및 정산 도메인 (`payments`, `refunds`, `Settlements`, `Invoices`)

예약금 결제, 환불, 점주에게 수익을 정산하는 등 모든 금융 관련 데이터를 관리합니다.

| 테이블명 | 설명 | 주요 컬럼 |
| :--- | :--- | :--- |
| **`payments`** | 예약금, 선결제 등 **결제 내역**. | `payment_id`, `reservation_id`, `status`, `method`, `amount` |
| **`refunds`** | **환불 처리 내역**. | `refund_id`, `payment_id`, `status`, `refundable_amount`, `penalty_amount` |
| **`Settlements`** | 플랫폼이 점주에게 수익금을 **정산한 내역**. | `stl_id`, `restaurant_id`, `payout_date`, `stl_amount`, `status` |
| **`Invoices`** | 구독료, 광고비 등 점주에게 발행되는 **청구서**. | `invoice_id`, `restaurant_id`, `status`, `total_amount`, `due_date` |
| **`Invoice_payments`** | 청구서에 대한 **결제 내역**. | `pay_id`, `invoice_id`, `amount`, `paid_at`, `method` |

#### 6. 통계 도메인 (`Daily*`, `Weekly*`)

서비스 운영 및 분석을 위한 다양한 통계 데이터를 집계합니다.

| 테이블명 | 설명 | 주요 컬럼 |
| :--- | :--- | :--- |
| **`Daily_restaurant_stats`** | **식당별 일일 통계** (조회수, 예약 시도 수 등). | `stat_date`, `restaurant_id`, `view_count`, `confirm_count` |
| **`Daily_global_finance`** | **서비스 전체의 일일 재무 현황**. | `stat_date`, `rev_total`, `payment_success_cnt` |
| **`Daily_restaurant_finance`** | **식당별 일일 정산 예정 금액** 요약. | `stat_date`, `restaurant_id`, `in_expected`, `out_expected`, `net_amount` |
| **`Restaurant_user_stats`** | **특정 사용자의 식당 방문 통계** (방문 횟수, 총 사용 금액 등). | `restaurant_id`, `user_id`, `visit_cnt`, `total_spend_amt` |

---

### 🔑 관계 (Foreign Key) 요약

- **`Users`**는 `Reviews`, `Bookmarks`, `reservations` 등 대부분의 활동에서 주체가 됩니다.
- **`Owners`**는 `Restaurants`를 소유하며, `Staffs`를 관리합니다.
- **`Restaurants`**는 `Menus`, `reservations`, `Reviews` 등 식당과 관련된 대부분의 정보의 중심이 됩니다.
- **`reservations`**는 `payments` (결제)와 `Receipts` (영수증)으로 이어지며, 예약 프로세스의 핵심적인 역할을 합니다.
- **`Reviews`**는 `Receipts`를 통해 실제 방문 여부를 증명할 수 있으며, `Comments` (답글)를 가질 수 있습니다.