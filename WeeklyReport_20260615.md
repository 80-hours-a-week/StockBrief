# [주간 업무 보고 & 발표 자료] 2026년 6월 3주차 (2026-06-15)

> **작성일:** 2026년 6월 15일  
> **대상 범위:** StockBrief-be, StockBrief-fe, Repository Governance  
> **스프린트 단계:** Sprint 2 (계약 정합성 · repo 분리 준비 · 운영 하드닝) 완료

---

## 📌 1. 주간 하이라이트 (Key Summary)
- **프론트엔드/백엔드 계약 정합성 정렬:** FE와 BE 간의 `/v1/stocks/*` API 스펙(검색, 후보군, 상세, 근거, 챗봇) 계약을 완전히 정비하여 로컬 및 스테이징 환경에서의 연동 오차를 최소화했습니다.
- **백엔드 라우팅 아키텍처 전면 리팩토링 (God Module 해결):** 기존 1,050라인 이상의 거대한 단일 모듈이었던 `routes.py`를 각각의 도메인별 라우트(`candidates.py`, `stocks.py`, `chat.py`, `evidence.py`, `meta.py`)로 분할하고, 비즈니스 로직을 격리하기 위해 전용 서비스 레이어(`candidate_service.py`, `stock_service.py` 등)를 성공적으로 도입했습니다.
- **성능 및 보안 취약점 대대적 하드닝 (Code Review 반영):**
  - **성능 개선:** 종목 조회 시 발생하던 **N+1 쿼리 문제(종목 100개 기준 1,000+ DB 요청)를 1회 벌크 쿼리 방식으로 개선**하고, Cognito JWT 검증 시 매 요청마다 JWKS 서버를 왕복하던 로직을 **LRU 캐시 기법으로 튜닝**하여 API 응답 시간을 200~500ms 단축했습니다.
  - **보안 강화:** 백엔드 SQL LIKE 와일드카드 이스케이프 처리, 프론트엔드 모든 라우트 파라미터에 `encodeURIComponent` 적용, HTTP 보안 헤더(CSP, X-Frame-Options 등)를 `next.config.ts`에 구성하였습니다.
- **PR 리뷰 자동화 및 머지 가드레일 도입:** FE/BE 분리 레포지토리 운영 안정성을 위해 GitHub Actions 기반의 자동 PR 리뷰 워크플로우와 자가 병합 제어(Guarded auto-merge) 가드레일을 장착하고 Discord 연동 알림(한글 알림)을 추가 완료했습니다.

---

## 🏗️ 2. 아키텍처 개선 사항 (Architecture Improvements)

### 1) 백엔드 라우터-서비스 아키텍처 분리 (Sprint 2 반영)
기존 HTTP 요청 처리와 핵심 비즈니스 로직이 한곳에 얽혀있던 구조를 레이어드 아키텍처(Layered Architecture)로 리팩토링하여 독립적인 단위 테스트가 가능하도록 개선했습니다.

```mermaid
graph TD
    User([사용자]) <-->|API Request| HTTP_Layer[FastAPI App / main.py]
    
    subgraph Routes [APIs / Router Layer]
        HTTP_Layer <--> Candidates[routes/candidates.py]
        HTTP_Layer <--> Stocks[routes/stocks.py]
        HTTP_Layer <--> Chat[routes/chat.py]
        HTTP_Layer <--> Evidence[routes/evidence.py]
        HTTP_Layer <--> Protected[protected_routes.py]
    end

    subgraph Services [Business Logic Layer]
        Candidates <--> CandService[candidate_service.py]
        Stocks <--> StockService[stock_service.py]
        Chat <--> ChatComposer[chat/composer.py]
        Evidence <--> EvidService[evidence_service.py]
        Protected <--> UserService[User / Watchlist CRUD]
    end

    subgraph Data [Data Access Layer]
        CandService <--> ORM[(SQLAlchemy ORM / DB Session)]
        StockService <--> ORM
        EvidService <--> ORM
        
        CandService <--> ExtClient[External API Clients<br>OpenDART / NAVER News]
        ExtClient <--> Cache[(Cache Store)]
    end

    style Routes fill:#e8f4f8,stroke:#333
    style Services fill:#dff2e8,stroke:#333
```

