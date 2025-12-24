# 스프링 부트로 이메일 인증서비스 구현

### 구조도

![/images/image.png](../images/image.png)

### 0. 구글 SMTP 서비스 설정하기

1. **구글 서비스 로그인**
2. **Gmail에 들어가서 오른쪽 상단 톱니바퀴 클릭**
3. **빠른 설정 - [모든 설정보기]**

![/images/image%201.png](../images/image%201.png)

위 설정대로 체크하고 변경사항 저장 (저도 해보는데 IMAP를 사용할 수 있습니다 문구가 안뜨긴 하네요)

→ 안떠도 전송 잘됨 확인

1. **구글 계정 들어가기**

![/images/image%202.png](../images/image%202.png)

1. **계정 들어간 후 위의 검색에서 “앱 비밀번호” 검색하고 들어가기**
2. **본인인증하기**
3. **앱 비밀번호 생성하기 → 이후 스프링 부트 SMTP에 사용될 번호이므로 잘 보관**

![/images/image%203.png](../images/image%203.png)

### 1. Redis 설정

1-1. **Redis 설치**

- ubuntu 환경에서 설치하는 방법

```java
$ sudo add-apt-repository ppa:redislabs/redis
$ sudo apt update
$ sudo apt install redis -y
$ redis-server --version
//버전 잘 나오면 잘 설치된 것임
```

- 소스코드로 ubuntu에 설치하기

```java
$ sudo apt update
$ sudo apt install make gcc -y # 도커 등 일부 환경에서는 curl도 입력한다.
$ curl http://download.redis.io/releases/redis-7.0.4.tar.gz -o redis- 7.0.4.tar.gz
$ tar xzf redis-7.0.4.tar.gz
$ cd redis-7.0.4/ && make && sudo make PREFIX=/usr/local/ install
```

이후, 메일이 보내지려면 `redis-server`, `redis-cli` 차례로 입력해서 redis server만 켜두면 됨

![image.png](/images/image%204.png)

---

**`application.properties`**

```java
spring.data.redis.host=localhost
spring.data.redis.port=6379
```

**`application-secret.properties`**

```java
# --- Google SMTP ?? ---
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=wonyejeon04@gmail.com
spring.mail.password=hnvk hsrc yywv hbuz

# --- SMTP ?? ?? ---
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
spring.mail.properties.mail.smtp.starttls.required=true
spring.mail.properties.mail.smtp.connectiontimeout=5000
spring.mail.properties.mail.smtp.timeout=5000
spring.mail.properties.mail.smtp.writetimeout=5000

# --- ??? ?? (?? ?? ?? ??) ---
# 3? = 3 * 60 * 1000 = 180000
mail.auth-code-expiration-millis=180000
```

- 현재 초를 밀리초로 해놔서 180000ms = 3분 설정함
- password가 구글에서 받아왔던 16자리 인증코드
- username은 보내는 사람의 메일일

**`build.gradle`**

```java
..
// Redis 의존성 추가
	implementation 'org.springframework.boot:spring-boot-starter-data-redis'

	//이메일 의존성 추가
	implementation 'org.springframework.boot:spring-boot-starter-mail'

	// Thymeleaf (HTML 템플릿 엔진)
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
	
	
```

**`common/util/RedisUtil`**

```java
import lombok.RequiredArgsConstructor;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.ValueOperations;
import org.springframework.stereotype.Service;

import java.time.Duration;

@RequiredArgsConstructor
@Service
public class RedisUtil {
    /**
     * 스프링이 제공하는 Redis 클라이언트,  Redis 명령어를 자바 코드로 보낼 수 있음
     * */
    private final StringRedisTemplate template;

    public String getData(String key){
        ValueOperations<String, String> ops = template.opsForValue();
        return ops.get(key);
    }
    //Redis에 저장된 key에 해당하는 값(value) 가져오기
    //이메일로 발송된 인증코드 꺼낼 때 사용

    public boolean existData(String key){
        return Boolean.TRUE.equals(template.hasKey(key));
    }
    //key가 Redis에 살아있는 지 확인(유효한지, 시간 초과인지)

    public void setDataExpire(String key, String value, long duration){
        ValueOperations<String, String> ops = template.opsForValue();
        Duration expireDuration = Duration.ofMillis(duration);
        ops.set(key, value, expireDuration);
    }
    //데이터 저장+유효기간 저장
    //데이터를 저장하면서 언제 자동으로 삭제될지 TTL 설정
    //시간 지나면 Redis가 알아서 데이터 지움 

    public void deleteData(String key){
        template.delete(key);
    }
    //데이터 즉시 삭제(인증 성공 시 사용하게 됨)
}
```

