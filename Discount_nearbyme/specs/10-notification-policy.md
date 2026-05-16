# Notification Policy

# Status

Draft

---

# Related Documents

- [[02-verification-loop]]
- [[07-teams-architecture]]
- [[09-admin-console]]
- [[15-power-automate-flow]]
- [[18-operating-model]]

----

## Objective

Discount_nearbyme 서비스의
알림 정책 및 운영 이벤트 전달 구조를 정의한다.

---

# Notification Philosophy

알림은 단순 정보 전달이 아니라
운영 및 검증 루프를 유지하기 위한 핵심 시스템이다.

목표:
- 검증 누락 방지
- 운영 효율 향상
- 사용자 참여 유도
- 데이터 신뢰도 유지

---

# Notification Channels

| Channel | Usage |
|---|---|
| Microsoft Teams | 기본 운영 알림 |
| Power Automate | 자동화 트리거 |
| Email | 필요 시 보조 사용 |
| Power Apps In-App | 사용자 상태 표시 |

---

# Notification Types

| Type | Description |
|---|---|
| Verification Reminder | 검증 요청 |
| Expiration Alert | 만료 예정 |
| User Report Alert | 사용자 신고 |
| New Submission | 신규 제보 |
| Weekly Summary | 주간 요약 |
| System Alert | 시스템 오류 |

---

# Verification Reminder

## Trigger

- last_verified_at 기준 30일 경과
- 사용자 신고 발생
- 신규 혜택 등록

## Receiver

- Operator
- Reviewer

## Priority

HIGH

---

# Expiration Alert

## Trigger

- 종료일 14일 전
- 종료일 경과

## Receiver

- Operator

## Actions

- 기간 연장 검토
- 업체 재확인
- EXPIRED 처리

---

# User Report Alert

## Trigger

사용자 신고 발생 시

## Receiver

- Operator
- Reviewer

## Priority

HIGH

## Example Cases

- 할인 종료
- 허위 정보
- 위치 오류
- 폐업

---

# New Submission Notification

## Trigger

신규 혜택 제보 등록

## Receiver

- Operator

## Actions

- 검증 Queue 등록
- 검토 요청

---

# Weekly Summary

운영 현황 요약 제공

Contents:
- 신규 혜택 수
- 검증 완료 수
- 만료 처리 수
- 사용자 신고 수
- 인기 혜택 TOP10

---

# Teams Notification Strategy

## Recommended Usage

- Teams Channel Notification
- Adaptive Card
- Mention 기능 활용

---

# Notification Priority

| Priority | Meaning |
|---|---|
| HIGH | 즉시 확인 필요 |
| MEDIUM | 운영 확인 필요 |
| LOW | 참고용 |

---

# Anti-Spam Principles

1. 중복 알림 최소화
2. 중요 이벤트 우선
3. Summary 기반 묶음 제공
4. 과도한 Mention 사용 지양

---

# Future Enhancements

- 개인화 알림
- AI 기반 중요도 판단
- 사용자 관심 카테고리 알림
- 점심시간 추천 알림
- 지역 기반 Push

---

# Design Principles

1. 운영 루프 유지 목적 우선
2. Teams 중심 알림 구조 사용
3. 자동화 기반 운영 지향
4. 사용자 피로도 최소화
5. 중요 이벤트 중심 설계