# Benefit Entity Schema

# Status

Draft

---

# Related Documents

- [[02-verification-loop]]
- [[03-database-schema]]
- [[04-ranking-engine]]
- [[08-sharepoint-list-schema]]
- [[17-kpi-and-success-metrics]]

-----

## Objective

회사 주변 할인 및 혜택 정보를 구조화하여
지도 기반 탐색 및 검증 루프 운영이 가능하도록 설계한다.

---

# Core Entities

## Vendor

업체 기본 정보

| Field | Type | Description |
|---|---|---|
| vendor_id | UUID | 업체 고유 ID |
| vendor_name | String | 업체명 |
| category | String | 업종 |
| address | String | 주소 |
| latitude | Float | 위도 |
| longitude | Float | 경도 |
| phone | String | 전화번호 |
| business_hours | String | 영업시간 |
| status | Enum | ACTIVE / CLOSED / VERIFY_REQUIRED |

---

## Benefit

할인/혜택 정보

| Field | Type | Description |
|---|---|---|
| benefit_id | UUID | 혜택 ID |
| vendor_id | UUID | 연결 업체 |
| benefit_title | String | 혜택명 |
| benefit_description | Text | 혜택 설명 |
| discount_type | Enum | PERCENT / FIXED / SERVICE |
| discount_value | Number | 할인값 |
| condition_text | Text | 사용 조건 |
| start_date | Date | 시작일 |
| end_date | Date | 종료일 |
| verification_status | Enum | VERIFIED / PENDING / EXPIRED |
| last_verified_at | Timestamp | 마지막 검증일 |

---

## Feedback

사용자 검증 피드백

| Field | Type | Description |
|---|---|---|
| feedback_id | UUID | 피드백 ID |
| benefit_id | UUID | 혜택 ID |
| feedback_type | Enum | VALID / INVALID / REPORT |
| comment | Text | 사용자 의견 |
| created_at | Timestamp | 등록일 |

---

# Initial Design Principles

1. 모든 혜택은 검증 상태를 가져야 한다.
2. 지도 표시를 위해 위도/경도가 필수이다.
3. 할인 정보는 기간 기반으로 관리한다.
4. 사용자 피드백을 검증 루프에 반영한다.
5. 권역 기반 필터링이 가능해야 한다.