## 4-1. API 개요

### RESTful API 기반
### JSON 통신
### JWT 인증 필수

## 4-2. Swagger

Swagger UI 제공
URL:
/swagger-ui/index.html
Swagger를 통해 다음 내용을 확인할 수 있다.
전체 API 목록
Request / Response 스키마
인증 방식
에러 코드

## 4-3. 대표 API 예시
계약 상세 조회

Method: GET

URL: /api/contracts/{id}

Response

{
  "contractCode": "CON-2025-021",
  "contractName": "글로벌텍 장비 렌탈",
  "status": "P",
  "monthlyPayment": 1200000,
  "currentStep": 2
}