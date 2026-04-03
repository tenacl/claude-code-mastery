# LLM으로 개인 지식 베이스 만들기 — 완전 가이드

> 원문 인사이트: Andrej Karpathy 스타일의 LLM Knowledge Base 구축법  
> 정리: 익환 (2026-04-04)

---

## 개념 한 줄 요약

> **"원시 데이터를 LLM이 컴파일해서 위키로 만들고, 그 위키를 LLM이 운영하는 지식 시스템"**

사람이 글을 쓰는 게 아니다. LLM이 쓰고, LLM이 유지보수하고, LLM이 Q&A한다.  
사람은 **읽고, 질문하고, 판단**만 한다.

---

## 전체 아키텍처

```
[원본 데이터] → raw/
      ↓ LLM 컴파일
[위키] → wiki/ (.md 파일들)
      ↓ LLM 운영
[출력] → 답변 .md / 슬라이드 / 시각화
      ↓ 다시 위키로 축적
[강화된 위키] → 점점 두꺼워짐
```

```
도구 스택:
- 수집: Obsidian Web Clipper + 이미지 다운로드 핫키
- IDE: Obsidian (raw/ + wiki/ + output/ 모두 뷰)
- LLM: Claude Code / Codex (위키 작성/운영)
- 검색: 자체 제작 CLI 검색 엔진 (LLM 도구로 연결)
- 시각화: Marp (슬라이드), matplotlib (차트)
```

---

## 1단계: 디렉토리 구조 설계

```
knowledge-base/
├── raw/                    # 원본 자료 (손대지 않음)
│   ├── articles/           # 웹 아티클 (.md)
│   ├── papers/             # 논문 PDF → .md 변환본
│   ├── repos/              # GitHub 레포 요약
│   ├── datasets/           # 데이터셋 메타데이터
│   └── images/             # 관련 이미지 (로컬 저장)
│
├── wiki/                   # LLM이 컴파일한 위키 (자동 생성)
│   ├── _index.md           # 전체 문서 목록 + 한 줄 요약
│   ├── concepts/           # 개념 아티클
│   │   ├── transformer.md
│   │   ├── attention.md
│   │   └── ...
│   ├── people/             # 인물 정리
│   ├── papers/             # 논문 요약 + 평가
│   └── topics/             # 주제별 분류
│
├── output/                 # LLM 생성 출력물
│   ├── answers/            # Q&A 결과 .md
│   ├── slides/             # Marp 슬라이드
│   └── charts/             # matplotlib 차트
│
├── tools/                  # 자체 제작 CLI 도구
│   └── search.py           # 위키 검색 엔진
│
└── CLAUDE.md               # LLM 운영 규칙
```

---

## 2단계: 원본 데이터 수집 (raw/)

### 웹 아티클 수집

**Obsidian Web Clipper** 사용:
1. Chrome/Firefox 확장 설치
2. 읽고 싶은 아티클 → 클리퍼 실행 → `raw/articles/` 에 .md로 저장
3. **이미지 핫키 설정**: 아티클 내 이미지를 로컬 `raw/images/`로 자동 다운로드

```bash
# 핫키 또는 스크립트로 이미지 일괄 다운로드
python tools/download_images.py raw/articles/article-name.md
```

### 논문 수집

```bash
# PDF → Markdown 변환
pip install marker-pdf
marker_single paper.pdf --output_dir raw/papers/

# 또는 Claude에게 직접 변환 요청
claude --print "raw/papers/paper.pdf 를 읽고 핵심 내용을 raw/papers/paper.md로 변환해줘"
```

### GitHub 레포 수집

```bash
# 레포 구조 + README + 핵심 파일 요약
claude --print "https://github.com/user/repo 를 분석해서 raw/repos/repo-name.md로 요약해줘"
```

### 수집 원칙

- **raw/는 절대 직접 편집하지 않는다** — 원본 보존
- 파일명: `YYYY-MM-DD-제목.md` 형식
- 상단에 메타데이터 frontmatter 추가:

