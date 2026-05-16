# SharePoint List Schema

# Status

Draft

---

# Related Documents

- [[03-database-schema]]
- [[14-power-apps-screen-design]]
- [[15-power-automate-flow]]
- [[16-sharepoint-list-setup-guide]]
- [[ADR-003-storage-strategy]]

---

## Objective

Discount_nearbyme MVP를
Microsoft Teams + Power Apps + SharePoint List 기반으로 구현하기 위한
물리 데이터 구조를 정의한다.

본 문서는 [[03-database-schema]]에서 정의한 논리 데이터 모델을
SharePoint Online List로 구현하기 위한 컬럼, 타입, Choice 값, Lookup 관계를 정의한다.

---

# Scope

## This document defines

- SharePoint List names
- SharePoint column types
- Required fields
- Choice values
- Lookup relationships
- MVP simplification options

## This document does not define

- Logical entity philosophy
- Full platform-independent data model
- Power Apps screen design
- Power Automate flow logic
- 실제 생성 절차

Actual setup steps are defined in:

- [[16-sharepoint-list-setup-guide]]

---

# Implementation Direction

초기 MVP에서는 Dataverse 대신 SharePoint List를 사용한다.

Reason:
- 라이선스 부담 최소화
- M365 기본 환경 활용
- Power Apps 연결 용이
- 운영자가 이해하기 쉬움
- 빠른 MVP 구현 가능

---

# Core SharePoint Lists

| List Name | Logical Entity | Purpose |
|---|---|---|
| Vendors | Vendor | 업체 기본 정보 |
| Benefits | Benefit | 할인 및 혜택 정보 |
| Feedbacks | Feedback | 사용자 피드백 및 신고 |
| VerificationLogs | VerificationLog | 운영자 검증 이력 |
| UserActivities | UserActivity | 사용자 행동 로그 |

---

# List 1 — Vendors

## Purpose

업체 기본 정보를 저장한다.

| Column | Type | Required | Description |
|---|---|---|---|
| Title | Single line text | Yes | 업체명 |
| VendorId | Single line text | Yes | 업체 고유 ID |
| VendorName | Single line text | Yes | 업체명 |
| Category | Choice | Yes | 업종 |
| Address | Multiple lines text | Yes | 주소 |
| Latitude | Number | Yes | 위도 |
| Longitude | Number | Yes | 경도 |
| Phone | Single line text | No | 전화번호 |
| BusinessHours | Multiple lines text | No | 영업시간 |
| AreaCode | Choice | Yes | 권역 |
| VendorStatus | Choice | Yes | ACTIVE / CLOSED / VERIFY_REQUIRED |

---

# List 2 — Benefits

## Purpose

업체별 할인 및 혜택 정보를 저장한다.

| Column | Type | Required | Description |
|---|---|---|---|
| Title | Single line text | Yes | 혜택명 |
| BenefitId | Single line text | Yes | 혜택 ID |
| Vendor | Lookup | Yes | Vendors List 연결 |
| BenefitTitle | Single line text | Yes | 혜택명 |
| BenefitDescription | Multiple lines text | Yes | 상세 설명 |
| DiscountType | Choice | Yes | PERCENT / FIXED / SERVICE / OTHER |
| DiscountValue | Number | No | 할인값 |
| ConditionText | Multiple lines text | No | 사용 조건 |
| StartDate | Date | No | 시작일 |
| EndDate | Date | No | 종료일 |
| IsAlwaysOn | Yes/No | Yes | 상시 여부 |
| VerificationStatus | Choice | Yes | VERIFIED / PENDING / EXPIRED / REPORTED / UNKNOWN |
| LastVerifiedAt | Date and Time | No | 최종 검증일 |
| SourceType | Choice | Yes | USER / OPERATOR / PARTNER / WEB |
| BenefitStatus | Choice | Yes | ACTIVE / HIDDEN / DELETED / ARCHIVED |

---

# List 3 — Feedbacks

## Purpose

사용자 피드백 및 신고 정보를 저장한다.

