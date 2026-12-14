<img src="./assets/lith-harbor-header.svg" width="100%" alt="리스항구의 푸른 바다와 하얀 마을을 배경으로 한 정형진의 백엔드 개발자 프로필" />

Java와 Spring Boot로 주문 API와 실시간 게임 서버를 만드는 **신입 백엔드 개발자 정형진**입니다. [이메일](mailto:poll3581@naver.com)

## 대표 프로젝트

### 띱 · 배달 주문 플랫폼

**메뉴판 조회 p95를 2.61초에서 11.5ms로 줄였습니다.** 노트북 한 대에서 k6 가상 사용자 600명이 같은 가게의 메뉴판을 3분간 반복 조회한 결과입니다. [측정 그래프](https://github.com/Hyeongjin3581/kdt2026-project2-teamproject/blob/main/backend/docs/images/menu-board-cache-before-after.png)

5인 팀에서 업주 백엔드와 점주 웹을 맡았습니다. 조회가 몰릴 때 응답 시간의 대부분이 DB 커넥션을 기다리는 데 쓰여, 메뉴판을 가게별로 Redis에 캐시했습니다. 메뉴를 수정하면 DB 트랜잭션이 커밋된 뒤 해당 가게의 캐시를 지웁니다. 새 주문은 SSE로 점주 화면에 전달합니다. [저장소](https://github.com/Hyeongjin3581/kdt2026-project2-teamproject)

### 셔터런 · 실시간 2D 협동 웹게임

개인 프로젝트로, 여러 플레이어가 함께 좀비를 피해 탈출하는 게임입니다. Java와 WebSocket으로 서버가 위치·충돌·감염·탈출을 판정하도록 구현했습니다. 서버를 AWS 서울 리전으로 옮긴 뒤 왕복 지연 시간(RTT)은 **90–110ms → 13–24ms**로 줄었습니다. 코드를 푸시하면 GitHub Actions가 약 4분 안에 새 버전을 배포합니다. [플레이](https://shutter-run-kr.duckdns.org) · [저장소](https://github.com/Hyeongjin3581/shutter-run)

### 온케어 스케줄 · 방문요양 일정 관리

4인 팀에서 요양보호사 추천과 결원 대체를 맡았습니다. 근무 가능 시간과 기존 일정의 중복 여부를 확인한 뒤, 조건을 통과한 후보에게 점수를 매겨 상위 3명을 추천합니다. 배정을 거절한 요양보호사가 다시 1순위에 오르던 문제를 찾아, 같은 방문의 대체 후보에서 제외하도록 수정했습니다. [저장소](https://github.com/Hyeongjin3581/kdt2026-project1-teamproject)

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| 백엔드 | Java 17·21, Spring Boot, Spring Data JPA, MySQL, Redis, JWT, WebSocket, SSE |
| 배포·측정 | Docker, AWS EC2, GitHub Actions, Gradle, k6, Grafana |
| 프런트엔드 | React, TypeScript, JavaScript, HTML, CSS |
| 데이터·IoT | Python, pandas, TensorFlow Lite, OpenCV, Raspberry Pi |
| 협업 | Git, GitHub, Jira, Figma |

<details>
<summary><strong>미니 프로젝트와 KDT 학습 기록</strong></summary>

| 프로젝트 | 맡은 일 |
| --- | --- |
| [고령 운전자 사고·교통 접근성 분석](https://github.com/Hyeongjin3581/kdt2026-mini3-teamproject) | 팀장 · pandas 데이터 분석 |
| [무인 장비 대여 플랫폼](https://github.com/Hyeongjin3581/kdt2026-mini2-teamproject) | Java·JDBC·MySQL로 대여·반납 구현 |
| [리뷰 커뮤니티](https://github.com/Hyeongjin3581/kdt2026-mini1-teamproject) | 커뮤니티·상세 화면 구현 |

**KDT 실습 저장소** · [Spring](https://github.com/Hyeongjin3581/kdt2026-springweb) · [React](https://github.com/Hyeongjin3581/kdt2026-react) · [Backend](https://github.com/Hyeongjin3581/kdt2026-backend) · [Frontend](https://github.com/Hyeongjin3581/kdt2026-frontend) · [Python](https://github.com/Hyeongjin3581/kdt2026-python)

[Notion 수업 정리](https://app.notion.com/p/KDT-7-6-12-28-39624243c2ee807593fce533ed30c01f)

</details>

<details>
<summary><strong>저장소 언어 비율</strong></summary>

<img src="./assets/languages.svg" width="100%" alt="프로젝트 저장소의 언어별 사용 비율" />

</details>
