# SharePoint List Setup Guide

# Status

Draft

---

# Related Documents

- [[08-sharepoint-list-schema]]
- [[14-power-apps-screen-design]]
- [[15-power-automate-flow]]

----

## Objective

Discount_nearbyme MVP 구현을 위해
SharePoint Online에 필요한 List를 생성하고
기본 컬럼을 설정하는 절차를 정의한다.

---

# Setup Philosophy

초기 MVP에서는 완벽한 DB 모델보다
Power Apps에서 바로 CRUD 가능한 단순한 List 구조를 우선한다.

---

# Required Lists

| List Name | Purpose |
|---|---|
| Vendors | 업체 기본 정보 |
| Benefits | 할인 및 혜택 정보 |
| Feedbacks | 사용자 피드백 및 신고 |
| VerificationLogs | 검증 이력 |
| UserActivities | 사용자 행동 로그 |

---

# Recommended Creation Order

1. Vendors
2. Benefits
3. Feedbacks
4. VerificationLogs
5. UserActivities

Reason:
Benefits List가 Vendors List를 참조하므로
Vendors를 먼저 만든다.

---

# List 1 — Vendors

## Purpose

업체 정보를 저장한다.

## Columns

| Column Name | Type | Required | Example |
|---|---|---|---|
| VendorId | Single line text | Yes | VND-000001 |
| VendorName | Single line text | Yes | 스타벅스 삼성역점 |
| Category | Choice | Yes | CAFE |
| Address | Multiple lines text | Yes | 서울 강남구 ... |
| Latitude | Number | Yes | 37.508 |
| Longitude | Number | Yes | 127.063 |
| Phone | Single line text | No | 02-0000-0000 |
| BusinessHours | Multiple lines text | No | 09:00-22:00 |
| AreaCode | Choice | Yes | SAMSEONG |
| VendorStatus | Choice | Yes | ACTIVE |

## Choice Values

### Category

- FOOD
- CAFE
- HEALTH
- BEAUTY
- LIFE
- EDUCATION
- TRANSPORT
- ETC

### VendorStatus

- ACTIVE
- CLOSED
- VERIFY_REQUIRED

### AreaCode

- HQ_500M
- HQ_1KM
- GANGNAM
- SAMSEONG
- YEOKSAM
- ETC

---

# List 2 — Benefits

## Purpose

업체별 할인 및 혜택 정보를 저장한다.

## Columns

| Column Name | Type | Required | Example |
|---|---|---|---|
| BenefitId | Single line text | Yes | BNF-000001 |
| VendorId | Lookup | Yes | Vendors.VendorId |
| BenefitTitle | Single line text | Yes | 임직원 10% 할인 |
| BenefitDescription | Multiple lines text | Yes | 사원증 제시 시 적용 |
| DiscountType | Choice | Yes | PERCENT |
| DiscountValue | Number | No | 10 |
| ConditionText | Multiple lines text | No | 점심시간 제외 |
| StartDate | Date | No | 2026-05-01 |
| EndDate | Date | No | 2026-12-31 |
| IsAlwaysOn | Yes/No | Yes | No |
| VerificationStatus | Choice | Yes | PENDING |
| LastVerifiedAt | Date and Time | No | 2026-05-16 |
| SourceType | Choice | Yes | USER |
| BenefitStatus | Choice | Yes | ACTIVE |

## Choice Values

### DiscountType

- PERCENT
- FIXED
- SERVICE
- OTHER

### VerificationStatus

- VERIFIED
- PENDING
- EXPIRED
- REPORTED
- UNKNOWN

### SourceType

- USER
- OPERATOR
- PARTNER
- WEB

### BenefitStatus

- ACTIVE
- HIDDEN
- DELETED
- EXPIRED

---

# List 3 — Feedbacks

## Purpose

사용자 피드백 및 신고 정보를 저장한다.

## Columns

| Column Name | Type | Required | Example |
|---|---|---|---|
| FeedbackId | Single line text | Yes | FDB-000001 |
| BenefitId | Lookup | Yes | Benefits.BenefitId |
| UserEmail | Single line text | Yes | user@company.com |
| FeedbackType | Choice | Yes | VALID |
| Comment | Multiple lines text | No | 정상 사용 가능 |
| CreatedAt | Date and Time | Yes | 2026-05-16 |

