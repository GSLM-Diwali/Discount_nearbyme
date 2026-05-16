# Admin Console

# Status

Draft

---

# Related Documents

- [[02-verification-loop]]
- [[10-notification-policy]]
- [[14-power-apps-screen-design]]
- [[15-power-automate-flow]]
- [[18-operating-model]]

----

## Objective

운영자가 혜택 데이터를 지속적으로 검증 및 관리할 수 있도록
관리자 기능 구조를 정의한다.

---

# Admin Philosophy

Discount_nearbyme는
"운영 중심 데이터 플랫폼" 성격을 가진다.

따라서 Admin Console은
단순 관리화면이 아니라
데이터 품질 유지 시스템 역할을 수행해야 한다.

---

# Admin Roles

| Role | Description |
|---|---|
| Operator | 혜택 검증 및 수정 |
| Admin | 시스템 및 권한 관리 |
| Reviewer | 사용자 신고 검토 |
| Auditor | 운영 이력 확인 |

---

# Main Admin Menus

| Menu | Description |
|---|---|
| Dashboard | 운영 현황 요약 |
| Benefit Management | 혜택 관리 |
| Vendor Management | 업체 관리 |
| Verification Queue | 검증 필요 목록 |
| User Reports | 사용자 신고 처리 |
| Expiration Management | 만료 예정 관리 |
| Activity Logs | 운영 로그 |
| Settings | 시스템 설정 |

---

# Dashboard

운영 현황을 요약 표시한다.

Widgets:
- 전체 혜택 수
- VERIFIED 비율
- 만료 예정 건수
- 신규 제보 수
- 사용자 신고 수
- 최근 검증 활동

---

# Benefit Management

운영자가 혜택 정보를 관리한다.

Functions:
- 생성
- 수정
- 비활성화
- 삭제
- 검증 상태 변경
- 기간 수정
- 카테고리 수정

---

# Vendor Management

업체 기본 정보를 관리한다.

Functions:
- 업체 등록
- 업체 상태 변경
- 위치 수정
- 권역 변경
- 중복 업체 처리

---

# Verification Queue

검증 필요 항목을 관리한다.

Queue Conditions:
- 장기 미검증
- 사용자 신고 발생
- 신규 제보
- 만료 임박

Actions:
- VERIFIED 처리
- RECHECK 요청
- EXPIRED 처리
- CLOSED 처리

---

# User Reports

사용자 신고를 검토한다.

Report Types:
- 혜택 종료
- 정보 오류
- 위치 오류
- 업체 폐업
- 허위 정보

---

# Expiration Management

만료 예정 혜택을 관리한다.

Functions:
- 종료일 확인
- 업체 재확인
- 기간 연장
- EXPIRED 처리

---

# Activity Logs

운영 변경 이력을 저장한다.

Tracked Events:
- 혜택 수정
- 상태 변경
- 검증 처리
- 신고 처리
- 삭제 작업

---

# Notification Integration

## Teams Notifications

Examples:
- 신규 신고 발생
- 검증 요청
- 만료 예정
- 신규 제보

---

# Admin UX Principles

1. 검증 작업을 최소 클릭으로 수행한다.
2. 상태 기반 Queue 중심 UX 사용.
3. 중요 작업은 로그를 남긴다.
4. 모바일보다는 Desktop 운영 우선.
5. Teams 내부 사용성을 고려한다.

---

# Future Enhancements

- Bulk Update
- CSV Upload
- AI Validation Support
- Duplicate Detection
- Operator KPI Dashboard
- Approval Workflow

---

# Design Principles

1. 운영 효율성을 최우선한다.
2. 데이터 품질 유지에 집중한다.
3. 검증 중심 운영 구조를 유지한다.
4. 사용자 신고를 적극 반영한다.
5. 변경 이력 추적 가능성을 확보한다.