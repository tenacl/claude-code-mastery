# Claude Code 완전 마스터 가이드

## 이 레포의 위치 (agent-research-map 기준)
- **속하는 축**: 축 1(구성) — Claude Code를 실제로 세팅하고 하네스를 구현하는 실전 구성 관점을 제공한다
- **전체 지도**: https://github.com/tenacl/agent-research-map
- **다음에 읽을 것**: [claude-code-study](https://github.com/tenacl/claude-code-study)

> 온보딩 → 응용 → 멀티에이전트 운용 → 하네스 엔지니어링까지  
> `.claude/` 폴더 해부 + 유출 시스템 프롬프트 분석 결합본  
> 정리: 익환 (2026-04-04)

---

## 목차

1. [Claude Code란 무엇인가](#1-claude-code란-무엇인가)
2. [온보딩 — 설치부터 첫 설정까지](#2-온보딩--설치부터-첫-설정까지)
3. [.claude/ 폴더 완전 해부](#3-claude-폴더-완전-해부)
4. [유출 시스템 프롬프트 분석](#4-유출-시스템-프롬프트-분석)
5. [기본 사용법 마스터](#5-기본-사용법-마스터)
6. [응용 — 커스텀 커맨드 · 규칙 · Hooks](#6-응용--커스텀-커맨드--규칙--hooks)
7. [멀티에이전트 운용](#7-멀티에이전트-운용)
8. [하네스 엔지니어링](#8-하네스-엔지니어링)
9. [실전 체크리스트](#9-실전-체크리스트)

---

## 1. Claude Code란 무엇인가

Claude Code는 터미널에서 동작하는 **에이전틱 코딩 도구**다.  
단순한 코드 자동완성이 아니라 **실제로 파일을 읽고, 수정하고, 명령어를 실행하고, 깃을 조작하고, PR을 만드는** AI 에이전트다.

### 핵심 차이점

| 일반 AI 채팅 | Claude Code |
|-------------|-------------|
| 코드를 보여줌 | 파일을 직접 수정함 |
| 사용자가 복붙 | 자동으로 적용 |
| 컨텍스트 없음 | 프로젝트 전체 파악 |
| 단발성 | 세션 간 메모리 유지 |

### 아키텍처

```
사용자 ↔ Claude Code CLI (터미널)
              ↓
         CLAUDE.md (프로젝트 지식)
              ↓
      Claude Agent SDK (Anthropic API)
              ↓
    [도구: Read/Write/Edit/Bash/Task/Skill]
              ↓
         실제 파일시스템 · Git · GitHub
```

---

## 2. 온보딩 — 설치부터 첫 설정까지

### 설치

```bash
# macOS/Linux (권장)
curl -fsSL https://claude.ai/install.sh | bash

# Homebrew
brew install --cask claude-code

# Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex
```

### 첫 실행

```bash
cd ~/your-project
claude
/init   # Claude Code가 프로젝트 읽고 starter CLAUDE.md 자동 생성
```

### 5단계 시작 순서

```
1단계: /init → CLAUDE.md 생성 → 핵심만 남기고 200줄 이하로 다이어트
2단계: .claude/settings.json → allow/deny 권한 정책 설정
3단계: .claude/commands/ → 자주 쓰는 워크플로우 커맨드 1~2개 추가
4단계: CLAUDE.md가 커지면 → .claude/rules/로 분리 + 경로 스코핑
5단계: ~/.claude/CLAUDE.md → 개인 원칙 (전 프로젝트 적용)
```

---

## 3. .claude/ 폴더 완전 해부

### 전체 구조

```
프로젝트/
├── .claude/                    # 팀 공유 (git 커밋)
│   ├── CLAUDE.md               # ★ 핵심 — 시스템 프롬프트로 직접 주입
│   ├── CLAUDE.local.md         # 개인 전용 (자동 gitignore)
│   ├── rules/                  # 관심사별 분리 규칙
│   │   ├── api-conventions.md
│   │   ├── testing.md
│   │   └── security.md
│   ├── commands/               # 커스텀 슬래시 커맨드
│   │   ├── review.md           → /project:review
│   │   └── fix-issue.md        → /project:fix-issue
│   ├── skills/                 # Claude 자동 감지 워크플로우
│   │   └── security-review/
│   │       ├── SKILL.md
│   │       └── DETAILED_GUIDE.md
│   ├── agents/                 # 서브에이전트 페르소나
│   │   ├── code-reviewer.md
│   │   └── security-auditor.md
│   └── settings.json           # 권한 정책
│
~/.claude/                      # 개인 전용 (로컬)
├── CLAUDE.md                   # 전역 개인 원칙
├── projects/                   # 세션 기록 + auto-memory
├── commands/                   # 개인 커맨드 (/user:xxx)
├── skills/                     # 개인 스킬
└── agents/                     # 개인 에이전트
```

---

### CLAUDE.md — 가장 중요한 파일

**Claude Code 세션 시작 시 제일 먼저 시스템 프롬프트로 로드된다.**

#### 써야 할 것

```markdown
## 빌드/테스트 명령어
- 빌드: `npm run build`
- 테스트: `npm test`
- 린트: `npm run lint`

## 아키텍처
- Turborepo 모노레포 (apps/, packages/ 구조)
- TypeScript strict 모드 — 미사용 변수 = 에러
- 에러 핸들링: `logger.error()` 사용, console.log 절대 금지

## 코딩 컨벤션
- import는 절대 경로 (`@/components/...`)
- 컴포넌트 파일명: PascalCase
- 유틸 함수: camelCase
```

#### 쓰지 말 것

- 린터/포매터 설정으로 해결 가능한 것
- 링크로 대체 가능한 전체 문서
- 이론 설명하는 긴 단락

> **200줄 제한** — 초과하면 컨텍스트를 잡아먹고 지시 준수율이 떨어진다.

#### 계층 구조 (모두 병합됨)

```
~/.claude/CLAUDE.md           # 전역 (모든 프로젝트)
    ↓ 병합
프로젝트/CLAUDE.md             # 프로젝트 공통
    ↓ 병합
프로젝트/CLAUDE.local.md       # 개인 전용
    ↓ 병합
서브디렉토리/CLAUDE.md          # 폴더별 규칙
```

---

### rules/ — 관심사 분리

CLAUDE.md가 커지면 rules/ 폴더로 분리한다.

```markdown
<!-- .claude/rules/api-conventions.md -->
# API 규칙
- REST 엔드포인트: `/api/v1/resource`
- 응답 형식: `{ data, error, meta }`
- 인증: Bearer 토큰
```

#### 경로 스코핑 (강력 기능)

```markdown
---
paths:
  - src/api/**
  - src/handlers/**
---
# API Rules
이 규칙은 src/api/ 또는 src/handlers/ 파일 편집 시에만 로드된다.
```

→ 해당 파일 작업 시에만 활성화. 불필요한 컨텍스트 낭비 없음.

---

### commands/ — 커스텀 슬래시 커맨드

`.claude/commands/파일명.md` → `/project:파일명`

```markdown
<!-- .claude/commands/review.md -->
Review the following changes for security, performance, and test coverage:

`git diff HEAD`

Focus on:
1. Security vulnerabilities (OWASP Top 10)
2. Performance bottlenecks
3. Missing test cases
```

**실행**: `/project:review` → 실제 git diff가 자동 삽입

#### 인자 전달

```markdown
<!-- .claude/commands/fix-issue.md -->
Fix GitHub issue #$ARGUMENTS

`gh issue view $ARGUMENTS`

Implement the fix following our coding conventions in CLAUDE.md.
```

**실행**: `/project:fix-issue 234`

| 종류 | 위치 | 커맨드 prefix |
|------|------|--------------|
| 팀 공유 | `.claude/commands/` | `/project:` |
| 개인 전용 | `~/.claude/commands/` | `/user:` |

---

### skills/ — 자동 감지 워크플로우

커맨드와 달리 **Claude가 대화를 보고 스스로 호출한다.**

```
.claude/skills/security-review/
├── SKILL.md              # 트리거 조건 + 실행 지시
└── DETAILED_GUIDE.md     # 번들 지원 파일
```

```markdown
<!-- SKILL.md -->
---
description: PR이나 코드 변경의 보안 취약점을 검토할 때 사용
---
# Security Review Skill

1. DETAILED_GUIDE.md를 참고해 체계적으로 검토
2. OWASP Top 10 기준으로 각 항목 확인
3. 심각도(Critical/High/Medium/Low)로 분류
```

**커맨드 vs 스킬 차이점**

| | 커맨드 | 스킬 |
|--|--------|------|
| 트리거 | 사용자가 `/project:xxx` 입력 | Claude가 자동 감지 |
| 구조 | 단일 파일 | 디렉토리 패키지 |
| 지원 파일 | 없음 | 번들 파일 가능 |

---

### agents/ — 서브에이전트 페르소나

```markdown
<!-- .claude/agents/code-reviewer.md -->
---
model: claude-haiku-4-5      # 비용 효율적인 모델
tools: [Read, Grep, Glob]    # 읽기 전용 도구만
---
# Code Reviewer Agent

코드 리뷰 전문가. 파일 수정 절대 금지.

리뷰 기준:
1. 보안 취약점 (최우선)
2. 성능 문제
3. 테스트 커버리지
4. 코드 가독성

보고 형식: `파일명:라인번호 — 문제설명`
```

**핵심 설계 원칙:**
- `tools` 필드로 권한 최소화
- `model` 필드로 비용 최적화 (단순 작업엔 Haiku)
- 독립 컨텍스트 윈도우 → 메인 세션 오염 없음

---

### settings.json — 권한 정책

```json
{
  "$schema": "https://claude.ai/schema/settings.json",
  "allow": [
    "Bash(npm run *)",
    "Bash(pnpm *)",
    "Bash(git diff *)",
    "Bash(git log *)",
    "Bash(git status *)",
    "Bash(gh issue *)",
    "Bash(gh pr *)",
    "Read", "Write", "Edit", "Glob", "Grep"
  ],
  "deny": [
    "Bash(rm -rf *)",
    "Bash(curl *)",
    "Bash(git push --force *)",
    "Read(.env)",
    "Read(.env.*)",
    "Read(secrets/**)",
    "Read(**/*.pem)",
    "Read(**/*.key)"
  ]
}
```

| 구분 | 동작 |
|------|------|
| `allow` | 확인 없이 자동 실행 |
| `deny` | 완전 차단 |
| 둘 다 없음 | Claude가 실행 전 확인 요청 |

---

## 4. 유출 시스템 프롬프트 분석

> 출처: [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) (Claude Code v2.1.50, 2026-02-20)

유출된 시스템 프롬프트를 분석하면 Claude Code의 **내부 동작 원리**를 파악하고 역으로 더 효율적으로 활용할 수 있다.

---

### 4-1. CLAUDE.md = 시스템 프롬프트 직접 주입

```
당신이 CLAUDE.md에 쓴 내용은 그대로 Claude의 시스템 프롬프트가 된다.
```

CLAUDE.md는 단순한 "참고 문서"가 아니라 **Claude의 행동 규칙 자체**다.  
"절대 console.log 쓰지 마라"라고 쓰면 Claude는 정말로 안 쓴다.

---

### 4-2. TodoWrite 필수 내장 원칙

유출 프롬프트:
> "Use the TodoWrite tools VERY frequently to track tasks and give visibility."  
> "It is critical that you mark todos as completed as soon as you are done."

**활용법:**
```
복잡한 작업 시작 시: "Todo 목록으로 계획 먼저 세워줘"
→ Claude가 단계별 분해 + 완료 표시하며 진행 → 실수 감소
```

---

### 4-3. 병렬 도구 호출 최적화

유출 프롬프트:
> "If multiple tools can run in parallel, call them in a single message."  
> "Maximize use of parallel tool calls where possible."

**활용법:**
```
"다음 세 파일을 동시에 읽어서 비교해줘: src/a.ts, src/b.ts, src/c.ts"
→ 하나씩 읽는 것보다 3배 빠름
```

---

### 4-4. 파일 읽기 선행 원칙

유출 프롬프트:
> "NEVER propose changes to code you haven't read."

Claude Code는 파일을 먼저 읽지 않고 수정하지 않는다.  
**역으로 활용:** 파일을 먼저 보여주거나 언급하면 Claude가 더 정확하게 동작한다.

---

### 4-5. 과잉 엔지니어링 금지 원칙

유출 프롬프트:
> "Avoid over-engineering. Only make changes that are directly requested."  
> "Don't add features, refactor code, or make improvements beyond what was asked."  
> "Three similar lines of code is better than a premature abstraction."

**함의:**
- "버그 하나 고쳐줘" → 주변 코드 건드리지 않음
- 추가 기능 원하면 **명시적으로** 요청해야 함
- 리팩터링 원하면 "이 부분도 같이 정리해줘" 따로 말해야 함

---

### 4-6. 컨텍스트 자동 요약 메커니즘

유출 프롬프트:
> "The conversation has unlimited context through automatic summarization."  
> "Use the Task tool to reduce context usage during file search."

**활용법:**
```bash
/compact   # 수동으로 대화 압축 (긴 세션에서 유용)
/memory    # 세션 메모리 확인/편집
```

→ Claude가 "기억하는 것 같다"면 `~/.claude/projects/`에 auto-save된 것

---

### 4-7. 보안 테스트 지원 범위

유출 프롬프트:
> "Assist with authorized security testing, defensive security, CTF challenges."  
> "Refuse destructive techniques, DoS, mass targeting, supply chain compromise."

**허용:** CTF, 방어적 보안, 취약점 분석(본인 프로젝트), 인가된 펜테스팅  
**거부:** DoS/DDoS, 실제 공격 익스플로잇, 악의적 탐지 우회

---

### 4-8. 에이전트 SDK 기반 확인

유출된 내부 헤더:
```
x-anthropic-billing-header: cc_version=2.1.50.b97; cc_entrypoint=sdk-cli
```

Claude Code는 **Claude Agent SDK** 위에서 동작한다.  
→ SDK 직접 사용 가능 → 하네스 엔지니어링의 기반

---

## 5. 기본 사용법 마스터

### 핵심 슬래시 커맨드

| 커맨드 | 설명 |
|--------|------|
| `/init` | 프로젝트 스캔 후 CLAUDE.md 생성 |
| `/help` | 도움말 |
| `/compact` | 대화 요약 (컨텍스트 절약) |
| `/memory` | 자동 저장된 메모리 확인/편집 |
| `/bug` | 버그 리포트 (GitHub 이슈 자동 생성) |
| `/fast` | Fast 모드 토글 (같은 모델, 더 빠른 출력) |
| `/project:xxx` | 커스텀 프로젝트 커맨드 실행 |
| `/user:xxx` | 개인 커맨드 실행 |

### 효과적인 프롬프트 패턴

```bash
# 좋은 예 — 컨텍스트 포함
"src/api/auth.ts의 JWT 토큰 만료 처리에 버그가 있어.
refreshToken 만료 시 401 대신 500을 반환하고 있어. 수정해줘."

# 나쁜 예 — 컨텍스트 없음
"버그 고쳐줘"

# 좋은 예 — 범위 명확
"auth.ts만 수정해. 다른 파일은 건드리지 마."

# 좋은 예 — 단계 분리
"1단계: 현재 코드 분석해서 문제 파악.
 2단계: 수정 계획 보여줘.
 3단계: 승인 후 적용."
```

### 권한 모드

```bash
claude                                    # 기본 (민감한 작업 전 확인)
claude --permission-mode bypassPermissions # 모든 확인 건너뜀
claude --print "prompt"                    # 비대화형 원샷 실행
```

---

## 6. 응용 — 커스텀 커맨드 · 규칙 · Hooks

### 유용한 커스텀 커맨드 예시

```markdown
<!-- .claude/commands/standup.md -->
오늘의 스탠드업 정리를 도와줘.

최근 커밋 내역:
`git log --oneline --since="yesterday" --author="$(git config user.name)"`

위 내역을 바탕으로 정리:
- 어제 한 일
- 오늘 할 일
- 블로커 (코드에서 TODO/FIXME 있으면 포함)
```

```markdown
<!-- .claude/commands/security-scan.md -->
이 PR의 보안 취약점을 스캔해줘.

변경사항:
`git diff origin/main...HEAD`

OWASP Top 10 기준으로 각 항목 확인.
발견된 항목: `파일명:라인번호` 형식으로 보고.
```

### Hooks — 이벤트 기반 자동화

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint --fix"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude 작업 완료\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

**Hook 이벤트 목록**

| 이벤트 | 발생 시점 |
|--------|---------|
| `PreToolUse` | 도구 실행 전 |
| `PostToolUse` | 도구 실행 후 |
| `Notification` | Claude가 알림 보낼 때 |
| `Stop` | Claude 응답 완료 시 |
| `SubagentStop` | 서브에이전트 완료 시 |

**활용 예:**
- 파일 저장 후 자동 린트
- 커밋 후 자동 빌드 검증
- 작업 완료 시 macOS 알림
- 서브에이전트 결과를 Slack 전송

---

## 7. 멀티에이전트 운용

### 에이전트 설계 원칙

```markdown
# 좋은 에이전트 설계

---
model: claude-haiku-4-5      # 가벼운 작업엔 Haiku (비용 절감)
tools: [Read, Grep, Glob]    # 필요한 도구만
---
# Read-only Analyzer
파일을 읽고 분석하는 전용 에이전트.
절대 파일 수정 안 함.
```

```markdown
# 나쁜 에이전트 설계

---
model: claude-opus-4-6        # 단순 작업에 Opus = 비용 낭비
tools: [Read, Write, Bash, WebSearch, ...]  # 모든 도구 = 보안 리스크
---
# Do Everything
뭐든 다 하는 에이전트.
```

### 병렬 에이전트 패턴

```
CLAUDE.md에:

## 에이전트 사용 규칙
- 보안 관련 리뷰 → security-auditor 에이전트
- 테스트 코드 작성 → test-writer 에이전트
- 복잡한 리팩터링 → code-reviewer 분석 후 진행
```

**병렬 실행 요청:**
```
"다음 세 가지를 병렬로 처리해줘:
1. src/api/ 전체 보안 감사 (security-auditor 사용)
2. src/components/ 미테스트 함수 파악 (test-writer 사용)
3. src/utils/ 성능 병목 분석"
```

### 에이전트 모델 선택 가이드

| 작업 유형 | 권장 모델 | 이유 |
|-----------|----------|------|
| 파일 탐색/분석 | Haiku | 빠르고 저렴 |
| 코드 리뷰 | Haiku/Sonnet | 읽기 작업 |
| 복잡한 리팩터링 | Sonnet | 균형 |
| 아키텍처 설계 | Opus | 깊은 추론 필요 |
| 보안 분석 | Sonnet/Opus | 정확도 중요 |

---

## 8. 하네스 엔지니어링

하네스 엔지니어링이란 **Claude Code를 SDK로 프로그래밍적으로 제어**하는 것이다.  
CLI 대화를 넘어서 자동화 파이프라인, CI/CD 통합, 멀티에이전트 오케스트레이션을 구현한다.

### 비대화형 모드 (CI/CD 통합)

```bash
# GitHub Actions에서 PR 자동 리뷰
- name: Claude Code Review
  run: |
    claude --permission-mode bypassPermissions --print \
      "이 PR의 변경사항을 리뷰해줘: $(git diff origin/main...HEAD)"
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

### 환경 변수 기반 설정

```bash
export ANTHROPIC_API_KEY="sk-ant-..."      # API 키 (OAuth 대신)
export CLAUDE_CODE_MODEL="claude-opus-4-6" # 모델 선택
export CLAUDE_CODE_NON_INTERACTIVE=1       # 비대화형 기본값
```

### Python 멀티에이전트 오케스트레이션

```python
import subprocess
import asyncio

async def run_claude_agent(task: str, workdir: str) -> str:
    """Claude Code를 서브프로세스로 실행"""
    proc = await asyncio.create_subprocess_exec(
        "claude",
        "--permission-mode", "bypassPermissions",
        "--print", task,
        cwd=workdir,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE
    )
    stdout, _ = await proc.communicate()
    return stdout.decode()

async def parallel_code_review(project_path: str):
    """3개 에이전트 병렬 실행"""
    tasks = [
        run_claude_agent("보안 취약점 스캔 후 JSON으로 보고", project_path),
        run_claude_agent("성능 병목 파악 후 JSON으로 보고", project_path),
        run_claude_agent("테스트 커버리지 분석 후 JSON으로 보고", project_path),
    ]
    security, performance, coverage = await asyncio.gather(*tasks)
    return {
        "security": security,
        "performance": performance,
        "coverage": coverage
    }

# 실행
results = asyncio.run(parallel_code_review("/path/to/project"))
```

### Claude Agent SDK 직접 사용

```typescript
import Anthropic from "@anthropic-ai/sdk";
import fs from "fs";

const client = new Anthropic();

async function runClaudeWithProjectRules(task: string) {
  const claudeMd = fs.readFileSync(".claude/CLAUDE.md", "utf-8");
  
  const response = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 8096,
    system: `당신은 코딩 에이전트다.\n\n프로젝트 규칙:\n${claudeMd}`,
    messages: [{ role: "user", content: task }],
  });
  
  return response.content[0].text;
}
```

### MCP(Model Context Protocol) 통합

```json
// .claude/mcp-servers.json
{
  "mcpServers": {
    "jira": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-jira"],
      "env": {
        "JIRA_URL": "https://your-domain.atlassian.net",
        "JIRA_TOKEN": "${JIRA_API_TOKEN}"
      }
    },
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "${SLACK_BOT_TOKEN}"
      }
    }
  }
}
```

**활용 예:**
```
"Jira 이슈 PROJ-1234를 분석하고 관련 코드 수정해줘.
완료 시 이슈를 Done으로 이동하고 Slack #dev에 요약 전송해줘."
```

### 하네스 vs 일반 사용 비교

| | 일반 CLI 사용 | 하네스 엔지니어링 |
|--|-------------|----------------|
| 진입점 | 터미널 대화 | SDK/subprocess |
| 대상 | 개발자 1명 | 자동화 파이프라인 |
| 활성화 | 수동 | 이벤트 기반 자동 |
| 통합 | 없음 | CI/CD, Slack, Jira 등 |
| 에이전트 수 | 단일 | 멀티 오케스트레이션 |
| 비용 관리 | 개인 | 팀/조직 단위 제어 |

---

## 9. 실전 체크리스트

### 프로젝트 설정

- [ ] `/init` 실행 후 CLAUDE.md 200줄 이하로 다이어트
- [ ] `settings.json`에 allow/deny 규칙 설정
- [ ] `.env`, `secrets/` 폴더 deny에 추가
- [ ] 팀 공통 커맨드 2~3개 작성 (review, fix-issue, standup)
- [ ] CLAUDE.md에 빌드/테스트/린트 명령어 기재
- [ ] 아키텍처 핵심 결정사항 기재

### 효율적인 사용 습관

- [ ] 복잡한 작업 전 "Todo로 계획 세워줘" 요청
- [ ] 여러 파일 분석 시 "병렬로 읽어줘" 명시
- [ ] 범위 명확화: "A파일만 수정, B파일 건드리지 마"
- [ ] 단계별 진행: "분석 → 계획 보여줘 → 승인 후 실행"
- [ ] 세션이 길어지면 `/compact`로 주기적 압축

### 멀티에이전트

- [ ] 에이전트별 최소 권한 도구 설정
- [ ] 모델 선택: 단순 작업 Haiku, 복잡 작업 Sonnet/Opus
- [ ] 에이전트 description 명확하게 (자동 트리거용)
- [ ] 읽기 전용 에이전트에 Write 도구 제거

### 하네스 엔지니어링

- [ ] CI/CD에 `--print --permission-mode bypassPermissions` 사용
- [ ] API 키를 환경변수로 안전하게 관리
- [ ] 비대화형 실행 시 타임아웃 설정
- [ ] 병렬 에이전트 결과 취합 로직 구현
- [ ] MCP 서버로 외부 시스템 연결 검토

---

## 참고 자료

- [공식 문서](https://code.claude.com/docs/en/overview)
- [.claude/ 폴더 해부 (원문)](https://blog.dailydoseofds.com/p/anatomy-of-the-claude-folder)
- [유출 시스템 프롬프트](https://github.com/asgeirtj/system_prompts_leaks)
- [Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code/sdk)
- [MCP 공식 스펙](https://modelcontextprotocol.io)

---

*이 문서는 공개된 정보와 분석을 기반으로 작성되었습니다.*
