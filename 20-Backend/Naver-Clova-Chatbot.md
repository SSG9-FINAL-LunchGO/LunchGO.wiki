# Naver Clova Chatbot

## 1. 챗봇 구현 기술

### 1-1. **규칙 기반**

사람이 설정한 규칙(if/then)에 응답

<img width="464" alt="chatbot1" src="https://github.com/user-attachments/assets/8d32b583-bc59-4d91-bbad-e6afbe5bf161" />

- 안녕하세요라는 단어가 포함되어있으면, 챗봇도 안녕하세요!라고 답함
- 배고파라는 단어가 들어가있으면 아래의 3가지 메뉴 중 선택하세요!라고 답함

→ 룰과 데이터를 넣어서 구현을 하는게 굉장히 쉽지만, 답변의 커버리지가 굉장히 좁음, 인간이 지정한 규 외에는 대답을 하지 않음

### 1-2. **기계 학습 기반**

통계적으로 정답 확률이 높은 답변을 기계가 스스로 계산

<img width="458" height="90" alt="chatbot2" src="https://github.com/user-attachments/assets/25e52809-b722-4902-b1d2-a94ba5079dae" />

<aside>

**답변 산출 과정**

- 입력된 단어를 해석하는 자연어 처리
- 무엇을 물었는지 자신의 지식 중에서 찾기
- 가장 정답 확률이 높은 것으로 대답
</aside>

→ 학습 데이터가 필요하며, 잘못된 답변을 하는 경우 훈련 데이터나 학습 데이터를 튜닝 재학습 과정을 통해 챗봇이 스스로 학습함

---

## 2. 챗봇 설계하기

챗봇 기술의 핵심 = 자연어 처리 (인간의 언어를 어떻게 컴퓨터가 알아들을 것인가?)

### **챗봇 디자인 순서**

1. 챗봇을 통해 해결하고 싶은 문제 나열
    - 영역의 우선순위와 중요도 결정
2. 챗봇 구축 목표 설정
    - 사용할 목적 및 효과 설정
3. 챗봇 유형 선택
    - 비즈니스 요구사항을 해결하기 위해 선택할 챗봇 정하기
4. 챗봇 시나리오 작성
    - 비즈니스 프로세스에서 챗봇 스크립트 작성 시작

---

## 3. 네이버 클로바 챗봇

서비스 이용 신청 → 챗봇 설계 → 도메인 생성 → 대화 생성 → 빌드 → 테스트 → 연동 → 재학습

### 3-1. **Domain**

챗봇의 기준이 되는 단위로, 한개의 챗봇당 한개의 도메인을 생성

이 도메인을 통해 챗봇 빌더 화면으로 진입

<img width="1000" alt="chatbot3" src="https://github.com/user-attachments/assets/19f7a228-52c4-42ee-80c1-5cbfa01c2c47" />

<img width="1000" alt="chatbot4" src="https://github.com/user-attachments/assets/dcde718c-a2a2-493d-a7a9-a2c6c09f53f8" />

### 3-2. **대화 관리**

텍스트로만 구성할 수도 있고, 폼, 액션 메소드, 태스크 등을 활용하여 더 다채로운 대화 구성 가능

- 질문 등록
    - 사용자가 문의할 것으로 예상되는 질문을 입력
    - 대화 모델은 입력된 질문을 학습하여, 유사한 질문까지 이해할 수 있음
    - 일반 질문, 정규식 질문, 인텐트, call 이벤트
- 답변 생성
    - 입력한 질문에 대한 답변을 입력
    - 챗봇이 응답할 메시지를 직접 입력해도 되지만, 조건, 사용자 변수, 후속 동작 등을 설정하고 답변 유형을 다양하게 입력할 수 있음
    - 이미지도 가능
    - 답변 조건
        - 시간/일자 조건
        - 엔티티 조건
        - 폼 조건
        - 사용자 변수
        - 커스텀 v1.0, 커스텀 v2.0
- 객관식 답변
    - 사용자에게 여러 답변 옵션을 제공하여 선택할 수 있음
    - 폼 입력 기능을 통하여 여러 절차의 대화 가능

