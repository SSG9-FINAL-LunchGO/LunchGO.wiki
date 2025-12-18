# 사업자등록번호 권위확인 API 이용방법

### 0. 사전 `SecretKey` 발급하기

[multi_swagger_guide.pdf](attachment:85fffb75-b757-4249-9f6e-d89d20fa37c7:multi_swagger_guide.pdf)

1. https://www.data.go.kr/data/15081808/openapi.do 접속
2. 사전 **회원가입 필수** 및 **본인인증**
3. 이후 **활용신청** 누른 뒤 **웹 개발** 선택하고 사유 적은 뒤 신청하면 됨

### **1. **데이터 준비 및 유효성 검사 필수\*\*

- 필수 입력 값: **사업자명(`p_nm`), 개업일자(`start_at`), 사업자등록번호(`b_no`)**
- 데이터 정제: **개업일자**와 **사업자등록번호** 모두 하이픈(-)을 제거하기

```jsx
const cleanBusinessNum = businessNum.value.replace(/[^0-9]/g, "");
const cleanStartDt = startAt.value.replace(/[^0-9]/g, "");
const cleanName = name.value;
```

### 2. API 요청

- **API 주소**: **https://api.odcloud.kr/api/nts-businessman/v1/validate**
- **인증 키**: servicekey ⇒ URL 파라미터로 함께 전달하는 방식 채택
- **요청 방식**: POST
- **요청 데이터 (Payload)**: `businesses`라는 배열 안에 객체를 담아 보내기
  - `b_no`: 사업자등록번호
  - `start_dt`: 개업일자 (YYYYMMDD)
  - `p_nm`: 대표자 성명

```jsx
//api 연동
  const SERVICE_KEY =
    '71e991b467c362f2d2661868fbc38193524993405b29e8b95253665610407c50';

  try {
    const response = await axios.post(
      `https://api.odcloud.kr/api/nts-businessman/v1/validate?serviceKey=${SERVICE_KEY}`,
      {
        businesses: [
          {
            b_no: cleanBusinessNum,
            start_dt: cleanStartDt,
            p_nm: cleanName,
          },
        ],
      },
      {
        headers: {
          'Content-Type': 'application/json',
          Accept: 'application/json',
        },
      }
    );
```

### 3. 응답 처리 및 상태 검증

**API 응답 데이터(data.data[0])**

- **`valid`**: 입력한 정보(번호, 날짜, 이름)가 국세청 정보와 일치하는지 여부 (`01`: 일치, `02`: 불일치)
- **`status.b_stt_cd`**: 사업자의 현재 상태 (`01`: 계속사업자, `02`: 휴업, `03`: 폐업)

**코드의 로직 흐름**

**A. 정보 일치 여부 확인 (`valid`)**

- **`valid === '02'` (불일치):**
  - 대표자명, 개업일자, 사업자등록번호 중 하나라도 틀린 경우
  - `businessNumMsg`에 에러 메시지를 표시하고 함수를 종료(`return`)합니다.
- **`valid === '01'` (일치):**
  - 정보가 일치하면 사업자 상태(`status`)를 추가로 확인

**B. 사업자 상태 확인 (`b_stt_cd`)**

정보가 일치할 때(`valid === '01'`) 사업자 상태에 따라 분기

- **`01` (계속사업자):**
  - 정상 영업 중인 상태
  - **메시지**: "사업자 정보가 확인되었습니다."
  - 함수가 종료되지 않고 다음 단계로 진행
- **`02` (휴업자):**
  - 휴업 중인 사업자
  - **메시지**: "휴업 상태인 사업자입니다."
  - 현재 코드는 휴업자도 다음 단계로 진행
- **`03` (폐업자):**
  - 폐업한 사업자
  - **메시지**: "폐업한 사업자입니다."
  - **실패 처리:** `isBusinessNumAppropriate`를 `false`로 설정하고 함수를 종료(`return`)하여 가입을 차단합니다.

```jsx
const data = response.data;

    if (data.data && data.data.length > 0) {
      const result = data.data[0]; //어짜피 정보 1개

      // valid: '01'(일치), '02'(불일치)
      if (result.valid === '01') {
        // 일치하더라도 폐업자일 수 있으므로 상태코드(b_stt_cd)도 확인 권장
        // status가 없을 수도 있으니 안전하게 접근
        const status = result.status?.b_stt_cd || '';

        if (status === '01') {
          // 01: 계속사업자
          businessNumMsg.value = '사업자 정보가 확인되었습니다.';
        } else if (status === '02') {
          businessNumMsg.value = '휴업 상태인 사업자입니다.';
        } else if (status === '03') {
          businessNumMsg.value = '폐업한 사업자입니다.';
          isBusinessNumAppropriate.value = false;
          return;
        } else {
          // 상태 정보가 없지만 valid가 01인 경우 (드물지만 통과 처리 or 경고)
          businessNumMsg.value = '사업자 정보가 없습니다.';
          isBusinessNumAppropriate.value = false;
          return;
        }
      } else {
        // valid: '02' 인 경우 (정보 불일치)
        businessNumMsg.value =
          '사업자 정보가 국세청 등록 정보와 일치하지 않습니다.\n대표자명, 개업일자, 사업자번호를 다시 확인해주세요.';
        isBusinessNumAppropriate.value = false;
        return;
      }
    } else {
      return alert('검증 오류가 발생했습니다.');
    }
  } catch (e) {
    console.error('API Error: ', e);
  }
```

⇒ 더 자세한 정보는 위의 링크를 통해 확인 부탁드립니다!
