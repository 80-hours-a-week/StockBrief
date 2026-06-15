# [주간 업무 보고 & 발표 자료] 2026년 6월 2주차 (2026-06-08)

> **작성일:** 2026년 6월 8일  

---

## 📌 1. 주간 하이라이트 (Key Summary)
- **전략적 피봇 및 포지셔닝 확정:** 단순 "AI 주식 요약" 서비스에서 **"근거 우선 정보 탐색 서비스(Evidence-first explorer)"**로 포지셔닝을 재정비하였습니다. 초보 투자자가 **5분 안에 관심 후보 3개를 탐색하고 출처·기준일·리스크를 함께 검증**할 수 있는 명확한 유저 플로우를 정립했습니다.
- **아키텍처 설계:** 금융 정보의 엄격한 가드레일과 환각 방지를 위해 **Strands Agents SDK + Amazon Bedrock**을 활용한 **단일 Agentic RAG** 아키텍처를 수립하였습니다.
- **개발 환경 셋업 및 Sprint 1:** Frontend(Amplify Hosting)와 Backend(FastAPI), Database(PostgreSQL+pgvector)의 골격을 확정하고 이번 주 목표인 **"온보딩 ➔ 선호 설정 ➔ 종목 검색"의 데이터 흐름**을 확정 짓는 개발을 진행 중입니다.

---

## 🏗️ 2. 아키텍처 다이어그램 (Architecture Diagrams)

### 1) 클라우드 인프라 아키텍처
AWS 유료 계정과 Terraform(IaC) 기반으로 구성되는 StockBrief의 배포 환경 아키텍처입니다. 프론트엔드는 AWS Amplify로 빠르게 배포하고, FastAPI 백엔드는 ECS Fargate 및 ALB와 연결하여 안전한 격리 환경을 구축합니다.

```mermaid
graph TD
    User([사용자]) <-->|HTTPS| FE[AWS Amplify Hosting<br>Next.js App Router]
    FE <-->|REST API| ALB[Application Load Balancer]

    subgraph VPC [AWS VPC - ap-northeast-2]
        ALB <-->|HTTP| ECS[ECS Fargate<br>FastAPI Backend]
        ECS <-->|Data & Embeddings| RDS[(RDS PostgreSQL 16<br>+ pgvector)]
    end

    ECS <-->|Credentials| SM[AWS Secrets Manager]
    ECS -->|Logs & Audit| CW[CloudWatch Logs]
    ECS <-->|Reasoning & Gen| Bedrock["Amazon Bedrock<br>(OpenAI / Claude)"]

    ECS <-->|External Request| OpenDART[OpenDART API]
    ECS <-->|External Request| Naver[NAVER 뉴스 API]
    ECS <-->|Data Load| CSV[KRX / Sample CSV]

    style VPC fill:#f9f9f9,stroke:#333,stroke-width:2px
    style FE fill:#ff9900,stroke:#333,color:#fff
    style ECS fill:#3f72af,stroke:#333,color:#fff
    style RDS fill:#112d4e,stroke:#333,color:#fff
    style Bedrock fill:#d291bc,stroke:#333,color:#fff
```

### 2) AI 에이전틱 RAG 파이프라인 아키텍처
단순 선형 RAG를 보완하고 환각(Hallucination) 및 규제 위반을 원천 차단하기 위해 **Strands Agents SDK**를 기반으로 설계된 **Corrective RAG 및 Self-RAG** 패턴입니다.

