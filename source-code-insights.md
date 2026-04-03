# Claude Code 소스코드 심층 분석

> 실제 Claude Code 소스코드 분석 결과 (2026-04-01)  
> 원본: `/codex-vault/research/2026-04-01-claude-code-source-analysis.md`

---

## 핵심 요약

| 모듈 | 핵심 인사이트 | 소스 위치 |
|------|-------------|---------|
| Bridge | 세션마다 work ID / ingress JWT / compat ID 관리. OAuth 토큰은 자식 env에서 제거. | `bridgeMain.ts:163` |
| Memdir | MEMORY.md 200줄/25KB 제한. 초과 시 경고. topic 파일 분리 강제. | `memdir.ts:34` |
| Compact | hook-aware /compact → 자동 임계값 → 세션메모리 폴백 → micro/time 기반 tool 정리 | `compact.ts:374` |
| Hooks | REPL bridge hook이 백그라운드 세션 초기화. 권한 컨텍스트가 auto-approve/persist 결정 | `useReplBridge.tsx:1` |

---

## 1. Bridge — 원격 세션 관리 내부 구조

### 핵심 동작

```
runBridgeLoop:
  - per-session: handle, start_time, ingress_token, timer, compat_id
  - 만료된 JWT → reconnectSession으로 재큐잉 (Redis stuck 방지)
  - 자식 프로세스에서 OAuth 토큰 제거 + ingress 토큰만 주입
  - stdout 감시: activity, permission prompt, 첫 user 메시지 → 세션 타이틀 자동 설정
```

### 환경 API 우회 경로 (숨겨진 기능)

Environments API 완전 우회 경로가 존재한다:
1. `/v1/code/sessions` 로 세션 생성
2. OAuth → worker JWT/epoch 교환 (`/bridge` 엔드포인트)
3. SSE 트랜스포트 구성
4. echo 트래픽 dedup + 선제적 re-auth 스케줄링

→ **GrowthBook 게이트 뒤에 숨겨져 있음** (`remoteBridgeCore.ts:166`)

### 실용 팁

> "원격 제어가 계속 비활성화된다면, 토글을 맹목적으로 켜기보다 auth를 갱신해라."  
> bridge는 3회 init 실패 후 재시도를 멈추고 10초 후 enable 스위치를 자동 초기화한다.

---

## 2. Memdir — 메모리 서브시스템 완전 해부

### 두 단계 워크플로우 (강제)

```
MEMORY.md:
  - 한 줄 참조만 기록: "auth 설정 → auth.md 참조"
  - 200줄 / 25KB 초과 시 경고 + 잘림
  - 자세한 내용은 topic 파일(auth.md 등)에 분리

topic 파일들:
  - ~/.claude/memory/auth.md, testing.md, ...
  - 실제 내용이 여기 들어감
```

### Kairos 모드 (장기 세션)

```python
# 일반 모드: MEMORY.md 직접 편집
MEMORY.md 수정

# Kairos(assistant) 모드: 날짜별 로그 추가
logs/2026/04/2026-04-04.md 에 timestamped bullet 추가
# → nightly dream distillation(야간 요약) 작업이 여기서 가져감
```

> **함의:** 장기 실행 에이전트 세션에서는 MEMORY.md를 직접 수정하면 안 된다.  
> 날짜별 로그 경로에 추가해야 야간 요약 작업이 정상 동작한다.

### 쿼리 타임 recall 메커니즘

```
1. 최대 200개 Markdown 파일 스캔
2. frontmatter 파싱 + manifest 생성
3. Sonnet에게 JSON 스키마로 "최대 5개 관련 메모리" 선택 요청
4. 이미 서페이스된 것 또는 최근 사용 도구와 연관된 것은 제외
```

→ **Claude가 "기억하는 것 같다"면** `~/.claude/projects/`에 auto-save된 것이 recall된 것

### 보안 하드닝

team memory 경로 보호:
- null byte, Unicode 트릭, 절대경로 키 거부
- realpath 워크로 dangling symlink / 루프 탐지
- 쓰기 전 전체 검증

---

## 3. Compact — 컨텍스트 압축 전략 전체 계층

```
Level 1: /compact 명령 (수동)
  └ hook 지시 + 사용자 지시 병합
  └ 1-turn 스트리밍 요약 (캐시 공유)
  └ prompt-too-long이면 오래된 API 라운드부터 drop 후 재시도

Level 2: Auto-compact (자동)
  └ 20K 토큰 output 예약
  └ 3회 실패 시 중단

Level 3: Session-memory compact
  └ API 요약 없이 디스크 메모리로 대체 가능
  └ → 네트워크 없이도 갑자기 compaction이 일어나는 이유

Level 4: Micro-compact (도구 결과 정리)
  └ Read/Bash/Grep/Web 결과 토큰 추정
  └ 캐시 편집 적용 또는 [Old tool result content cleared] 대체
  └ 1시간 idle 후 자동 발동

Level 5: API micro-compact (Ant 빌드)
  └ tool use 지우기, 마지막 N thinking turn 유지
  └ 서버 측 컨텍스트 관리와 클라이언트 휴리스틱 정렬
```

### compaction 후 복원 범위

compaction 이후 자동 복원되는 것:
- 최근 파일 읽기 결과 (50K 토큰 한도)
- plan 파일 / plan-mode 리마인더
- async-agent 상태 목록
- deferred tool 스키마 + MCP 지시사항