<img width="648" height="563" alt="chatbot5" src="https://github.com/user-attachments/assets/e1217fba-5eab-4b75-83be-14ba21beb88c" />

### 3-3. **컨텍스트 설정**

대화와 대화를 연결하여 관리할 수 있게 해주는 기능, 연결하고자 하는 대화의 output과 input에 동일한 컨텍스트를 입력하여 연걸

→ 연속성 있게 구동될 수 있도록!

<img width="1231" height="542" alt="chatbot6" src="https://github.com/user-attachments/assets/924d2092-b463-4808-91db-02def49c60e3" />

### 3-4. **챗봇 빌드**

- 대화 모델 빌드: 딥러닝 모델을 학습하여 빌드
- 빠른 빌드: 딥러닝 모델을 학습하지 않고 빌드
- 변경된 설정 적용: 대화 모델 학습 없지 일부 설정이 변경된 사항을 챗봇 서비스에 바로 적용하는 기능

### 3-5. **챗봇 테스트**

- 수동 테스트: 직접 수동으로 질문을 입력하여 테스트
- 자동 테스트: 엑셀 파일을 업로드하여 자동으로 테스트, 정해진 양식의 질문 목록을 업로드하여 자동 테스트를 통해 추출되는 답변을 한 번에 확인 가능
- 품질 테스트: 자동 테스트의 고급 기능으로, 베타 버전이 변경되는 시점마다 자동으로 테스트를 진행하여 데이터의 품질을 체크

### 3-6. **피드백**

사용자의 대화 기록을 바탕으로 사용자가 챗봇과 어떤 대화를 했는지 파악해야함

→ 답변의 품질을 높기이기 위해서 챗봇이 대답하지 못한 사용자의 질문을 대화에 반영해야하는데, 이러한 과정을 **재학습**이라고 함

---

## 4. 네이버 클로바 챗봇 질문 등록하기

1. 로그인 후 콘솔에서 services - CLOVA CHATBOT 들어가기

<img width="1200" alt="chatbot7" src="https://github.com/user-attachments/assets/21ebdf46-39df-40d2-8ec3-cabbda56c55a" />

1. 해당 LunchGo helper 도메인 선택 후 **빌더 실행하기** 누르기
    - 도메인의 경우, 완성된 후 마지막 빌드할 때 Standard로 바꿀 예정, 현재는 trial임

1. 왼쪽 탭의 **대화 관리** 클릭 후, 질문 등록을 위해 **대화 등록** 클릭

1. 대화 이름은 `런치고 (이름)`으로 통일하여 밑에 하나의 주제에 대한 질문 등록 및 답변 등록

<img width="1179" height="777" alt="chatbot8" src="https://github.com/user-attachments/assets/db8614d4-ba39-42d1-a150-57d085b853cf" />

- **질문 작성 방법**
    
    ### ✔ 질문 개수
    
    - **15~30개**가 가장 안정적인데, 10개-15개도 충분하다고 봄
    - AI를 이용하여 물어보면 다양한 상황(모바일, 부정형 등)에 맞게 한 주제에 대한 여러 질문을 뽑아주니 유용하게 이용해보자
    
    ### ✔ 넣지 말아야 할 것
    
    - 의도가 다른 2개를 한 질문에 넣기(ex. 휴면 처리 시점 + 휴면 해지 방법)
        
        → **다른 의도라 블록 분리해야 함 또는 말풍선 추가하여 객관식 답변으로 유도할 수 있음**
        
- **답변 작성 방법**
    
    <img width="1524" height="569" alt="chatbot9" src="https://github.com/user-attachments/assets/6b44bb48-0edc-4e5d-8879-c8b9fd08f93d" />

    
    먼저 **기본 답변** 등록은 필수!
    
    이후, 또 다른 말풍선으로 이어지고 싶으면 밑에 말풍선 추가를 눌러서 대화를 이어가도록 만들 수 있음
    
- **후속 동작**
    
    해당 답변 후 다른 질문으로 이어지게 유도할 수 있게하는 장치 → 질문의 흐름이 중요하다면 이를 이용해야함!
    

