# 🌱 잔디 심고 갈래?

> 혼자 코딩하지만 함께 몰입하고 있다는 감각을 전달하는 GitHub 기반 온라인 모각코 서비스

<a href="https://jandiplease.duckdns.org/">
  <img width="100%" alt="잔디 심고 갈래? 서비스 소개 이미지" src="https://github.com/user-attachments/assets/835f9102-6397-4615-85ea-95efe05e4499" />
</a>
<p align="center"><em>이미지를 클릭하면 서비스로 이동합니다.</em></p>

---

## 💡 핵심 가치

| | 가치 | 설명 |
|---|---|---|
| 🌍 | **공동의 성장** | 개발자들의 GitHub 활동이 모여 맵을 변화시킵니다 |
| ⏱️ | **집중의 시각화** | 커밋, PR, 집중 시간이 실시간으로 반영됩니다 |
| 🐾 | **펫과 함께** | 활동으로 얻은 포인트로 펫을 뽑고 성장시킵니다 |
| 🤝 | **느슨한 연대** | 캠/마이크 없이, 같은 공간에서 함께 코딩하는 경험 |

---

## 📚 Wiki 구성

### 기획 및 설계
- [[기획서|pre-report]] - 서비스 기획 및 기능 명세

### 기술 챌린지
문제 해결 과정과 학습 정리

| 문서 | 주제 |
|------|------|
| [[탭 비활성화 타이머 버그|tech-challenge-tab-throttling-timer]] | 브라우저 쓰로틀링 해결 |
| [[맵 리스폰 동기화|tech-challenge-map-respawn-sync]] | 맵 전환 시 동기화 |
| [[방어적 에러 핸들링|tech-challenge-defensive-error-handling]] | GitHub 폴링 에러 처리 |
| [[GraphQL→REST 전환|tech-challenge-graphql-to-rest]] | API 방식 전환 |

### 아키텍처 결정 (ADR)
주요 기술적 의사결정 기록

| ADR | 주제 |
|-----|------|
| [[ADR-001|adr-001-nginx-reverse-proxy]] | Nginx 리버스 프록시 도입 |
| [[ADR-002|adr-002-squash-merge-stacked-pr]] | 스쿼시 머지 전략 |
| [[ADR-003|adr-003-weekly-leaderboard-season]] | 주간 리더보드 시즌제 |
| [[ADR-004|adr-004-sqlite-selection]] | SQLite 데이터베이스 선택 |
| [[ADR-005|adr-005-utc-timezone-unification]] | 서버 시간 UTC 통일 |
| [[ADR-006|adr-006-point-weight-and-limits]] | 포인트 가중치 및 제한 정책 |
| [[ADR-007|adr-007-pet-gacha-system]] | 펫/가챠 시스템 설계 |

### 회의록
- Week 1~2, 5~8 일별 회의록 (사이드바 참조)

---

## 🛠️ 기술 스택

### Frontend
<div>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Phaser-8B5FBF?style=for-the-badge&logo=phaser&logoColor=white" alt="Phaser"/>
  <img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge&logo=react&logoColor=white" alt="Zustand"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS"/>
</div>

### Backend
<div>
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS"/>
  <img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.io"/>
  <img src="https://img.shields.io/badge/TypeORM-FE0803?style=for-the-badge&logo=typeorm&logoColor=white" alt="TypeORM"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
</div>

### Infra
<div>
  <img src="https://img.shields.io/badge/Oracle_Cloud-F80000?style=for-the-badge&logo=oracle&logoColor=white" alt="Oracle Cloud"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx"/>
  <img src="https://img.shields.io/badge/PM2-2B037A?style=for-the-badge&logo=pm2&logoColor=white" alt="PM2"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
</div>

---

## 👥 팀 소개 - Estrogen Quattro

에스트로겐 충만한 개발자 4인의 웹 개발 프로젝트 🤓

<table>
  <thead>
    <tr>
      <th align="center">
        <a href="https://github.com/heisjun">김준혁</a>
      </th>
      <th align="center">
        <a href="https://github.com/honki12345">김훈기</a>
      </th>
      <th align="center">
        <a href="https://github.com/songhaechan">송해찬</a>
      </th>
      <th align="center">
        <a href="https://github.com/ldh-dodo">이도현</a>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">J070</td>
      <td align="center">J086</td>
      <td align="center">J147</td>
      <td align="center">J181</td>
    </tr>
    <tr>
      <td align="center">
        <img src="https://avatars.githubusercontent.com/u/82956755?v=4" width="150" alt="김준혁" />
      </td>
      <td align="center">
        <img src="https://avatars.githubusercontent.com/u/70520674?v=4" width="150" alt="김훈기" />
      </td>
      <td align="center">
        <img src="https://avatars.githubusercontent.com/u/74394344?v=4" width="150" alt="송해찬" />
      </td>
      <td align="center">
        <img src="https://avatars.githubusercontent.com/u/132376178?v=4" width="150" alt="이도현" />
      </td>
    </tr>
  </tbody>
</table>

---

## 🔗 링크

- 🌐 [서비스 접속](https://jandiplease.duckdns.org/)
- 📦 [GitHub Repository](https://github.com/boostcampwm2025/web19-estrogenquattro)
- 📒 [팀 노션](https://www.notion.so/_Web19-2c31150b31ad80ba9a71c2a17c63e693)

### 주요 문서
- [아키텍처 개요](https://github.com/boostcampwm2025/web19-estrogenquattro/blob/main/docs/architecture/OVERVIEW.md)
- [게임 엔진 구조](https://github.com/boostcampwm2025/web19-estrogenquattro/blob/main/docs/architecture/GAME_ENGINE.md)
- [REST API 명세](https://github.com/boostcampwm2025/web19-estrogenquattro/blob/main/docs/api/REST_ENDPOINTS.md)
- [소켓 이벤트](https://github.com/boostcampwm2025/web19-estrogenquattro/blob/main/docs/api/SOCKET_EVENTS.md)
- [개발 가이드](https://github.com/boostcampwm2025/web19-estrogenquattro/blob/main/docs/guides/DEVELOPMENT.md)

---

*함께 코딩하고 있다는 느낌, 지금 바로 경험해보세요!* 🌱