```markdown
---
source: https://...
date: 2026-04-04
type: article|paper|repo
topics: [transformer, attention]
---
```

---

## 3단계: LLM으로 위키 컴파일

이것이 핵심이다. LLM이 raw/ 데이터를 읽고 wiki/를 자동 생성한다.

### CLAUDE.md 작성 (위키 운영 규칙)

```markdown
# Knowledge Base 운영 규칙

## 역할
당신은 이 지식 베이스의 편집장이다.
raw/의 데이터를 읽고 wiki/를 작성/유지보수한다.
절대 raw/를 수정하지 않는다.

## wiki/ 구조 원칙
1. 모든 개념은 wiki/concepts/개념명.md 파일 하나
2. 모든 파일 상단에 관련 개념 백링크 포함
3. _index.md는 항상 최신 상태 유지
4. 새 raw/ 파일 추가 시 관련 wiki/ 파일 업데이트

## 아티클 형식
각 wiki 아티클은 다음 구조를 따른다:
- 한 줄 정의
- 핵심 개념 (3~5개 bullet)
- 관련 raw/ 문서 링크
- 관련 wiki/ 개념 백링크
- 오픈 질문 (더 탐구할 것들)

## _index.md 형식
| 파일 | 한 줄 요약 | 관련 개념 |
|------|-----------|---------|
```

### 초기 컴파일 명령

```bash
# 1. raw/ 전체 스캔 후 위키 초기 생성
claude --permission-mode bypassPermissions --print \
"raw/ 디렉토리의 모든 파일을 읽고 wiki/를 생성해줘.
CLAUDE.md의 규칙을 따라.
_index.md부터 시작해서 concepts/, papers/ 순으로 작성해."

# 2. 새 raw/ 파일 추가 후 점진적 업데이트
claude --permission-mode bypassPermissions --print \
"raw/articles/new-article.md를 읽고 관련 wiki/ 파일들을 업데이트해줘.
새 개념이 있으면 wiki/concepts/에 추가하고 _index.md도 갱신해."
```

### 점진적 컴파일 스크립트

```python
# tools/compile_wiki.py
import subprocess
import os
from pathlib import Path

def get_new_raw_files(last_compiled: str) -> list:
    """마지막 컴파일 이후 추가된 raw/ 파일 목록"""
    result = subprocess.run(
        ["git", "diff", "--name-only", last_compiled, "HEAD", "--", "raw/"],
        capture_output=True, text=True
    )
    return result.stdout.strip().split('\n')

def compile_new_files(files: list):
    """새 파일들을 위키로 컴파일"""
    file_list = '\n'.join(files)
    prompt = f"""
다음 새 파일들을 읽고 wiki/를 업데이트해줘:
{file_list}

1. 각 파일의 핵심 개념 파악
2. 해당 개념이 wiki/concepts/에 있으면 업데이트, 없으면 신규 생성
3. _index.md에 새 항목 추가
4. 관련 기존 wiki 파일에 백링크 추가
"""
    subprocess.run([
        "claude", "--permission-mode", "bypassPermissions", "--print", prompt
    ])

if __name__ == "__main__":
    new_files = get_new_raw_files("HEAD~1")
    if new_files:
        compile_new_files(new_files)
        print(f"✅ {len(new_files)}개 파일 컴파일 완료")
```

---

## 4단계: 위키로 Q&A

위키가 ~100개 아티클, ~400K 단어 규모가 되면 복잡한 질문도 가능해진다.

### Q&A 실행 방법

```bash
# 단순 질문
claude --print \
"wiki/_index.md를 먼저 읽고, attention mechanism과 관련된 모든 wiki 파일을 읽은 다음,
'왜 attention이 RNN보다 병렬화가 쉬운가?' 에 대해 답해줘.
답변을 output/answers/attention-vs-rnn.md로 저장해줘."

# 비교 분석
claude --print \
"wiki/의 관련 파일들을 읽고
'GPT vs BERT 아키텍처 비교' 슬라이드를 Marp 형식으로 만들어줘.
output/slides/gpt-vs-bert.md로 저장해."

# 시각화 요청
claude --print \
"wiki/concepts/transformer.md를 읽고
transformer 아키텍처를 matplotlib으로 시각화하는 Python 코드를 작성해서 실행해줘.
output/charts/transformer-arch.png로 저장해."
```

