# Map Display Policy

# Status

Draft

---

# Related Documents

- [[06-user-flow]]
- [[11-mvp-scope]]
- [[14-power-apps-screen-design]]

---

## Objective

Discount_nearbyme 서비스에서
혜택 위치 정보를 어떻게 사용자에게 표시할지 정의한다.

본 문서는:
- 지도 표시 정책
- 위치 UX
- 권역 기반 노출
- MVP 지도 전략

을 정의한다.

---

# Map Philosophy

지도는 단순 시각화가 아니라:

- 사용자 접근성
- 근거리 탐색
- 점심시간 활용성
- 실제 방문 가능성

을 높이는 것을 목표로 한다.

---

# MVP Map Strategy

초기 MVP에서는
복잡한 GIS 시스템보다
간단하고 운영 가능한 지도 구조를 우선한다.

MVP 목표:
- 위치 확인 가능
- 길찾기 가능
- 권역 탐색 가능

---

# Map Usage Scenarios

| Scenario | Description |
|---|---|
| 점심 식당 탐색 | 근거리 음식점 확인 |
| 카페 탐색 | 회의/휴식 장소 탐색 |
| 병원/약국 탐색 | 긴급 생활 편의 |
| 운동시설 탐색 | 퇴근 후 시설 확인 |

---

# Core Map Functions

| Function | MVP Scope |
|---|---|
| Benefit Location Display | YES |
| External Map Link | YES |
| Area Filtering | YES |
| Current Location Awareness | OPTIONAL |
| Full Interactive Map | LIMITED |
| Route Guidance | External App |

---

# Location Data Policy

모든 혜택은 위치 정보를 가진다.

Required:
- Address
- Latitude
- Longitude
- AreaCode

---

# Area Strategy

초기 MVP는 권역 기반 구조를 사용한다.

Examples:
- HQ_500M
- HQ_1KM
- GANGNAM
- SAMSEONG
- YEOKSAM

---

# Map Display Modes

## 1. List + Map Hybrid

추천 MVP 구조.

구성:
- 좌측: 혜택 리스트
- 우측: 제한적 지도 표시

---

## 2. External Map Link

MVP 기본 전략.

Examples:
- Kakao Map
- Naver Map
- Google Maps

---

## 3. Embedded Static Map

선택적 사용 가능.

Use Cases:
- Detail Screen
- Nearby Preview

---

# Nearby Logic

향후 위치 기반 기능 고려 가능.

Examples:
- 현재 위치 반경 500m
- 도보 10분 이내
- 점심시간 추천

단 MVP에서는 권역 기반 우선 사용.

---

# Map Marker Policy

지도 마커는 단순하게 유지한다.

Examples:
- FOOD
- CAFE
- HEALTH
- LIFE

복잡한 clustering은 MVP 제외.

---

# UX Principles

1. 지도보다 리스트 탐색을 우선한다.
2. 위치 확인은 빠르게 가능해야 한다.
3. 외부 지도 앱 활용을 허용한다.
4. 모바일에서도 사용 가능해야 한다.
5. MVP에서는 복잡한 GIS 기능을 제외한다.

---

# Future Enhancements

- Full interactive map
- Distance sorting
- Heatmap
- Lunch density analysis
- Location-based recommendation
- Real-time nearby suggestion

---

# Risks

| Risk | Mitigation |
|---|---|
| 지도 구현 복잡도 증가 | External map link 활용 |
| 모바일 성능 문제 | 단순 map UI 유지 |
| 위치 정확도 오류 | Verification Loop 연결 |
| 과도한 GIS 요구 | MVP Scope 제한 |

---

# Design Principles

1. MVP에서는 단순한 지도 UX를 우선한다.
2. 권역 기반 탐색을 우선 적용한다.
3. 리스트 중심 UX를 유지한다.
4. 외부 지도 서비스 활용을 허용한다.
5. 향후 위치 기반 추천 확장을 고려한다.