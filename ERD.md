
# ERD (Entity Relationship Diagram)

## 1. 개요

Oddinary 서비스의 데이터베이스 구조를 정의한 ERD

사용자 정보, 문화 콘텐츠, 찜, 리뷰, 사용자 행동 기록, 주문, 결제 및 예약 데이터를 관리하기 위한 테이블과 관계를 나타냄

---

## 2. ERD 다이어그램


<a href="https://github.com/user-attachments/assets/d57ebe33-b78b-470b-9194-f9500e460855">
  <img src="https://github.com/user-attachments/assets/d57ebe33-b78b-470b-9194-f9500e460855" width="900" alt="ERD" />
</a>

---



## 3. 주요 테이블

| 테이블명 | 설명 | 주요 컬럼 |
|---|---|---|
| `users` | 사용자 계정 및 선호 정보 관리 | id, email, name, categories, tags, survey_completed, created_at |
| `auth_sessions` | 로그인 세션 관리 | token_hash, user_id, expires_at |
| `contents` | 문화 콘텐츠 정보 관리 | id, source, source_id, title, category, region, price, bookable |
| `bookmarks` | 사용자 찜 목록 관리 | user_id, content_id, created_at |
| `behavior_events` | 사용자 행동 이벤트 기록 | event_id, event_type, user_id, content_id, occurred_at, properties |
| `orders` | 콘텐츠 주문 및 결제 상태 관리 | payment_id, user_id, content_id, quantity, amount, status, idempotency_key |
| `payment_history` | 결제 상태 변경 이력 관리 | id, payment_id, status, amount, created_at, cancelled_amount, provider_transaction_id |
| `reservations` | 콘텐츠 예약 정보 관리 | id, payment_id, user_id, content_id, status, created_at |
| `reviews` | 콘텐츠 리뷰 및 평점 관리 | id, user_id, content_id, rating, body, updated_at |

※ users, contents, orders는 핵심 컬럼만 표기하였으며,
나머지 6개 테이블은 전체 컬럼을 표기함.
전체 테이블 구조 및 자료형은 ERD 다이어그램 참고



---

## 4. 테이블별 주요 기능

### 4.1 사용자 관리

- **users**: 회원 정보, 관심 카테고리, 선호 태그, 초기 설문 결과 저장
- **auth_sessions**: 로그인 세션 토큰 해시 및 만료 시간 관리

### 4.2 콘텐츠 관리

- **contents**: 문화 콘텐츠의 제목, 카테고리, 지역, 장소, 기간, 가격 및 이미지 정보 저장
- **bookmarks**: 사용자가 찜한 콘텐츠 정보 관리
- **reviews**: 콘텐츠에 대한 사용자 평점 및 리뷰 저장

### 4.3 사용자 행동 기록

- **behavior_events**: 사용자 행동 유형, 발생 시간 및 추가 속성 정보 기록
- **user_id, content_id**: 사용자 및 콘텐츠와 연결하여 행동 데이터 관리

### 4.4 주문 및 결제 관리

- **orders**: 주문 정보, 결제 금액 및 결제 상태 관리
- **payment_history**: 결제 상태 변경 및 취소 금액 등의 이력 저장
- **reservations**: 예약 정보 및 상태 관리(추후 예약 관련 제도 도입 예정)
---

## 5. 테이블 간 관계

| 관계 | 설명 |
|---|---|
| `users` → `auth_sessions` | 사용자별 로그인 세션 관리 |
| `users` ↔ `contents` | bookmarks를 통한 찜 관계 |
| `users` → `behavior_events` | 사용자별 행동 기록 관리 |
| `users` → `orders` | 사용자별 주문 정보 관리 |
| `contents` → `orders` | 콘텐츠별 주문 정보 연결 |
| `orders` → `payment_history` | 주문에 연결된 결제 이력 관리 |
| `orders` → `reservations` | 결제 ID를 통한 예약 정보 연결 |
| `users` / `contents` → `reviews` | 사용자 및 콘텐츠별 리뷰 관리 |

---

## 6. 데이터 처리 흐름

| 단계 | 기능 | 처리 내용 |
|---|---|---|
| 1 | 회원가입 | users에 사용자 정보 저장 |
| 2 | 로그인 | auth_sessions에서 로그인 세션 관리 |
| 3 | 콘텐츠 조회 | contents에서 문화 콘텐츠 정보 조회 |
| 4 | 찜 및 리뷰 | bookmarks, reviews에 사용자 활동 정보 저장 |
| 5 | 행동 기록 | behavior_events에 사용자 행동 이벤트 기록 |
| 6 | 주문 및 결제 이력 | orders, payment_history에서 주문 및 결제 이력 관리 |
| 7 | 예약 | reservations에서 예약 정보 및 상태 관리 |

---


### 7.1 주요 제약 조건

- **bookmarks**: user_id와 content_id를 복합 기본 키로 사용
- **behavior_events**: user_id와 content_id는 NULL 허용(미로그인 사용자 등의 이벤트 기록)

### 7.2 주요 설계 특징

- **데이터 관계 관리**: PK, FK를 활용한 테이블 연결
- **개인화 추천 기반**: 초기 설문, 찜, 리뷰 및 행동 데이터 활용 구조
- **데이터 중복 방지**: bookmarks의 복합 기본 키를 통해 중복 찜 방지
- **결제 이력 관리**: orders와 payment_history를 분리하여 관리
- **기능 확장성**: 추후 예약 기능 도입을 고려한 구조 설계