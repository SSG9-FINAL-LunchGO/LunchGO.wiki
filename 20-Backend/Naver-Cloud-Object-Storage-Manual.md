[Notion 링크](https://www.notion.so/Naver-Cloud-Object-Storage-LunchGO-2d2a84820e13807383dff352fbbdd414)

**기술 스택 : Spring Boot + AWS SDK v2 + NCP Object Storage**

> 💡 요약
> 
> - 공개: reviews, cafeteria → Public URL 사용
> - 비공개: receipts → 조회 시 Presigned URL 변환
> - DB에는 영수증 키만 저장

---

## ✅ 기본 정보

- 버킷: lunchgo-storage
- 엔드포인트: [https://kr.object.ncloudstorage.com](https://kr.object.ncloudstorage.com/)
- 리전: kr-standard

---

## 🔧 서버 설정

> ⚠️ 환경 변수 설정 (필수)
application-secret.properties에 접근키/시크릿키 저장
> 

```sql
ncp.object-storage.access-key=ncp_iam_BPASKR1F5ZrOERs70QZJ
ncp.object-storage.secret-key=ncp_iam_BPKSKR7OdVHne0riwbJb44jVe2ICVc6xST
```

> ⚙️ application.properties (기본값)
> 

```sql
ncp.object-storage.endpoint=https://kr.object.ncloudstorage.com
ncp.object-storage.region=kr-standard
ncp.object-storage.bucket=lunchgo-storage
ncp.object-storage.public-read=true
ncp.object-storage.max-size-bytes=10485760
ncp.object-storage.allowed-content-types=image/jpeg,image/png,image/webp
```

---

## 📂 저장 경로 규칙

> 아래와 같이 저장이 되어야할 이미지 파일의 경로 규칙 및 디렉토리만 생성해논다. 년도, 월 디렉토리는 생성 필요 없음 → 서비스 레이어에서 해줌
> 
- 리뷰 이미지: reviews/{yyyy}/{mm}/{uuid}.ext
- 영수증 이미지: receipts/{yyyy}/{mm}/{uuid}.ext
- 구내식당 메뉴: cafeteria/{yyyy}/{mm}/{dd}/{uuid}.ext

---

## ✅ 업로드 정책

> 허용할 파일 타입을 지정하고, 용량을 지정한다. 파일을 공개로 업로드 할지, 중요한 데이터라서 비공개로 업로드할지 정해야 한다.
> 
- 허용 타입: image/jpeg, image/png, image/webp
- 최대 용량: 10MB
- 공개 업로드: reviews, cafeteria
- 비공개 업로드: receipts

---

## 🔗 API 목록

> ✅ 업로드 (서버 직접 업로드)
POST /api/v1/images/upload/{domain}
> 
- domain: reviews | receipts | cafeteria
- 요청: multipart/form-data with file

예시 응답:

```java
{
"fileUrl": "https://kr.object.ncloudstorage.com/lunchgo-storage/reviews/2025/03/uuid.jpg",
"key": "reviews/2025/03/uuid.jpg",
"contentType": "image/jpeg",
"size": 123456
}
```

포스트맨 테스트 결과

![ncloud1.png](https://raw.githubusercontent.com/wiki/SSG9-FINAL-LunchGO/LunchGO/images/ncloud1.png)

> ✅ 영수증 OCR + 저장
POST /api/ocr/receipt?reservationId={id}
> 
- OCR → object storage에 업로드 → DB 저장 → receiptId 반환
- DB에는 키만 저장

![ncloud2.png](https://raw.githubusercontent.com/wiki/SSG9-FINAL-LunchGO/LunchGO/images/ncloud2.png)

![ncloud3.png](https://raw.githubusercontent.com/wiki/SSG9-FINAL-LunchGO/LunchGO/images/ncloud3.png)

> ✅ 영수증 Presigned URL
GET /api/v1/images/presign?key=receipts/...&expiresSeconds=300
> 

![ncloud4.png](https://raw.githubusercontent.com/wiki/SSG9-FINAL-LunchGO/LunchGO/images/ncloud4.png)

---

## ✅ 조회 흐름 (영수증)

- 리뷰 상세 조회 시 VisitInfo.receiptImageUrl이 Presigned URL로 내려옴
- 프론트는 해당 URL로 이미지 표시

---

## 🧹 실패 시 정리 정책

- 영수증 업로드 이후 DB 저장 실패 시 객체 즉시 삭제

---

# 상세 구현 코드

## image 폴더

### `config/ObjectStorageConfig.java`

**AWS SDK for Java v2**(software.amazon.awssdk)를 사용하여 Naver Cloud Platform(NCP)의 Object Storage(S3 호환)에 접속하기 위한 **Spring Boot 설정 클래스**

```java
@Configuration
@EnableConfigurationProperties(ObjectStorageProperties.class)
public class ObjectStorageConfig {

    @Bean
    public S3Client s3Client(ObjectStorageProperties properties) {
        return S3Client.builder()
            .endpointOverride(URI.create(properties.getEndpoint()))
            .region(Region.of(properties.getRegion()))
            .serviceConfiguration(S3Configuration.builder().pathStyleAccessEnabled(true).build())
            .credentialsProvider(StaticCredentialsProvider.create(
                AwsBasicCredentials.create(properties.getAccessKey(), properties.getSecretKey())
            ))
            .build();
    }

    @Bean
    public S3Presigner s3Presigner(ObjectStorageProperties properties) {
        return S3Presigner.builder()
            .endpointOverride(URI.create(properties.getEndpoint()))
            .region(Region.of(properties.getRegion()))
            .credentialsProvider(StaticCredentialsProvider.create(
                AwsBasicCredentials.create(properties.getAccessKey(), properties.getSecretKey())
            ))
            .build();
    }
}

```

A. @EnableConfigurationProperties(ObjectStorageProperties.class)

- application.properties (또는 yml)에 있는 설정값들을 자바 객체(ObjectStorageProperties)로 맵핑해서 가져옵니다.

B. s3Client Bean (파일 업로드/삭제용)

```java
@Bean
public S3Client s3Client(ObjectStorageProperties properties) {
    return S3Client.builder()
        .endpointOverride(URI.create(properties.getEndpoint())) // (1)
        .region(Region.of(properties.getRegion()))            // (2)
        .serviceConfiguration(S3Configuration.builder()
            .pathStyleAccessEnabled(true).build())            // (3)
        .credentialsProvider(...)                             // (4)
        .build();
}
```

1. **endpointOverride**: AWS S3가 아닌 **NCP Object Storage**를 사용하므로, 엔드포인트(https://kr.object.ncloudstorage.com)를 강제로 덮어씌웁니다. 이 설정이 없으면 코드는 자꾸 aws.amazon.com으로 접속을 시도하다가 에러가 납니다.
2. **region**: kr-standard 리전을 설정합니다.
3. **pathStyleAccessEnabled(true)**: **★매우 중요★**
    - **Virtual Hosted Style (AWS 기본):** https://bucket-name.endpoint.com/key
    - **Path Style (NCP 권장):** https://endpoint.com/bucket-name/key
    - NCP를 포함한 많은 S3 호환 스토리지들은 **Path Style**을 명시적으로 켜줘야 호환성 문제가 생기지 않습니다.
4. **credentialsProvider**: Access Key와 Secret Key를 주입합니다.

C. s3Presigner Bean (임시 URL 발급용)

```java
@Bean
public S3Presigner s3Presigner(ObjectStorageProperties properties) {
    // ... 설정 내용은 S3Client와 거의 동일 ...
}
```

- **역할:** **영수증 이미지 조회용 보안 URL(Presigned URL)**을 생성하는 전용 객체입니다.
- S3Client와 별도로 Bean을 등록한 것은 좋은 설계입니다. (역할 분리)
- **Presigned URL 이란?**
    
    AWS S3 같은 저장소에서 특정 객체에 대해 제한된 시간 동안만 접근할 수 있도록 미리 서명된 URL을 말합니다. 즉, 권한이 없는 사용자도 이 URL을 받으면 정해진 시간 동안 업로드나 다운로드를 직접 수행할 수 있습니다
    
    **특징**:
    
    - **유효 기간**이 설정되어 있음 (예: 5분, 1시간 등).
    - **업로드/다운로드 권한**을 포함할 수 있음.
    - URL 자체에 **서명(Signature)** 이 포함되어 있어 인증 대체 역할을 함.
    
    **비유**: 수표처럼 "미리 서명된 권한 증서"를 전달하는 것과 유사
    
    ⚙️ 동작 방식
    
    1. **클라이언트 → 서버**: 파일 업로드/다운로드 요청.
    2. **서버 → S3**: 서버가 AWS SDK를 통해 프리사인드 URL 생성.
    3. **서버 → 클라이언트**: 생성된 URL을 클라이언트에 전달.
    4. **클라이언트 → S3**: 클라이언트가 URL을 사용해 직접 S3에 업로드/다운로드 수행
    
    ✅ 장점
    
    - **서버 부하 감소**: 대용량 파일을 서버를 거치지 않고 직접 S3에 전송 가능.
    - **보안성**: URL은 제한된 시간 동안만 유효, 권한도 제한적.
    - **유연성**: Content-Type, 파일 크기 제한 등 메타데이터를 포함할 수 있음
    
    ⚠️ 주의할 점
    
    - **유효 기간 관리**: 너무 길게 설정하면 보안 위험, 너무 짧으면 사용성 저하.
    - **권한 범위 제한**: 업로드만 허용할지, 다운로드도 허용할지 명확히 설정해야 함.
    - **객체 덮어쓰기 위험**: 같은 키(Key)에 업로드하면 기존 파일이 덮어씌워짐.
    
    📊 비교: 일반 업로드 vs 프리사인드 URL
    
    | 방식 | 특징 | 장점 | 단점 |
    | --- | --- | --- | --- |
    | **일반 업로드 (서버 경유)** | 브라우저 → 서버 → S3 | 서버에서 파일 검증, 후처리 가능 | 서버 리소스 소모, 대용량 업로드 시 병목 발생 |
    | **프리사인드 URL** | 브라우저 → S3 직접 업로드 | 서버 부하 없음, 빠른 전송 | 서버에서 파일 검증 어려움, URL 관리 필요 |

### `controller/ImageUploadController.java`

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/v1/images")
public class ImageUploadController {

    private final ObjectStorageService objectStorageService;

    @PostMapping("/upload/{domain}")
    public ResponseEntity<ImageUploadResponse> upload(
        @PathVariable String domain,
        @RequestParam("file") MultipartFile file
    ) {
        ImageUploadResponse response = objectStorageService.upload(domain, file);
        return ResponseEntity.ok(response);
    }

    @GetMapping("/presign")
    public ResponseEntity<PresignedUrlResponse> presign(
        @RequestParam("key") String key,
        @RequestParam(value = "expiresSeconds", defaultValue = "300") long expiresSeconds
    ) {
        if (!key.startsWith("receipts/")) {
            return ResponseEntity.badRequest().build();
        }
        long safeSeconds = Math.min(Math.max(expiresSeconds, 60), 900);
        String url = objectStorageService.createPresignedUrl(key, Duration.ofSeconds(safeSeconds));
        return ResponseEntity.ok(new PresignedUrlResponse(url));
    }
}
```

- **{domain} PathVariable:** "reviews", "receipts", "cafeteria" 등을 동적으로 받아 처리
- **key.startsWith("receipts/"):** **핵심 보안 로직**입니다.
    - 아무리 인증된 사용자라도, 이 API를 통해 '리뷰 이미지'나 다른 시스템 파일의 프리사인드 URL을 만들 필요는 없습니다. (리뷰는 이미 공개)
    - 오직 **'영수증' 폴더에 대해서만 서명된 URL을 발급**하겠다는 의도가 명확합니다.
- **safeSeconds 로직:**
    - 사용자가 expiresSeconds에 1초를 넣거나 999999초를 넣는 것을 방지합니다.
    - *최소 60초 ~ 최대 15분(900초)**으로 강제하는 로직은 아주 훌륭한 방어 코드입니다.

### 추가 예정 : 인증/인가 적용 (@PreAuthorize)

현재 코드에는 보안 어노테이션이 없습니다. **영수증 조회 권한**은 매우 중요합니다.

아무나 /presign API를 호출해서 남의 영수증 URL을 따낼 수 없도록 막아야 합니다.

- **방법:** Spring Security가 적용되어 있다면, 로그인한 사용자만 접근 가능하게 하거나, 더 나아가 **"해당 영수증의 주인(User) 혹은 관리자(Admin)"** 인지 확인하는 로직이 서비스 단에 있어야 합니다.
    - *컨트롤러 레벨:* @PreAuthorize("isAuthenticated()") (최소한 로그인 필요)
    - *서비스 레벨:* 요청한 key가 실제 DB 상에서 요청자가 볼 수 있는 파일인지 검증 필요. (단, 현재 컨트롤러 구조상 key만 받으므로 완벽한 검증은 어렵고, 최소한 로그인은 필수입니다.)

### `service/ObjectStorageService.java`

### 1. 핵심 로직: 도메인별 보안 분리 전략 (upload 메서드)

domain 파라미터 하나로 **저장 경로, ACL 권한, 반환 값**까지 분기 처리

```java
// ACL(접근 권한) 설정 로직
if (isPublicDomain(domain) && properties.isPublicRead()) {
    requestBuilder.acl(ObjectCannedACL.PUBLIC_READ);
}

// ... 업로드 수행 ...

// 반환 URL 설정 로직
String fileUrl = null;
if (isPublicDomain(domain)) {
    fileUrl = buildPublicUrl(key);
}
// -> 영수증(receipts)일 경우 fileUrl은 null로 반환됨 (의도된 설계)
return new ImageUploadResponse(fileUrl, key, contentType, file.getSize());
```

- **`isPublicDomain`:** "reviews", "cafeteria"만 true를 반환합니다.
- **영수증(receipts)의 흐름:**
    - `isPublicDomain`이 `false`이므로 PUBLIC_READ 권한이 부여되지 않습니다. (기본값 Private 적용)
    - fileUrl도 null로 리턴됩니다.
    - **결과:** 프론트엔드는 key값만 받게 되며, 이를 이용해 나중에 createPresignedUrl을 호출해야만 이미지를 볼 수 있습니다. **(보안 요구사항 충족)**

---

### 2. 체계적인 키(Key) 생성 전략 (buildKey)

**날짜 기반 폴더링 + UUID** 

```java
return switch (domain.toLowerCase(Locale.ROOT)) {
    case "reviews" -> String.format("reviews/%s/%s/%s.%s", year, month, uuid, extension);
    case "receipts" -> String.format("receipts/%s/%s/%s.%s", year, month, uuid, extension);
    case "cafeteria" -> String.format("cafeteria/%s/%s/%s/%s.%s", year, month, day, uuid, extension); // 구내식당은 '일' 단위까지
    default -> throw new IllegalArgumentException("unsupported domain: " + domain);
};
```

- **성능 최적화:** 한 폴더에 파일이 몰리는 것을 방지하기 위해 yyyy/MM 구조를 채택
- **구내식당 특화:** 매일 메뉴가 바뀌는 구내식당(cafeteria)은 day까지 폴더를 나눔
- **확장성:** Java 14+의 Switch Expression을 사용하여 가독성 높임

---

### 3. 견고한 유효성 검사 (validateFile)

MultipartFile을 다룰 때 필수적인 방어 로직들이 잘 갖춰져 있습니다.

```java
// 1. 용량 제한 확인
if (maxSize > 0 && file.getSize() > maxSize) { ... }

// 2. 허용된 확장자(MIME type) 확인
boolean allowed = allowedTypes.stream().anyMatch(...);
```

- 설정 파일(properties)에서 값을 가져와 검사하므로, 나중에 정책이 바뀌어도 코드 수정 없이 설정만 바꾸면 됩니다.
- ResponseStatusException(HttpStatus.BAD_REQUEST, ...)를 사용하여 컨트롤러가 별도 예외 처리를 하지 않아도 적절한 HTTP 400 응답이 나가도록 설계되었습니다.

---

### 4. 확장자 추출 로직 (resolveExtension)

단순히 파일명만 믿지 않고 Content-Type을 기반으로 확장자를 추론하는 백업 로직이 들어있어 안정적입니다.

- 사용자가 image 라고만 파일명을 올려도, 헤더가 image/png라면 .png로 저장됩니다.
- Locale.ROOT를 사용하여 대소문자 이슈(PNG vs png)를 방지한 점도 디테일합니다.

---

### 5. 유틸리티 기능 (normalizeKey)

```java
public String normalizeKey(String storedValue) {
    // DB에 실수로 "https://endpoint/bucket/key" 풀 경로가 저장되어 있어도
    // "key" 부분만 깔끔하게 발라내는 로직
}
```

- 나중에 DB 마이그레이션이나 데이터 정합성을 맞출 때 아주 유용한 헬퍼 메서드입니다. 삭제(deleteObject)나 프리사인드 URL 발급 시에는 반드시 key만 필요하기 때문입니다.

전체 코드

---

```java
@Service
@RequiredArgsConstructor
public class ObjectStorageService {

    private static final DateTimeFormatter YEAR_FORMAT = DateTimeFormatter.ofPattern("yyyy");
    private static final DateTimeFormatter MONTH_FORMAT = DateTimeFormatter.ofPattern("MM");
    private static final DateTimeFormatter DAY_FORMAT = DateTimeFormatter.ofPattern("dd");

    private final S3Client s3Client;
    private final S3Presigner s3Presigner;
    private final ObjectStorageProperties properties;

    public ImageUploadResponse upload(String domain, MultipartFile file) {
        validateUpload(file);

        String contentType = resolveContentType(file);
        String extension = resolveExtension(file, contentType);
        String key = buildKey(domain, extension);

        PutObjectRequest.Builder requestBuilder = PutObjectRequest.builder()
            .bucket(properties.getBucket())
            .key(key)
            .contentType(contentType);

        if (isPublicDomain(domain) && properties.isPublicRead()) {
            requestBuilder.acl(ObjectCannedACL.PUBLIC_READ);
        }

        try {
            s3Client.putObject(
                requestBuilder.build(),
                RequestBody.fromInputStream(file.getInputStream(), file.getSize())
            );
        } catch (IOException e) {
            throw new IllegalStateException("failed to upload file", e);
        }

        String fileUrl = null;
        if (isPublicDomain(domain)) {
            fileUrl = buildPublicUrl(key);
        }
        return new ImageUploadResponse(fileUrl, key, contentType, file.getSize());
    }

    public void validateUpload(MultipartFile file) {
        if (file == null || file.isEmpty()) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "file is required");
        }
        String contentType = resolveContentType(file);
        validateFile(file, contentType);
    }

    public String createPresignedUrl(String key, Duration duration) {
        GetObjectRequest getObjectRequest = GetObjectRequest.builder()
            .bucket(properties.getBucket())
            .key(key)
            .build();

        GetObjectPresignRequest presignRequest = GetObjectPresignRequest.builder()
            .signatureDuration(duration)
            .getObjectRequest(getObjectRequest)
            .build();

        PresignedGetObjectRequest presignedRequest = s3Presigner.presignGetObject(presignRequest);
        return presignedRequest.url().toString();
    }

    public void deleteObject(String key) {
        if (key == null || key.isBlank()) {
            return;
        }
        s3Client.deleteObject(DeleteObjectRequest.builder()
            .bucket(properties.getBucket())
            .key(key)
            .build());
    }

    private String buildKey(String domain, String extension) {
        LocalDate today = LocalDate.now();
        String year = YEAR_FORMAT.format(today);
        String month = MONTH_FORMAT.format(today);
        String day = DAY_FORMAT.format(today);
        String uuid = UUID.randomUUID().toString();

        return switch (domain.toLowerCase(Locale.ROOT)) {
            case "reviews" -> String.format("reviews/%s/%s/%s.%s", year, month, uuid, extension);
            case "receipts" -> String.format("receipts/%s/%s/%s.%s", year, month, uuid, extension);
            case "cafeteria" -> String.format("cafeteria/%s/%s/%s/%s.%s", year, month, day, uuid, extension);
            default -> throw new IllegalArgumentException("unsupported domain: " + domain);
        };
    }

    private boolean isPublicDomain(String domain) {
        String normalized = domain.toLowerCase(Locale.ROOT);
        return "reviews".equals(normalized) || "cafeteria".equals(normalized);
    }

    private String buildPublicUrl(String key) {
        return properties.getEndpoint() + "/" + properties.getBucket() + "/" + key;
    }

    private String resolveExtension(MultipartFile file, String contentType) {
        String original = file.getOriginalFilename();
        if (original != null) {
            int idx = original.lastIndexOf('.');
            if (idx > -1 && idx + 1 < original.length()) {
                return original.substring(idx + 1).toLowerCase(Locale.ROOT);
            }
        }

        if (MediaType.IMAGE_JPEG_VALUE.equals(contentType)) {
            return "jpg";
        }
        if (MediaType.IMAGE_PNG_VALUE.equals(contentType)) {
            return "png";
        }
        if (MediaType.IMAGE_GIF_VALUE.equals(contentType)) {
            return "gif";
        }
        if ("image/webp".equals(contentType)) {
            return "webp";
        }

        return "bin";
    }

    private String resolveContentType(MultipartFile file) {
        String contentType = file.getContentType();
        if (contentType == null || contentType.isBlank()) {
            return MediaType.APPLICATION_OCTET_STREAM_VALUE;
        }
        return contentType;
    }

    private void validateFile(MultipartFile file, String contentType) {
        long maxSize = properties.getMaxSizeBytes();
        if (maxSize > 0 && file.getSize() > maxSize) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "file exceeds max size");
        }

        List<String> allowedTypes = properties.getAllowedContentTypes();
        if (allowedTypes != null && !allowedTypes.isEmpty()) {
            boolean allowed = allowedTypes.stream()
                .anyMatch(type -> type.equalsIgnoreCase(contentType));
            if (!allowed) {
                throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "unsupported content type");
            }
        }
    }

    public String normalizeKey(String storedValue) {
        if (storedValue == null || storedValue.isBlank()) {
            return null;
        }
        String prefix = properties.getEndpoint() + "/" + properties.getBucket() + "/";
        if (storedValue.startsWith(prefix)) {
            return storedValue.substring(prefix.length());
        }
        return storedValue;
    }
}

```

## 영수증 OCR + 업로드 + DB 저장

```java
@PostMapping("/receipt")
public ResponseEntity<?> uploadReceipt(
@RequestParam("file") MultipartFile file,
@RequestParam("reservationId") Long reservationId
) {
objectStorageService.validateUpload(file);
  ReceiptDTO result = ocrService.recognizeReceipt(file);
  if (result == null) {
      return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).build();
  }

  ImageUploadResponse uploadResponse = objectStorageService.upload("receipts", file);
  String receiptKey = uploadResponse.getKey();

  try {
      Receipt receipt = receiptService.createReceipt(reservationId, receiptKey, result);
      result.setReceiptId(receipt.getReceiptId());
      result.setReceiptImageKey(receiptKey);
  } catch (RuntimeException ex) {
      objectStorageService.deleteObject(receiptKey);
      throw ex;
  }

  return ResponseEntity.ok(result);
  }

```

## 리뷰 상세 조회에서 Presigned 변환

```java
private void applyReceiptImagePresign(VisitInfo visitInfo) {
String storedValue = visitInfo.getReceiptImageUrl();
if (storedValue == null || storedValue.isBlank()) return;
  String key = objectStorageService.normalizeKey(storedValue);
  if (key == null || !key.startsWith("receipts/")) return;

  String presigned = objectStorageService.createPresignedUrl(key, Duration.ofMinutes(5));
  visitInfo.setReceiptImageUrl(presigned);
 }

```