### RAG 없이 가능한 이유

> 원문: "I thought I had to reach for fancy RAG, but the LLM has been pretty good about auto-maintaining index files and brief summaries."

**LLM이 RAG를 대체하는 방법:**
1. `_index.md`에 모든 문서의 한 줄 요약이 있음
2. LLM이 질문을 읽고 `_index.md` 스캔 → 관련 파일 식별
3. 관련 파일만 선택적으로 읽음 → 효율적

**한계:** ~100개 아티클, ~400K 단어까지는 이 방식이 유효.  
그 이상이 되면 RAG(Chroma, Pinecone 등) 또는 파인튜닝 고려.

---

## 5단계: 출력을 위키로 환류

**핵심 원칙:** Q&A 결과가 위키를 강화해야 한다.

```bash
# Q&A 결과를 위키에 통합
claude --print \
"output/answers/attention-vs-rnn.md를 읽고
이 답변에서 위키에 추가할 만한 새로운 인사이트를 추출해서
wiki/concepts/attention.md에 'Comparative Insights' 섹션으로 추가해줘."
```

→ **탐구할수록 위키가 두꺼워진다. 지식이 축적된다.**

---

## 6단계: 위키 헬스체크 (Linting)

```bash
# 주기적 헬스체크
claude --print \
"wiki/ 전체를 스캔해서:
1. 서로 모순되는 정보를 찾아라
2. 비어있는 섹션을 식별하고 raw/ 자료로 채워라
3. 연결되지 않은 개념들 사이의 새로운 관계를 제안해라
4. 추가 탐구할 만한 질문 5개를 제안해라

결과를 output/health-check-YYYY-MM-DD.md로 저장해."
```

### 자동 헬스체크 스케줄

```bash
# cron: 매주 일요일 오전 9시 헬스체크
0 9 * * 0 cd ~/knowledge-base && claude --print "$(cat tools/health-check-prompt.md)"
```

---

## 7단계: 검색 엔진 구축

```python
# tools/search.py — 위키 검색 CLI
import os
import re
import sys
from pathlib import Path

def search_wiki(query: str, wiki_dir: str = "wiki/") -> list:
    """위키에서 쿼리 관련 파일 검색"""
    results = []
    
    for md_file in Path(wiki_dir).rglob("*.md"):
        content = md_file.read_text()
        
        # 단순 키워드 매칭
        score = sum(1 for word in query.lower().split() 
                   if word in content.lower())
        
        if score > 0:
            # 첫 200자 추출 (미리보기)
            preview = content[:200].replace('\n', ' ')
            results.append({
                "file": str(md_file),
                "score": score,
                "preview": preview
            })
    
    return sorted(results, key=lambda x: x["score"], reverse=True)[:10]

if __name__ == "__main__":
    query = " ".join(sys.argv[1:])
    results = search_wiki(query)
    
    for r in results:
        print(f"[{r['score']}] {r['file']}")
        print(f"  {r['preview'][:100]}...")
        print()
```

```bash
# LLM이 검색 도구를 써서 Q&A
claude --print \
"tools/search.py를 사용해서 'positional encoding' 관련 파일을 찾고
찾은 파일들을 읽어서 positional encoding의 한계를 설명해줘."
```

---

## 8단계: 파인튜닝으로 발전 (고급)

위키가 충분히 커지면 파인튜닝으로 "위키 내용을 모델 가중치에 내장"할 수 있다.

```
현재: LLM이 컨텍스트 윈도우로 위키를 읽음
     → 컨텍스트 한계 존재, API 비용 발생

파인튜닝 후: LLM이 위키 내용을 "알고 있음"
            → 직접 질의 가능, 컨텍스트 소비 없음
```