**`common/config/RedisConfig`**와 **`common/config/EmailConfig`**는 서버가 2대 이상일 때, 또는 예약 부분에서 dto를 json형태로 serializer 해야할 때 사용하는 것이므로 굳이 사용하지 않아도 springboot가 알아서 **`JavaMailSender`**라는 빈 객체 만들어줌

### 2. EmailDTO

```java
import lombok.Data;

@Data
public class EmailDTO {
    private String mail;
    //메일 주소
    
    private String verifyCode;
    // 인증 코드
}
```

### 3. EmailService

```java
package com.example.LunchGo.email.service;

import com.example.LunchGo.common.util.RedisUtil;
import jakarta.mail.MessagingException;
import jakarta.mail.internet.MimeMessage;
import lombok.RequiredArgsConstructor;
import lombok.extern.log4j.Log4j2;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.stereotype.Service;
import org.thymeleaf.context.Context;
import org.thymeleaf.spring6.SpringTemplateEngine;

import java.util.Random;

@Log4j2
@Service
@RequiredArgsConstructor
public class EmailServiceImpl implements EmailService {

    private final JavaMailSender javaMailSender;
    private final RedisUtil redisUtil;
    private final SpringTemplateEngine templateEngine;
    
    @Value("${spring.mail.username}")
    private String senderEmail;

    @Override
    public String createCode() {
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

    //이메일 내용 초기화
    @Override
    public String setContext(String code) {
        Context context = new Context();

        context.setVariable("code", code);
        //스프링부트가 주입받은 엔진으로 resources/templates/mail.html 파일 찾음
        return templateEngine.process("mail", context);
    }

    @Override
    public MimeMessage createEmailForm(String email) throws MessagingException {
        String authCode = createCode();

        MimeMessage message = javaMailSender.createMimeMessage();
        message.addRecipients(MimeMessage.RecipientType.TO, email);
        message.setSubject("[LunchGo] 인증번호 입니다. 인증번호 입력란에 입력해주세요.");
        message.setFrom(senderEmail);
        message.setText(setContext(authCode), "utf-8", "html");

        redisUtil.setDataExpire(email, authCode, 1000* 60*3L);
        return message;
    }

    //이메일 폼 생성 및 이메일 보내기
    @Override
    public void sendEmail(String toEmail) throws MessagingException {
        if(redisUtil.existData(toEmail)) {
            redisUtil.deleteData(toEmail);
        }

        MimeMessage emailForm = createEmailForm(toEmail);
        javaMailSender.send(emailForm);
    }

    //코드 검증
    @Override
    public Boolean verifyEmailCode(String email, String code) {
        String codeFoundByEmail = redisUtil.getData(email);
        log.info("code found by email: "+ codeFoundByEmail);
        if(codeFoundByEmail == null) return false; //코드가 null인 경우
        return codeFoundByEmail.equals(code);
    }
}

```

### 4. EmailController

```java
package com.example.LunchGo.email.controller;

import com.example.LunchGo.email.dto.EmailDTO;
import com.example.LunchGo.email.service.EmailService;
import jakarta.mail.MessagingException;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.*;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api")
public class EmailController {
    private final EmailService emailService;

    @PostMapping("/email/send")
    public ResponseEntity<?> sendEmail(@RequestBody EmailDTO emailDTO) {
        if(!StringUtils.hasLength(emailDTO.getMail())) return new ResponseEntity<>(HttpStatus.BAD_REQUEST); //필수 요소
        try {
            emailService.sendEmail(emailDTO.getMail());
        }catch(MessagingException e){
            return new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR); //메일이 안보내질 경우 500 에러 처리
        }
        return new ResponseEntity<>(HttpStatus.OK);
    }

    @PostMapping("/email/verify")
    public ResponseEntity<Boolean> verifyEmail(@RequestBody EmailDTO emailDTO) {
        if(!StringUtils.hasLength(emailDTO.getMail()) || !StringUtils.hasLength(emailDTO.getVerifyCode())) {
            return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
        }
        boolean isVerify = emailService.verifyEmailCode(emailDTO.getMail(), emailDTO.getVerifyCode());
        return ResponseEntity.ok(isVerify);
    }
}

```

### 5. Test

1. 메일로 인증코드 발송

![/images/image%205.png](../images/image%205.png)

2. 메일함 확인

![/images/image%206.png](../images/image%206.png)

- 이렇게 메일이 전송됨(html 구조는 바꿀 예정)

3.  인증코드 맞는지 검증

![/images/image%207.png](/images/image%207.png)

### 6. 최종 디자인

![/images/image%208.png](/images/image%208.png)