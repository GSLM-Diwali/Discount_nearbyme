# ADR-003 Storage Strategy

# Status

Approved

---

# Related Documents

- [[03-database-schema]]
- [[08-sharepoint-list-schema]]
- [[13-security-and-governance]]
- [[16-sharepoint-list-setup-guide]]

----

# Context

Discount_nearbyme MVP의 데이터 저장 구조를 결정해야 한다.

초기 검토 대상:
- Dataverse
- Dataverse for Teams
- SharePoint List
- Excel

---

# Problem

Dataverse는 다음 리스크가 존재한다.

- Premium 라이선스 가능성
- Power Platform 권한 제한 가능성
- 회사 보안 정책 검토 필요
- 초기 MVP 대비 구조 복잡성 증가

또한 MVP 단계에서는
빠른 구축과 운영 단순성이 중요하다.

---

# Decision

초기 MVP는 SharePoint List 기반으로 구현한다.

구조:
Teams
→ Power Apps
→ SharePoint List
→ Power Automate

Excel은 보조 입력 및 업로드 용도로만 사용한다.

---

# Rationale

## Why SharePoint List

- Microsoft 365 기본 환경과 친화적
- Teams 및 Power Apps 연결 용이
- 라이선스 부담 감소
- 운영 난이도 낮음
- CRUD 구현 충분
- 보안 검토 부담 감소

---

# Why Not Excel as Primary DB

Excel은 다음 한계가 존재한다.

- 동시 편집 안정성 부족
- 관계형 데이터 구조 약함
- 운영 이력 관리 어려움
- Power Apps 성능 한계 가능성
- 장기 운영 부적합

따라서 Excel은 보조 도구로만 활용한다.

---

# Future Direction

중장기적으로 아래 확장을 고려한다.

- Dataverse Migration
- Azure SQL
- API Layer
- External Partner Integration
- AI Recommendation Engine

---

# Consequences

## Positive

- 빠른 MVP 구축 가능
- Teams 중심 사용자 경험 유지
- Low-code 기반 운영 가능
- 초기 개발 난이도 감소

---

## Negative

- SharePoint List 성능 한계 가능성
- 복잡한 관계형 구조 구현 제한
- 대량 데이터 확장성 제한

---

# Final Principle

MVP에서는
"빠른 운영 가능한 시스템 구축"을 우선한다.

초기 단계에서 과도한 엔터프라이즈 구조를 지양한다.