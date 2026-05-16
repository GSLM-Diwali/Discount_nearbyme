# Spec Index

## Objective

Discount_nearbyme 프로젝트의
전체 Spec 및 ADR 문서를 관리한다.

---

# Core Specs

| ID | Document | Status | Description |
|---|---|---|---|
| 01 | [[01-benefit-entity-schema]] | Draft | 혜택 데이터 구조 |
| 02 | [[02-verification-loop]] | Draft | 검증 루프 정책 |
| 03 | [[03-database-schema]] | Draft | DB 구조 |
| 04 | [[04-ranking-engine]] | Draft | 랭킹 정책 |
| 05 | [[05-map-display-policy]] | Draft | 지도 UX 정책 |
| 06 | [[06-user-flow]] | Draft | 사용자 흐름 |
| 07 | [[07-teams-architecture]] | Draft | Teams 구조 |
| 08 | [[08-sharepoint-list-schema]] | Draft | SharePoint 구조 |
| 09 | [[09-admin-console]] | Draft | 운영자 화면 |
| 10 | [[10-notification-policy]] | Draft | 알림 정책 |
| 11 | [[11-mvp-scope]] | Draft | MVP 범위 |
| 12 | [[12-roadmap]] | Draft | 개발 로드맵 |
| 13 | [[13-security-and-governance]] | Draft | 보안 정책 |
| 14 | [[14-power-apps-screen-design]] | Draft | Power Apps 화면 |
| 15 | [[15-power-automate-flow]] | Draft | Power Automate 구조 |
| 16 | [[16-sharepoint-list-setup-guide]] | Draft | SharePoint 구축 |
| 17 | [[17-kpi-and-success-metrics]] | Draft | KPI 정의 |
| 18 | [[18-operating-model]] | Draft | 운영 모델 |

---

# ADR Documents

| ADR | Document | Status |
|---|---|---|
| ADR-001 | [[ADR-001-project-setup]] | Approved |
| ADR-002 | [[ADR-002-platform-direction]] | Approved |
| ADR-003 | [[ADR-003-storage-strategy]] | Approved |

---

# Dependency Highlights

| Spec | Depends On |
|---|---|
| Ranking Engine | Entity + Verification |
| Notification Policy | Verification + Admin |
| Power Automate Flow | Notification + Verification |
| Operating Model | KPI + Notification + Admin |

---

# Governance Principles

1. 모든 주요 정책 변경은 관련 Spec 동시 수정 검토.
2. ADR은 주요 기술 결정 변경 시 작성.
3. Deprecated 문서는 즉시 Archived 처리하지 않는다.
4. Spec 변경 시 Dependency 확인 수행.
5. MVP Scope 변경은 별도 Review 수행.
6. 모든 Spec 문서는 Status 및 Related Documents Header를 가진다.
7. Related Documents는 강한 dependency 기준으로만 연결한다.
8. Logical Model과 Physical Model 문서를 분리 유지한다.
---

# Review Process

## Minor Change

Spec 직접 수정 가능

---

## Major Change

아래 항목 영향 시 관련 Spec 검토 필요:
- Status 값 변경
- Verification 정책 변경
- Ranking 정책 변경
- 권한 구조 변경
- Storage 구조 변경

---

# Future Enhancements

- Spec Tagging
- Auto Dependency Tracking
- AI Spec Review
- Change Impact Analysis
- Auto Documentation Generation