## 5. 챗봇과 API Gateway 연동

### 5-1. API Gateway 이용 신청

챗봇은 도메인마다 1개의 고유한 InvokeURL을 가짐 

→ InvokeURL을 바로 공개하는 것이 아니라, 네이버 클라우드 플랫폼의 API Gateway에 연동하여 사용

**연동 순서**

1. 챗봇 도메인의 InvokeURL을 API Gateway의 Endpoint로 연결
2. 메신저 연동/고유 채널 연동

**자동 연동 신청으로 바로 InvokeURL 받기**

<img width="1500" alt="chatbot10" src="https://github.com/user-attachments/assets/9d6e8819-21d8-4a0e-9127-5f28ca67de01" />

→ InvokeURL을 호출하면 SecretKey가 발급됨

### 5-2. 헤더 설정 및 구체화

- 요청 헤더

<img width="896" height="626" alt="chatbot11" src="https://github.com/user-attachments/assets/a33ca248-41f7-4542-87bd-69c855ebec6f" />

**Open**

- 요청

```json
{
"version": "v2",
"userId": "{userId}",
"userIp": "{userIp}",
"timestamp": 12345678,
"bubbles": [ 
    {
        "type": "text",
        "data" : 
        { 
            "description" : "postback text of welcome action" 
        }
    } 
],
"event": "open"
}
```

- 응답

```json
{
    "version":"v2",
    "userId":"{userId}",
    "timestamp":1725842214334,
    "bubbles":[
        {
        "type":"text",
        "data":{
            "description":"안녕하세요.\n궁금한 점을 챗봇에게 물어보세요."
            },
            "information":[
                {"key":"chatType", "value":"TEXT"},
                {"key":"chatType", "value":"TEXT"},
                {"key":"defaultMsgType", "value":"welcomeMsg"},
                {"key":"welcomeMsgId", "value":"20727"},
                {"key":"endOfBubble", "value":"endOfBubble"}
            ]
        }
    ],
    "entities":[],
    "persistentMenu":
    {
        "type":"template",
        "title":"PersistentMenu",
        "data":
        {
            "contentTable":[
                [
                    {
                        "rowSpan":1,
                        "colSpan":1,
                        "data":
                            {
                                "type":"button",
                                "title":"PersistentMenu1",
                                "subTitle":"",
                                "data":
                                    {
                                        "type":"basic",
                                        "action":
                                            {
                                                "type":"utterance",
                                                "data":
                                                    {
                                                        "utteranceId":5560752,
                                                        "text":"PersistentMenu1",
                                                        "postback":"_U_5560752"
                                                    }
}}}}]]}},
    "keywords":[],
    "conversation":
        {
            "scenarioName":null,
            "chatUtteranceSetId":null,
            "types":[]
        },
    "event":"open"
}

```

**Send** 

- 요청

```json
{
"version": "v2",
"userId": "{userId}",
"userIp": "{userIp}",
"timestamp": 12345678,
"bubbles": [ 
    {
        "type": "text",
        "data" : { 
            "description" : "콘솔에서 CLOVA Chatbot 서비스에 어떻게 접근하나요?" 
        } 
    } 
],
"event": "send"
}
```

- 텍스트 응답

```json
{
  "version": "v2",
  "userId": "{userId}",
  "timestamp": 1664169457884,
  "bubbles": [
    {
      "type": "text",
      "data": {
        "description": "Chatbot Answer",
        "url": "https://ncloud.com", // optional : URL
        "urlAlias": "https://ncloud.com" // optional : URL
      },
      "information": [
        {
          "key": "chatType",
          "value": "TEXT"
        },
        {
          "key": "chatType",
          "value": "TEXT"
        },
        {
          "key": "score",
          "value": "1.0"
        },
        {
          "key": "scenarioName",
          "value": "Conversation Name"
        },
        {
          "key": "endOfBubble",
          "value": "endOfBubble"
        },
        {
          "key": "matchingType",
          "value": "exactMatch"
        },
        {
          "key": "domainCode",
          "value": "Domain Code"
        }
      ],
      "context": []
    }
  ],
  "scenario": {
    "name": "Conversation Name",
    "chatUtteranceSetId": 4929383, // 대화 발화 아이디 (Conversation ID)
    "intent": []
  },
  "entities": [],
  "keywords": [],
  "conversation": {
    "scenarioName": "Conversation Name",
    "chatUtteranceSetId": 4929383, // 대화 발화 아이디 (Conversation ID)
    "types": []
  },
  "normalizer": "null",
  "event": "send"
}
```

