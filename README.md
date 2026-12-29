### 안녕하세요, 백엔드 개발자 유승환입니다 👋

데이터 구조를 설계하고, 서버를 배포하고, 문제의 원인을 끝까지 찾는 개발자입니다.
무엇을 왜 바꿨는지 커밋과 문서에 남기는 것을 중요하게 생각합니다.

- 🎓 동양미래대학교 웹응용소프트웨어공학과 (2027.02 졸업 예정)
- 📜 정보처리기사 (2026.12 취득)
- 📄 포트폴리오: [노션 포트폴리오](https://aquamarine-antelope-e6e.notion.site/423e4424dec68167bb31c1a020dc90af)
- 📫 seung453439@gmail.com

---

### 🛠 Tech Stack

| 영역 | 기술 |
| --- | --- |
| Backend | ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| Database | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| DevOps | ![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |
| Mobile | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) |

---

### 📌 대표 프로젝트

#### [소아과 진료 예약 API](https://github.com/yshskek/pediatric-reservation-api) · 동시성 제어와 자동 배포 (개인 프로젝트, 2026.12)

> 정원이 10명 남은 진료 시간에 100명이 동시에 예약하면 어떻게 될까?

BabySense에서 겪은 소아과 예약 문제를 Spring Boot로 풀며, 설계부터 배포까지 혼자 진행했습니다.

- **동시 예약 문제 재현** · 100명이 동시에 예약하는 테스트를 만들자 정원 10명에 예약이 98건까지 생겼습니다. 원인은 같은 남은 자리 수를 읽고 서로 덮어쓰는 갱신 손실이었습니다.
- **해결 방법 비교** · 비관적 락, 낙관적 락, 원자적 UPDATE를 같은 조건에서 측정해 비교했고, 재시도 코드 없이 정원 규칙을 한 곳에 둘 수 있는 비관적 락을 골랐습니다. 이제 정확히 10명만 성공합니다.
- **실제 DB에서 다시 확인** · H2에서 통과한 락을 PostgreSQL 17에서 다시 검증하고, 락을 빼면 테스트가 실패하는 것까지 확인했습니다.
- **자동 배포** · main에 push하면 PostgreSQL로 테스트한 뒤 이미지를 GHCR에 올리고, EC2 서버가 새 이미지를 받아 스스로 교체합니다.

`Java 21` `Spring Boot` `JPA` `PostgreSQL` `Docker` `GitHub Actions` `AWS EC2`

#### [BabySense](https://github.com/2skyy/BabySence) · 영유아 케어 의사결정 지원 앱 (4인 팀 졸업 작품, 2026.03 ~ 2026.12)

체온·수유·수면 기록을 공인 지침으로 판정해, 보호자가 다음 행동을 정할 수 있게 돕는 앱입니다. 백엔드를 맡았습니다.

- **백엔드 구조 전환** · 엔티티 3개뿐이던 Spring 서버를 Supabase PostgreSQL로 전환하고, 16개 테이블과 RLS 권한 정책을 설계해 별도 CRUD 서버 없이 기록 기능 전체가 동작하게 했습니다.
- **확장에 강한 권한 설계** · 권한 확인을 `owns_baby()` 함수 하나로 모아, 이후 보호자 공유 기능이 추가될 때 함수 하나만 바꾸자 모든 기록 정책이 따라갔습니다.
- **서버 배포** · 개발 PC에서만 돌던 FastAPI 분석 서버를 AWS EC2에 systemd 서비스로 배포해, 재부팅해도 스스로 복구되게 했습니다.
- **원인 추적** · 첫 측정만 실패하던 버그에서 서비스 준비 전에 보낸 신호가 유실되던 원인을 찾아 고쳤습니다.

`Flutter` `Supabase` `PostgreSQL` `FastAPI` `AWS EC2` `FCM`
