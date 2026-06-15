# 로드맵

> **프로젝트 기간:** 2026.06.01 ~ 2026.07.05 (약 5주)  
> **1차 릴리즈:** `MVP 1.0 - 국내 주식 관심 후보 탐색`
> **문서 역할:** 팀 공유용 로드맵 요약  
> **상세 실행 기준:** [스프린트_플래닝.md](../process/스프린트_플래닝.md)
> **현재 스냅샷:** 2026-06-11 기준, FE/BE 분리 레포에서 backbone 계약 정렬과 CI 거버넌스가 진행된 상태를 반영해 후속 일정은 하드닝/동기화 중심으로 재편한다.

---

## 전체 일정

| Phase | 기간 | 목표 | 주요 산출물 |
| :--- | :--- | :--- | :--- |
| **Phase 0** | 06.01 ~ 06.09 | 기획 확정 · API PoC · backbone 초안 | 계약 초안, mock flow, seed 기준 |
| **Phase 1** | 06.10 ~ 06.16 | 계약 정합성 · repo 분리 준비 · 운영 가이드 | `/v1/stocks/*` 계약, request id, CI/PR 템플릿, Discord webhook |
| **Phase 2** | 06.17 ~ 06.23 | staging 배포 · 외부 데이터 1차 연동 | Lambda/API Gateway, Amplify URL, OpenDART/NAVER fallback |
| **Phase 3** | 06.24 ~ 06.30 | AI 안정화 · 상세 polish | AI policy, candidate detail polish, RAG 준비 |
| **Phase 4** | 07.01 ~ 07.05 | QA · 릴리즈 · 발표 | release candidate, demo checklist, final docs |

---

## 스프린트 요약

| Sprint | 기간 | 목표 | 리뷰 데모 |
| :---: | :--- | :--- | :--- |
| **S0** | 06.01 ~ 06.09 | 범위 확정, API PoC, backbone 초안 | API contract, mock flow, seed 기준 |
| **S1** | 06.10 ~ 06.16 | 계약 정합성, runtime 정렬, repo 운영 준비 | 후보/상세/근거 계약, CORS, request id, CI gate |
| **S2** | 06.17 ~ 06.23 | staging 배포, 외부 API 1차 연동, branch protection | Amplify/API Gateway URL, OpenDART/NAVER fallback |
| **S3** | 06.24 ~ 06.30 | AI 안정화, 화면 polish | AI policy, detail polish, RAG 준비 |
| **S4** | 07.01 ~ 07.05 | QA, 배포, 발표 준비 | release candidate, demo script, final docs |

---

## 기능 우선순위

### P0 — MVP 필수

| 기능 | 설명 |
| :--- | :--- |
| 사용자 선호 설정 | 관심 산업, 투자 성향, 선호 지표 |
| 종목 검색 | 종목명/코드 검색 |
| 후보 종목 리스트 | 점수·근거와 함께 관심 후보 표시 |
| 점수 계산·근거 표시 | 재무/뉴스/공시/가격 기반, 지표별 분해 |
| 종목 상세 | 차트, 재무, 뉴스, 공시, AI 브리프 |
| AI 챗봇 | 출처·기준일 기반 질의응답 |
| 관심종목 | 저장/삭제/목록 조회 |
| API 연동 | OpenDART, NAVER Search, 캐싱 |

### P1 — 시간 여유 시

- 종목 비교 (2~3개)
- KRX 일별매매 연동
- 점수 변화 히스토리
- 키워드/테마 탐색
- API 상태 모니터링

### P2 — MVP 이후

- 알림 (뉴스/공시)
- 포트폴리오·계좌 연동
- 실시간 시세
- 백테스트, 프리미엄, 푸시

---

## API 연동 계획

| 우선순위 | API | 용도 |
| :---: | :--- | :--- |
| **P0** | OpenDART | 공시, 기업정보, 재무제표 |
| **P0** | NAVER Search API | 종목별 뉴스 검색 |
| **P1** | KRX Open API | 일별매매, 거래대금, 가격 흐름 |
| **제외** | KIS Developers | 제3자 표출 제한 — MVP 범위 외 |

> KRX 승인 지연 시: OpenDART + NAVER 중심으로 축소하거나 샘플 CSV로 대체

---

## MVP 1.0 릴리즈

### 포함

- 온보딩/선호 설정, 홈, 종목 탐색, 종목 상세, 관심종목, AI 챗봇
- OpenDART/NAVER API 연동, 캐싱
- 출처·기준일·면책 문구 표시
- CORS/secret fallback/route alias 정합성
- Discord webhook 및 분리 레포 운영 절차
- FE Node 24 / Next.js 16.2.9, BE Python 3.13 기준 CI 통과

### 제외

- 실시간 주문, 계좌 연동, 결제/프리미엄
- 푸시 알림, 매수/매도 추천, 목표가/수익률 예측

### 완료 기준

- [ ] 온보딩 → 후보 탐색 → 상세 → 챗봇 → 관심종목 저장 흐름 완료
- [ ] 10개 이상 종목 샘플 동작
- [ ] 외부 데이터 출처 2종 이상 연결 (뉴스/공시/재무 중)
- [ ] API 실패 시 오류·빈 상태 표시
- [ ] 발표 데모 5분 내 실행 가능

---

## 장기 방향 (MVP 이후)

2026-06-07 로드맵 v2 회의 결정과 [아키텍처_v2.md](../engineering/architecture/아키텍처_v2.md) 기준 확장 아이디어:

| 영역 | 방향 |
| :--- | :--- |
| 커뮤니티 | 인사이트 추적, 신뢰도 스코어, 노이즈 캔슬링 |
| 정보 UX | Tier 1-3 정보 계층화 (초보~상급) |
| 데이터 | 마이데이터 연동, 진성 주주 인증 |
| AgentCore | Runtime 안정화 후 Memory, Gateway, Identity, Observability 확장 |
| 개인화 | PostgreSQL 선호 설정 → AgentCore Memory → Neptune GraphRAG |
| 멀티 에이전트 | Supervisor/Hierarchical 패턴으로 Researcher, Analyst, Guardrail 역할 분리 |
| 보안/거버넌스 | Bedrock Guardrails, Cedar 정책, 도구 권한 경계, 감사 로그 리포트 |

## 문서 정리 상태

| 문서 | 상태 |
| :--- | :--- |
| [스프린트_플래닝.md](../process/스프린트_플래닝.md) | Sprint 실행 계획 canonical |
| [이번주_스프린트_플랜_20260609.md](../process/이번주_스프린트_플랜_20260609.md) | 2026-06-09 주간 스냅샷 |
| [로드맵_v2.md](../product/로드맵_v2.md) | 2026-06-07 회의 결정 스냅샷, 아카이브 후보 |

## 변경 이력

| 일자 | 변경 내용 |
| :--- | :--- |
| 2026-06-11 | 분리 레포 backbone 진행 상태, runtime 정렬, staging/외부 데이터 일정 재조정 반영 |
