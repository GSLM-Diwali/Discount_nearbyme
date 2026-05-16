# KPI And Success Metrics

# Status

Draft

---

# Related Documents

- [[04-ranking-engine]]
- [[11-mvp-scope]]
- [[12-roadmap]]
- [[18-operating-model]]

----

## Objective

Discount_nearbyme MVP 및 파일럿 운영의
성과를 판단하기 위한 핵심 지표를 정의한다.

---

# Measurement Philosophy

본 서비스의 성공은 단순 방문자 수가 아니라
"유효한 혜택 데이터가 지속적으로 유지되고 실제 사용되는가"로 판단한다.

---

# KPI Categories

| Category | Description |
|---|---|
| Data Coverage | 혜택 데이터 확보 수준 |
| Data Quality | 데이터 정확도 및 검증 수준 |
| User Engagement | 사용자 참여도 |
| Operational Efficiency | 운영 효율성 |
| Business Value | 실질 혜택 가치 |

---

# 1. Data Coverage Metrics

| Metric | Definition | MVP Target |
|---|---|---|
| Registered Vendors | 등록 업체 수 | 30+ |
| Registered Benefits | 등록 혜택 수 | 50+ |
| Category Coverage | 카테고리 수 | 5+ |
| Area Coverage | 권역 수 | 1+ |

---

# 2. Data Quality Metrics

| Metric | Definition | MVP Target |
|---|---|---|
| Verified Ratio | VERIFIED 혜택 비율 | 70%+ |
| Expired Ratio | 만료 혜택 비율 | 10% 이하 |
| Pending Ratio | 검증 대기 비율 | 20% 이하 |
| Invalid Report Rate | 유효하지 않다는 신고 비율 | 추적 |

---

# 3. User Engagement Metrics

| Metric | Definition | MVP Target |
|---|---|---|
| Active Users | 파일럿 기간 내 사용자 수 | 50+ |
| Feedback Count | 사용자 피드백 수 | 30+ |
| New Submissions | 신규 제보 수 | 10+ |
| Favorites | 즐겨찾기 수 | 추적 |
| Map Clicks | 지도/길찾기 클릭 수 | 추적 |

---

# 4. Operational Efficiency Metrics

| Metric | Definition | MVP Target |
|---|---|---|
| Report Handling Lead Time | 신고 처리 리드타임 | 3영업일 이내 |
| Verification Lead Time | 신규 제보 검증 리드타임 | 5영업일 이내 |
| Expiration Handling Rate | 만료 예정 처리율 | 80%+ |
| Weekly Admin Workload | 주간 운영 소요시간 | 추적 |

---

# 5. Business Value Metrics

| Metric | Definition | MVP Target |
|---|---|---|
| Estimated Savings | 사용자가 체감한 절감액 | 추정 |
| Benefit Usage Count | 실제 사용 피드백 수 | 추적 |
| High Value Benefit Count | 고가치 혜택 수 | 추적 |
| Repeat Usage | 반복 사용 추정 | 추적 |

---

# KPI Dashboard Candidate

초기에는 Power Apps 또는 SharePoint View로 관리하고,
향후 Power BI 연계를 고려한다.

Dashboard Widgets:
- Total Benefits
- Verified Ratio
- Pending Verification
- User Reports
- New Submissions
- Popular Benefits
- Expiring Soon

---

# Reporting Cadence

| Report | Frequency | Audience |
|---|---|---|
| Weekly Operation Summary | Weekly | Operator |
| Pilot Review | Monthly | Admin / Sponsor |
| Data Quality Review | Monthly | Operator |
| Expansion Review | End of Pilot | Decision Maker |

---

# MVP Success Criteria

MVP는 아래 조건을 만족하면 성공으로 판단한다.

1. 50개 이상 혜택 등록
2. 70% 이상 VERIFIED 유지
3. 사용자 피드백 30건 이상 확보
4. 신고 처리 리드타임 3영업일 이내
5. 운영자가 주간 단위로 관리 가능
6. Teams 내에서 사용 가능

---

# Failure Signals

아래 신호가 발생하면 운영 모델 재설계가 필요하다.

| Signal | Meaning |
|---|---|
| VERIFIED 비율 하락 | 검증 루프 약화 |
| 신고 미처리 증가 | 운영자 부담 증가 |
| 사용자 피드백 부족 | 사용 가치 부족 |
| 데이터 중복 증가 | 입력 구조 문제 |
| 만료 혜택 다수 노출 | 자동화 실패 |

---

# Design Principles

1. Vanity Metric보다 운영 품질 지표를 우선한다.
2. 데이터 신뢰도를 핵심 KPI로 둔다.
3. 사용자 참여는 피드백과 제보 중심으로 측정한다.
4. 운영 리드타임을 반드시 추적한다.
5. 확장 여부는 KPI 기반으로 판단한다.