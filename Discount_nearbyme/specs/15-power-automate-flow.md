# Power Automate Flow

# Status

Draft

---

# Related Documents

- [[02-verification-loop]]
- [[08-sharepoint-list-schema]]
- [[09-admin-console]]
- [[10-notification-policy]]
- [[13-security-and-governance]]
- [[18-operating-model]]

----

## Objective

Discount_nearbyme MVP의
검증, 만료, 신고, 제보 알림을 자동화하기 위한
Power Automate Flow 구조를 정의한다.

---

# Automation Philosophy

자동화는 복잡한 업무를 완전히 대체하기보다
운영자가 놓치기 쉬운 검증 이벤트를 알려주는 역할을 우선한다.

---

# Core Flows

| Flow | Purpose |
|---|---|
| New Submission Alert | 신규 혜택 제보 알림 |
| User Report Alert | 사용자 신고 알림 |
| Expiration Alert | 만료 예정 알림 |
| Verification Reminder | 장기 미검증 알림 |
| Weekly Summary | 주간 운영 요약 |
| Status Update Log | 상태 변경 기록 |

---

# Flow 1 — New Submission Alert

## Trigger

SharePoint List: Benefit  
When an item is created

## Condition

SourceType = USER  
VerificationStatus = PENDING

## Actions

1. Teams 운영 채널에 알림 전송
2. Verification Queue에 표시
3. 필요 시 Operator에게 Mention

## Output

- 신규 제보 알림
- 검증 필요 상태 유지

---

# Flow 2 — User Report Alert

## Trigger

SharePoint List: Feedback  
When an item is created

## Condition

FeedbackType = REPORT or INVALID

## Actions

1. Teams 운영 채널 알림
2. 해당 Benefit의 VerificationStatus를 REPORTED로 변경
3. VerificationLog 생성
4. 운영자 검토 요청

## Output

- 신고 알림
- 혜택 재검증 Queue 등록

---

# Flow 3 — Expiration Alert

## Trigger

Scheduled flow  
Daily 09:00

## Condition

Benefit.EndDate <= Today + 14 days  
BenefitStatus = ACTIVE

## Actions

1. 만료 예정 목록 조회
2. Teams 운영 채널 요약 전송
3. 필요 시 VerificationStatus를 PENDING으로 변경

## Output

- 만료 예정 혜택 알림

---

# Flow 4 — Auto Expire Benefit

## Trigger

Scheduled flow  
Daily 09:10

## Condition

Benefit.EndDate < Today  
IsAlwaysOn = false  
BenefitStatus = ACTIVE

## Actions

1. BenefitStatus를 HIDDEN 또는 EXPIRED로 변경
2. VerificationStatus를 EXPIRED로 변경
3. VerificationLog 생성

## Output

- 만료 혜택 자동 처리

---

# Flow 5 — Verification Reminder

## Trigger

Scheduled flow  
Weekly Monday 09:00

## Condition

LastVerifiedAt <= Today - 30 days  
BenefitStatus = ACTIVE

## Actions

1. 장기 미검증 혜택 목록 조회
2. Teams 운영 채널에 요약 전송
3. VerificationStatus를 PENDING으로 변경

## Output

- 장기 미검증 혜택 재확인 요청

---

# Flow 6 — Weekly Summary

## Trigger

Scheduled flow  
Every Friday 16:00

## Contents

- 신규 제보 수
- 신규 신고 수
- 검증 완료 수
- 만료 예정 수
- VERIFIED 비율
- 인기 혜택 TOP 10

## Actions

1. SharePoint List 데이터 집계
2. Teams 운영 채널에 요약 전송

## Output

- 주간 운영 리포트

---

# Flow 7 — Status Update Log

## Trigger

SharePoint List: Benefit  
When an item is modified

## Condition

VerificationStatus or BenefitStatus changed

## Actions

1. 변경 전/후 상태 기록
2. VerificationLog 또는 ActivityLog 생성
3. 변경자 정보 기록

## Output

- 상태 변경 이력 저장

---

# Teams Notification Format

## Basic Message

- Event Type
- Benefit Title
- Vendor Name
- Current Status
- Required Action
- Link to Power Apps screen

---

# Adaptive Card Candidate

향후 고도화 시 Adaptive Card를 활용한다.

Actions:
- Mark as Verified
- Mark as Expired
- Open Detail
- Assign Operator

---

# Error Handling

## Basic Policy

1. Flow 실패 시 운영자에게 알림
2. 실패 로그 기록
3. 재실행 가능하도록 설계

---

# Flow Priority

## Priority 1

- New Submission Alert
- User Report Alert
- Expiration Alert

## Priority 2

- Verification Reminder
- Auto Expire Benefit

## Priority 3

- Weekly Summary
- Status Update Log

---

# Design Principles

1. Scheduled Flow와 Event-based Flow를 분리한다.
2. 초기 MVP에서는 알림 중심으로 단순하게 설계한다.
3. 자동 상태 변경은 보수적으로 적용한다.
4. 운영자가 최종 확인할 수 있는 구조를 유지한다.
5. Teams 알림은 과도하게 발생하지 않도록 한다.