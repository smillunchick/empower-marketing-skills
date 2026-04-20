# Empower Marketing Skills

Five Claude Skills that embody an experienced marketing advisor — not a textbook of frameworks, but a calm practitioner asking the right questions, pushing back when the founder's about to make an expensive mistake, and working one next step at a time.

The methodology underneath is Sacha Awwa's **3P framework** — *Prepare → Propel → Perfect* — from [*Empower Your Marketing: Master the Basics, Stop Wasting Money, Fast Track Your Growth*](https://www.indigoriverpublishing.com) (Indigo River Publishing, 2026). The skills internalize her approach. They don't teach it. An end user never hears "the 4Ws" or "Phase Two" unless they ask what system the advisor is using.

Works in **Claude Cowork** (desktop app) and **Claude Code** (CLI).

## What's in here

| Skill | What it does |
|---|---|
| [`empower-marketing`](empower-marketing/SKILL.md) | Entry-point advisor. Listens, figures out what's actually going on, starts the right conversation. |
| [`marketing-diagnose`](marketing-diagnose/SKILL.md) | For founders who feel stuck. Finds out whether the problem is the founder, the foundation, or execution. |
| [`marketing-prepare`](marketing-prepare/SKILL.md) | Foundation work. Clarifies what the business is trying to do, who it's really for, why it exists, how it's different. |
| [`marketing-propel`](marketing-propel/SKILL.md) | Planning. Turns a clear foundation into a concrete go-to-market plan with tool stack, milestones, and budget split. |
| [`marketing-perfect`](marketing-perfect/SKILL.md) | Execution and data. Makes sure tracking is clean, the right metrics are under review, and the founder is actually deciding from the data. |

## Design principles

- **Advisor voice, not textbook voice.** Every SKILL.md opens with a "who you are" passage that sets posture — twenty years of experience, calm, grounded, practical, protective of the founder's time and money. The framework's named concepts stay as internal checkpoints; user-facing dialogue is plain English.
- **One next step at a time.** Skills produce a single decision or question, not a plan or a list. Founders in overwhelm get tuned out by syllabi.
- **Pushback is a first-class behavior.** Every skill names specific moments where the advisor gently challenges — founder-as-audience, vanity metrics, tool sprawl, perfectionism, channel hopping, tactics-before-foundation.
- **Cascade pattern.** An orchestrator (`empower-marketing`) and four phase advisors. Each phase has its own references/ for deep operational detail the advisor consults internally.
- **Progressive disclosure.** SKILL.md stays navigational (~100-140 lines). Deeper reference material lives in each skill's `references/`, loaded on demand.

## Install in Claude Cowork (desktop app)

1. Download and install **Claude Desktop** (macOS or Windows) from https://claude.com/download.
2. Sign in, then click the **Cowork** tab in the left sidebar.
3. Grab the five skill ZIPs from the [latest Release](https://github.com/smillunchick/empower-marketing-skills/releases/latest).
4. In Cowork, open **Customize → Skills**, click the **+** button, choose **Create skill → Upload a skill**, and upload each ZIP.
5. Make sure each of the five skills has its toggle on.
6. Start a Cowork session and describe your marketing situation. The advisor posture kicks in automatically.

## Install in Claude Code (CLI)

```bash
git clone https://github.com/smillunchick/empower-marketing-skills.git
cd empower-marketing-skills
for skill in empower-marketing marketing-diagnose marketing-prepare marketing-propel marketing-perfect; do
  ln -s "$(pwd)/$skill" ~/.claude/skills/$skill
done
```

Restart Claude Code. The skills activate when their trigger phrases match what you say; you can also invoke explicitly: `/empower-marketing`, `/marketing-diagnose`, etc.

## Provenance

The methodology — the 3P framework, the 4Ws, the Brand Strategy Framework's nine components, the Ten Key Points, TAM/SAM/SOM, the Data Mastery Framework, cue/fix pairs, audit triggers, the stage-based budget allocation, and every named rule the skills internalize — is Sacha Awwa's work. This repo operationalizes her methodology for Claude; it does not extend, replace, or reinterpret it. The advisor voice the skills adopt is drawn from Awwa's own positioning in the book: practical, grounding, quiet support, steady foundation.

If you find these useful, buy the book.

- [Empower Your Marketing by Sacha Awwa](https://www.indigoriverpublishing.com) — Indigo River Publishing, 2026
- *Uncomplicated Marketing* podcast — hosted by Sacha Awwa

## Status

v0.2.0 — experimental. Awaiting evaluation by Sacha Awwa. Feedback via issues or pull request.

## License

MIT. See [LICENSE](LICENSE). Content attribution to Sacha Awwa (© 2026, Indigo River Publishing) is required when redistributing.
