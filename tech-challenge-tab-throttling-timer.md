# 기술 챌린지: 탭 비활성화 타이머 버그

> 📅 2026-01-20 | 해결: PR #205 | 🔗 w07-day02 1차 회의 (10:00~11:21)

## 문제 상황

집중 시간 측정 기능에서 **탭을 비활성화**하면 시간이 제대로 측정되지 않는 버그가 발생했습니다.

### 증상

```
"지금 한 30분 돌려봤거든요. 근데 10분밖에 안 되는 거예요.
이걸로 보면 13시간 돌아가야 하는데 지금 55분이라고 떠요."
- 이도현
```

- 탭을 비활성화한 상태에서 집중 시간이 느리게 증가
- 새로고침 시 집중 시간이 0으로 표시되는 현상
- 태스크 전환 후 새로고침하면 이전 태스크의 집중 시간이 사라짐

---

## 원인 분석

### 브라우저 쓰로틀링

```
"setInterval이랑 setTimeout을 쓰면 다른 탭으로 가면
스로틀링이 걸려서 뒤로 밀려버릴 수가 있다."
- 김훈기
```

브라우저는 **배터리 절약과 성능 최적화**를 위해 백그라운드 탭의 타이머를 쓰로틀링합니다:

| 브라우저 | 백그라운드 탭 쓰로틀링 |
|----------|----------------------|
| Chrome | 1초 → 최대 1분 간격으로 제한 |
| Firefox | 1초 → 최대 1초 간격 (덜 공격적) |
| Safari | 1초 → 최대 1분+ 간격 |

### 기존 코드의 문제점

```typescript
// 기존 방식: setInterval로 1초마다 count++
incrementFocusTime: () => set((s) => ({ focusTime: s.focusTime + 1 }))
```

- `setInterval`이 정확히 1초마다 실행된다고 가정
- 백그라운드 탭에서는 쓰로틀링으로 인해 **시간 손실** 발생

---

## 논의 과정

### 허트비트 방식 제안

```
"그래서 집중 시간 같은 거는 서버에서 1분마다 계속 허트비트처럼
브로드캐스트를 던져줘야 되지 않나."
- 김훈기
```

**장점**: 서버 시간 기준으로 정확한 동기화
**단점**: 네트워크 트래픽 증가, 서버 부하

### visibilitychange 이벤트 발견

```
"탭이 비활성화 됐을 때 이벤트가 있다. visibilitychange 이벤트."
- 이도현
```

```
"그러면 탭이 다시 활성화 됐을 때 서버에서 한번 가져오면 되겠네요."
- 송해찬
```

**결론**: 타임스탬프 기반 계산 + `visibilitychange` 조합으로 해결

---

## 해결 방안

### 타임스탬프 기반 시간 계산

`setInterval`의 콜백 실행 횟수에 의존하지 않고, **타임스탬프 차이**로 경과 시간을 계산합니다.

```typescript
// 변경된 방식: 타임스탬프 기반 계산
getFocusTime: () => {
  if (status === "FOCUSING" && serverReceivedAt > 0) {
    const clientElapsed = Math.floor((Date.now() - serverReceivedAt) / 1000);
    return baseFocusSeconds + serverCurrentSessionSeconds + clientElapsed;
  }
  return baseFocusSeconds;
}
```

### 주요 변수

| 변수 | 설명 |
|------|------|
| `baseFocusSeconds` | 서버에서 받은 누적 집중 시간 |
| `serverCurrentSessionSeconds` | 서버에서 계산한 현재 세션 경과 시간 |
| `serverReceivedAt` | 서버 응답을 받은 클라이언트 타임스탬프 |
| `clientElapsed` | 서버 응답 이후 클라이언트에서 경과한 시간 |

### visibilitychange 이벤트 활용

```typescript
document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'visible') {
    // 탭 복귀 시 즉시 UI 갱신
    // getFocusTime()이 타임스탬프 기반이므로 자동으로 정확한 시간 계산
  }
});
```

