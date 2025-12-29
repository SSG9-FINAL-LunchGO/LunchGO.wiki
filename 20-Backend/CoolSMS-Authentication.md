# 전화번호로 인증번호 보내기

### CoolSMS 사용

- API 연동이 쉬움
- 단, 15번까지 무료라 남발하면 결제됨
- 그냥 인증하는 본인이 결제하도록 하겠음..

### 0. CoolSMS 가입 및 API Key 발급받기

1. **가입 후 메시지 전송 tab바 클릭**

[https://coolsms.co.kr/](https://coolsms.co.kr/)

2.  **왼쪽 nav 바의 개발/연동 - [API Key 관리] 선택**

![coolsms5.png](https://raw.githubusercontent.com/wiki/SSG9-FINAL-LunchGO/LunchGO/images/coolsms5.png)

3.  **API Key 발급받기**

![coolsms1.png](https://raw.githubusercontent.com/wiki/SSG9-FINAL-LunchGO/LunchGO/images/coolsms1.png)

- 해당 키는 일단 모든 IP 접속 허용해놨으니, 서버 올려서 테스트할 때 잘 작동할 것임

### 1. JAVA 환경 설정

**`build.gradle`**

```java
implementation 'net.nurigo:sdk:4.3.0'
```

**`application-secret.properties`**

```java
# coolSMS
coolsms.apiKey=NCSNWYCH4U5UKPPH
coolsms.secretkey=JLMEVZJC4SV940IBVPBQ1MD8O3ZUKIDH
coolsms.from=01042556115
```

- 이 때, 번호는 회원가입한 번호를 적어야만 함!!
- default로 쓰지 않을거면, 번호 등록 필수

### 2. dto

**`SmsDTO.java`**

```java
import lombok.Data;

@Data
public class SmsDTO {
    //발신 번호
    private String phone;
    //인증번호
    private String verifyCode;
}
```

### 3. service

**`SmsService.java`**

```java

import com.example.LunchGo.common.util.RedisUtil;
import jakarta.annotation.PostConstruct;
import lombok.RequiredArgsConstructor;
import net.nurigo.sdk.NurigoApp;
import net.nurigo.sdk.message.model.Message;
import net.nurigo.sdk.message.request.SingleMessageSendingRequest;
import net.nurigo.sdk.message.response.SingleMessageSentResponse;
import net.nurigo.sdk.message.service.DefaultMessageService;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.web.server.ResponseStatusException;

import java.util.Random;

@Service
@RequiredArgsConstructor
public class SmsServiceImpl implements SmsService {

    private final RedisUtil redisUtil;

    @Value("${coolsms.apiKey}")
    private String apiKey;

    @Value("${coolsms.secretkey}")
    private String apiSecret;

    @Value("${coolsms.from}") // 발신번호
    private String fromNumber;

    private DefaultMessageService messageService;

    @PostConstruct
    public void init() {
        this.messageService = NurigoApp.INSTANCE.initialize(apiKey, apiSecret, "https://api.coolsms.co.kr");
    }

    @Override
    public String createVerifyCode() {
        int leftLimit = 48; //'0'
        int rightLimit = 122; // 'z'
        int targetStringLength = 6;
        Random random = new Random();

        return random.ints(leftLimit, rightLimit+1)
                .filter(i-> (i <= 57 || i >= 65) && (i <= 90 || i>= 97))
                .limit(targetStringLength)
                .collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append)
                .toString();
    }

    @Override
    public void certificateSMS(String phone) {
        //랜덤 번호 생성
        String randomNum = createVerifyCode();

        //메시지 생성
        Message coolsms = new Message();
        coolsms.setFrom(fromNumber);
        coolsms.setTo(phone);
        coolsms.setText("[LunchGo] 인증번호 [" + randomNum + "]를 입력해 주세요."); //내용

        long expireTime = 1000*60*3L; //유효기간 설정 후 redis에 저장
        redisUtil.setDataExpire(phone, randomNum, expireTime);

        if(redisUtil.existData(phone)){
            redisUtil.deleteData(phone); //이미 존재하면 데이터 지우고 다시 보내기
        }

        try { //인증번호 전송
            SingleMessageSentResponse response = this.messageService.sendOne(new SingleMessageSendingRequest(coolsms));
        }catch(Exception e) {
            redisUtil.deleteData(phone);
            throw new ResponseStatusException(HttpStatus.INTERNAL_SERVER_ERROR, e.getMessage()); //메시지 전송 실패시 서버 문제
        }
    }

    //인증번호 검증
    @Override
    public Boolean verifySMSCode(String phone, String code) {
        String codeByPhone = redisUtil.getData(phone);

        if(codeByPhone == null) return false;
        return code.equals(codeByPhone);
    }
}

```

### 4. controller

**`SmsController.java`**

```java
package com.example.LunchGo.sms.controller;

import com.example.LunchGo.sms.dto.SmsDTO;
import com.example.LunchGo.sms.service.SmsService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api")
public class SmsController {
    private final SmsService smsService;

    @PostMapping("/sms/send")
    public ResponseEntity<?> sendSMS(@RequestBody SmsDTO smsDTO) {
        if(!StringUtils.hasLength(smsDTO.getPhone())) return new ResponseEntity<>(HttpStatus.BAD_REQUEST);

        smsService.certificateSMS(smsDTO.getPhone().replace("-", "")); //전화번호 양식 지우고 인증번호 발송
        //메시지 전송 실패시 500 에러 보냄
        return new ResponseEntity<>(HttpStatus.OK);
    }

    @PostMapping("/sms/verify")
    public ResponseEntity<Boolean> verifySMS(@RequestBody SmsDTO smsDTO) {
        if(!StringUtils.hasLength(smsDTO.getPhone()) || !StringUtils.hasLength(smsDTO.getVerifyCode())) return new ResponseEntity<>(HttpStatus.BAD_REQUEST);

        Boolean result = smsService.verifySMSCode(smsDTO.getPhone(), smsDTO.getVerifyCode());
        //인증코드 일치하면 true, 안맞으면 false
        return ResponseEntity.ok(result);
    }
}

```

### 5. Test

**마찬가지로 실행 전, Redis 서버를 켜줘야함!!!**

1. 인증번호 전송

![coolsms4.png](https://raw.githubusercontent.com/wiki/SSG9-FINAL-LunchGO/LunchGO/images/coolsms4.png)

2. 인증번호 확인

![coolsms3.png](https://raw.githubusercontent.com/wiki/SSG9-FINAL-LunchGO/LunchGO/images/coolsms3.png)

3.  인증번호 유효성 확인

![coolsms2.png](https://raw.githubusercontent.com/wiki/SSG9-FINAL-LunchGO/LunchGO/images/coolsms2.png)
