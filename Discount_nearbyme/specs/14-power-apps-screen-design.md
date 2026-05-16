# Power Apps Screen Design

# Status

Draft

---

# Related Documents

- [[06-user-flow]]
- [[08-sharepoint-list-schema]]
- [[09-admin-console]]
- [[11-mvp-scope]]
- [[15-power-automate-flow]]

----

## Objective

Discount_nearbyme MVP를 Power Apps로 구현하기 위한
주요 화면 구조와 화면별 기능을 정의한다.

---

# Design Philosophy

MVP 화면은 복잡한 앱보다
"조회, 제보, 검증, 관리"를 빠르게 수행하는
단순한 업무형 앱 구조를 우선한다.

---

# App Type

초기 MVP는 Canvas App을 우선 고려한다.

Reason:
- 빠른 화면 구성 가능
- SharePoint List 연동 용이
- Teams 탭 배포 가능
- 모바일/데스크톱 대응 가능

---

# Main Screens

| Screen | Purpose |
|---|---|
| Home Screen | 주요 혜택 및 메뉴 진입 |
| Benefit List Screen | 혜택 목록 조회 |
| Benefit Detail Screen | 혜택 상세 확인 |
| Submit Benefit Screen | 신규 혜택 제보 |
| Feedback Screen | 사용 가능/불가 피드백 |
| Admin Dashboard Screen | 운영 현황 요약 |
| Admin Benefit Management Screen | 혜택 관리 |
| Verification Queue Screen | 검증 필요 항목 관리 |
| User Report Screen | 사용자 신고 처리 |

---

# 1. Home Screen

## Purpose

사용자가 앱에 진입했을 때
주요 혜택과 메뉴를 빠르게 확인한다.

## Components

- App title
- Search bar
- Category quick filter
- Nearby benefit section
- Recently verified section
- Popular benefit section
- Navigation buttons

## Primary Actions

- 혜택 검색
- 카테고리 선택
- 혜택 상세 진입
- 신규 제보 진입

---

# 2. Benefit List Screen

## Purpose

사용자가 조건에 맞는 혜택을 탐색한다.

## Components

- Search input
- Category filter
- Area filter
- Verification status filter
- Sort option
- Benefit card list

## Benefit Card Fields

- Vendor Name
- Benefit Title
- Category
- Area
- Verification Status
- Expiration Date
- Short Description

## Primary Actions

- 상세 보기
- 즐겨찾기
- 신고
- 지도 링크 열기

---

# 3. Benefit Detail Screen

## Purpose

혜택 사용 전 상세 조건과 위치를 확인한다.

## Components

- Vendor name
- Benefit title
- Benefit description
- Discount condition
- Address
- Business hours
- Verification status
- Last verified date
- Map link
- Feedback buttons

## Primary Actions

- 사용 가능 피드백
- 사용 불가 피드백
- 정보 오류 신고
- 길찾기 열기

---

# 4. Submit Benefit Screen

## Purpose

사용자가 신규 혜택을 제보한다.

## Input Fields

| Field | Required |
|---|---|
| Vendor Name | Yes |
| Category | Yes |
| Address | Yes |
| Benefit Title | Yes |
| Benefit Description | Yes |
| Discount Type | No |
| Discount Value | No |
| Condition Text | No |
| End Date | No |
| Attachment | No |

## Submit Behavior

신규 제보는 기본적으로 PENDING 상태로 등록한다.

---

# 5. Feedback Screen

## Purpose

사용자가 혜택 사용 가능 여부 또는 오류를 제보한다.

## Feedback Types

- VALID
- INVALID
- REPORT
- COMMENT

## Primary Actions

- 피드백 저장
- Benefit 상태 업데이트 트리거
- 운영자 알림 트리거

---

# 6. Admin Dashboard Screen

## Purpose

운영자가 전체 운영 상태를 확인한다.

## Dashboard Cards

- Total Benefits
- Verified Benefits
- Pending Verification
- Expiring Soon
- User Reports
- New Submissions

---

# 7. Admin Benefit Management Screen

## Purpose

운영자가 혜택 정보를 수정 및 관리한다.

## Functions

- 혜택 조회
- 혜택 수정
- 혜택 비활성화
- 상태 변경
- 종료일 수정
- 검증 완료 처리

---

# 8. Verification Queue Screen

## Purpose

검증이 필요한 혜택을 Queue 기반으로 관리한다.

## Queue Sources

- 신규 제보
- 장기 미검증
- 사용자 신고
- 만료 임박

## Actions

- VERIFIED 처리
- EXPIRED 처리
- RECHECK 유지
- HIDDEN 처리

---

# 9. User Report Screen

## Purpose

사용자 신고를 운영자가 검토한다.

## Report Types

- 혜택 종료
- 위치 오류
- 업체 폐업
- 조건 오류
- 기타

## Actions

- 신고 확인
- 혜택 수정
- 검증 Queue 이동
- 신고 종료

---

# Navigation Structure

Home
→ Benefit List
→ Benefit Detail
→ Feedback

Home
→ Submit Benefit

Admin Dashboard
→ Benefit Management
→ Verification Queue
→ User Report

---

# UX Principles

1. 사용자 화면과 운영자 화면을 분리한다.
2. MVP에서는 화면 수를 과도하게 늘리지 않는다.
3. 리스트 기반 탐색을 우선 구현한다.
4. 지도는 링크 또는 제한적 임베딩으로 시작한다.
5. 관리자 화면은 Queue 중심으로 설계한다.
6. Teams 내 사용성을 우선 고려한다.

---

# MVP Screen Priority

## Priority 1

- Home Screen
- Benefit List Screen
- Benefit Detail Screen
- Submit Benefit Screen

## Priority 2

- Feedback Screen
- Admin Benefit Management Screen
- Verification Queue Screen

## Priority 3

- Admin Dashboard Screen
- User Report Screen
- Map enhancement

---

# Future Enhancements

- Full map view
- Sliding card UI
- Personalized home
- Adaptive Card interaction
- QR or coupon view
- AI recommendation panel