- 객관식 응답

```json
{
  "version": "v2",
  "userId": "{userId}",
  "timestamp": 1664171884718,
  "bubbles": [
    {
      "type": "template",
      "data": {
        "cover": {
          "type": "text",
          "data": {
            "description": "Chatbot Answer"
          }
        },
        "contentTable": [
          [
            {
              "rowSpan": 1,
              "colSpan": 1,
              "data": {
                "type": "button",
                "title": "Button Name",
                "data": {
                  "type": "basic",
                  "action": {
                    "type": "postback",
                    "data": {
                      "postback": "UnexpiredForm\u241e47952\u241e0",
                      "displayText": "Button Name", // 버튼 이름이 표시되게 할 경우 이 값을 사용 (Use this value if you want the button name to be displayed.)
                      "postbackFull": "_T_UnexpiredForm\u241e47952\u241e0" // 버튼이 실행되게 할 경우 이 값을 사용 (Use this value if you want a button action.)
                    }
                  }
                }
              }
            }
          ]
        ]
      },
      "information": [
        {
          "key": "imageOnly",
          "value": "false"
        },
        {
          "key": "chatType",
          "value": "SINGLEFORM"
        },
        {
          "key": "chatType",
          "value": "SINGLEFORM"
        },
        {
          "key": "score",
          "value": "1.0"
        },
        {
          "key": "scenarioName",
          "value": "Conversation Name"
        },
        {
          "key": "endOfBubble",
          "value": "endOfBubble"
        },
        {
          "key": "matchingType",
          "value": "exactMatch"
        },
        {
          "key": "domainCode",
          "value": "Domain Code"
        },
        {
          "key": "formStart",
          "value": "true"
        }
      ],
      "context": []
    }
  ],
  "scenario": {
    "name": "Conversation Name",
    "chatUtteranceSetId": 4929389, // 대화 발화 아이디 (Conversation ID)
    "intent": []
  },
  "entities": [],
  "keywords": [],
  "conversation": {
    "scenarioName": "Conversation Name",
    "chatUtteranceSetId": 4929389, // 대화 발화 아이디 (Conversation ID)
    "types": []
  },
  "normalizer": "null",
  "event": "send"
}

```

**`application.properties`**

```java
#chatbot
ncp.chatbot.api-url=${NCP_CHATBOT_API_URL}
ncp.chatbot.secret-key=${NCP_CHATBOT_SECRET_KEY}
```

**`chatbot/dto/ChatbotMessageRequest.java`**

```java
package com.example.LunchGo.chatbot.dto;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class ChatbotMessageRequest {
    private String message;
    private String userId; //한 세션에 대한 대화를 유지하기 위해
}
```

**`chatbot/service/NcpChatbotService.java`**

