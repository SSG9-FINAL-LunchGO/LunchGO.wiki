### 🏛️ 확장성과 보안을 고려한 3-Tier 아키텍처

팀 프로젝트의 시스템 아키텍처는 확장성과 보안을 핵심 가치로 설계되었습니다. 프론트엔드(Vue.js) 정적 자산은 Object Storage로 분리해 배포하고, 백엔드(Spring Boot)와 데이터 계층은 외부에서 직접 접근할 수 없는 사설망(Private Subnet)에 배치했습니다.

운영 환경에서는 Public Subnet에 Bastion 역할의 Nginx와 모니터링 구성요소(Prometheus/Grafana)를 두고, Private Subnet에 WAS/DB/Redis/Scouter를 배치해 보안과 운영 관측을 동시에 확보했습니다.

---

### 🗺️ 전체 아키텍처 구성도

```mermaid
flowchart LR
  User[User Browser]
  Admin[Ops PC]
  LocalTunnel[SSH Tunnel]
  Slack[Slack]
  OS[Object Storage Bucket]

  subgraph VPC[NCP VPC]
    subgraph PublicSubnet[Public Subnet - Bastion]
      Nginx[Nginx Gateway]
      Prometheus[Prometheus]
      Grafana[Grafana]
    end
    subgraph PrivateSubnet[Private Subnet]
      WAS[Spring Boot WAS]
      MySQL[(MySQL)]
      Redis[(Redis)]
      MySQLExporter[MySQL Exporter]
      RedisExporter[Redis Exporter]
      ScouterServer[Scouter Collector]
      ScouterWeb[Scouter Webapp]
      NAT[NAT Gateway]
    end
  end

  User -->|Static assets| OS
  User -->|API requests| Nginx
  Admin -->|Scouter UI /scouter| Nginx
  Admin -->|SSH -L 6100/6180/6188| LocalTunnel
  LocalTunnel -->|Forward 6100/6180/6188| ScouterServer
  Nginx -->|Proxy /api| WAS
  Nginx -->|Proxy /scouter| ScouterWeb
  WAS --> MySQL
  WAS --> Redis
  WAS -->|Outbound| NAT

  Prometheus -->|Scrape 9104| MySQLExporter
  Prometheus -->|Scrape 9121| RedisExporter
  MySQLExporter --> MySQL
  RedisExporter --> Redis
  Grafana -->|Query| Prometheus

  WAS -->|APM Agent 6100| ScouterServer
  ScouterWeb --> ScouterServer
  Admin -->|3000/9090| Grafana
  Admin -->|3000/9090| Prometheus
  ScouterServer -->|Alert Webhook| Slack
```

---

### 🔧 상세 구성 및 역할

#### 1. 프론트엔드: Object Storage (정적 웹사이트 호스팅)

- **핵심 역할:** Vue.js로 빌드된 정적 파일(HTML, CSS, JS)을 사용자 브라우저에 직접 제공합니다.
- **동작 방식:** 사용자가 웹사이트에 접속하면, Nginx 서버를 거치지 않고 Object Storage에서 바로 웹 페이지를 로드합니다.
- **주요 장점:**
    - **서버 부하 최소화:** 정적 파일 요청이 백엔드 서버에 전혀 영향을 주지 않습니다.
    - **속도 최적화:** 사용자는 가장 가까운 스토리지 서버에서 빠르게 파일을 다운로드할 수 있습니다.
    - **높은 안정성:** 백엔드 서버에 장애가 발생해도, 프론트엔드 화면은 정상적으로 표시됩니다.
- **주요 설정:**
    - NCP Object Storage 버킷 생성 후 `정적 웹사이트 호스팅` 기능 활성화
    - 버킷의 ACL(Access Control List)을 `Public Read`로 설정하여 누구나 웹 파일에 접근할 수 있도록 허용
    - `npm run build`로 생성된 `dist` 폴더의 결과물을 버킷에 업로드하여 배포

#### 2. 게이트웨이: Nginx Server (Public Subnet)

- **핵심 역할:** 외부 인터넷과 내부 사설망을 연결하는 유일한 관문(Gateway)이자, 모든 API 요청을 제어하는 문지기입니다.
- **주요 기능:**
    - **리버스 프록시 (Reverse Proxy):** `도메인.com/api` 와 같은 API 요청을 받아, 내부망에 있는 Spring Boot 서버의 사설 IP로 안전하게 전달합니다.
    - **운영용 프록시 경로:** Scouter Web UI는 `/scouter`로 프록시해 운영 접근 경로를 단일화합니다.
    - **SSL 인증서 처리:** HTTPS 통신을 위한 SSL 암호화 및 복호화를 담당하여, 백엔드 서버의 부담을 줄여줍니다.
    - **CORS 처리:** Object Storage와 API 서버는 서로 다른 도메인을 사용하므로, 브라우저의 보안 정책(CORS)에 위배되지 않도록 요청을 허용하는 설정을 담당합니다.
    - **프리플라이트 안정화:** 운영 환경에서는 `OPTIONS` 요청을 Nginx에서 선처리해 백엔드 부하를 줄이고, 장애 시에도 CORS 응답을 보장합니다.
    - **배스천 호스트 (Bastion Host):** 개발자가 내부망에 있는 Spring Boot 서버나 DB에 접속해야 할 때, 이 Nginx 서버를 통해 안전하게 우회 접속(터널링)하는 통로 역할을 합니다.

#### 3. 백엔드: Spring Boot WAS (Private Subnet)