**복원되지 않는 것:**
- 오래된 tool 결과 (micro-compact에 의해 정리됨)
- 명시적으로 `/compact` 실행 전에 명시한 정보가 아닌 것

### Post-compact 정리 항목

`runPostCompactCleanup`이 지우는 것:
- memoized 사용자 컨텍스트
- 분류기 승인 (classifier approvals)
- Bash speculative 체크
- beta tracing 상태

**남겨두는 것:** invoked skill 목록 (의도적으로 유지)

---

## 4. Hooks — 비동기 UX 오케스트레이션

### REPL Bridge Hook

```typescript
// useReplBridge.tsx:1
- AppState 감시
- 반복 실패 후 재시도 스로틀
- 이전 teardown 완료 대기
- init 경로 동적 import
- inbound CLAUDE 메시지 + 첨부파일 → REPL 큐 주입
```

### Deferred Hook 메시지

```typescript
// useDeferredHookMessages.ts:4
- UI는 즉시 렌더링
- session-start hook은 백그라운드에서 resolve
- onSubmit이 첫 API 호출 전에 await할 수 있도록 promise 콜백 노출
```

→ **함의:** hook 결과가 첫 API 호출 전에 반드시 처리됨

### 도구 권한 컨텍스트

```
PermissionContext.ts:45:
  - 각 승인/거부를 로깅
  - 분류기(classifier)로 자동 승인 가능
  - 결정사항 영속화 (persist)
  - 취소 시 tool 사용 중단
  - user / hook / classifier 세 가지 소스를 단일 플로우로
```

---

## 5. 소스코드 분석에서 나온 실용 권장사항

### MEMORY.md 운용

```markdown
# 좋은 MEMORY.md 항목
- auth 설정: auth.md 참조
- DB 스키마: database.md 참조

# 나쁜 MEMORY.md 항목
## Auth 설정
JWT_SECRET은 환경변수 JWT_SECRET에서 로드...
(긴 내용 → 200줄 초과 시 경고 + 잘림)
```

### 세션 시작 메시지 전략

> "Make your first user message descriptive — the bridge captures the first true human line to auto-title remote sessions."

첫 메시지가 세션 타이틀이 된다. 의미 있는 첫 메시지를 쓰면 나중에 세션을 재개할 때 찾기 쉽다.

### /compact 활용

```bash
# /compact 직전에 원하는 섹션 지시:
"compaction 시 현재 버그 수정 컨텍스트와 TODO 목록을 반드시 포함해줘"
→ code가 hook 출력 + 사용자 지시를 병합해서 요청한 섹션을 따름
```

### 장기 idle 대응

```
1시간+ idle 후:
- micro-compact가 오래된 tool 결과를 [Old tool result content cleared]로 대체
→ 중요한 tool 출력은 항상 파일에 저장해야 함
→ 오래된 세션 재개 시 핵심 tool 결과 다시 실행 필요
```

### 원격 컨트롤 장애 대응

```
Claude Code 원격 제어가 갑자기 꺼진다면:
- 토글 반복 ❌
- auth 갱신 ✅
- bridge는 3회 실패 후 재시도 중단 + 10초 후 enable 스위치 자동 OFF
```

---

## 6. 놀라운 발견

### 네트워크 없이 compaction 발생하는 이유

Session memory compaction이 API 요약 호출을 **완전히 건너뛸 수 있다**:
- 저장된 세션 로그를 summary로 직접 주입
- → 네트워크 활동 없이 갑자기 compaction이 발생하는 이유가 이것

### Environments API 완전 우회

CLI가 Environments API를 완전히 우회하는 숨겨진 경로 존재:
- `/v1/code/sessions` → `/bridge` → SSE transport
- GrowthBook 피처 게이트 뒤에 숨겨짐
- → 특정 조건에서 예상치 못한 세션 동작의 원인이 될 수 있음

### 1시간 idle = tool 결과 삭제

> "A one-hour idle gap is enough for the time-based microcompactor to wipe older tool outputs."

→ **중요한 데이터는 항상 파일에 저장해야 한다. 대화 내 tool 결과는 1시간 후 사라진다.**

---

## 참고 소스 위치

| 분석 항목 | 소스 파일 |
|-----------|----------|
| Bridge 루프 | `src/bridge/bridgeMain.ts:163` |
| 세션 스포너 | `src/bridge/sessionRunner.ts:248` |
| 원격 브리지 코어 | `src/bridge/remoteBridgeCore.ts:166` |
| Memdir 메인 | `src/memdir/memdir.ts:205` |
| 메모리 스캔 | `src/memdir/memoryScan.ts:24` |
| Compact 메인 | `src/services/compact/compact.ts:374` |
| Auto compact | `src/services/compact/autoCompact.ts:32` |
| Session memory compact | `src/services/compact/sessionMemoryCompact.ts:437` |
| Micro compact | `src/services/compact/microCompact.ts:400` |
| Post-compact 정리 | `src/services/compact/postCompactCleanup.ts:31` |
| REPL bridge hook | `src/hooks/useReplBridge.tsx:1` |
| Deferred hook | `src/hooks/useDeferredHookMessages.ts:4` |
| Permission context | `src/hooks/toolPermission/PermissionContext.ts:45` |
