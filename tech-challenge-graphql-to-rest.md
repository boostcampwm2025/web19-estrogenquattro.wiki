# GitHub 폴링: GraphQL에서 REST API로 전환

> 📅 2026-01-27 | 🔗 [#240](https://github.com/boostcampwm2025/web19-estrogenquattro/issues/240) | 🏷️ GitHub API, 성능 최적화

## 문제 상황

GitHub 활동을 감지하기 위해 **GraphQL API**를 사용 중이었으나, 이벤트 상세 정보(레포지토리명, PR 제목 등)를 얻을 수 없었음

### 기존 방식 (GraphQL)

```graphql
{
  user(login: "username") {
    contributionsCollection {
      totalCommitContributions  # 숫자만 제공
      totalPullRequestContributions
    }
  }
}
```

**한계점**: "커밋 3개" 라는 숫자만 알 수 있고, 어떤 레포에서 어떤 커밋인지 알 수 없음

---

## 해결: REST Events API로 전환

### 비교 분석

| 항목 | GraphQL | REST Events API |
|------|---------|-----------------|
| 정보 수준 | 총량만 (숫자) | **상세 정보** (레포명, 메시지, 제목) |
| 감지 지연 | 실시간 (폴링 주기) | 평균 8분, 최대 30분+ |
| Rate Limit | 매 요청 소모 | **ETag로 304면 0 소모** |
| Private 기여 | 포함 | 미포함 (`/events/public`) |

### 선택 이유

**이벤트 상세 정보**가 게임 UX에 필수적 (포인트 히스토리에 "feat: 로그인 구현" 표시)

감지 지연은 게임 특성상 허용 가능 (즉각 반응보다 재미 요소가 중요)

---

## 핵심 구현

### 1. ETag 기반 조건부 요청

```typescript
// 첫 요청
GET /users/{username}/events/public
→ 200 OK + ETag: "abc123"

// 이후 요청
GET /users/{username}/events/public
If-None-Match: "abc123"
→ 304 Not Modified (Rate Limit 소모 없음!)
```

**효과**: 변화 없을 때 Rate Limit 절약

### 2. 이벤트 ID 함정 발견

**문제**: GitHub 이벤트 ID는 시간순이 아님!

```
ID: 7860880060, Type: PushEvent,   time: 10:39:06Z
ID: 6090909336, Type: IssuesEvent, time: 10:39:10Z (더 최신!)
```

BigInt 비교로 `7860880060 > 6090909336`이지만, IssuesEvent가 더 최신

**해결**: ID 크기 비교 대신 **배열 인덱스 기반 findIndex** 사용

```typescript
// GitHub Events API는 created_at 내림차순 정렬
// lastEventId 앞에 있는 것들이 새 이벤트
const lastIndex = events.findIndex(e => e.id === lastEventId);
const newEvents = events.slice(0, lastIndex);
```

### 3. 추가 API 호출로 상세 정보 조회

| 이벤트 | 부족한 정보 | 추가 API |
|--------|------------|----------|
| PushEvent | 커밋 개수, 메시지 | **Compare API** |
| PullRequestEvent | PR 제목 | **PR API** |
| PullRequestReviewEvent | PR 제목 | **PR API** |

```typescript
// PushEvent → Compare API로 커밋 상세 조회
GET /repos/{owner}/{repo}/compare/{before}...{head}
→ { total_commits: 3, commits: [{ message: "feat: ..." }] }

// PullRequestEvent → PR API로 제목 조회
GET /repos/{owner}/{repo}/pulls/{number}
→ { title: "feat: 로그인 구현" }
```

---

## 머지 커밋 판별

Compare API 응답에서 실제 커밋만 카운트 (머지 커밋 제외)

```typescript
function isMergeCommit(commit) {
  // 방법 1: parents가 2개 이상 (가장 확실)
  if (commit.parents.length >= 2) return true;

  // 방법 2: GitHub이 커미터인 경우 (PR 머지)
  if (commit.commit.committer?.name === 'GitHub') return true;

  return false;
}

const actualCommitCount = commits.filter(c => !isMergeCommit(c)).length;
```

---

## 폴링 전략

### 폴링 주기

```typescript
const POLL_INTERVAL = 120_000;         // 120초 (기본)
const POLL_INTERVAL_BACKOFF = 600_000; // 10분 (rate limit 시)
```

| 응답 | 다음 폴링 |
|------|----------|
| 200 OK | 120초 |
| 304 Not Modified | 120초 |
| 401 Unauthorized | **폴링 중지** |
| 403/429 Rate Limit | **10분** |

### 첫 폴링 처리 (Baseline)

접속 전 이벤트는 브로드캐스트하지 않음:

```
첫 요청 → lastEventId = 최신 이벤트 ID (브로드캐스트 X)
이후 요청 → lastEventId 이후 이벤트만 처리 (브로드캐스트 O)
```

---

## 결과

### Before vs After

| 항목 | Before (GraphQL) | After (REST) |
|------|-----------------|--------------|
| 포인트 히스토리 | "커밋 +2" | "feat: 로그인 구현 +2" |
| Rate Limit 효율 | 매번 소모 | 변화 없으면 0 |
| 폴링 주기 | 30초 | 120초 (지연 고려) |

---

## 배운 점

1. **API 선택은 트레이드오프**: 실시간성 vs 상세 정보
2. **ETag 활용**: Rate Limit 절약의 핵심
3. **가정 검증 필수**: 이벤트 ID가 시간순이라는 가정이 틀렸음
4. **Fallback 설계**: PR API 실패 시 `#PR번호`로 대체

---

## 관련 자료

- [GitHub Events API 공식 문서](https://docs.github.com/en/rest/activity/events)
- [GitHub 폴링 시스템 내부 문서](https://github.com/boostcampwm2025/web19-estrogenquattro/blob/main/docs/api/GITHUB_POLLING.md)