---

## 아키텍처

### 시간 계산 흐름

```
┌─────────────────────────────────────────────────────────────┐
│                         Server                               │
├─────────────────────────────────────────────────────────────┤
│  focused 이벤트 발생 시:                                      │
│  - totalFocusSeconds (DB에 저장된 누적 시간)                  │
│  - currentSessionSeconds (현재 세션 경과 시간 = now - start) │
└─────────────────────────────────────────────────────────────┘
                              │
                    Socket.io │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        Client                                │
├─────────────────────────────────────────────────────────────┤
│  수신 시점 기록:                                              │
│  - baseFocusSeconds = totalFocusSeconds                     │
│  - serverCurrentSessionSeconds = currentSessionSeconds       │
│  - serverReceivedAt = Date.now()                            │
│                                                              │
│  표시 시간 계산:                                              │
│  - clientElapsed = (Date.now() - serverReceivedAt) / 1000   │
│  - displayTime = base + serverSession + clientElapsed       │
└─────────────────────────────────────────────────────────────┘
```

### 탭 상태별 동작

```mermaid
stateDiagram-v2
    [*] --> Active: 페이지 로드
    Active --> Background: 탭 전환
    Background --> Active: 탭 복귀

    state Active {
        [*] --> Tick
        Tick --> Calculate: 1초 간격
        Calculate --> Render
        Render --> Tick
    }

    state Background {
        [*] --> Throttled
        Throttled --> Throttled: 쓰로틀링 적용
        note right of Throttled: setInterval 지연되어도\n타임스탬프 기반이므로 문제 없음
    }

    state "탭 복귀" as Active2 {
        [*] --> Recalculate: visibilitychange
        Recalculate --> Render2: getFocusTime()
        note right of Recalculate: Date.now() 기준\n정확한 시간 계산
    }
```

---

## 변경 파일

| 파일 | 변경 내용 |
|------|----------|
| `useFocusTimeStore.ts` | 타임스탬프 기반 getFocusTime(), 태스크 전환 시 emit 허용 |
| `useTasksStore.ts` | 타임스탬프 기반 getTaskDisplayTime(), toggleTaskTimer() |
| `TasksMenu.tsx` | 타임스탬프 기반 렌더링 |
| `RemotePlayer.ts` | 타임스탬프 기반 집중 시간 표시 |

---

## 결과

- 탭을 비활성화했다가 다시 돌아와도 **정확한 집중 시간** 표시
- `visibilitychange` 이벤트로 탭 복귀 시 **즉시 UI 갱신**
- 태스크 전환 후 새로고침해도 이전 태스크의 **집중 시간 유지**
- 브라우저 쓰로틀링에 **완전히 독립적**인 시간 계산

---

## 교훈

1. **브라우저 타이머는 신뢰할 수 없다**: 백그라운드 탭에서는 `setInterval`/`setTimeout`이 지연됨
2. **타임스탬프 기반 설계**: 콜백 실행 횟수가 아닌 시간 차이로 계산
3. **visibilitychange 활용**: 탭 상태 변화 감지로 UX 개선
4. **서버-클라이언트 시간 동기화**: 서버 시간을 기준점으로 삼고 클라이언트는 offset만 계산

---

## 참석자

- J070_김준혁, J086_김훈기, J147_송해찬, J181_이도현

---

## 관련 자료

- [PR #205: fix: 탭 비활성화 시 집중 시간 업데이트 안되는 버그 수정](https://github.com/boostcampwm2025/web19-estrogenquattro/pull/205)
- [Issue #192: 탭 비활성화 시 집중 시간 업데이트 안되는 버그](https://github.com/boostcampwm2025/web19-estrogenquattro/issues/192)
- [MDN: Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
- [Chrome Developers: Background Tabs](https://developer.chrome.com/blog/background_tabs/)