```java
package com.example.LunchGo.chatbot.service;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.RequiredArgsConstructor;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Service;
import org.springframework.web.client.HttpStatusCodeException;
import org.springframework.web.client.RestTemplate;
import org.springframework.web.server.ResponseStatusException;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.Base64;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class NcpChatbotService {

    private static final String SIGNATURE_HEADER = "X-NCP-CHATBOT_SIGNATURE";
    private static final String VERSION = "v2";
    private static final String EVENT_SEND = "send";
    private static final String EVENT_OPEN = "open";

    private final ObjectMapper objectMapper;
    private final RestTemplate restTemplate = new RestTemplate();

    @Value("${ncp.chatbot.api-url}")
    private String apiUrl;

    @Value("${ncp.chatbot.secret-key}")
    private String secretKey;

    public String sendMessage(String message, String userId, String userIp) {
        if (message == null || message.isBlank()) {
            return "";
        }
        String resolvedUserId = resolveUserId(userId);
        String requestBody = buildRequestBody(EVENT_SEND, message, resolvedUserId, userIp);
        return executeRequest(requestBody);
    }

    public String open(String message, String userId, String userIp) {
        String resolvedUserId = resolveUserId(userId);
        String resolvedMessage = (message == null || message.isBlank()) ? "open" : message;
        String requestBody = buildRequestBody(EVENT_OPEN, resolvedMessage, resolvedUserId, userIp);
        return executeRequest(requestBody);
    }

    private String resolveUserId(String userId) {
        return (userId == null || userId.isBlank())
                ? UUID.randomUUID().toString()
                : userId;
    }

    private String executeRequest(String requestBody) {
        String signature = makeSignature(requestBody, secretKey);

        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        headers.add(SIGNATURE_HEADER, signature);

        HttpEntity<String> entity = new HttpEntity<>(requestBody, headers);

        try {
            ResponseEntity<String> response = restTemplate.exchange(
                    apiUrl,
                    HttpMethod.POST,
                    entity,
                    String.class
            );
            return response.getBody() == null ? "" : response.getBody();
        } catch (HttpStatusCodeException ex) {
            throw new ResponseStatusException(ex.getStatusCode(), "NCP chatbot request failed", ex);
        } catch (Exception ex) {
            throw new ResponseStatusException(HttpStatus.INTERNAL_SERVER_ERROR, "NCP chatbot request failed", ex);
        }
    }

    private String buildRequestBody(String event, String message, String userId, String userIp) {
        Map<String, Object> payload = new LinkedHashMap<>();
        payload.put("version", VERSION);
        payload.put("userId", userId);
        if (userIp != null && !userIp.isBlank()) {
            payload.put("userIp", userIp);
        }
        payload.put("timestamp", System.currentTimeMillis());

        Map<String, Object> bubble = new LinkedHashMap<>();
        bubble.put("type", "text");
        Map<String, Object> data = new LinkedHashMap<>();
        data.put("description", message);
        bubble.put("data", data);

        payload.put("bubbles", List.of(bubble));
        payload.put("event", event);

        try {
            return objectMapper.writeValueAsString(payload);
        } catch (JsonProcessingException ex) {
            throw new ResponseStatusException(HttpStatus.INTERNAL_SERVER_ERROR, "Chatbot payload build failed", ex);
        }
    }

    private String makeSignature(String message, String secretKey) {
        try {
            SecretKeySpec signingKey = new SecretKeySpec(
                    secretKey.getBytes(StandardCharsets.UTF_8),
                    "HmacSHA256"
            );
            Mac mac = Mac.getInstance("HmacSHA256");
            mac.init(signingKey);
            byte[] rawHmac = mac.doFinal(message.getBytes(StandardCharsets.UTF_8));
            return Base64.getEncoder().encodeToString(rawHmac);
        } catch (Exception ex) {
            throw new ResponseStatusException(HttpStatus.INTERNAL_SERVER_ERROR, "Chatbot signature build failed", ex);
        }
    }
}

```

- ***클래스 전체 구조***
    - `apiUrl`: APIGW Invoke URL
    - `secretKey`: 챗봇 연동 Secret Key
    - `RestTemplate`로 HTTP POST 호출
    - 요청 바디(JSON 문자열) = `buildRequestBody(...)`
    - 서명(HMAC-SHA256 + Base64) = `makeSignature(...)`
    - 헤더 `X-NCP-CHATBOT_SIGNATURE`에 서명 넣어서 요청
