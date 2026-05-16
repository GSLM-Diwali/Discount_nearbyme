# User Flow

# Status

Draft

---

# Related Documents

- [[05-map-display-policy]]
- [[11-mvp-scope]]
- [[14-power-apps-screen-design]]

----

## Objective

사용자가 회사 주변 혜택 정보를
쉽게 탐색하고 검증에 참여할 수 있도록
핵심 사용자 흐름을 정의한다.

---

# User Types

| User Type | Description |
|---|---|
| General User | 일반 사용자 |
| Contributor | 혜택 제보 사용자 |
| Operator | 운영 관리자 |

---

# Main User Journey

앱 진입
→ 지도/리스트 확인
→ 혜택 선택
→ 상세 정보 확인
→ 혜택 사용
→ 피드백 또는 신고
→ 검증 루프 반영

---

# Core User Flows

## Flow 1 — Nearby Discovery

앱 실행
→ 현재 위치 확인
→ 주변 혜택 표시
→ 지도 또는 리스트 탐색
→ 상세 페이지 진입

---

## Flow 2 — Search

검색창 입력
→ 업체명/카테고리 검색
→ 필터 적용
→ 결과 리스트 표시

---

## Flow 3 — Benefit Detail

혜택 상세 진입
→ 할인 조건 확인
→ 사용 가능 여부 확인
→ 위치 및 영업시간 확인
→ 길찾기 연결

---

## Flow 4 — User Verification

혜택 사용 후
→ 사용 가능/불가 선택
→ 코멘트 입력 가능
→ 검증 상태 반영

---

## Flow 5 — User Report

정보 오류 발견
→ 신고 버튼 클릭
→ 오류 유형 선택
→ 운영자 검토 요청

---

## Flow 6 — New Benefit Submission

신규 혜택 제보
→ 업체 정보 입력
→ 혜택 정보 입력
→ 사진 첨부 가능
→ 검증 대기 상태 등록

---

# Operator Flow

운영자 로그인
→ 검증 필요 목록 확인
→ 업체 검증 수행
→ VERIFIED 상태 변경
→ 만료 혜택 정리

---

# Navigation Structure

| Menu | Description |
|---|---|
| Home | 주변 혜택 |
| Map | 지도 보기 |
| Ranking | 인기 혜택 |
| Submit | 혜택 제보 |
| My Activity | 내 제보/피드백 |
| Admin | 운영자 메뉴 |

---

# Mobile UX Principles

1. 최소 클릭 구조 유지
2. 지도/리스트 빠른 전환 제공
3. 하단 슬라이딩 카드 사용 고려
4. 한 손 사용성 우선
5. 빠른 신고 기능 제공

---

# Teams Integration Ideas

- Teams Tab 형태 제공
- Teams 로그인 연동
- Teams 알림 연계
- 사내 그룹 기반 권역 추천

---

# Future Enhancements

- 즐겨찾기
- AI 추천
- 점심 추천
- 팀별 인기 혜택
- 사용자 레벨 시스템
- 스탬프/리워드