```mermaid
flowchart TD
    Query([사용자 질문]) --> IG[입력 가드레일<br>투자자문/매수유도 필터링]
    IG --> QC[질의 분류 및 라우팅<br>Strands Agents]
    
    subgraph TC [Agent Loop: MCP 도구 호출]
        QC --> ToolCall{도구 호출 결정?}
        ToolCall -->|Yes| TC1[stock_search]
        ToolCall -->|Yes| TC2[score_engine]
        ToolCall -->|Yes| TC3[get_disclosures]
        ToolCall -->|Yes| TC4[get_news]
        ToolCall -->|Yes| TC5[rag_search]
    end
    
    TC1 & TC2 & TC3 & TC4 & TC5 --> Obs[Observation<br>도구 실행 결과 수집]
    Obs --> ToolCall
    
    ToolCall -->|No / 근거 수집 완료| Grade[근거 충분성 평가<br>Corrective RAG]
    Grade -->|충분| Gen[출처 기반 응답 생성<br>Amazon Bedrock]
    Grade -->|부족 / Faithfulness 미달| Refuse[답변 보류 및 면책 고지]
    
    Gen & Refuse --> OG[출력 가드레일<br>추천성 표현 및 자가 검증]
    OG --> Response([최종 답변 반환])
    
    %% 관측성 연동
    Observe[(CloudWatch / Langfuse<br>Strands OTel Trace)]
    Obs -.->|Trace| Observe
    Gen -.->|Trace| Observe
    
    style TC fill:#e8f4f8,stroke:#333,stroke-width:1px
    style IG fill:#f3c623,stroke:#333
    style OG fill:#f3c623,stroke:#333
    style Refuse fill:#ff7675,stroke:#333
```

---

## 📈 3. 지난 주 작업 성과 (Sprint 0: 6/1 ~ 6/3 & 기획 고도화)

### 1) 서비스 기획 및 포지셔닝 고도화
- **"근거 우선" 차별화 포인트 수립:** 경쟁 서비스(단순 이슈 요약)와의 정면 대결을 피하고, 데이터의 **신뢰성(출처, 기준일, 리스크 태그, 점수 근거)**을 전면에 내세워 초보 투자자가 직접 검토할 후보를 발굴하도록 돕는 가치 제안을 설계하였습니다.
- **로드맵 v2 재정비:** MVP 개발 범위를 명확히 규정하고, 대규모 멀티 에이전트 및 GraphRAG 등은 Post-MVP 확장 로드맵(Phase 4~9)으로 매핑하여 일정 리스크를 최소화했습니다.

### 2) 기술 스택 및 AWS IaC 아키텍처 구상
- **AWS 유료 계정 + Terraform 기반 인프라 설계:** VPC, ECS Fargate, RDS PostgreSQL, Secrets Manager, AWS Amplify를 활용한 아키텍처를 수립하였습니다.
- **보안 및 규제 가드레일 설계:** AWS Secrets Manager를 통한 시크릿 관리, 추천성 표현 및 투자자문 차단 필터, 보류 응답(Faithfulness 미달 시) 등의 원칙을 세웠습니다.

---

## 📅 4. 이번 주 작업 계획 (Sprint 1: 6/4 ~ 6/9 & Sprint 2 대비)

### 1) 이번 주 (Sprint 1) 개발 목표: 데모 골격과 데이터 흐름 확정
> **"사용자가 성향을 입력하고, 이에 맞춰 기본 종목 후보군을 검색할 수 있는 E2E 뼈대 완성"**

- **프론트엔드 (FE):**
  - Next.js App Router 기반의 프로젝트 레이아웃 및 라우팅 구성
  - 온보딩 및 선호 설정(투자 성향, 선호 지표, 관심 산업) UI 구현
  - 종목 탐색 UI 1차 정적 화면 구성
  - AWS Amplify 앱 생성 및 프론트엔드 자동 배포 파이프라인 연결
- **백엔드 (BE) & 데이터:**
  - FastAPI 및 Pydantic 기반 API 골격 구성 및 `/health` 헬스체크 구현
  - DB 스키마 정의 및 PostgreSQL(pgvector 포함) 데이터베이스 적용
  - 사용자 선호 설정 저장/조회 API 구현
  - 30개 데모 종목 기본 데이터 적재 및 종목 검색 API 구현
- **AWS/DevOps:**
  - Terraform remote state (S3 + DynamoDB Lock) 버킷 생성
  - AWS Budgets 설정을 통해 월 $50 초과 방지 알람 설정

### 2) 다음 주 (Sprint 2) 대비 계획
- **핵심 목표:** `OpenDART/NAVER 뉴스 연동, 점수 엔진 및 캐싱 구현`
- **주요 태스크:**
  - OpenDART/NAVER API 실연동 모듈 구현 및 데이터 적재 파이프라인 가동.
  - 규칙 기반 랭킹 알고리즘(8개 영역 100점 만점 + 리스크 감점) 엔진 설계의 구체적 코드화.

---
