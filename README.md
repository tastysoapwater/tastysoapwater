# Introduction

Java와 Spring Boot를 중심으로 백엔드 개발을 공부하고 있습니다.  
인증/인가, 위치 기반 기능, 알림, 관리자 기능처럼 실제 서비스 흐름과 운영에 연결되는 서버 기능을 구현해 왔습니다.

최근에는 MSA 구조의 서비스에서 Auth, Notification, Admin 도메인을 개발했고, 보호자-피보호자 위치 기반 서비스와 AI 도구를 활용한 해커톤 백엔드 프로토타이핑도 경험했습니다.

---

## About Me

- Backend Developer
- Java / Spring Boot 기반 서버 개발
- REST API 설계 및 프론트엔드 연동 경험
- JWT, Refresh Token, Kakao OAuth 인증 흐름 구현 경험
- Firebase FCM 기반 푸시 알림 구현 경험
- MSA 환경에서 내부 API 연동 및 사용자 상태 동기화 경험
- AI-assisted / Vibe Coding 기반 빠른 프로토타이핑 경험

---

## Main Tech Stack

### Backend

![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=OpenJDK&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=SpringBoot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=SpringSecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=for-the-badge)
![REST API](https://img.shields.io/badge/REST%20API-005571?style=for-the-badge)

### Database

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MySQL&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=MariaDB&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=PostgreSQL&logoColor=white)

### Auth & External

![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSONWebTokens&logoColor=white)
![Refresh Token](https://img.shields.io/badge/Refresh%20Token-333333?style=for-the-badge)
![Kakao OAuth](https://img.shields.io/badge/Kakao%20OAuth-FFCD00?style=for-the-badge&logo=Kakao&logoColor=000000)
![Firebase FCM](https://img.shields.io/badge/Firebase%20FCM-FFCA28?style=for-the-badge&logo=Firebase&logoColor=000000)
![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=for-the-badge&logo=AmazonS3&logoColor=white)
![WebClient](https://img.shields.io/badge/WebClient-6DB33F?style=for-the-badge)
![Jsoup](https://img.shields.io/badge/Jsoup-3F7EBA?style=for-the-badge)

### Tools

![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=Swagger&logoColor=000000)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=Gradle&logoColor=white)
![AI-assisted Coding](https://img.shields.io/badge/AI--assisted%20Coding-412991?style=for-the-badge)

---

## Projects

### Team Projects

#### After-Buy

전자기기 보증기간을 등록하고, 만료 시점에 알림을 받을 수 있는 MSA 기반 서비스입니다.

- Period: 2026
- Role: Backend Developer
- Tech: Java 21, Spring Boot, Spring Security, JPA, MySQL, JWT, Kakao OAuth, Firebase FCM, AWS S3, WebClient
- Repository:
  - https://github.com/After-Buy/after-buy-auth-service
  - https://github.com/After-Buy/after-buy-notification-service
  - https://github.com/After-Buy/after-buy-admin-service

Main Contributions:

- Kakao OAuth 기반 로그인 및 신규 회원 자동 가입 구현
- JWT Access Token / Refresh Token 발급 및 재발급 구조 구현
- Refresh Token 저장 및 폐기 기반 로그아웃 처리
- 회원 탈퇴 시 Device / Notification Service 데이터 정리 흐름 구현
- Firebase FCM 기반 보증기간 만료 알림 발송 구현
- 관리자용 오류 로그 처리 및 FAQ 관리 기능 구현

#### severe-coding-center

보호자와 피보호자를 연결해 위치 확인, 지오펜스, SOS 긴급 호출, 알림 기록을 제공하는 위치 기반 안전 관리 서비스입니다.

- Role: Backend Developer
- Tech: Java 17, Spring Boot, Spring Security, JPA, MariaDB, JWT, Kakao OAuth, Firebase FCM
- Repository: https://github.com/severe-coding-center/backend

Main Contributions:

- 보호자/피보호자 역할 기반 API 접근 제어 구현
- 피보호자 위치 업로드 및 보호자 최신 위치 조회 API 구현
- 보호자-피보호자 관계 검증 기반 위치 접근 제어 구현
- 지오펜스 설정/해제 기능 구현
- SOS 이벤트 기록 및 연결된 보호자 대상 FCM 푸시 알림 구현
- Refresh Token 재발급/로그아웃 흐름 구현

---

### Hackathon Projects

#### DevLink

개발자들이 포트폴리오를 등록하고, 좋아요와 랭킹을 통해 프로젝트를 탐색할 수 있는 포트폴리오 공유 플랫폼입니다.  
해커톤 특성상 AI 도구를 적극 활용한 바이브 코딩 방식으로 빠르게 백엔드를 프로토타이핑했습니다.

- Role: Backend Prototyping
- Tech: Java 21, Spring Boot, Spring Security, JPA, PostgreSQL, Swagger, Jsoup
- Development Style: AI-assisted / Vibe Coding
- Repository: https://github.com/AI-Hackerthon-2026/backend

Main Contributions:

- AI 도구 기반 Spring Boot 백엔드 프로토타이핑
- 포트폴리오 등록/조회/수정/삭제 API 구현
- 참여자 및 기술 스택 일괄 저장 로직 구현
- 좋아요 기반 정렬 및 랭킹 기능 구현
- 사용자 프로필 수정 및 검색 API 구현
- 이미지 업로드, MIME/확장자 검증, 정적 리소스 서빙 구현
- 미인증/미권한 JSON 응답 처리 개선
- PostgreSQL 마이그레이션 및 WAR 배포 설정 적용

---

## What I Focus On

- 인증과 사용자 상태 흐름을 안정적으로 설계하는 것
- 민감한 데이터에 대한 접근 권한을 명확히 검증하는 것
- 프론트엔드가 사용하기 쉬운 API 응답 구조를 만드는 것
- 장애나 실패 상황이 전체 흐름을 망가뜨리지 않도록 처리하는 것
- AI 도구를 활용하되, 실행 결과와 예외 상황은 직접 검증하는 것

---

## Contact

- GitHub: https://github.com/tastysoapwater
- Email: gnslwkd13@gachon.ac.kr
