# Operating Model

# Status

Draft

---

# Related Documents

- [[02-verification-loop]]
- [[09-admin-console]]
- [[10-notification-policy]]
- [[15-power-automate-flow]]
- [[17-kpi-and-success-metrics]]

----

## Objective

Discount_nearbyme 서비스를
지속적으로 운영하기 위한 역할, 프로세스,
운영 주기 및 책임 구조를 정의한다.

---

# Operating Philosophy

Discount_nearbyme는
단순 게시판이 아니라
"지속적으로 검증되는 운영형 데이터 플랫폼"을 목표로 한다.

따라서:
- 데이터 품질 유지
- 검증 루프 유지
- 운영 책임 명확화
- 사용자 참여 유도

를 핵심 운영 원칙으로 한다.

---

# Core Operating Roles

| Role | Responsibility |
|---|---|
| General User | 혜택 조회 및 피드백 |
| Contributor | 신규 혜택 제보 |
| Operator | 검증 및 데이터 관리 |
| Reviewer | 신고 검토 |
| Admin | 시스템 운영 및 정책 관리 |
| Sponsor | 서비스 방향성 및 지원 |

---

# Main Operational Activities

| Activity | Description |
|---|---|
| Benefit Registration | 신규 혜택 등록 |
| Verification | 혜택 유효성 검증 |
| Expiration Review | 만료 예정 관리 |
| User Report Handling | 사용자 신고 처리 |
| Data Cleanup | 중복/오류 데이터 정리 |
| KPI Monitoring | 운영 지표 확인 |

---

# Operational Cycle

## Daily

- 신규 제보 확인
- 사용자 신고 확인
- 긴급 수정 처리

---

## Weekly

- 장기 미검증 혜택 검토
- 만료 예정 혜택 확인
- 운영 Summary 확인
- 데이터 품질 점검

---

## Monthly

- KPI Review
- 권역별 데이터 품질 점검
- 운영 정책 개선
- 사용자 피드백 분석

---

# Verification Operating Model

## Verification Sources

| Source | Reliability |
|---|---|
| 운영자 전화 확인 | HIGH |
| 직접 방문 | HIGH |
| 사용자 피드백 | MEDIUM |
| 웹사이트 확인 | MEDIUM |
| 장기 미검증 | LOW |

---

# Verification SLA

| Event | SLA |
|---|---|
| 신규 제보 검토 | 5영업일 이내 |
| 사용자 신고 처리 | 3영업일 이내 |
| 만료 예정 검토 | 종료일 이전 |
| 긴급 오류 수정 | 1영업일 이내 |

---

# Queue-Based Operations

운영자는 Queue 기반으로 업무를 처리한다.

## Queues

- New Submission Queue
- Verification Queue
- User Report Queue
- Expiration Queue
- Data Cleanup Queue

---

# User Participation Model

사용자 참여를 적극 활용한다.

Examples:
- 사용 가능 여부 피드백
- 정보 오류 신고
- 신규 혜택 제보

---

# Data Quality Strategy

## Main Principles

1. VERIFIED 상태 우선 노출
2. 장기 미검증 자동 PENDING 처리
3. 신고 누적 시 재검증
4. 만료 혜택 자동 숨김 고려

---

# Escalation Model

운영자가 처리하기 어려운 경우
Admin 또는 Sponsor에게 Escalation 가능

Examples:
- 반복 허위 정보
- 정책 충돌
- 권한 문제
- 시스템 이슈

---

# Governance Strategy

## MVP Stage

- 소규모 운영
- 수작업 일부 허용
- 운영자 중심 검증

---

## Growth Stage

- 자동화 확대
- KPI 기반 운영
- 권역 확장
- 운영 정책 체계화

---

# Communication Model

## Teams Usage

운영 관련 커뮤니케이션은
Teams 기반으로 수행한다.

Examples:
- 운영 채널
- 검증 알림
- 주간 운영 요약
- 신고 처리 논의

---

# Success Conditions

운영 모델은 아래 조건을 만족해야 한다.

1. 운영자가 과부하되지 않는다.
2. 데이터 품질이 유지된다.
3. 사용자 참여가 지속된다.
4. 검증 루프가 동작한다.
5. Teams 내에서 자연스럽게 사용된다.

---

# Failure Signals

| Signal | Meaning |
|---|---|
| 검증 Queue 누적 | 운영 과부하 |
| 신고 미처리 증가 | 운영 리소스 부족 |
| VERIFIED 비율 하락 | 품질 저하 |
| 사용자 참여 감소 | 서비스 가치 감소 |
| 데이터 중복 증가 | 운영 프로세스 문제 |

---

# Future Enhancements

- AI 검증 지원
- 자동 Duplicate Detection
- 운영 KPI Dashboard
- 운영자 Assignment
- Approval Workflow
- Reward System

---

# Design Principles

1. 운영 가능한 범위 내에서 시작한다.
2. 데이터 품질을 최우선으로 둔다.
3. 운영자 부담을 지속적으로 관리한다.
4. 사용자 참여를 검증 루프에 활용한다.
5. Teams 중심 운영을 유지한다.