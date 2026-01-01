# 2. 기술 스택 / 환경
## 2-1. 기술 스택

구분 | 내용
-- | --
Language | Java 17 
Framework | Spring Boot 3.x
ORM / Mapper | JPA + MyBatis 혼합
Database | MariaDB
Cache | Redis (선택적, Draft/임시 데이터)
Messaging | (선택) Kafka / RabbitMQ
Auth | JWT 기반 인증
API 문서 | Swagger (springdoc-openapi)
Build | Gradle

## 2-2. 실행 및 배포 환경

구분 | 환경
-- | --
개발 | Local (H2 / MariaDB)
운영 | AWS EC2
DB | AWS RDS (MariaDB)
배포 방식 | Docker 기반 컨테이너
환경 분리 | dev / prod
로그 | File + Console