```python
# 위키를 파인튜닝 데이터셋으로 변환
# tools/generate_finetune_data.py

import json
from pathlib import Path

def wiki_to_qa_pairs(wiki_dir: str) -> list:
    """위키 아티클 → Q&A 쌍 생성 (GPT 파인튜닝 형식)"""
    pairs = []
    
    for md_file in Path(wiki_dir).rglob("*.md"):
        content = md_file.read_text()
        concept = md_file.stem.replace('-', ' ')
        
        # 기본 Q&A 쌍
        pairs.append({
            "messages": [
                {"role": "user", "content": f"{concept}에 대해 설명해줘"},
                {"role": "assistant", "content": content}
            ]
        })
    
    return pairs

pairs = wiki_to_qa_pairs("wiki/")
with open("finetune-data.jsonl", "w") as f:
    for pair in pairs:
        f.write(json.dumps(pair, ensure_ascii=False) + "\n")
```

---

## 전체 워크플로우 한눈에 보기

```
1. 자료 발견
      ↓
2. Obsidian Web Clipper로 raw/ 저장
      ↓
3. compile_wiki.py 실행 (LLM이 wiki/ 업데이트)
      ↓
4. Obsidian에서 wiki/ 탐색
      ↓
5. Claude에게 질문 → output/ 생성
      ↓
6. output/를 wiki/에 환류 (지식 축적)
      ↓
7. 주기적 헬스체크 (모순 발견, 연결 강화)
      ↓
8. (선택) 파인튜닝으로 위키를 모델에 내장
```

---

## 실전 팁

### Obsidian 플러그인 추천

| 플러그인 | 용도 |
|---------|------|
| Web Clipper | 웹 아티클 → .md 수집 |
| Marp | .md → 슬라이드 렌더링 |
| Dataview | 위키 데이터 쿼리/시각화 |
| Graph View | 개념 간 연결망 시각화 |
| Local Images | 이미지 로컬 자동 저장 |

### 규모별 전략

| 위키 규모 | 전략 |
|---------|------|
| ~50개 아티클 | LLM이 전체 읽기 가능, RAG 불필요 |
| ~100개 (~400K 단어) | _index.md 기반 선택적 읽기 |
| ~500개 이상 | RAG (Chroma/Pinecone) 도입 |
| 대규모 | 파인튜닝으로 모델에 내장 |

### 비용 최적화

```bash
# 전체 재컴파일 대신 diff 기반 점진적 업데이트
git diff --name-only HEAD~1 HEAD -- raw/
# → 새로 추가된 파일만 LLM에 전달

# 헬스체크는 싼 모델로 (Claude Haiku 등)
ANTHROPIC_MODEL=claude-haiku-4-5 python tools/health_check.py
```

---

## 핵심 원칙 3가지

1. **raw/는 신성불가침** — LLM도, 사람도 원본을 수정하지 않는다
2. **위키는 LLM의 영역** — 사람이 직접 편집하지 않는다. LLM에게 지시한다
3. **출력은 다시 위키로** — 모든 탐구가 지식으로 축적되어야 한다

---

## 다산 원칙으로 보는 이 시스템

> **수사찰록법(隨事察錄法)** — "보는 즉시 기록하라"  
> 이 시스템의 본질: 인터넷에서 보는 모든 것이 즉시 원본으로 저장되고, LLM이 즉시 위키로 컴파일한다.

> **거일반삼법(擧一反三法)** — "하나를 보고 셋을 추론하라"  
> 이 시스템의 강점: Q&A가 쌓일수록 LLM이 원본에 없던 연결과 인사이트를 발견한다.

> **반복참정법(反復參定法)** — "반복해서 정제하라"  
> 헬스체크: 위키를 주기적으로 돌아보며 모순을 제거하고 연결을 강화한다.

---

## 참고 원문

> Andrej Karpathy style LLM Knowledge Base 방법론  
> 원문 요점: "raw data → LLM compile → .md wiki → LLM Q&A → 위키 환류"  
> "사람이 위키를 편집하는 일은 거의 없다. 그것은 LLM의 영역이다."
