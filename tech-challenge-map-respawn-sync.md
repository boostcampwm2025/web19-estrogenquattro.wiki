# 맵 전환 후 리스폰 위치 동기화 문제

> 📅 2026-01-30 | 🔗 [#328](https://github.com/boostcampwm2025/web19-estrogenquattro/issues/328) | 🏷️ Socket.io, 멀티플레이어 동기화

## 문제 상황

맵 전환 후 리스폰된 플레이어의 위치가 **다른 유저에게 동기화되지 않는** 버그 발생

### 재현 방법

1. 여러 유저가 같은 방에 접속
2. 프로그레스 100% 도달하여 맵 전환 발생
3. 맵 전환 후 다른 유저의 위치 확인 → **이전 위치에 그대로 표시됨**

---

## 원인 분석

### 코드 흐름 추적

```
서버: progress 100% 도달
  ↓
서버 → 클라이언트: map_switch { mapIndex }
  ↓
SocketManager.onMapSwitch(mapIndex)
  ↓
MapScene.performMapSwitch(mapIndex)
  ↓
this.player.setPosition(spawnPos.x, spawnPos.y)  ← ❌ 로컬만 변경
```

### 근본 원인

`MapScene.performMapSwitch()`에서 플레이어 리스폰 후 **새 위치를 서버에 전송하지 않음**:

```typescript
// frontend/src/game/scenes/MapScene.ts
if (this.player) {
  const spawnPos = this.mapManager.getRandomSpawnPosition();
  this.player.setPosition(spawnPos.x, spawnPos.y);
  // ❌ 서버에 새 위치 전송 없음
}
```

---

## 해결 방안 비교

| 방안 | 설명 | 장점 | 단점 |
|------|------|------|------|
| **1. moving 래퍼** | 리스폰 후 기존 moving 이벤트 전송 | 기존 인프라 재사용, 서버 변경 없음 | 의미상 부정확 |
| 2. 전용 이벤트 | `respawned` 이벤트 신규 추가 | 명확한 의미 | 오버엔지니어링 |
| 3. 서버 주도 | map_switch 응답에 좌표 포함 | 서버 권위적 설계 | 큰 구조 변경 필요 |

### 선택: 방안 1 (moving 래퍼)

**이유**: 기존 인프라를 재사용하여 최소한의 변경으로 해결

---

## 구현

### 1. SocketManager에 래퍼 메서드 추가

```typescript
// frontend/src/game/managers/SocketManager.ts

/**
 * 리스폰 위치를 서버에 전송 (moving 이벤트 래퍼)
 * - 맵 전환 후 플레이어 위치 동기화에 사용
 * - 기존 moving 이벤트 인프라 재사용
 */
public sendRespawnPosition(x: number, y: number): void {
  const socket = getSocket();
  if (!socket) return;

  socket.emit('moving', {
    x,
    y,
    isMoving: false,
    direction: 'down',
    timestamp: Date.now(),
  });
}
```

### 2. 맵 전환 시 호출

```typescript
// frontend/src/game/scenes/MapScene.ts
private performMapSwitch(mapIndex: number) {
  this.mapManager.switchToMap(mapIndex, () => {
    // ... 기존 설정 코드 ...

    // 플레이어 리스폰 + 위치 동기화
    if (this.player) {
      const spawnPos = this.mapManager.getRandomSpawnPosition();
      this.player.setPosition(spawnPos.x, spawnPos.y);
      this.socketManager.sendRespawnPosition(spawnPos.x, spawnPos.y);  // ✅ 추가
    }
  });
}
```

---

## 추가 검토: 이벤트 순서 문제

### 우려 사항

> 리스폰 직후 moving 이벤트가 다른 클라이언트의 맵 전환 완료 전에 도착하면 유실되지 않을까?

### 검토 결과: 문제 없음

**핵심**: `otherPlayers` Map이 맵 전환 시에도 **유지**됨

```typescript
// performMapSwitch()에서 otherPlayers를 건드리지 않음
private performMapSwitch(mapIndex: number) {
  this.mapManager.switchToMap(mapIndex, () => {
    this.setupCollisions();
    this.setupUI();
    // otherPlayers는 그대로 유지
  });
}
```

**시나리오 분석**:

| 순서 | B가 받는 이벤트 | 결과 |
|------|----------------|------|
| Case 1 | moved → map_switch | ✅ 위치 업데이트 후 맵 전환 |
| Case 2 | map_switch → moved | ✅ 맵 전환 후 위치 업데이트 |

---

## 설계 결정

### Q. 리스폰 좌표를 클라이언트가 결정해도 되나요?

**결정: 유지**

- 치팅 가능성은 있음 (임의 좌표 전송 가능)
- 하지만 이 게임 특성상 **치팅 방지보다 단순성 우선**
- 향후 필요 시 서버 주도 리스폰으로 전환 가능

---

## 배운 점

1. **기존 인프라 재사용**: 새 이벤트를 만들기 전에 기존 이벤트를 래핑하는 방법 검토
2. **상태 유지 확인**: 씬 전환 시 어떤 객체가 유지/파괴되는지 코드로 확인
3. **이벤트 순서 분석**: 분산 시스템에서 이벤트 순서가 보장되지 않을 때의 시나리오 분석
4. **트레이드오프**: 완벽한 설계 vs 실용적 선택 (치팅 방지 < 단순성)

---

## 관련 자료

- [Socket.io 이벤트 명세](https://github.com/boostcampwm2025/web19-estrogenquattro/blob/main/docs/api/SOCKET_EVENTS.md)
- [게임 엔진 구조](https://github.com/boostcampwm2025/web19-estrogenquattro/blob/main/docs/architecture/GAME_ENGINE.md)
