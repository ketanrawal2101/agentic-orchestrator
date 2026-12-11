# Agentic Orchestrator

A user-friendly **Node-Graph Agentic LLM Orchestrator** that reads your request, thinks through the plan, observes available context, dispatches multiple specialized subagents **in parallel**, votes on their outputs, and returns the **best, verified response**.

Anyone can install this repository as an open agent skill using `npx skills add`:

```bash
npx skills add ketanrawal2101/agentic-orchestrator -g -y
```

---

## How It Works (Node-Graph Architecture)

```mermaid
flowchart TD
    U[User Request] --> R[1. Read Node<br/>Parse intent, files & constraints]
    R --> T[2. Think Node<br/>Plan & select 1-3 best subagents]
    T --> O[3. Observe Node<br/>Check workspace, tools & context]
    O --> P1[Subagent A]
    O --> P2[Subagent B]
    O --> P3[Subagent C]
    P1 --> V[4. Vote & Score Node<br/>Accuracy 40% · Completeness 30% · Actionability 30%]
    P2 --> V
    P3 --> V
    V --> F[5. Best Response<br/>Verified & ready to use]
```

1. **Read:** Understands the user's goal, attached files, and platform.
2. **Think:** Breaks the task down and picks the best subagents/skills.
3. **Observe:** Checks local files, tools, and environment state.
4. **Parallel Invoke:** Runs 2–3 candidate subagents simultaneously when a task benefits from multiple perspectives.
5. **Vote & Select Best:** Scores each output on **Accuracy & Grounding (40%)**, **Completeness (30%)**, and **Actionability (30%)**, returning only the winning result.

---

## Included Subagents & Skills

### Core Orchestrator
* `skills/agent-orchestrator` — The central node-graph orchestrator & voting engine.

### Video & Content Creation Skills
* `skills/video-editing-skill` — Talking-head/vlog editing: silence & filler removal, jump cuts, audio leveling, SRT captions.
* `skills/editing` — General video editing workflows.
* `skills/youtube-editing` — Long-form YouTube pacing, retention, and structure.
* `skills/short-editing` — Short-form Reels, Shorts, and TikTok editing.
* `skills/broll` — B-roll selection and visual matching.
* `skills/clips` — Clip organization and highlight extraction.
* `skills/vox` — Voiceover scripting and audio direction.
* `skills/studio-script` — Video scriptwriting.
* `skills/studio-setup` — Recording and studio setup guidance.
* `skills/publish` — Publishing checklists and metadata.
* `skills/short-translate` — Translating and localizing short-form videos.
* `skills/insta-audit` — Instagram profile & reel audits.
* `skills/outliers` — Finding high-performing outlier content patterns.
* `skills/steal` — Breaking down and adapting winning video structures.
* `skills/codex-images` — Generating visual assets and thumbnails.

---

## Quick Start

1. **Install globally:**
   ```bash
   npx skills add ketanrawal2101/agentic-orchestrator -g -y
   ```
2. **Ask your agent anything** (e.g., *"Use agent-orchestrator to plan and edit my Ahmedabad Seva vlog from ~/Downloads/Vlog"*).
3. The orchestrator will automatically route, run parallel subagents, vote on the best output, and give you the final result.
