# /sync-pr - PR 기획서 동기화 명령

Merged PR을 분석하여 기획서(pre-report.md)에 반영합니다.

## 저장소 정보

- **GitHub Repository**: https://github.com/boostcampwm2025/web19-estrogenquattro
- **상태 파일**: `.claude/sync-pr-state.json`

## 실행 절차

### 1. 상태 파일 확인

`.claude/sync-pr-state.json`에서 마지막 동기화 시점을 읽습니다:

```json
{
  "last_synced_at": "2026-01-21T15:34:14Z"
}
```

### 2. Merged PR 목록 조회

```bash
gh pr list --repo boostcampwm2025/web19-estrogenquattro --state merged --limit 50 --json number,title,body,mergedAt
```

### 3. 신규 PR 필터링

`last_synced_at`보다 이후에 머지된 PR만 처리합니다 (`mergedAt` 기준).

### 4. PR 분석 및 반영

**모든 prefix 검토** (feat, fix, docs, setting, refactor, chore 등)

각 PR에 대해:
1. PR 제목과 본문 확인
2. 기획서에 이미 반영된 내용인지 확인
3. 신규 기능/변경사항이면 적절한 섹션에 추가
4. 태그 형식: `(PR #번호 반영)`

### 5. 상태 파일 업데이트

처리 완료 후 `last_synced_at`를 처리한 PR 중 가장 늦은 `mergedAt` 값으로 업데이트합니다.

## 반영 위치 (pre-report.md 섹션)

| PR 유형 | 반영 섹션 |
|---------|----------|
| 맵/공간 관련 | 3.2 변화하는 가상 공간 |
| 개인 성취/포인트 | 3.3 개인화 및 리워드 시스템 |
| 캐릭터/펫 | 3.4 캐릭터 시스템 / 펫 마스코트 시스템 |
| GitHub 연동 | 3.5 GitHub 활동 연동 |
| 채팅/상호작용 | 3.6 소통 및 상호작용 |
| 인프라/배포 | 5. 개발 우선순위 > 인프라 |

## 반영된 PR 기록

처리된 PR은 `pre-report.md`의 `## 9. 반영된 PR 목록` 섹션에 기록:

```markdown
## 9. 반영된 PR 목록

| PR | 제목 | 머지일 | 반영 내용 |
|----|------|--------|----------|
| #161 | feat: GitHub polling api 연동 | 2026-01-21 | 3.5 GitHub 연동 - 폴링 API 구현 완료 |
```

- 최신 PR이 위로 오도록 역순 정렬

## 주의사항

- 회의록(wXX-dayYY)에서 이미 결정/반영된 내용은 중복 반영 주의
- 구현 완료된 기능은 "진행 중"에서 "확정 (MVP)"으로 이동 검토
- PR 본문에 기획 관련 결정이 있으면 우선 반영
