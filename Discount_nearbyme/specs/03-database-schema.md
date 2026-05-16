# Database Schema

# Status

Draft

---

# Related Documents

- [[01-benefit-entity-schema]]
- [[02-verification-loop]]
- [[08-sharepoint-list-schema]]
- [[14-power-apps-screen-design]]
- [[15-power-automate-flow]]

---

## Objective

Discount_nearbyme 서비스의 핵심 데이터를
플랫폼에 종속되지 않는 논리 데이터 모델로 정의한다.

본 문서는 특정 구현 기술이나 저장소 구조가 아니라
서비스가 관리해야 하는 데이터 개념, 엔티티, 관계를 정의한다.

SharePoint List, Dataverse, Azure SQL 등 실제 구현 방식은
별도 물리 구현 문서에서 정의한다.

---

# Scope

## This document defines

- Core logical entities
- Entity relationships
- Key attributes
- Data lifecycle concepts
- Platform-independent data model

## This document does not define

- SharePoint List column type
- Power Apps field configuration
- Dataverse physical table setup
- Actual implementation steps

Physical implementation is defined in:

- [[08-sharepoint-list-schema]]
- [[16-sharepoint-list-setup-guide]]

---

# Core Logical Entities

| Entity | Description |
|---|---|
| Vendor | 혜택을 제공하는 업체 |
| Benefit | 업체가 제공하는 할인 및 혜택 |
| Feedback | 사용자의 피드백 및 신고 |
| VerificationLog | 혜택 검증 이력 |
| UserActivity | 사용자 행동 로그 |

---

# Entity 1 — Vendor

## Description

업체의 기본 정보를 표현한다.

## Key Attributes

| Attribute | Description |
|---|---|
| VendorId | 업체 고유 식별자 |
| VendorName | 업체명 |
| Category | 업종 |
| Address | 주소 |
| Location | 위도/경도 기반 위치 정보 |
| ContactInfo | 전화번호 등 연락 정보 |
| BusinessHours | 영업시간 |
| AreaCode | 권역 코드 |
| VendorStatus | 업체 상태 |

---

# Entity 2 — Benefit

## Description

업체가 제공하는 할인, 제휴, 서비스 혜택 정보를 표현한다.

## Key Attributes

| Attribute | Description |
|---|---|
| BenefitId | 혜택 고유 식별자 |
| VendorId | 연결된 업체 |
| BenefitTitle | 혜택명 |
| BenefitDescription | 혜택 상세 설명 |
| DiscountType | 할인 유형 |
| DiscountValue | 할인값 |
| ConditionText | 사용 조건 |
| ValidityPeriod | 시작일/종료일 |
| IsAlwaysOn | 상시 혜택 여부 |
| VerificationStatus | 검증 상태 |
| LastVerifiedAt | 최종 검증일 |
| BenefitStatus | 혜택 노출 상태 |
| SourceType | 데이터 출처 |

---

# Entity 3 — Feedback

## Description

사용자가 혜택을 사용한 뒤 남기는 피드백 또는 신고 정보를 표현한다.

## Key Attributes

| Attribute | Description |
|---|---|
| FeedbackId | 피드백 고유 식별자 |
| BenefitId | 연결된 혜택 |
| UserId | 사용자 식별자 |
| FeedbackType | 사용 가능/불가/신고/코멘트 |
| Comment | 사용자 의견 |
| CreatedAt | 생성일 |

---

# Entity 4 — VerificationLog

## Description

운영자가 혜택의 유효성을 검증한 이력을 표현한다.

## Key Attributes

| Attribute | Description |
|---|---|
| VerificationLogId | 검증 로그 고유 식별자 |
| BenefitId | 연결된 혜택 |
| VerifiedBy | 검증자 |
| VerificationMethod | 검증 방법 |
| VerificationResult | 검증 결과 |
| Comment | 검증 의견 |
| VerifiedAt | 검증일 |

---

# Entity 5 — UserActivity

## Description

사용자의 조회, 즐겨찾기, 지도 클릭, 피드백 등 행동 데이터를 표현한다.

## Key Attributes

| Attribute | Description |
|---|---|
| UserActivityId | 행동 로그 고유 식별자 |
| UserId | 사용자 식별자 |
| BenefitId | 연결된 혜택 |
| ActivityType | 행동 유형 |
| CreatedAt | 발생일 |

---

# Logical Relationships

| Relationship | Type | Description |
|---|---|---|
| Vendor → Benefit | 1:N | 한 업체는 여러 혜택을 가질 수 있다 |
| Benefit → Feedback | 1:N | 한 혜택은 여러 피드백을 받을 수 있다 |
| Benefit → VerificationLog | 1:N | 한 혜택은 여러 검증 이력을 가질 수 있다 |
| Benefit → UserActivity | 1:N | 한 혜택은 여러 사용자 행동 로그와 연결될 수 있다 |

---

# Data Lifecycle

## Benefit Lifecycle

Draft
→ Pending Verification
→ Verified
→ Active
→ Expiring Soon
→ Expired
→ Hidden or Archived

---

# Key Status Concepts

## VerificationStatus

| Status | Meaning |
|---|---|
| VERIFIED | 최근 검증 완료 |
| PENDING | 검증 필요 |
| EXPIRED | 기간 만료 |
| REPORTED | 사용자 신고 발생 |
| UNKNOWN | 상태 불명 |

## BenefitStatus

| Status | Meaning |
|---|---|
| ACTIVE | 사용자에게 노출 |
| HIDDEN | 사용자에게 숨김 |
| DELETED | 삭제 처리 |
| ARCHIVED | 보관 처리 |

---

# Design Principles

1. 논리 데이터 모델은 특정 기술에 종속되지 않는다.
2. Vendor와 Benefit은 분리한다.
3. 모든 Benefit은 검증 상태를 가진다.
4. 사용자 피드백은 검증 루프에 연결한다.
5. 운영 이력은 별도 로그로 남긴다.
6. 물리 구현은 SharePoint List, Dataverse, SQL 등으로 대체 가능해야 한다.