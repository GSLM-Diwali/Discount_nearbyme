# MVP Scope

# Status

Draft

---

# Related Documents

- [[12-roadmap]]
- [[14-power-apps-screen-design]]
- [[17-kpi-and-success-metrics]]

----

## Objective

Discount_nearbyme의 초기 MVP 범위를 정의하여
과도한 기능 확장을 방지하고 빠른 검증 가능한 제품을 만든다.

---

# MVP Goal

회사 주변 혜택 정보를
수집, 조회, 검증, 신고할 수 있는
Teams 기반 내부 서비스를 구축한다.

---

# MVP Platform

초기 MVP는 아래 구조를 기준으로 한다.

Microsoft Teams
→ Power Apps
→ SharePoint List
→ Power Automate

---

# In Scope

## 1. Benefit Discovery

사용자가 주변 혜택을 조회할 수 있다.

Included:
- 혜택 리스트
- 카테고리 필터
- 권역 필터
- 검증 상태 표시
- 혜택 상세 보기

---

## 2. Vendor & Benefit Data Management

운영자가 업체와 혜택 정보를 관리할 수 있다.

Included:
- 업체 등록
- 혜택 등록
- 혜택 수정
- 혜택 비활성화
- 만료일 관리

---

## 3. Verification Loop

혜택 유효성을 관리한다.

Included:
- 검증 상태 관리
- 최종 검증일 관리
- 만료 예정 확인
- 신고 기반 재검증

---

## 4. User Feedback

사용자가 혜택 사용 가능 여부를 피드백할 수 있다.

Included:
- 사용 가능
- 사용 불가
- 정보 오류 신고
- 코멘트 입력

---

## 5. Admin Console

운영자가 데이터 품질을 관리할 수 있다.

Included:
- 검증 필요 목록
- 신고 목록
- 만료 예정 목록
- 운영 로그 확인

---

## 6. Notification

운영자에게 주요 이벤트를 알린다.

Included:
- 신규 제보 알림
- 신고 발생 알림
- 만료 예정 알림
- 장기 미검증 알림

---

# Out of Scope

MVP에서는 아래 기능을 제외한다.

| Feature | Reason |
|---|---|
| AI 추천 | 초기 데이터 부족 |
| 개인화 추천 | 사용자 행동 데이터 축적 필요 |
| 외부 공개 웹서비스 | 보안 검토 부담 |
| 결제/쿠폰 발급 | 운영 복잡도 증가 |
| 업체 셀프 등록 | 검증 체계 선행 필요 |
| 복잡한 랭킹 알고리즘 | MVP에서는 단순 점수 우선 |
| Native Mobile App | Teams/Power Apps 우선 |
| Dataverse | 라이선스/권한 리스크 |
| Azure SQL | 초기 MVP 대비 과도함 |

---

# MVP Success Criteria

| Metric | Target |
|---|---|
| 초기 등록 혜택 수 | 50개 이상 |
| 초기 등록 업체 수 | 30개 이상 |
| VERIFIED 비율 | 70% 이상 |
| 사용자 피드백 | 파일럿 기간 30건 이상 |
| 신고 처리 리드타임 | 3영업일 이내 |
| 만료 혜택 자동 식별 | 가능 |
| 운영자 수작업 관리 가능성 | 가능 |

---

# MVP User Groups

| Group | Description |
|---|---|
| Pilot Users | 초기 테스트 사용자 |
| Operators | 혜택 검증 담당자 |
| Admins | 시스템 관리 담당자 |

---

# MVP Data Scope

초기 데이터 범위:

- 회사 기준 반경 500m~1km
- 식당
- 카페
- 병원/약국
- 운동시설
- 생활편의시설

---

# MVP UX Scope

초기 화면:

1. Home
2. Benefit List
3. Benefit Detail
4. Submit Benefit
5. Admin Console

지도 화면은 MVP에서 단순 위치 링크 또는 제한적 지도 표시로 시작할 수 있다.

---

# MVP Build Priority

## Priority 1

- SharePoint List 생성
- Power Apps 기본 CRUD
- 혜택 리스트 화면
- 관리자 등록 화면

## Priority 2

- 검증 상태 관리
- 사용자 신고
- Power Automate 알림

## Priority 3

- 지도 연동
- 랭킹 표시
- 주간 운영 요약

---

# Design Principles

1. 작게 시작한다.
2. 검증 가능한 기능부터 만든다.
3. 운영자가 관리 가능한 구조를 우선한다.
4. AI/추천/고도화 기능은 후순위로 둔다.
5. Teams 내부 사용성을 우선한다.