## Choice Values

### FeedbackType

- VALID
- INVALID
- REPORT
- COMMENT

---

# List 4 — VerificationLogs

## Purpose

운영자 검증 이력을 저장한다.

## Columns

| Column Name | Type | Required | Example |
|---|---|---|---|
| VerificationLogId | Single line text | Yes | VLG-000001 |
| BenefitId | Lookup | Yes | Benefits.BenefitId |
| VerifiedBy | Single line text | Yes | operator@company.com |
| VerificationMethod | Choice | Yes | PHONE |
| VerificationResult | Choice | Yes | VERIFIED |
| Comment | Multiple lines text | No | 전화 확인 완료 |
| VerifiedAt | Date and Time | Yes | 2026-05-16 |

## Choice Values

### VerificationMethod

- PHONE
- VISIT
- WEB
- DOCUMENT
- USER_REPORT

### VerificationResult

- VERIFIED
- INVALID
- RECHECK

---

# List 5 — UserActivities

## Purpose

사용자 행동 로그를 저장한다.

## Columns

| Column Name | Type | Required | Example |
|---|---|---|---|
| UserActivityId | Single line text | Yes | ACT-000001 |
| UserEmail | Single line text | Yes | user@company.com |
| BenefitId | Lookup | No | Benefits.BenefitId |
| ActivityType | Choice | Yes | VIEW |
| CreatedAt | Date and Time | Yes | 2026-05-16 |

## Choice Values

### ActivityType

- VIEW
- FAVORITE
- FEEDBACK
- REPORT
- SUBMIT
- CLICK_MAP

---

# Important SharePoint Notes

## Title Column

SharePoint List는 기본적으로 Title 컬럼을 가진다.

Recommended usage:
- Vendors: Title = VendorName
- Benefits: Title = BenefitTitle
- Feedbacks: Title = FeedbackId
- VerificationLogs: Title = VerificationLogId
- UserActivities: Title = UserActivityId

---

# Lookup Column Policy

초기 MVP에서는 Lookup을 제한적으로 사용한다.

Recommended:
- Benefits.VendorId → Vendors
- Feedbacks.BenefitId → Benefits
- VerificationLogs.BenefitId → Benefits
- UserActivities.BenefitId → Benefits

---

# Attachment Policy

Attachments는 초기 MVP에서 선택적으로 허용한다.

Recommended:
- Benefits: 허용 가능
- Feedbacks: 허용 가능
- Vendors: 선택
- Logs: 비추천

---

# Permission Policy

## Default

SharePoint Site 권한을 따른다.

## Recommended

| List | Permission |
|---|---|
| Vendors | 운영자 수정 / 사용자 읽기 |
| Benefits | 운영자 수정 / 사용자 읽기 |
| Feedbacks | 사용자 생성 / 운영자 읽기 |
| VerificationLogs | 운영자 생성 및 읽기 |
| UserActivities | 시스템 생성 / 운영자 읽기 |

---

# Implementation Steps

1. SharePoint Site 선택 또는 생성
2. Vendors List 생성
3. Benefits List 생성
4. Feedbacks List 생성
5. VerificationLogs List 생성
6. UserActivities List 생성
7. Choice 값 설정
8. Lookup 관계 설정
9. 권한 설정
10. Power Apps 연결 테스트

---

# MVP Simplification Option

초기 구현이 너무 복잡하면
아래 3개 List만 먼저 만든다.

| List | Purpose |
|---|---|
| Vendors | 업체 |
| Benefits | 혜택 |
| Feedbacks | 피드백/신고 |

VerificationLogs와 UserActivities는
Phase 2에서 추가 가능하다.

---

# Design Principles

1. SharePoint List는 운영자가 이해할 수 있어야 한다.
2. 컬럼명은 Power Apps에서 읽기 쉬운 형태로 만든다.
3. Choice 값은 과도하게 늘리지 않는다.
4. Lookup은 필요한 경우에만 사용한다.
5. MVP에서는 단순성을 우선한다.