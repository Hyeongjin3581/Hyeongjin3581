<img src="./assets/lith-harbor-header.svg" width="100%" alt="리스항구의 푸른 바다와 하얀 마을을 배경으로 한 정형진의 백엔드 개발자 프로필" />

Java와 Spring Boot로 주문 API와 실시간 게임 서버를 만드는 **신입 백엔드 개발자 정형진**입니다. [이메일](mailto:poll3581@naver.com)

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛵 띱 (DDIP)</h3>
      <p><b>정규 프로젝트 2</b> · 5인 팀 · 진행 중<br/>
      <code>Spring Boot</code> <code>JPA</code> <code>Redis</code> <code>SSE</code> <code>React·TS</code></p>
      <p>위치 기반 배달 주문 플랫폼<br/>업주 백엔드와 점주 웹 담당</p>
      <ul>
        <li>SSE로 점주 화면에 새 주문을 실시간 전달</li>
        <li>DB 커넥션 대기를 줄이기 위해 가게별로 메뉴판을 Redis에 캐시</li>
        <li>메뉴 변경 시 DB 커밋 후 해당 가게의 캐시 삭제</li>
      </ul>
      <p><b>메뉴판 조회 p95&nbsp; 2.61초 → 11.5ms</b><br/>로컬 k6 테스트 · 가상 사용자 600명이 같은 가게의 메뉴판을 3분간 반복 조회</p>
      <a href="https://github.com/Hyeongjin3581/kdt2026-project2-teamproject">저장소 →</a> · <a href="https://github.com/Hyeongjin3581/kdt2026-project2-teamproject/blob/main/backend/docs/images/menu-board-cache-before-after.png">측정 그래프 →</a>
    </td>
    <td width="50%" valign="top">
      <h3>🧟 셔터런 (Shutter Run)</h3>
      <p><b>개인 프로젝트</b> · 진행 중<br/>
      <code>Spring Boot 4</code> <code>WebSocket</code> <code>Docker</code> <code>AWS EC2</code></p>
      <p>실시간 2D 협동 좀비 생존 웹게임<br/>게임 서버 설계부터 AWS 배포까지 담당</p>
      <ul>
        <li>WebSocket으로 플레이어 입력을 받아 서버에서 위치·충돌·감염·탈출 판정</li>
        <li>GitHub Actions로 배포 자동화<br/>코드 푸시 후 약 4분 안에 배포 완료</li>
      </ul>
      <p><b>왕복 지연 시간(RTT)&nbsp; 90–110ms → 13–24ms</b><br/>게임 서버를 AWS 서울 리전으로 이전한 결과</p>
      <a href="https://github.com/Hyeongjin3581/shutter-run">저장소 →</a> · <a href="https://shutter-run-kr.duckdns.org">플레이 →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏠 온케어 스케줄</h3>
      <p><b>정규 프로젝트 1</b> · 4인 팀<br/>
      <code>Spring Boot</code> <code>JPA</code> <code>MySQL</code> <code>React</code></p>
      <p>방문요양 일정 관리 서비스<br/>요양보호사 추천과 결원 대체 담당</p>
      <ul>
        <li>근무 가능 시간과 일정 중복 여부를 확인한 뒤 점수순으로 상위 3명 추천</li>
        <li>결원 발생 시 같은 추천 로직을 적용하고, 해당 방문을 거절한 사람이 다시 추천되던 문제 해결</li>
      </ul>
      <a href="https://github.com/Hyeongjin3581/kdt2026-project1-teamproject">저장소 →</a>
    </td>
    <td width="50%" valign="top">
      <h3>📚 KDT 2026 학습 기록</h3>
      <p><b>수업 실습 저장소</b> · 2026.07 ~ 2026.12<br/>
      <code>Java</code> <code>Spring Boot</code> <code>React</code> <code>Python</code></p>
      <p>
      <code>springweb</code> <a href="https://github.com/Hyeongjin3581/kdt2026-springweb">Repo 바로가기 →</a><br/>
      <code>react&nbsp;&nbsp;&nbsp;&nbsp;</code> <a href="https://github.com/Hyeongjin3581/kdt2026-react">Repo 바로가기 →</a><br/>
      <code>backend&nbsp;&nbsp;</code> <a href="https://github.com/Hyeongjin3581/kdt2026-backend">Repo 바로가기 →</a><br/>
      <code>frontend&nbsp;</code> <a href="https://github.com/Hyeongjin3581/kdt2026-frontend">Repo 바로가기 →</a><br/>
      <code>python&nbsp;&nbsp;&nbsp;</code> <a href="https://github.com/Hyeongjin3581/kdt2026-python">Repo 바로가기 →</a>
      </p>
      <a href="https://app.notion.com/p/KDT-7-6-12-28-39624243c2ee807593fce533ed30c01f">Notion 수업 정리 바로가기 →</a>
    </td>
  </tr>
</table>

<br/>

<br/>

## 🛠 Tech Stack

**Backend**<br/>
![Java](https://img.shields.io/badge/Java-17%20%7C%2021-black?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-6DB33F?style=flat&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat&logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-FB015B?style=flat&logo=jsonwebtokens&logoColor=white)
![WebSocket SSE](https://img.shields.io/badge/WebSocket%C2%B7SSE-4A5568?style=flat)

**DevOps · 측정**<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat&logo=gradle&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat&logo=k6&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)

**Frontend**<br/>
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css&logoColor=white)

**Python · AI · IoT**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow_Lite-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)

**Collaboration**<br/>
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)

<br/>

## 📂 Other Projects

| 프로젝트 | 맡은 일 |
| --- | --- |
| [고령 운전자 사고·교통 접근성 분석](https://github.com/Hyeongjin3581/kdt2026-mini3-teamproject) | 팀장 · pandas 데이터 분석 |
| [무인 장비 대여 플랫폼](https://github.com/Hyeongjin3581/kdt2026-mini2-teamproject) | Java·JDBC·MySQL로 대여·반납 구현 |
| [리뷰 커뮤니티](https://github.com/Hyeongjin3581/kdt2026-mini1-teamproject) | 커뮤니티·상세 화면 구현 |

<details>
<summary><strong>저장소 언어 비율</strong></summary>

<img src="./assets/languages.svg" width="100%" alt="프로젝트 저장소의 언어별 사용 비율" />

</details>
