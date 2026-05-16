#  Roadmap

# Status

Draft

---

# Related Documents

- [[11-mvp-scope]]
- [[17-kpi-and-success-metrics]]
- [[18-operating-model]]

----

## Objective

Discount_nearbyme의
MVP 구축 및 고도화 로드맵을 정의한다.

---

# Product Vision

회사 주변 혜택 정보를
지속적으로 수집, 검증, 운영할 수 있는
Teams 기반 내부 혜택 플랫폼 구축

---

# Phase Overview

| Phase | Goal |
|---|---|
| Phase 0 | 구조 및 설계 정의 |
| Phase 1 | MVP 구축 |
| Phase 2 | 파일럿 운영 |
| Phase 3 | 운영 안정화 |
| Phase 4 | 고도화 및 AI 확장 |

---

# Phase 0 — Architecture & Planning

## Goal

서비스 구조 및 운영 정책 정의

## Includes

- Entity Schema
- Verification Policy
- Ranking Logic
- Teams Architecture
- SharePoint Schema
- Notification Policy
- MVP Scope

## Deliverables

- Markdown Specs
- GitHub Repository
- Obsidian Wiki
- ADR Documents

## Status

Completed / In Progress

---

# Phase 1 — MVP Build

## Goal

Teams 기반 최소 운영 가능한 서비스 구축

## Includes

### Power Apps

- 혜택 리스트
- 혜택 상세
- 신규 제보
- 관리자 CRUD

### SharePoint Lists

- Vendor
- Benefit
- Feedback
- VerificationLog

### Power Automate

- 만료 예정 알림
- 검증 요청
- 신고 알림

---

# Phase 1 Success Criteria

| Metric | Target |
|---|---|
| 혜택 등록 가능 | Yes |
| CRUD 가능 | Yes |
| 검증 루프 동작 | Yes |
| Teams 내 사용 가능 | Yes |
| 운영자 관리 가능 | Yes |

---

# Phase 2 — Pilot Operation

## Goal

실제 사용자 기반 파일럿 운영

## Scope

- 특정 권역 대상 운영
- 제한된 사용자 그룹
- 운영자 검증 프로세스 테스트

---

# Pilot Target

Examples:
- 본사 반경 500m
- 강남권역
- 특정 조직 대상

---

# Pilot KPIs

| KPI | Target |
|---|---|
| 등록 혜택 수 | 50+ |
| 사용자 피드백 수 | 30+ |
| VERIFIED 비율 | 70%+ |
| 신고 처리 SLA | 3일 이내 |

---

# Phase 3 — Operational Stabilization

## Goal

운영 안정성 및 데이터 품질 향상

## Includes

- 운영 Queue 최적화
- 검증 프로세스 개선
- 운영 로그 분석
- 사용자 행동 분석
- 운영 리포트 자동화

---

# Phase 4 — Advanced Features

## Goal

추천 및 데이터 기반 기능 확장

## Candidate Features

- AI 추천
- 개인화 추천
- 점심 추천
- 지역 기반 추천
- Power BI Dashboard
- AI 기반 검증 지원
- Teams Bot
- Adaptive Card

---

# Technical Evolution

## MVP

Teams
→ Power Apps
→ SharePoint List
→ Power Automate

---

## Future

Teams
→ SPFx / Custom App
→ API Layer
→ Azure SQL / Dataverse
→ AI Services

---

# Governance Strategy

## Initial Stage

- 소규모 운영
- Low-code 중심
- 운영자 수작업 일부 허용

---

## Growth Stage

- 데이터 품질 자동화
- 운영 프로세스 체계화
- 권한 체계 강화
- AI 지원 확대

---

# Risks

| Risk | Mitigation |
|---|---|
| 데이터 품질 저하 | Verification Loop |
| 운영 과부하 | Queue 기반 운영 |
| SharePoint 성능 한계 | 향후 Dataverse 고려 |
| 사용자 참여 부족 | Teams 알림 및 피드백 유도 |
| 과도한 기능 확장 | MVP Scope 유지 |

---

# Design Principles

1. 작게 시작한다.
2. 운영 가능한 구조를 우선한다.
3. 데이터 품질을 핵심 가치로 둔다.
4. Teams 기반 사용성을 유지한다.
5. AI 기능은 데이터 축적 이후 확장한다.