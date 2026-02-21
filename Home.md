# 🌱 잔디 심고 갈래?

> 혼자 코딩하지만 함께 몰입하고 있다는 감각을 전달하는 GitHub 기반 온라인 모각코 서비스

<a href="https://commitplease.com/">
  <img width="100%" alt="잔디 심고 갈래? 서비스 소개 이미지" src="https://github.com/user-attachments/assets/835f9102-6397-4615-85ea-95efe05e4499" />
</a>
<p align="center"><em>이미지를 클릭하면 서비스로 이동합니다.</em></p>

---

## 💡 핵심 가치

- 🌍 **공동의 성장** - 개발자들의 GitHub 활동이 모여 맵을 변화시킵니다
- ⏱️ **집중의 시각화** - 커밋, PR, 집중 시간이 실시간으로 반영됩니다
- 🐾 **펫과 함께** - 활동으로 얻은 포인트로 펫을 뽑고 성장시킵니다
- 🤝 **느슨한 연대** - 캠/마이크 없이, 같은 공간에서 함께 코딩하는 경험

---

## 📚 Wiki 구성

### 기획 및 설계
- [[기획서|pre-report]] - 서비스 기획 및 기능 명세

### 기술 챌린지
문제 해결 과정과 학습 정리

- [[도메인 전환 로그인 루프|tech-challenge-domain-cutover-auth-loop]] - 도메인 전환 시 인증 루프 대응
- [[탭 비활성화 타이머 버그|tech-challenge-tab-throttling-timer]] - 브라우저 쓰로틀링 해결
- [[맵 리스폰 동기화|tech-challenge-map-respawn-sync]] - 맵 전환 시 동기화
- [[방어적 에러 핸들링|tech-challenge-defensive-error-handling]] - GitHub 폴링 에러 처리
- [[GraphQL→REST 전환|tech-challenge-graphql-to-rest]] - API 방식 전환
- [[SQLite 쓰기 직렬화|tech-challenge-sqlite-write-serialization]] - SQLite 락/경합 안정화

### 아키텍처 결정 (ADR)
주요 기술적 의사결정 기록

- [[ADR-001: Nginx 도입|adr-001-nginx-reverse-proxy]]
- [[ADR-002: 스쿼시 머지 전략|adr-002-squash-merge-stacked-pr]]
- [[ADR-003: 주간 리더보드 시즌제|adr-003-weekly-leaderboard-season]]
- [[ADR-004: SQLite 선택|adr-004-sqlite-selection]]
- [[ADR-005: 서버 시간 UTC 통일|adr-005-utc-timezone-unification]]
- [[ADR-006: 포인트 가중치 및 제한 정책|adr-006-point-weight-and-limits]]
- [[ADR-007: 펫/가챠 시스템 설계|adr-007-pet-gacha-system]]
- [[ADR-008: 프로필 팔로우 단순화|adr-008-profile-follow-simplification]]
- [[ADR-009: GCP 마이그레이션|adr-009-gcp-migration-for-overseas-launch]]
- [[ADR-010: GCP 리전/사양 기준안|adr-010-gcp-region-and-instance-baseline]]
- [[ADR-011: 도메인 리다이렉트 전환|adr-011-domain-cutover-with-redirect]]
- [[ADR-012: CommitPlease 도메인 확정|adr-012-commitplease-domain-finalization]]
- [[ADR-013: dev 통합 브랜치 전략|adr-013-dev-branch-staged-release-strategy]]

### 회의록
- 일별 회의록 (사이드바 참조)

---

## 🔗 링크

- 🌐 [서비스 접속](https://commitplease.com/)
- ↪️ [기존 도메인(리다이렉트)](https://jandiplease.duckdns.org/)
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
