## Weiland-structure-skill
An AI agent skill (skill.md) for outlining and structuring novels, based on the methodology from K.M. Weiland's book Structuring Your Novel.

---  
# Weiland-structure-skill

An AI agent co-writer skill package designed for novelists and storytellers, built upon the structural storytelling methodology of K.M. Weiland's Structuring Your Novel.  
This skill provides a complete workflow ranging from macro-level three-act plot architecture to micro-level Scene & Sequel mechanics, sentence-level Motivation-Reaction Units (MRU), and practical templates for manuscript auditing and continuity tracking.  

Directory Structure

'''ASCII
weiland-structure-skill/                      # GitHub repository root  
├── .gitignore                                # Exclude OS temp files (.DS_Store, etc.)  
├── README.md                                 # Human-facing guide (outside skill dir, ignored by agent)  
└── structuring-your-novel/                   # [Core Skill Package]  
    ├── SKILL.md                              # Entry point: language auto-detection, dialogue protocol, router  
    ├── references/  
    │   ├── 01-story-structure.md             # 3-act 10-step macro structure & 5-pillar planning  
    │   ├── 02-scene-and-sequel.md            # Scene (Action) & Sequel (Reaction) drafting rules  
    │   └── 03-sentence-mru.md                # MRU causality, multilingual syntax adaptation, prose economy  
    └── templates/  
        ├── story-ledger.md                   # Master state ledger template (copied per new novel project)  
        └── audit-checklists.md               # Unified checklists for revision & structural diagnostics  
'''    
Key Features

• Macro Plot Architecture (01-story-structure.md): Organizes your story around the Three-Act Structure, ensuring strong hooks, plot points, midpoints, and climaxes.  
• Scene & Sequel Dynamics (02-scene-and-sequel.md): Balances action-driven Scenes and reaction-driven Sequels to maintain tight cause-and-effect momentum.  
• Sentence-Level Immersion (03-sentence-mru.md): Refines prose using Motivation-Reaction Units (MRU) to keep readers grounded in the viewpoint character's immediate experience.  
• Continuity & Manuscript Audits (templates/): Includes story-ledger.md to track narrative promises and audit-checklists.md to diagnose structural weaknesses in drafts.  

Installation

Because SKILL.md dynamically references files inside references/ and templates/, place the entire weiland-structure-skill directory into your AI agent's skills folder.

Claude Code

Copy the directory into your project's .claude/skills/ folder or your global skills directory:

bash  
# Project-level installation  
cp -r weiland-structure-skill /path/to/your-project/.claude/skills/

# Global installation  
cp -r weiland-structure-skill ~/.claude/skills/  
코드를 사용할 때는 주의가 필요합니다.  

Cursor / Windsurf / Other AI IDEs

Place the folder inside your workspace (e.g., .cursor/rules/) and invoke @SKILL.md in your chat session to activate the co-writer workflow.  

Prompt Examples

• "Outline my fantasy novel concept using the Three-Act framework in 01-story-structure.md."  
• "Audit Chapter 3 against 02-scene-and-sequel.md and identify any missing beats in the Scene-Sequel loop."  
• "Rewrite this confrontation scene using the MRU principles from 03-sentence-mru.md."  
• "Initialize a story-ledger.md file based on my current outline to track foreshadowing and character goals."  

Credits & Disclaimer

• Source Material: The structural concepts in this skill are adapted from Structuring Your Novel: Essential Keys for Writing an Outstanding Story by K.M. Weiland (Helping Writers Become Authors).  
• Disclaimer: This is an unofficial fan-made skill package created to assist writers using AI coding and writing agents. It does not reproduce copyrighted text from the book, but rather translates its structural frameworks into actionable agent instructions. For full explanations and examples, please support the author by reading the original book.  

---  
# Weiland-structure-skill

K.M. 와일랜드(K.M. Weiland)의 저서 《독자를 끝까지 붙잡는 이야기 구조 짜는 법(Structuring Your Novel)》의 핵심 작법 이론을 바탕으로 설계된 AI 에이전트용 소설 집필 코라이터 스킬 패키지입니다.  
거시적인 3막 구조 기획부터 미시적인 씬(Scene)과 시퀄(Sequel) 설계, 문장 단위의 MRU(Motivation-Reaction Units) 교정, 그리고 원고 일관성 관리를 위한 실전 템플릿까지 체계적으로 제공합니다.

디렉터리 구조 (Directory Structure)

