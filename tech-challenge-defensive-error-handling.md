# GitHub 폴링 서비스 방어적 에러 핸들링

> 📅 2026-01-30 | 🔗 [#347](https://github.com/boostcampwm2025/web19-estrogenquattro/issues/347) | 🏷️ 에러 핸들링, 안정성

## 문제 상황

GitHub 폴링 서비스에서 **예상치 못한 예외 발생 시 전체 폴링이 중단**되는 문제

### 발견 경위

Issue #319 분석 중 발견. `GithubPollService`의 일부 경로에 try-catch가 없어 unhandled rejection 가능성 존재.

---

## 취약점 분석

### 보호 현황 점검

| 위치 | 코드 | try-catch | 위험도 |
|------|------|:---------:|:------:|
| `pollGithubEvents` | `fetch()` 호출 | ✅ | - |
| `pollGithubEvents` | `res.json()` 파싱 | ❌ | 중 |
| `handlePoll` | 전체 흐름 | ❌ | **높음** |
| `processEvents` | 개별 이벤트 처리 | ❌ | 중 |
| `pollGithubEvents` | DB 작업 (5개 경로) | ❌ | 중 |

### 실패 시나리오

```
GitHub API 비정상 응답 (HTML 에러 페이지)
  ↓
res.json() 파싱 실패
  ↓
Unhandled rejection
  ↓
❌ 해당 유저 폴링 영구 중단
```

---

## 해결: 다층 방어 전략

### 방어 계층 설계

```
┌─────────────────────────────────────────────┐
│ Layer 1: handlePoll 최상위 try-catch        │ ← 최후의 방어선
├─────────────────────────────────────────────┤
│ Layer 2: res.json() 파싱 보호               │
├─────────────────────────────────────────────┤
│ Layer 3: 개별 이벤트 처리 보호              │ ← 하나 실패해도 나머지 계속
├─────────────────────────────────────────────┤
│ Layer 4: DB 작업 보호 (5개 경로)            │ ← DB 실패해도 폴링 계속
└─────────────────────────────────────────────┘
```

---

## 구현 상세

### Layer 1: handlePoll 최상위 보호

```typescript
private async handlePoll(username: string) {
  try {
    // 기존 로직
  } catch (error) {
    this.logger.error(
      `[${username}] Unexpected error in handlePoll: ${error instanceof Error ? error.message : error}`,
    );
    // 이미 중지된 경우(401 등) 재스케줄링하지 않음
    if (this.pollingSchedules.has(username)) {
      this.scheduleNextPoll(username, POLL_INTERVAL);
    }
  }
}
```

**주의사항**:
- 401 토큰 만료 시 `stopPolling()` 호출 후 재스케줄링 안 함
- 403/429 rate limit 시 `POLL_INTERVAL_BACKOFF` (10분) 사용
- catch 블록에서 스케줄 존재 여부 확인 후 재스케줄링

### Layer 2: JSON 파싱 보호

```typescript
let eventsData: unknown;
try {
  eventsData = await res.json();
} catch (error) {
  this.logger.error(
    `[${username}] Failed to parse JSON response (status: ${res.status}, content-type: ${res.headers.get('content-type')})`,
  );
  return { status: 'error' };
}
```

**대응 케이스**: GitHub API가 HTML 에러 페이지 반환 시

### Layer 3: 개별 이벤트 보호

```typescript
for (const event of events) {
  try {
    // 기존 switch 로직
  } catch (error) {
    this.logger.error(
      `[${schedule.username}] Failed to process event ${event?.id ?? 'unknown'}: ${error}`,
    );
    continue;  // ✅ 나머지 이벤트 계속 처리
  }
}
```

**효과**: 하나의 malformed 이벤트가 전체를 망치지 않음

### Layer 4: DB 작업 보호

5개 경로 모두 동일 패턴:

```typescript
// 커밋 처리
if (details.commits.length > 0) {
  try {
    await this.githubService.incrementActivity(...);
    for (const commit of details.commits) {
      await this.pointService.addPoint(...);
    }
  } catch (error) {
    this.logger.error(`[${username}] Failed to save commit data: ${error}`);
  }
}
```

| 경로 | 실패 시 영향 |
|------|-------------|
| 커밋 | 커밋 기록만 누락, PR/이슈는 정상 |
| PR 생성 | PR 기록만 누락 |
| PR 머지 | 머지 기록만 누락 |
| 이슈 생성 | 이슈 기록만 누락 |
| PR 리뷰 | 리뷰 기록만 누락 |

---

## 결과

### Before vs After

| 상황 | Before | After |
|------|--------|-------|
| JSON 파싱 실패 | 폴링 영구 중단 | 120초 후 재시도 |
| 이벤트 1개 오류 | 전체 실패 | 나머지 계속 처리 |
| DB 저장 실패 | 폴링 중단 | 로그 후 계속 |
| 예상치 못한 에러 | 서비스 불안정 | 자동 복구 |

---

## 배운 점

1. **다층 방어 (Defense in Depth)**: 한 계층이 뚫려도 다음 계층이 방어
2. **Graceful Degradation**: 부분 실패 시 전체가 아닌 해당 부분만 영향
3. **로깅의 중요성**: 실패 시 디버깅 가능한 정보 (status, content-type 등) 포함
4. **상태 확인 후 재스케줄링**: 이미 중지된 폴링을 다시 시작하지 않도록

---

## 관련 자료

- [GitHub 폴링 시스템 문서](https://github.com/boostcampwm2025/web19-estrogenquattro/blob/main/docs/api/GITHUB_POLLING.md)
- [#319 GitHub API 크래시 분석](https://github.com/boostcampwm2025/web19-estrogenquattro/issues/319)