### 2) Cognito 인증 토큰 검증 속도 최적화
매 요청마다 AWS Cognito JWKS 서버로 네트워크 IO를 유발하여 병목현상이 발생하던 구간에 LRU Cache를 도입하여 로컬 검증 체계로 최적화했습니다.

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant App as API 서버 (BE)
    participant Cache as JWKS LRU 캐시
    participant Cognito as AWS Cognito (JWKS)

    User->>App: 인증 필요 API 호출 (Bearer JWT)
    App->>Cache: signing_key 존재 여부 확인
    alt 캐시 미스 (최초 요청 또는 10분 만료)
        Cache-->>App: Key 없음
        App->>Cognito: GET /well-known/jwks.json (HTTPS)
        Cognito-->>App: JWK Set 반환
        App->>Cache: signing_key 저장 (lifespan=600s)
    else 캐시 히트 (기존 캐시 활용)
        Cache-->>App: signing_key 즉시 반환 (Network I/O 0회)
    end
    App->>App: JWT 서명 로컬 검증
    App-->>User: API 응답 결과 반환
```

---

## 📈 3. 지난 주 작업 성과 (Sprint 2: 6/10 ~ 6/16)

### 1) 백엔드 (BE) 성과
* **구조 설계 개선 (Architecture):**
  - `routes.py` 1,050라인 파일을 라우터와 도메인별 서비스 레이어로 전면 분할 (`candidates`, `stocks`, `chat`, `evidence`, `meta` 모듈화).
  - 비즈니스 로직 분리를 위해 `candidate_service.py`, `stock_service.py`, `evidence_service.py` 개발 및 단위 테스트 작성.
* **성능 최적화 (Performance):**
  - **N+1 쿼리 해결:** 후보 목록 API에서 개별 종목별로 RiskSignal, Price, Evidence를 루프 내에서 조회하던 로직을 일괄 벌크 로드(`IN` 쿼리 활용) 후 메모리 조인 방식으로 전환.
  - **Cognito JWT 인증 가속화:** `auth.py`의 `PyJWKClient` 호출 부분에 `@lru_cache` 적용 및 HTTP 캐싱 보장으로 지연 시간(Latency) 200~500ms 이상 절감.
  - 정렬 키 함수 내에 숨어있던 종목별 DB count 조회 쿼리를 정렬 전 단일 벌크 쿼리로 최적화.
* **보안 및 예외 하드닝 (Security & Reliability):**
  - **SQL LIKE 인젝션 방어:** 검색 API 파라미터 `q` 입력 값에 `%` 또는 `_`가 포함될 시 임의 와일드카드로 매칭되지 않도록 SQL 이스케이프 함수 구현 및 단위 테스트 반영.
  - **레이스 컨디션 해결:** 신규 가입자 동시 로그인 시 데이터베이스 사용자 생성 로직(`_upsert_user_from_claims`)에서 발생하던 `IntegrityError`를 적절히 예외 처리하고 재시도하여 HTTP 500 에러를 원천 차단.
  - **AWS Secrets Manager 연동 표준화:** 수동으로 구현해 오던 AWS SigV4 서명 코드를 제거하고, 안정성 및 유지보수성을 극대화하기 위해 공식 SDK인 `boto3` 라이브러리로 대체 구현 완료 (PR #34).
  - DB 커넥션 풀을 적절히 명시적으로 구성하여 동시 요청 상황에서의 안정성 확보.

### 2) 프론트엔드 (FE) 성과
* **코드 결합성 제거 (Architecture):**
  - `/explore` 페이지와 `/recommendations` 페이지 간의 직접적인 import 의존성을 제거하고, 공통 프레젠테이션 컴포넌트인 `RecommendationsList`로 구조화 및 리팩토링.
* **보안 강화 (Security):**
  - **경로 조작 방어:** 외부 입력 파라미터(ticker)가 API URL 경로에 바인딩되는 부분에 모두 `encodeURIComponent`를 누수 없이 적용하여 경로 조작 위협 방어 (PR #26).
  - **로컬 스토리지 검증:** 온보딩 정보를 파싱할 때 단순 타입 캐스팅을 지양하고 스키마/타입 가드를 활용해 데이터 오염으로 인한 런타임 오류 방어.
  - **보안 헤더 강화:** `next.config.ts` 파일에 Content Security Policy(CSP), X-Frame-Options, X-Content-Type-Options, Referrer-Policy 헤더를 주입해 브라우저 보안 규격 보강 (PR #28).
* **성능 개선 (Performance):**
  - **마운트 시 N+1 API 요청 제거:** 추천 종목 목록 렌더링 시, 20개의 카드 컴포넌트가 각각 `getServerWatchlist` API를 개별 요청하던 현상을 차단하고, 상위 컴포넌트 단에서 일괄 조회하여 전달하는 데이터 플로우 구현.
  - `subscribeAuthSession`이 로그인 외의 모든 스토리지 이벤트에 콜백이 발화되던 문제를 특정 Key 필터링으로 수정.

### 3) 인프라 및 협업 거버넌스 (DevOps)
* **PR 리뷰 자동화 및 CI 강화:**
  - AI 에이전트와 연동 가능한 PR 자동 검증(Linting / Typecheck / Pytest / Build) 워크플로우를 완성하여 PR 빌드 무결성 유지.
  - PR이 통과했을 때 지정한 정책 기준에 따라 자동으로 머지하는 Auto-merge workflow 도입.
* **Discord 통합 알림:**
  - GitHub 이벤트(Push, PR, CI 성공/실패) 발생 시, Discord 채널로 한국어 맞춤형 알림봇을 전파하여 팀원 간 협업 가시성을 제고하였습니다.

---

## 📅 4. 이번 주 작업 계획 (Sprint 3: 6/17 ~ 6/23)

### 1) 프론트엔드 (FE) 개발 목표
- **홈 대시보드 화면 완성:** 시장 개요, 오늘의 추천 후보, 핵심 뉴스 및 주요 공시가 가시적으로 포함된 카드 기반 홈 UI 설계.
- **종목 상세 화면 및 데이터 바인딩:** 백엔드 실데이터 연동에 맞춘 추천 점수 컴포넌트, 뉴스 타임라인, DART 공시 타임라인 구현.
- **관심종목 (Watchlist) 관리 완성:** 관심 종목 추가/삭제 토글 및 관심 그룹 통합 뷰 기능.
- **AWS Amplify FE 배포:** 스테이징 API Gateway 주소와 Next.js 런타임을 맵핑하여 클라우드 상에서의 배포/동작 검증.

### 2) 백엔드 (BE) 및 데이터 수집 목표
- **외부 API 실데이터 연동:** OpenDART 오픈 API 및 NAVER 뉴스 검색 API 호출 어댑터 구현 및 스케줄링 적재 준비.
- **관심종목 CRUD API 실구현:** `protected_routes.py`에 연결된 watchlist 엔드포인트에 ORM CRUD 로직 결합.
- **예외 복원력 보강:** 외부 API 지연 및 쿼터 제한(Rate Limit) 초과 상황에서도 서킷 브레이커 또는 Fallback 데이터가 올바르게 내려가도록 대응.
- **AWS Serverless Infra 배포 가동:** Terraform으로 구성한 API Gateway + AWS Lambda 구성을 기동하여 퍼블릭 스테이징 API 엔드포인트 제공.

---

## 💾 5. 변경 사항 종합 이력 및 브랜치 상태
- **StockBrief-be:** `main` 브랜치에 routes 분리 완료(PR #32). 현재 추가적인 외부 SDK 리팩토링 및 환경 설정 하드닝 작업을 `pr-34` 브랜치에서 막바지 검증 중.
- **StockBrief-fe:** API 경로 이스케이프(PR #26), PR 자동 리뷰 가드(PR #27) 머지 완료. `diff.txt`에 추출되어 있는 보안 헤더, N+1 API 요청 최적화 및 dynamic export 리팩토링 코드군을 이번 주 초 `pr-28`로 최종 리뷰 및 머지 예정.