- ***설명***
    1. **sendMessage**
    
    사용자가 보낸 일반 메시지를 event=send 형태로 챗봇(ncp)에 전달하고, 챗봇 응답을 반환
    
    - **입력**
        - `message`: 사용자가 보낸 텍스트
        - `userId`: 사용자 식별자(대화 이력 분리용)로 없으면 새로 생성
        - `userIp`: 사용자 IP(옵션)
    - **동작**
        - `message`가 null/빈문자면 **빈 문자열 반환**
        - `resolveUserId(userId)`로 userId 확정
            - 없으면 `UUID.randomUUID().toString()`
        - `buildRequestBody(EVENT_SEND, message, resolvedUserId, userIp)`로 JSON 바디 생성
        - `executeRequest(requestBody)`로 실제 HTTP 호출
        - 응답 body 문자열 그대로 리턴
        
    1. **open**
    
    챗봇에 대화 시작을 이벤트를 보내는 메소드
    
    1. **resolveUserId**
    
    유저 ID가 없을 때 대체 ID 생성하여 항상 유효한 userId가 되게 함
    
    1. **executeRequest**
    
    실제로 **APIGW**에 **`HTTP POST`** 요청을 보내는 핵심 메소드
    
    - **입력**
        - `requestBody`: 이미 JSON 문자열로 만들어진 요청 바디
    - **동작**
        - `makeSignature(requestBody, secretKey)` → 요청 바디 기반으로 서명 생성
        - HTTP 헤더 구성
            - `Content-Type: application/json`
            - `X-NCP-CHATBOT_SIGNATURE: <signature>`
        - `HttpEntity<String>`로 body+header 묶기
        - `restTemplate.exchange(apiUrl, POST, entity, String.class)`로 호출
        - 응답 body 반환 (null이면 "")
    
    1. **buildRequestBody**
    
    NCP 챗봇이 요구하는 형태의 요청 JSON payload를 생성하고 문자열 반환
    
    1. **makeSignature**
    
    요청 body(message)에 대해 서명 문자열 생성→ NCP 챗봇 APIGW는 요청 위변조 방지/인증을 위해 `X-NCP-CHATBOT_SIGNATURE` 헤더에 이 서명을 요구
    

**`chatbot/controller/ChatbotController.java`**

```java
package com.example.LunchGo.chatbot.controller;

import com.example.LunchGo.chatbot.dto.ChatbotMessageRequest;
import com.example.LunchGo.chatbot.service.NcpChatbotService;
import lombok.RequiredArgsConstructor;
import jakarta.servlet.http.HttpServletRequest;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api/chatbot")
public class ChatbotController {

    private final NcpChatbotService chatbotService;

    @PostMapping("/open")
    public ResponseEntity<String> open(
            @RequestBody(required = false) ChatbotMessageRequest request,
            HttpServletRequest httpServletRequest
    ) {
        String message = request == null ? null : request.getMessage();
        String userId = request == null ? null : request.getUserId();
        String userIp = httpServletRequest == null ? null : httpServletRequest.getRemoteAddr();
        String response = chatbotService.open(message, userId, userIp);
        return ResponseEntity.ok(response);
    }

    @PostMapping("/message")
    public ResponseEntity<String> message(
            @RequestBody ChatbotMessageRequest request,
            HttpServletRequest httpServletRequest
    ) {
        String userIp = httpServletRequest == null ? null : httpServletRequest.getRemoteAddr();
        String response = chatbotService.sendMessage(request.getMessage(), request.getUserId(), userIp);
        return ResponseEntity.ok(response);
    }
}

```

- **`/api/chatbot/open`**은 환영 메시지 요청, **`/api/chatbot/message`**는 챗봇에 질문 요청 및 응답

**`chatbot/exception/ChatbotException.java`**

```java
package com.example.LunchGo.chatbot.exception;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.server.ResponseStatusException;

import java.util.Map;

@RestControllerAdvice(basePackages = {
    "com.example.LunchGo.chatbot"
})
public class ChatbotExceptionHandler {

    @ExceptionHandler(ResponseStatusException.class)
    public ResponseEntity<Map<String, String>> handleResponseStatus(ResponseStatusException ex) {
        String message = ex.getReason() != null ? ex.getReason() : "Request failed.";
        return ResponseEntity.status(ex.getStatusCode()).body(Map.of("message", message));
    }
}

```

### 5-3. flow chart

<img width="762" height="732" alt="chatbot12" src="https://github.com/user-attachments/assets/5556e78a-e730-4001-9c50-4fe1c2629437" />
