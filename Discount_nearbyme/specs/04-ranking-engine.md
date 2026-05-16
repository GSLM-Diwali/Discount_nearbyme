# Ranking Engine

# Status

Draft

---

# Related Documents

- [[01-benefit-entity-schema]]
- [[02-verification-loop]]
- [[10-notification-policy]]
- [[17-kpi-and-success-metrics]]

---

## Objective

Discount_nearbyme 서비스에서
혜택 정보를 어떤 기준으로 사용자에게 우선 노출할지 정의한다.

랭킹 시스템은 단순 인기순 정렬이 아니라:

- 신뢰도
- 최신성
- 사용자 반응
- 운영 상태

를 종합적으로 반영한다.

---

# Ranking Philosophy

본 서비스의 랭킹은
광고 중심이 아니라
"신뢰 가능한 혜택을 우선 노출"하는 것을 목표로 한다.

따라서:
- VERIFIED 상태
- 최신 검증 여부
- 사용자 피드백
- 활성 상태

를 중요하게 반영한다.

---

# Ranking Goals

1. 유효한 혜택 우선 노출
2. 사용자 경험 향상
3. 데이터 신뢰도 유지
4. 오래된 혜택 자동 하향
5. 운영 검증 루프 강화

---

# Ranking Factors

| Factor | Description | Weight Direction |
|---|---|---|
| Verification Status | 검증 상태 | HIGH |
| Last Verified Date | 최근 검증 여부 | HIGH |
| User Feedback | 사용자 반응 | MEDIUM |
| Benefit Freshness | 신규 혜택 여부 | MEDIUM |
| Expiration Proximity | 만료 임박 여부 | NEGATIVE |
| Popularity | 조회/클릭 수 | LOW |
| Operator Priority | 운영자 추천 여부 | OPTIONAL |

---

# Core Ranking Logic

## 1. Verification Priority

| Status | Score Impact |
|---|---|
| VERIFIED | +50 |
| PENDING | +10 |
| REPORTED | -30 |
| EXPIRED | -100 |
| UNKNOWN | -20 |

---

## 2. Freshness Score

최근 검증된 혜택에 가산점 부여.

| Last Verified | Score |
|---|---|
| 7일 이내 | +30 |
| 30일 이내 | +20 |
| 60일 이내 | +10 |
| 60일 초과 | -10 |

---

## 3. User Feedback Score

| Feedback Type | Score Impact |
|---|---|
| VALID | +5 |
| INVALID | -10 |
| REPORT | -20 |

---

# Popularity Signals

초기 MVP에서는 단순 popularity만 사용한다.

Examples:
- Detail View Count
- Favorite Count
- Map Click Count

Popularity는 보조 요소로만 사용한다.

---

# Expiration Penalty

만료 임박 혜택은 자동 감점한다.

| Condition | Score Impact |
|---|---|
| 7일 이내 만료 | -10 |
| 3일 이내 만료 | -20 |
| 만료됨 | Hidden 대상 |

---

# Suggested Ranking Formula

Example:

FinalScore =
VerificationScore
+ FreshnessScore
+ FeedbackScore
+ PopularityScore
- ExpirationPenalty

---

# Ranking Categories

## Recommended

신뢰도 기반 추천 혜택

---

## Popular

사용자 반응 기반 인기 혜택

---

## Newly Verified

최근 검증 완료 혜택

---

## Expiring Soon

곧 종료 예정 혜택

---

# MVP Simplification

초기 MVP에서는 복잡한 ML 기반 추천을 사용하지 않는다.

MVP Priority:
1. VERIFIED 우선
2. 최신 검증 우선
3. 신고 혜택 하향

---

# Future Enhancements

- AI Recommendation
- Personalized Ranking
- Location-aware Ranking
- Time-based Ranking
- Lunch Recommendation
- Collaborative Filtering

---

# Ranking Risks

| Risk | Mitigation |
|---|---|
| 오래된 혜택 상위 노출 | Freshness 반영 |
| 허위 인기 데이터 | Verification 우선 |
| 신고 혜택 노출 | Report penalty |
| 운영자 개입 과다 | Weight 제한 |

---

# Design Principles

1. VERIFIED 데이터를 우선 노출한다.
2. 신뢰도를 인기보다 우선한다.
3. 오래된 혜택은 자동 하향한다.
4. 사용자 피드백을 반영한다.
5. MVP에서는 단순한 규칙 기반으로 시작한다.