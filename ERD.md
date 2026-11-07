
# ERD (Entity Relationship Diagram)

## 1. 개요

Oddinary 서비스의 데이터베이스 구조를 정의한 ERD

사용자 정보, 문화 콘텐츠, 찜, 리뷰, 사용자 행동 기록, 주문, 결제 및 예약 데이터를 관리하기 위한 테이블과 관계를 나타냄

---

## 2. ERD 다이어그램

<a href="ERD_https://github.com/user-attachments/assets/d57ebe33-b78b-470b-9194-f9500e460855"">
  <img src="ERD_https://github.com/user-attachments/assets/d57ebe33-b78b-470b-9194-f9500e460855"" width="900" alt="ERD" />
</a>

<img width="900" alt="ERD" src="https://github.com/user-attachments/assets/d57ebe33-b78b-470b-9194-f9500e460855" />

---

## 3. 주요 테이블

| 테이블명 | 설명 | 주요 컬럼 |
|---|---|---|
| `users` | 사용자 계정 및 선호 정보 관리 | id, email, name |
| `auth_sessions` | 로그인 세션 관리 | token_hash, user_id |
| `contents` | 문화 콘텐츠 정보 관리 | id, title, category |
| `bookmarks` | 사용자 찜 목록 관리 | user_id, content_id |
| `behavior_events` | 사용자 행동 이벤트 기록 | event_id, event_type |
| `orders` | 콘텐츠 주문 및 결제 상태 관리 | payment_id, user_id, content_id |
| `payment_history` | 결제 상태 변경 이력 관리 | id, payment_id, status |
| `reservations` | 콘텐츠 예약 정보 관리 | id, payment_id, status |
| `reviews` | 콘텐츠 리뷰 및 평점 관리 | id, user_id, content_id |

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
- **reservations**: 결제와 연결된 예약 정보 및 상태 관리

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
| 6 | 주문 및 결제 | orders, payment_history에서 주문 및 결제 이력 관리 |
| 7 | 예약 | reservations에서 예약 정보 및 상태 관리 |

---

## 7. 데이터베이스 설계 참고 사항

| 구분 | 설명 |
|---|---|
| PK (Primary Key) | 각 데이터를 고유하게 식별하는 기본 키 |
| FK (Foreign Key) | 다른 테이블과 연결하는 외래 키 |
| UK (Unique Key) | 중복 값을 제한하는 고유 키 |

- **bookmarks**: user_id와 content_id를 복합 기본 키로 사용
- **behavior_events**: user_id와 content_id는 NULL 허용
- **결제 및 예약**: 주문과 결제 이력을 연결하여 데이터 관리
- **고유 제약 조건**: 실제 DB 스키마와 일치 여부 확인 필요

---

## 8. 추가 확인 사항

### 8.1 사용자 행동 데이터 저장 위치

- **MariaDB**: ERD의 behavior_events 테이블에 행동 기록 저장 구조 포함
- **MongoDB**: 시스템 아키텍처에서 사용자 행동 및 이벤트 데이터 저장 담당
- 두 DB의 데이터 저장 목적과 역할 구분 필요

### 8.2 제약 조건 확인

- PK, FK, UK 설정 검토
- 개별 고유 키와 복합 고유 키 구분
- 실제 DB 스키마와 ERD의 일치 여부 확인
