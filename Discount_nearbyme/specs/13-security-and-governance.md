# Security And Governance

# Status

Draft

---

# Related Documents

- [[07-teams-architecture]]
- [[08-sharepoint-list-schema]]
- [[15-power-automate-flow]]
- [[18-operating-model]]

---
## Objective

Discount_nearbyme 서비스의
보안, 권한, 운영 거버넌스 원칙을 정의한다.

---

# Security Philosophy

본 서비스는
외부 공개 서비스가 아닌
사내 Microsoft 365 환경 기반 내부 플랫폼을 목표로 한다.

따라서:
- 내부 사용자 중심
- 최소 권한 원칙
- M365 보안 체계 활용
- Low-risk MVP 전략

을 우선 적용한다.

---

# Core Security Principles

1. Microsoft 365 인증 체계를 활용한다.
2. 별도 계정 체계를 만들지 않는다.
3. 최소 권한 원칙을 적용한다.
4. 개인정보 저장을 최소화한다.
5. 운영 이력을 기록한다.
6. 외부 공개를 기본 전제로 하지 않는다.

---

# Authentication

## Primary Method

Microsoft Entra ID 기반 인증

Users:
- 사내 계정만 접근 허용
- Teams 로그인 재사용
- 별도 회원가입 없음

---

# Authorization Model

| Role | Permission |
|---|---|
| General User | 조회 및 피드백 |
| Contributor | 혜택 제보 |
| Operator | 검증 및 수정 |
| Admin | 설정 및 권한 관리 |

---

# Data Classification

## Low Sensitivity Data

Examples:
- 업체명
- 할인 정보
- 주소
- 카테고리

---

## Medium Sensitivity Data

Examples:
- 사용자 이메일
- 운영 로그
- 활동 이력

---

# Personal Data Policy

최소한의 개인정보만 저장한다.

Allowed:
- Microsoft 계정 이메일
- 사용자 활동 로그

Avoid:
- 전화번호
- 개인 주소
- 민감 개인정보

---

# Data Storage Policy

## Primary Storage

SharePoint List 사용

Reason:
- M365 기본 보안 체계 활용
- Teams 연동 용이
- 권한 제어 가능

---

# Attachment Policy

첨부파일은 SharePoint 기반 저장을 사용한다.

Examples:
- 업체 사진
- 영수증 이미지
- 혜택 안내 이미지

---

# Audit & Logging

운영 변경 이력을 기록한다.

Tracked Events:
- 혜택 수정
- 상태 변경
- 검증 처리
- 삭제
- 신고 처리

---

# Power Platform Governance

## Initial Strategy

- Low-code 중심
- Power Apps 사용
- Power Automate 사용
- SharePoint List 사용

---

# Environment Strategy

초기 MVP는
사내 승인된 기본 M365 환경 내에서 운영한다.

향후 필요 시:
- Dedicated Environment
- DLP Policy
- Managed Solution

검토 가능

---

# DLP Considerations

초기 MVP는
M365 Standard Connector 중심 사용을 원칙으로 한다.

Preferred:
- SharePoint
- Teams
- Office 365 Users

Avoid:
- Premium Connector 의존
- 외부 DB 직접 연결
- 비인가 SaaS 연동

---

# External API Policy

초기 MVP에서는
외부 API 사용을 최소화한다.

Potential Future Usage:
- Map API
- Geocoding API
- AI Recommendation API

---

# Security Risks

| Risk | Mitigation |
|---|---|
| 잘못된 혜택 정보 | Verification Loop |
| 권한 오남용 | Role-based Access |
| 데이터 품질 저하 | 운영 검증 |
| 과도한 권한 확장 | 최소 권한 원칙 |
| 무분별한 외부 연동 | DLP 정책 준수 |

---

# Governance Principles

1. MVP는 단순하게 운영한다.
2. M365 보안 체계를 최대 활용한다.
3. Premium 의존성을 최소화한다.
4. 운영 로그 기반 추적 가능성을 확보한다.
5. 향후 확장 가능한 구조를 유지한다.

---

# Future Considerations

- Dedicated Power Platform Environment
- Managed Solution Deployment
- Dataverse Migration
- API Gateway
- Centralized Audit
- Enterprise Governance Integration