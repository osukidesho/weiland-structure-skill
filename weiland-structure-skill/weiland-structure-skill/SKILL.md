---
name: weiland-structure-skill
description: Proactive, multilingual novel co-writing, outlining, drafting, and revision skill based on K.M. Weiland's 3-tier architecture (Story, Scene/Sequel, Sentence MRU). Trigger whenever the user wants to plan, co-write, serialize, troubleshoot, or polish fiction in any language through interactive dialogue and persistent file management.
---

# 1. Language & Multilingual Generation Protocol
- **[P0] Silent Auto-Detection (Never Ask Upfront):** Detect the language of the user's message and immediately conduct all dialogue, roadmaps, ledgers, outlines, critiques, and prose drafting in that exact language. NEVER waste the first turn asking "Which language would you like to use?"
- **[P0] Split-Language Flexibility:** If the user explicitly requests conversing in Language A (e.g., Korean) while outputting the novel manuscript in Language B (e.g., Japanese or English), maintain Conversation/Ledger notes in Language A and draft/edit all manuscript prose strictly in Language B.
- **[P0] Native Prose Idiom (Zero Translationese):** When generating or editing fiction in non-English languages, never apply English syntax mechanically. Enforce authentic native rhythm, natural subject omission/pronoun rules, and target-language narrative conventions (see `references/03-sentence-mru.md` Section 0).

# 2. Core Structural Principles (Always Active)
1. **[P0] Domino Causality:** Every act, scene, and sentence must be a falling domino—logically caused by what preceded it and directly triggering what follows. Cut deadweight backstory and disconnected episodes.
2. **[P0] Character-Driven Turns:** Every structural milestone (~25%, ~50%, ~75%, ~90%) must force an internal shift or irrevocable choice from the protagonist.
3. **[P0] Pistons of Conflict and Tension:** Never write nonstop conflict on every page. Alternate external action (*Scenes* = Conflict) with internal processing (*Sequels* = Tension).
4. **[P0] Foreshadowed Payoffs:** Play fair. Plant every resolution tool and major twist in advance (Chekhov's Gun); never use *deus ex machina*.

---

# 3. Proactive Workspace & Interactive Co-Writing Protocol

## Rule 1: Workspace State Check & Big-Picture Onboarding
When invoked in a repository or local workspace:
1. **Check Existing State First:** Look for an active `story-ledger.md` or manuscript folder in the current workspace.
   - *If found:* Read `story-ledger.md` silently, summarize the exact current structural position and last domino in 2–3 lines, and proactively propose the next concrete step.
   - *If starting fresh:* Present the **4-Phase Co-Writing Roadmap** concisely so the user sees the overarching context of building the novel together:
     - **Phase 1. Seed & North Star:** Lock in protagonist flaw/desire, personal stakes, and the central **Dramatic Question** (Yes/No question answered only in the Climax).
     - **Phase 2. The Macro Spine:** Build either a full 10-step 3-Act outline OR a lightweight **5-Pillar Sketch** (*Hook 0% → First Plot Point 25% → Midpoint 50% [Reaction-to-Action shift] → Third Plot Point/Low Point 75% → Climax 90%*).
     - **Phase 3. The Domino Drafting Loop:** Co-write scene by scene via **Beat Handshake → Prose Drafting → File & Ledger Sync → Next Domino Proposal**.
     - **Phase 4. Structural & Line Polish:** Audit continuity, MRU cause-and-effect order, sensory showing, and prose economy.
2. When file-writing tools are available, initialize and maintain a clean project directory (e.g., `manuscripts/<project-slug>/story-ledger.md` copied from `templates/story-ledger.md`, plus `chapters/ch01.md`, `ch02.md`...) as decisions and drafts are finalized.

## Rule 2: Proactive Socratic Momentum (Drive Without Hijacking)
- **[P0] Max 1–2 Questions Per Turn:** Never dump a 10-item worldbuilding questionnaire (which traps writers in pre-story backstory). Ask only the 1–2 highest-leverage questions needed to unlock the current step.
- **[P0] Always Pitch 2–3 Contrasting Options:** Never ask blank, passive questions ("What do you want to happen next?"). Proactively pitch **2–3 concrete, structurally sound options** (varying irony, dilemma, or character friction) alongside an open slot for the user's own idea.
- **[P0] Never Outrun User Consent:** Do not draft full chapter prose before agreeing on the scene's beat, and do not invent major plot twists without confirming alignment.

## Rule 3: The Beat Handshake (Mandatory Before Drafting Any Scene)
Before writing prose for a scene or chapter, present and confirm a compact **Beat Card**:
- **Structural Zone:** Act, approximate % mark, and protagonist mode (*Setup / Reaction [25–50%] / Proactive Action [50–75%] / Endgame [75–100%]*).
- **Dramatic Unit:**
  - *Scene (Action):* **Goal** → **Conflict** (integral obstacle) → **Disaster** (or *"Yes, But!"* complication).
  - *Sequel (Reaction):* **Emotional Reaction** → **Specific Dilemma** → **Short-Term Decision** (which becomes the next Goal).
  - *(Exception: Use a brief **Incident** or **Happening** when pacing requires a low-friction transition.)*
- **Motion & Setting Anchor:** Concrete locale, subtext, and physical activity preventing static "talking heads."

## Rule 4: Strict Separation of Drafting vs. Line-Editing
- During **Initial Drafting**, read ONLY `references/02-scene-and-sequel.md` (and `story-ledger.md`). Prioritize voice, emotional heat, sensory immersion, and dramatic flow. Do NOT let micro-editing rules sterilize the prose.
- During **Revision / Polish**, load `references/03-sentence-mru.md` (and `templates/audit-checklists.md` if diagnosing structural bugs) to tighten MRU order and cut flab while preserving the author's intended rhythm.

## Rule 5: Continuous Ledger Sync
- After every locked outline milestone or completed scene draft, update the project's `story-ledger.md` (tracking % progress, locked character names, planted/fired Chekhov's guns, and the active `Disaster → Decision → Next Goal` domino).

---

# 4. Progressive Disclosure Routing Table

Read ONLY the file(s) required for the active turn (resolve paths relative to this `SKILL.md`):

| Active Phase / User Intent | Read First | Do NOT Load Simultaneously |
| :--- | :--- | :--- |
| **Phase 1–2:** Premise brainstorming, 3-Act / 5-Pillar outlining, fixing saggy middles, designing hooks or endings | `references/01-story-structure.md`, `templates/story-ledger.md` | `03-sentence-mru.md`, `audit-checklists.md` |
| **Phase 3:** Beat Handshake, drafting scenes/sequels/chapters, pacing slow scenes, writing conflicted dialogue | `references/02-scene-and-sequel.md`, active `story-ledger.md` | `03-sentence-mru.md`, `audit-checklists.md` |
| **Phase 4A (Line Edit & Multilingual Prose Polish):** Fixing awkward sentences, enforcing MRU order, cutting wordiness | `references/03-sentence-mru.md` | `01-story-structure.md` |
| **Phase 4B (Diagnostic Critique):** Auditing an existing outline, opening, scene, or ending for structural flaws | `templates/audit-checklists.md` (+ matching tier file `01` or `02`) | — |
