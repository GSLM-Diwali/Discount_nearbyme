# Teams Architecture

# Status

Draft

---

# Related Documents

- [[10-notification-policy]]
- [[13-security-and-governance]]
- [[14-power-apps-screen-design]]
- [[15-power-automate-flow]]

----

## Objective

Discount_nearbyme 서비스를 Microsoft Teams 기반 내부 플랫폼으로 운영하기 위한 시스템 구조를 정의한다.

---

# Platform Direction

초기 MVP는 Microsoft 365 및 Teams 환경 내부에서 운영한다.

목표:
- 사내 보안 정책 준수
- 빠른 MVP 구축
- 운영 복잡도 최소화
- Teams 사용자 경험 활용

---

# High Level Architecture

User
→ Microsoft Teams
→ Power Apps
→ Dataverse for Teams
→ Power Automate
→ Teams Notification

---

# Core Components

| Component | Role |
|---|---|
| Microsoft Teams | 사용자 진입점 |
| Power Apps | 사용자 화면 및 앱 로직 |
| Dataverse for Teams | 혜택 데이터 저장소 |
| Power Automate | 검증/만료/신고 알림 자동화 |
| SharePoint | 첨부파일 및 이미지 저장 |
| Microsoft Entra ID | 인증 및 권한 관리 |

---

# User Access Model

| User Type | Permission |
|---|---|
| General User | 조회 및 피드백 |
| Contributor | 혜택 제보 |
| Operator | 검증 및 관리 |
| Admin | 시스템 설정 |

---

# Teams App Structure

| Tab | Description |
|---|---|
| Nearby Benefits | 지도/리스트 기반 주변 혜택 |
| Ranking | 인기 혜택 및 추천 혜택 |
| Submit Benefit | 신규 혜택 제보 |
| My Activity | 내 제보 및 피드백 |
| Admin Console | 운영자 관리 화면 |

---

# Authentication

Microsoft 365 계정을 기반으로 인증한다.

- 별도 회원가입 없음
- Teams 로그인 세션 활용
- 조직 계정 기반 접근 제어
- 운영자 권한은 보안 그룹 기반 관리

---

# Data Storage

## Primary Storage

Dataverse for Teams 사용

Primary tables:
- Vendor
- Benefit
- Feedback
- Verification Log
- User Activity

---

# File Storage

SharePoint 기반 저장을 고려한다.

Examples:
- 업체 사진
- 제보 첨부파일
- 영수증 이미지
- 제휴 증빙 문서

---

# Automation

## Power Automate Usage

| Workflow | Description |
|---|---|
| Expiration Alert | 만료 예정 혜택 알림 |
| Verification Reminder | 장기 미검증 혜택 재확인 요청 |
| User Report Alert | 사용자 신고 발생 알림 |
| Weekly Summary | 운영자용 주간 요약 |
| New Submission Alert | 신규 제보 발생 알림 |

---

# Security Principles

1. 외부 공개 서비스로 시작하지 않는다.
2. Microsoft 365 권한 체계를 우선 활용한다.
3. 사용자 권한별 접근 범위를 분리한다.
4. 운영자 검증 및 변경 로그를 남긴다.
5. 개인정보 및 민감정보 저장을 최소화한다.
6. 업체/혜택 데이터는 내부 사용 목적으로 제한한다.

---

# Scalability Considerations

## MVP

- Teams + Power Apps
- Dataverse for Teams
- Power Automate
- SharePoint Attachment

## Future Expansion

- SharePoint Framework Teams Tab
- Azure API
- External Map API
- Power BI Dashboard
- AI Recommendation Engine

---

# Design Principles

1. 사내 배포 안정성을 우선한다.
2. 개발 난이도를 낮추기 위해 Low-code 우선 접근한다.
3. 보안 검토 부담을 최소화한다.
4. 향후 고도화를 고려하되 MVP는 단순하게 유지한다.
5. 사용자 경험은 Teams 안에서 완결되는 구조를 우선한다.