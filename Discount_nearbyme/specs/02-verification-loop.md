# Verification Loop

# Status

Draft

---

# Related Documents

- [[01-benefit-entity-schema]]
- [[04-ranking-engine]]
- [[09-admin-console]]
- [[10-notification-policy]]
- [[15-power-automate-flow]]
- [[18-operating-model]]

----

## Objective

혜택 정보가 지속적으로 유효한 상태를 유지하도록
검증 루프를 운영한다.

---

# Verification States

| State | Description |
|---|---|
| VERIFIED | 최근 검증 완료 |
| PENDING | 검증 필요 |
| EXPIRED | 기간 만료 |
| REPORTED | 사용자 오류 신고 |
| CLOSED | 업체 폐업 |
| UNKNOWN | 상태 불명 |

---

# Verification Sources

| Source | Reliability |
|---|---|
| 운영자 직접 확인 | HIGH |
| 업체 전화 확인 | HIGH |
| 사용자 피드백 | MEDIUM |
| 웹사이트 확인 | MEDIUM |
| 일정 기간 미검증 | LOW |

---

# Verification Rules

## Rule 1

모든 혜택은 마지막 검증일(last_verified_at)을 가진다.

---

## Rule 2

30일 이상 검증되지 않은 혜택은
자동으로 PENDING 상태로 변경한다.

---

## Rule 3

종료일(end_date)이 지나면
자동으로 EXPIRED 상태로 변경한다.

---

## Rule 4

사용자 신고가 누적되면
REPORTED 상태로 변경한다.

---

## Rule 5

운영자가 검증 완료 시
VERIFIED 상태로 변경한다.

---

# Verification Workflow

사용자 등록
→ 검증 필요(PENDING)
→ 운영자 검증
→ 검증 완료(VERIFIED)
→ 일정 기간 경과
→ 재검증 필요(PENDING)

---

# Automation Ideas

## Power Automate

- 만료 예정 혜택 Teams 알림
- 장기 미검증 혜택 알림
- 사용자 신고 발생 알림
- 운영자 검증 요청

---

# Design Principles

1. 오래된 정보는 자동으로 신뢰도를 낮춘다.
2. 사용자 피드백을 검증 루프에 반영한다.
3. 검증 상태는 사용자에게 투명하게 공개한다.
4. 검증 자동화를 우선 고려한다.