| Column | Type | Required | Description |
|---|---|---|---|
| Title | Single line text | Yes | FeedbackId |
| FeedbackId | Single line text | Yes | 피드백 ID |
| Benefit | Lookup | Yes | Benefits List 연결 |
| UserEmail | Single line text | Yes | 사용자 이메일 |
| FeedbackType | Choice | Yes | VALID / INVALID / REPORT / COMMENT |
| Comment | Multiple lines text | No | 사용자 의견 |
| CreatedAt | Date and Time | Yes | 생성일 |

---

# List 4 — VerificationLogs

## Purpose

운영자 검증 이력을 저장한다.

| Column | Type | Required | Description |
|---|---|---|---|
| Title | Single line text | Yes | VerificationLogId |
| VerificationLogId | Single line text | Yes | 검증 로그 ID |
| Benefit | Lookup | Yes | Benefits List 연결 |
| VerifiedBy | Single line text | Yes | 검증자 |
| VerificationMethod | Choice | Yes | PHONE / VISIT / WEB / DOCUMENT / USER_REPORT |
| VerificationResult | Choice | Yes | VERIFIED / INVALID / RECHECK |
| Comment | Multiple lines text | No | 검증 의견 |
| VerifiedAt | Date and Time | Yes | 검증일 |

---

# List 5 — UserActivities

## Purpose

사용자 행동 로그를 저장한다.

| Column | Type | Required | Description |
|---|---|---|---|
| Title | Single line text | Yes | UserActivityId |
| UserActivityId | Single line text | Yes | 행동 ID |
| UserEmail | Single line text | Yes | 사용자 이메일 |
| Benefit | Lookup | No | Benefits List 연결 |
| ActivityType | Choice | Yes | VIEW / FAVORITE / FEEDBACK / REPORT / SUBMIT / CLICK_MAP |
| CreatedAt | Date and Time | Yes | 발생일 |

---

# Choice Values

## Category

- FOOD
- CAFE
- HEALTH
- BEAUTY
- LIFE
- EDUCATION
- TRANSPORT
- ETC

## AreaCode

- HQ_500M
- HQ_1KM
- GANGNAM
- SAMSEONG
- YEOKSAM
- ETC

## VendorStatus

- ACTIVE
- CLOSED
- VERIFY_REQUIRED

## DiscountType

- PERCENT
- FIXED
- SERVICE
- OTHER

## VerificationStatus

- VERIFIED
- PENDING
- EXPIRED
- REPORTED
- UNKNOWN

## BenefitStatus

- ACTIVE
- HIDDEN
- DELETED
- ARCHIVED

---

# Lookup Relationships

| Source List | Column | Target List |
|---|---|---|
| Benefits | Vendor | Vendors |
| Feedbacks | Benefit | Benefits |
| VerificationLogs | Benefit | Benefits |
| UserActivities | Benefit | Benefits |

---

# MVP Simplification Option

초기 구현 복잡도를 낮추기 위해
아래 3개 List만 먼저 구현할 수 있다.

| List | Purpose |
|---|---|
| Vendors | 업체 정보 |
| Benefits | 혜택 정보 |
| Feedbacks | 사용자 피드백 및 신고 |

VerificationLogs와 UserActivities는 Phase 2에서 추가 가능하다.

---

# SharePoint Implementation Notes

1. SharePoint 기본 Title 컬럼은 삭제하지 않는다.
2. Title은 각 List의 대표 표시명으로 사용한다.
3. Lookup Column은 필요한 관계에만 제한적으로 사용한다.
4. Power Apps 성능을 위해 Choice 값은 단순하게 유지한다.
5. 첨부파일은 Benefits와 Feedbacks에서만 우선 허용한다.
6. 대량 데이터 증가 시 Archive List 또는 Dataverse 이전을 검토한다.

---

# Design Principles

1. SharePoint List는 물리 구현 구조로만 정의한다.
2. 논리 모델은 [[03-database-schema]]를 따른다.
3. MVP에서는 단순성과 운영 가능성을 우선한다.
4. Excel은 운영 DB가 아니라 보조 입력/업로드 수단으로 제한한다.
5. 향후 Dataverse 또는 Azure SQL 이전 가능성을 열어둔다.