- **핵심 역할:** 애플리케이션의 핵심 비즈니스 로직을 수행하며, 데이터베이스 및 캐시와 통신합니다.
- **보안 설계:**
    - **외부 접근 차단:** 공인 IP 없이 사설 IP만 가지므로 외부에서 직접 접근이 불가능하며, 해킹 위협으로부터 원천적으로 보호됩니다.
    - **방화벽(ACG) 설정:** 오직 **Nginx 서버의 사설 IP로부터 오는 8080 포트 요청만** 허용하여, 허가된 경로 외의 모든 접근을 차단합니다.
- **외부 API 연동:**
    - 카카오 알림톡, 결제 모듈 등 외부 인터넷의 API를 호출해야 할 경우, **NAT Gateway**를 통해 사설망에서도 외부로 나가는 통신이 가능하도록 설정합니다.

#### 4. 데이터 계층: Managed Cloud DB (Private Subnet)

- **핵심 역할:** 데이터를 영구적으로 저장하고, 빠른 조회를 위해 캐시를 운영합니다.
- **구성 요소:**
    - **MySQL/Redis:** 사용자 데이터와 캐시를 Private Subnet에 배치하여 외부 접근을 차단합니다.
    - **Exporter 연동:** Prometheus 수집을 위해 MySQL/Redis Exporter를 연결합니다.
- **위치:** 백엔드 서버와 마찬가지로 외부 접근이 차단된 사설망에 연동된 전용 네트워크 대역에 위치하여 데이터를 안전하게 보호합니다.

---

#### 5. 모니터링/관측: Scouter + Prometheus + Grafana

- **Scouter:** WAS에 APM 에이전트를 연결하고, Collector/Webapp을 Private Subnet에 배치합니다.
- **Prometheus/Grafana:** Public Subnet에서 메트릭을 수집/시각화하며, Exporter를 통해 DB/Redis 지표를 수집합니다.
- **알림 연동:** Scouter에서 Slack Webhook으로 장애/이상 징후를 알립니다.

---

#### 6. 운영 접근: SSH 터널링 & Bastion

- **원칙:** Private Subnet 리소스는 공인 IP 없이 운영하며, 접근은 Bastion을 경유합니다.
- **접근 방식:** 운영 PC에서 Bastion으로 SSH 터널링(예: Scouter Collector 포트)을 사용해 필요한 범위만 안전하게 연결합니다.

---

### 🚀 확장 전략: 서비스 성장 시 대처법

현재 아키텍처는 구조 변경 없이, 필요한 부품만 교체하거나 추가하는 방식으로 손쉽게 확장이 가능합니다.

1.  **웹 서버(Nginx) 확장:**
    - Nginx 서버 한 대로 트래픽 감당이 어려워지면, 앞단에 **Application Load Balancer**를 추가하고 Nginx 서버를 여러 대로 늘려(Scale-out) 부하를 분산시킵니다.

2.  **WAS(Spring Boot) 확장:**
    - API 요청이 많아져 Spring Boot 서버의 부하가 증가하면, Private Subnet 내에서 서버를 여러 대로 복제(Auto Scaling)하고, Nginx 설정 파일에 새로 추가된 서버들의 사설 IP만 등록해주면 자동으로 부하가 분산됩니다.

3.  **프론트엔드(Object Storage) 확장:**
    - 전 세계 사용자를 대상으로 더 빠른 로딩 속도를 제공하고 싶다면, Object Storage 앞에 **CDN+(Content Delivery Network)**를 연동하여 사용자와 가장 가까운 서버에서 콘텐츠를 전송하도록 할 수 있습니다.
4.  **관측성(Scouter/Prometheus/Grafana) 확장:**
    - 지표와 트래픽이 증가하면 수집 주기/보관 정책을 조정하고, 필요 시 스토리지를 분리하거나 Grafana 인스턴스를 분리합니다.

---

### 📝 적용 체크리스트

1.  **CORS 문제 해결:**
    - **문제 상황:** Object Storage 주소에서 API 서버로 요청을 보내면, 브라우저가 다른 도메인 간의 통신을 차단합니다.
    - **해결 방안:** Spring Boot의 `WebMvcConfigurer` 설정에서 `.allowedOrigins("Object Storage 버킷의 Public 주소")` 코드를 추가하여, 해당 출처의 요청을 허용해야 합니다.

2.  **Vue 라우터 History Mode 설정:**
    - **문제 상황:** SPA(Single Page Application)의 경우, 사용자가 `/login`과 같은 특정 페이지로 직접 접속 시 Object Storage는 해당 경로를 인식하지 못해 404 에러를 반환합니다.
    - **해결 방안:** Object Storage의 **'에러 문서'** 설정 항목에 `index.html`을 지정합니다. 이렇게 하면 모든 경로 요청이 Vue 앱의 시작점인 `index.html`로 전달되어 Vue 라우터가 정상적으로 페이지를 처리할 수 있습니다.

3.  **Route Table 설정 (필수):**
    - **문제 상황:** Private Subnet의 Spring Boot 서버는 기본적으로 인터넷 통신이 불가능하여 외부 API 호출 시 타임아웃 오류가 발생합니다.
    - **해결 방안:** Private Subnet에 적용된 **Route Table**에 `0.0.0.0/0` (모든 외부 트래픽)의 목적지를 **NAT Gateway**로 지정하는 규칙을 추가해야 합니다.
4.  **Nginx CORS 프리플라이트 처리:**
    - **문제 상황:** 프리플라이트 요청이 백엔드 장애에 영향을 받거나 불필요한 부하가 발생할 수 있습니다.
    - **해결 방안:** `OPTIONS` 요청은 Nginx에서 처리하고 실제 API 요청만 백엔드로 전달합니다.
5.  **이미지 업로드 용량 제한:**
    - **문제 상황:** 업로드가 413으로 차단되면 브라우저는 CORS 오류처럼 보일 수 있습니다.
    - **해결 방안:** Nginx `client_max_body_size`와 Spring Boot 멀티파트 용량을 함께 조정합니다.
