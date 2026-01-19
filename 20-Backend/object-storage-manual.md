# Naver Object Storage 연동 매뉴얼 (LunchGO)

## 개요
- 스토리지: Naver Cloud Object Storage (S3 호환)
- 버킷: `lunchgo-storage`
- 엔드포인트: `https://kr.object.ncloudstorage.com`
- 리전: `kr-standard`
- 공개 도메인: `reviews`, `cafeteria`
- 비공개 도메인: `receipts`

## 저장 경로 규칙
- 리뷰 이미지: `reviews/{yyyy}/{mm}/{uuid}.ext`
- 영수증 이미지: `receipts/{yyyy}/{mm}/{uuid}.ext`
- 구내식당 메뉴: `cafeteria/{yyyy}/{mm}/{dd}/{uuid}.ext`

## 서버 설정
### 1) application-secret.properties
아래 키를 서버 환경에 저장합니다.
```
# Object Storage 인증 정보
ncp.object-storage.access-key=YOUR_ACCESS_KEY
ncp.object-storage.secret-key=YOUR_SECRET_KEY
```

### 2) application.properties (이미 반영됨)
```
ncp.object-storage.endpoint=https://kr.object.ncloudstorage.com
ncp.object-storage.region=kr-standard
ncp.object-storage.bucket=lunchgo-storage
ncp.object-storage.public-read=true
ncp.object-storage.max-size-bytes=10485760
ncp.object-storage.allowed-content-types=image/jpeg,image/png,image/webp
```

## 업로드 정책
- 허용 타입: `image/jpeg`, `image/png`, `image/webp`
- 최대 용량: 10MB
- 공개 업로드: `reviews`, `cafeteria`
- 비공개 업로드: `receipts` (DB에는 키만 저장)

## API 목록
### 1) 업로드 (서버 직접 업로드)
```
POST /api/v1/images/upload/{domain}
```
- `domain`: `reviews` | `receipts` | `cafeteria`
- 요청: `multipart/form-data` with `file`
- 응답 예시:
```
{
  "fileUrl": "https://kr.object.ncloudstorage.com/lunchgo-storage/reviews/2025/03/uuid.jpg",
  "key": "reviews/2025/03/uuid.jpg",
  "contentType": "image/jpeg",
  "size": 123456
}
```
- `receipts`의 경우 `fileUrl`은 `null`, `key`만 사용

### 2) 영수증 OCR + 저장
```
POST /api/ocr/receipt?reservationId={id}
```
- 요청: `multipart/form-data` with `file`
- 흐름:
  1) 파일 검증
  2) OCR 처리
  3) `receipts/...` 업로드
  4) `receipts.image_url`에 키 저장
  5) `receiptId` 반환

### 3) 영수증 Presigned URL
```
GET /api/v1/images/presign?key=receipts/...&expiresSeconds=300
```
- `receipts/...` 키만 허용
- 만료 기본 300초 (60~900초로 제한)
- 응답 예시:
```
{ "url": "https://kr.object.ncloudstorage.com/...&X-Amz-Signature=..." }
```

## 조회 흐름 (영수증)
- 리뷰 상세 조회 시 `VisitInfo.receiptImageUrl`에 **Presigned URL**이 내려옵니다.
- 프론트는 해당 URL로 이미지를 표시합니다.

## 실패 시 정리 정책
- 영수증 업로드 후 DB 저장 실패 시 업로드된 객체를 즉시 삭제합니다.

## 로컬 테스트 예시
```bash
# 리뷰 이미지 업로드
curl -X POST "http://localhost:8080/api/v1/images/upload/reviews" \
  -F "file=@/path/to/review.jpg"

# 영수증 OCR + 저장
curl -X POST "http://localhost:8080/api/ocr/receipt?reservationId=1" \
  -F "file=@/path/to/receipt.jpg"

# Presigned URL 생성
curl -X GET "http://localhost:8080/api/v1/images/presign?key=receipts/2025/03/uuid.jpg"
```

## 체크리스트
- [ ] `application-secret.properties`에 접근키/시크릿키 저장
- [ ] 버킷 권한 정책 확인 (리뷰/메뉴: public read, 영수증: private)
- [ ] 업로드 파일 타입/용량 제한 확인
- [ ] 리뷰 상세에서 영수증 이미지가 presigned URL로 내려오는지 확인