'''ASCII  
weiland-structure-skill/                      # GitHub 리포지토리 루트  
├── .gitignore                                # OS 임시파일(.DS_Store 등) 제외  
├── README.md                                 # 사람용 안내서 (스킬 폴더 밖이라 에이전트가 읽지 않음)  
└── structruing-your-novel/                   # [순수 스킬 패키지]  
    ├── SKILL.md                              # 진입점: 언어 자동 감지, 대화 프로토콜, 라우터  
    ├── references/  
    │   ├── 01-story-structure.md             # 3막 10단계 거시 구조 & 5대 기둥 기획법  
    │   ├── 02-scene-and-sequel.md            # Scene(Action) & Sequel(Reaction) 집필 규칙  
    │   └── 03-sentence-mru.md                # MRU 인과율, 다국어 문법 변환, 문장 압축  
    └── templates/  
        ├── story-ledger.md                   # 새 소설 시작 시 복사해 쓸 상태 원장 원본  
        └── audit-checklists.md               # 퇴고·구조 진단용 통합 체크리스트  
'''
코드를 사용할 때는 주의가 필요합니다.  

주요 기능 (Features)  

• 거시적 플롯 아키텍처 (01-story-structure.md): 이야기의 뼈대가 되는 3막 구조와 핵심 전환점(1차 플롯 포인트, 미드포인트, 3차 플롯 포인트, 클라이맥스)을 논리적으로 배치합니다.  
• 씬 & 시퀄 인과관계 설계 (02-scene-and-sequel.md): 모든 장면이 인과관계로 맞물리도록 행동 중심의 '씬'과 내면 정리 중심의 '시퀄'을 균형 있게 구성합니다.  
• 문장 단위 몰입도 교정 (03-sentence-mru.md): 독자가 인물의 감정에 자연스럽게 이입할 수 있도록 외부 자극(Motivation)과 내면·행동 반응(Reaction)의 순서에 맞춰 문장을 다듬습니다.  
• 집필 관리 및 원고 감사 (templates/): 장편 집필 중 설정 오류를 방지하는 story-ledger.md와 초고의 완성도를 객관적으로 진단하는 audit-checklists.md를 지원합니다.  

설치 및 적용 방법 (Installation)

이 스킬은 메인 지침서와 하위 레퍼런스 및 템플릿을 함께 참조하므로, weiland-structure-skill 폴더 전체를 사용 중인 AI 에이전트의 스킬 경로에 배치해야 합니다.

Claude Code

프로젝트 루트 디렉터리 또는 전역 설정 디렉터리에 폴더를 복사합니다.  

bash  
# 특정 프로젝트에만 적용할 경우  
cp -r weiland-structure-skill /path/to/your-project/.claude/skills/  

# 모든 프로젝트에 전역으로 적용할 경우  
cp -r weiland-structure-skill ~/.claude/skills/  
코드를 사용할 때는 주의가 필요합니다.  

Cursor / Windsurf 등 기타 에이전트

프로젝트 내 .cursor/rules/ 등의 지침 폴더에 해당 디렉터리를 추가한 뒤, 채팅창에서 @SKILL.md를 멘션하여 작업을 시작합니다.

활용 프롬프트 예시 (Usage Examples)

• "내 로맨스 판타지 시놉시스를 바탕으로 01-story-structure.md 기준에 맞춰 3막 구조 아웃라인을 잡아줘."  
• "작성한 3화 초고가 02-scene-and-sequel.md의 씬-시퀄 구조를 잘 따르고 있는지 분석하고 개선점을 제안해 줘."  
• "이 액션 장면의 문장들을 03-sentence-mru.md의 MRU 원칙에 맞게 더 생동감 있게 다듬어 줘."  
• "templates/story-ledger.md 양식을 사용해서 지금까지 확정된 세계관 설정과 복선을 정리해 줘."  

출처 및 면책 조항 (Credits & Disclaimer)

• 원작자 및 참고 도서: 본 스킬의 이론적 프레임워크는 **K.M. 와일랜드(K.M. Weiland)**의 저서 Structuring Your Novel: Essential Keys for Writing an Outstanding Story 및 그녀의 작법 아카이브(Helping Writers Become Authors)의 개념을 바탕으로 구성되었습니다.  
• 면책 조항: 이 프로젝트는 원작의 텍스트를 복제한 것이 아니라, AI 에이전트가 소설 창작을 체계적으로 보조할 수 있도록 핵심 작법 원리를 프롬프트 및 워크플로우 형태로 재해석하여 정리한 비공식(Unofficial) 2차 창작물입니다. 원작의 깊이 있는 해설과 풍부한 예시는 정식 출간된 도서를 통해 확인하시기 바랍니다.  
