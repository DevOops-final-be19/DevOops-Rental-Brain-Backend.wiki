# API 설계

## 1. API 설계 개요

RentalBrain의 API는 **도메인 중심 + CQRS(Command / Query 분리)** 원칙을 따른다.

- **Command API**
  - 데이터 생성 / 수정 / 상태 변경 담당
  - 트랜잭션, 검증, 이벤트 발행 포함
- **Query API**
  - 조회 전용 API
  - 대시보드·분석·목록 조회 성능 최적화

모든 API는 **RESTful 방식**으로 설계되며,  
인증이 필요한 API는 **JWT 기반 인증/인가**를 필수로 요구한다.

---

## 2. 공통 API 설계 규칙

### 2-1. URL 네이밍 규칙

- 도메인 기준으로 명확히 구분
- 동사는 URL에 포함하지 않음

---

### 2-2. HTTP Method 규칙

| Method | 용도 |
|------|----|
| GET | 조회(Query) |
| POST | 생성(Command) |
| PUT/PATCH | 상태 변경 / 부분 수정 |
| DELETE | 삭제 (Soft Delete 포함) |

---

### 2-3. 인증/인가 규칙

- 인증 필요 API
  - Header에 `Authorization: Bearer {AccessToken}` 필수
- 권한 기반 제어
  - 관리자 전용 API → `ADMIN_MANAGE`
- Refresh Token
  - HttpOnly Cookie 사용
  - AccessToken 만료 시 재발급 전용 API 제공

---

## 3. 도메인별 API 설계 요약

---

### 3-1. 인증 / 직원 (Security / Employee)

Method | Endpoint | 설명
-- | -- | --
POST | /login | 로그인 및 JWT 발급
POST | /auth/refresh | Access / Refresh Token 재발급
POST | /employees/logout | 로그아웃 (토큰 블랙리스트 처리)
GET | /employees/me | 내 정보 조회
PATCH | /employees/password | 비밀번호 변경
PATCH | /emp/admin/auth/modify | 직원 권한 수정 (관리자)

---

### 3-2. 고객 (Customer)

Method | Endpoint | 설명
-- | -- | --
POST | /customers | 고객 등록
PATCH | /customers/{id} | 고객 정보 수정
DELETE | /customers/{id} | 고객 삭제 (Soft Delete)
PATCH | /customers/{id}/restore | 고객 복구
GET | /customers | 고객 목록 조회
GET | /customers/{id} | 고객 상세 통합 조회
GET | /customers/kpi | 고객 KPI 조회

---

### 3-3. 채널 (Channel)

Method | Endpoint | 설명
-- | -- | --
POST | /channels | 채널 등록
PATCH | /channels/{id} | 채널 수정
DELETE | /channels/{id} | 채널 삭제
GET | /channels | 채널 목록 조회
GET | /channels/kpi | 채널 KPI 조회

---

### 3-4. 견적 / 상담 (Quote)

Method | Endpoint | 설명
-- | -- | --
POST | /quotes | 견적·상담 등록
PATCH | /quotes/{id} | 견적 수정
DELETE | /quotes/{id} | 견적 삭제
GET | /quotes | 견적 목록 조회
GET | /quotes/{id} | 견적 상세 조회
GET | /quotes/kpi | 견적 KPI 조회
GET | /quotes/insight | AI 견적 인사이트 조회

---

### 3-5. 계약 (Contract)

Method | Endpoint | 설명
-- | -- | --
POST | /contracts | 계약 생성
GET | /contracts | 계약 목록 조회
GET | /contracts/{id} | 계약 상세 조회
PATCH | /contracts/{id}/status | 계약 상태 변경
PATCH | /contracts/{id}/terminate | 계약 해지
GET | /contracts/summary | 계약 현황 요약

---

### 3-6. 결재 (Approval)

Method | Endpoint | 설명
-- | -- | --
POST | /approvals/{id}/approve | 결재 승인
POST | /approvals/{id}/reject | 결재 반려
GET | /approvals | 결재 목록 조회
GET | /approvals/status | 내 결재 현황 조회

---

### 3-7. 캠페인 (Coupon / Promotion)

Method | Endpoint | 설명
-- | -- | --
POST | /coupons | 쿠폰 생성
PATCH | /coupons/{id} | 쿠폰 수정
DELETE | /coupons/{id} | 쿠폰 삭제
GET | /coupons | 쿠폰 조회
POST | /promotions | 프로모션 생성
GET | /promotions | 프로모션 조회

---

### 3-8. 세그먼트 (Segment)

Method | Endpoint | 설명
-- | -- | --
POST | /segments | 세그먼트 생성
PATCH | /segments/{id} | 세그먼트 수정
DELETE | /segments/{id} | 세그먼트 삭제
GET | /segments | 세그먼트 목록
GET | /segments/{id} | 세그먼트 상세

---

### 3-9. 결제 / 연체 (Payment / Overdue)

Method | Endpoint | 설명
-- | -- | --
PATCH | /payments/{id}/complete | 결제 완료 처리
GET | /payments/{contractId} | 계약별 결제 내역 조회
GET | /overdues/pay | 수납 연체 조회
GET | /overdues/item | 제품 연체 조회
PATCH | /overdues/{id}/resolve | 연체 해결 처리

---

### 3-10. 자산 / AS (Product / Maintenance)

Method | Endpoint | 설명
-- | -- | --
POST | /items | 제품 등록
PATCH | /items/{id} | 제품 수정
GET | /items | 제품 조회
POST | /after-services | AS 생성
GET | /after-services | AS 목록 조회
GET | /after-services/summary | AS 요약

---

### 3-11. 분석 / 대시보드 (Analysis / Dashboard)

Method | Endpoint | 설명
-- | -- | --
GET | /dashboard/kpi | 메인 대시보드 KPI
GET | /dashboard/trend | 고객 트렌드
GET | /analysis/customer | 고객 분석
GET | /analysis/segment | 세그먼트 분석
GET | /analysis/support | 고객 응대 분석

---

### 3-12. 알림 (Notification)

Method | Endpoint | 설명
-- | -- | --
GET | /notifications | 알림 목록 조회
PATCH | /notifications/{id}/read | 알림 읽음 처리
DELETE | /notifications/{id} | 알림 삭제

---



