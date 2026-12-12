# Weiland Structure Skill

[![Agent Skill](https://img.shields.io/badge/AI_Agent-SKILL.md-blue?style=flat-square)](#)
[![Methodology](https://img.shields.io/badge/Craft-K.M._Weiland-8A2BE2?style=flat-square)](#credits--disclaimer)
[![Multilingual](https://img.shields.io/badge/Language-Auto--Detect_(EN%2FKO%2FJA)-success?style=flat-square)](#)

> An interactive AI agent co-writer skill (`SKILL.md`) for outlining, drafting, and auditing novels—built upon the structural storytelling methodology of K.M. Weiland's *Structuring Your Novel*.

[**English**](#english) | [**한국어**](#한국어)

---

<a id="english"></a>

## Overview

**Weiland Structure Skill** (`weiland-structure-skill`) is an AI agent co-writer package designed for novelists and storytellers. It provides a complete, progressive-disclosure workflow ranging from macro-level Three-Act plot architecture to meso-level Scene & Sequel mechanics, micro-level Motivation-Reaction Units (MRU), and practical templates for continuity tracking and manuscript auditing.

## Directory Structure

```text
weiland-structure-skill/                      # GitHub repository root
├── .gitignore                                # Exclude OS temp files (.DS_Store, etc.)
├── README.md                                 # Human-facing guide (outside skill dir, ignored by agent)
└── weiland-structure-skill/                  # [Core Skill Package]
    ├── SKILL.md                              # Entry point: language auto-detection, dialogue protocol, router
    ├── references/
    │   ├── 01-story-structure.md             # 3-act 10-step macro structure & 5-pillar planning
    │   ├── 02-scene-and-sequel.md            # Scene (Action) & Sequel (Reaction) drafting rules
    │   └── 03-sentence-mru.md                # MRU causality, multilingual syntax adaptation, prose economy
    └── templates/
        ├── story-ledger.md                   # Master state ledger template (copied per new novel project)
        └── audit-checklists.md               # Unified checklists for revision & structural diagnostics
```

## Key Features

| Module | File | Description |
| :--- | :--- | :--- |
| **Macro Plot Architecture** | `01-story-structure.md` | Organizes your story around the Three-Act Structure, ensuring strong hooks, plot points (25% / 50% / 75%), pinch points, and climaxes. |
| **Scene & Sequel Dynamics** | `02-scene-and-sequel.md` | Balances action-driven *Scenes* (Goal → Conflict → Disaster) and reaction-driven *Sequels* (Reaction → Dilemma → Decision) for tight causal momentum. |
| **Sentence-Level Immersion** | `03-sentence-mru.md` | Refines prose using Motivation-Reaction Units (MRU) and native-language syntax rules to keep readers grounded in the POV character's experience. |
| **Continuity & Audits** | `templates/` | Includes `story-ledger.md` to track Chekhov's guns and active dominoes, plus `audit-checklists.md` to diagnose structural weaknesses in drafts. |

## Installation

Because `SKILL.md` dynamically loads files inside `references/` and `templates/`, copy the inner **`weiland-structure-skill/`** skill directory (not the outer repo root containing `README.md`) into your AI agent's skills folder.

### Claude Code / Gemini CLI

Copy the core skill package into your project's skills directory or global skills folder:

```bash
# Project-level installation (Claude Code)
cp -r weiland-structure-skill/weiland-structure-skill /path/to/your-project/.claude/skills/

# Global installation (Claude Code)
cp -r weiland-structure-skill/weiland-structure-skill ~/.claude/skills/

# Global installation (Gemini CLI)
cp -r weiland-structure-skill/weiland-structure-skill ~/.gemini/skills/
```

### Cursor / Windsurf / Other AI IDEs

Place the inner `weiland-structure-skill/` skill folder inside your workspace (e.g., `.cursor/rules/` or `.agents/skills/`) and invoke `@SKILL.md` in your chat session to start the interactive co-writing workflow.

## Prompt Examples

* `"Let's co-write a dark fantasy novel from scratch. Walk me through the 4-phase roadmap."`
* `"Outline my mystery concept using the 5-Pillar framework in 01-story-structure.md."`
* `"Audit Chapter 3 against 02-scene-and-sequel.md and identify any missing beats in the Scene-Sequel loop."`
* `"Tighten this confrontation scene using the MRU principles from 03-sentence-mru.md."`

## Credits & Disclaimer

* **Source Material:** The structural concepts in this skill are adapted from *Structuring Your Novel: Essential Keys for Writing an Outstanding Story* by **K.M. Weiland** (*Helping Writers Become Authors*).
* **Disclaimer:** This is an unofficial, fan-made skill package created to assist writers using AI agents. It does not reproduce copyrighted narrative text from the book, but rather translates its structural frameworks into actionable agent directives. For full explanations and rich literary examples, please support the author by reading the original book.

---

<a id="한국어"></a>

## 소개 (Overview)

**Weiland Structure Skill**(`weiland-structure-skill`)은 K.M. 와일랜드(K.M. Weiland)의 저서 《독자를 끝까지 붙잡는 이야기 구조 짜는 법(*Structuring Your Novel*)》의 핵심 작법 이론을 바탕으로 설계된 **AI 에이전트용 소설 공동 집필(Co-Writer) 스킬 패키지**입니다.

거시적인 3막 구조 기획부터 중시적인 씬(Scene) & 시퀄(Sequel) 설계, 미시적인 문장 단위의 MRU(Motivation-Reaction Units) 및 번역투 교정, 그리고 장편 연재 일관성 유지를 위한 상태 원장 템플릿까지 점진적 공개(Progressive Disclosure) 구조로 제공합니다.

## 디렉터리 구조 (Directory Structure)

```text
weiland-structure-skill/                      # GitHub 리포지토리 루트
├── .gitignore                                # OS 임시파일(.DS_Store 등) 제외
├── README.md                                 # 사람용 안내서 (스킬 폴더 밖이라 에이전트가 읽지 않음)
└── weiland-structure-skill/                  # [순수 스킬 패키지]
    ├── SKILL.md                              # 진입점: 언어 자동 감지, 대화 프로토콜, 라우터
    ├── references/
    │   ├── 01-story-structure.md             # 3막 10단계 거시 구조 & 5대 기둥 기획법
    │   ├── 02-scene-and-sequel.md            # Scene(Action) & Sequel(Reaction) 집필 규칙
    │   └── 03-sentence-mru.md                # MRU 인과율, 다국어 문법 변환, 문장 압축
    └── templates/
        ├── story-ledger.md                   # 새 소설 시작 시 복사해 쓸 상태 원장 원본
        └── audit-checklists.md               # 퇴고·구조 진단용 통합 체크리스트
```

## 주요 기능 (Key Features)

| 모듈 | 파일명 | 핵심 역할 |
| :--- | :--- | :--- |
| **거시적 플롯 아키텍처** | `01-story-structure.md` | 이야기의 뼈대가 되는 3막 10단계 구조와 핵심 전환점(25% / 50% / 75% / 클라이맥스)을 인과율에 맞춰 배치합니다. |
| **씬 & 시퀄 도미노 설계** | `02-scene-and-sequel.md` | 외부 갈등 중심의 **씬**(목표→갈등→재난)과 내면 긴장 중심의 **시퀄**(반응→딜레마→결정)을 교차시켜 서사 동력을 유지합니다. |
| **문장 몰입도 & 한국어 교정** | `03-sentence-mru.md` | 자극(Motivation)→반응(Reaction) 순서를 강제하고, 한국어 집필 시 번역투 대명사(`그/그녀`)와 이중 피동(`~되어지다`) 등을 자연스럽게 다듬습니다. |
| **연재 원장 & 구조 감사** | `templates/` | 복선과 진행률을 추적하는 `story-ledger.md`와 초고의 구조적 결함을 정밀 진단하는 `audit-checklists.md`를 지원합니다. |

## 설치 및 적용 방법 (Installation)

`SKILL.md`가 하위 `references/` 및 `templates/` 경로를 상대 경로로 참조하므로, 리포지토리 루트가 아닌 안쪽의 **`weiland-structure-skill/` 스킬 패키지 폴더 통째로** 에이전트의 스킬 경로에 배치하세요. (루트의 `README.md`가 스킬 폴더에 섞여 들어가지 않아 토큰 낭비를 막습니다.)

### Claude Code / Gemini CLI

프로젝트 로컬 스킬 폴더 또는 전역(Global) 스킬 폴더에 복사합니다.

```bash
# 특정 프로젝트에만 적용할 경우 (Claude Code)
cp -r weiland-structure-skill/weiland-structure-skill /path/to/your-project/.claude/skills/

# 모든 프로젝트에 전역으로 적용할 경우 (Claude Code)
cp -r weiland-structure-skill/weiland-structure-skill ~/.claude/skills/

# 모든 프로젝트에 전역으로 적용할 경우 (Gemini CLI)
cp -r weiland-structure-skill/weiland-structure-skill ~/.gemini/skills/
```

### Cursor / Windsurf 등 기타 AI IDE

워크스페이스 내 `.cursor/rules/` 또는 `.agents/skills/` 폴더에 안쪽 `weiland-structure-skill/` 디렉터리를 넣은 뒤, 채팅창에서 `@SKILL.md`를 호출하여 공동 집필을 시작합니다.

## 활용 프롬프트 예시 (Usage Examples)

* `"새 미스터리 소설을 같이 쓰고 싶어. 전체 4단계 로드맵부터 제시해 줘."`
* `"내 로맨스 판타지 시놉시스를 바탕으로 01-story-structure.md의 5대 기둥 기준에 맞춰 3막 아웃라인을 잡아줘."`
* `"방금 쓴 3화 초고가 02-scene-and-sequel.md의 씬-시퀄 구조를 잘 따르고 있는지 진단하고 개선점을 제안해 줘."`
* `"이 추격 장면의 문장들을 03-sentence-mru.md의 MRU 원칙과 한국어 문법 규칙에 맞게 생동감 있게 다듬어 줘."`

## 출처 및 면책 조항 (Credits & Disclaimer)

* **원작자 및 참고 도서:** 본 스킬의 이론적 프레임워크는 **K.M. 와일랜드(K.M. Weiland)**의 저서 *Structuring Your Novel: Essential Keys for Writing an Outstanding Story* 및 작법 아카이브(*Helping Writers Become Authors*)의 개념을 바탕으로 구성되었습니다.
* **면책 조항:** 이 프로젝트는 원작 도서의 본문을 복제한 것이 아니라, AI 에이전트가 소설 창작을 체계적으로 보조할 수 있도록 핵심 구조 원리를 에이전트 지시문과 워크플로우 형태로 재해석한 비공식(Unofficial) 도구입니다. 깊이 있는 작법 해설과 풍부한 문학·영화 예시는 정식 출간된 원서를 통해 확인하시기 바랍니다.
