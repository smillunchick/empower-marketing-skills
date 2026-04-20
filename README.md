# Empower Marketing Skills

A cluster of five Claude Skills operationalizing Sacha Awwa's **3P marketing framework** — *Prepare → Propel → Perfect* — from her book [*Empower Your Marketing: Master the Basics, Stop Wasting Money, Fast Track Your Growth*](https://www.indigoriverpublishing.com) (Indigo River Publishing, 2026).

The skills let Claude act as a structured marketing thinking partner grounded in Awwa's methodology rather than generic AI advice. Each skill covers a specific phase of the cycle with its named frameworks, decision rules, and failure modes intact.

Works in **Claude Cowork** (desktop app) and **Claude Code** (CLI).

## What's in here

| Skill | Purpose | When to use |
|---|---|---|
| [`empower-marketing`](empower-marketing/SKILL.md) | Orchestrator. Routes to the right phase based on business state. | Start here if you're not sure where you are. |
| [`marketing-diagnose`](marketing-diagnose/SKILL.md) | Founder self-check (Entrepreneurial Paradox cue/fix pairs) + business audit (plateau triggers). | Founder feels stuck; existing business has plateaued. |
| [`marketing-prepare`](marketing-prepare/SKILL.md) | Phase One — foundation: objectives, budget, 4Ws, customer profile, Brand Strategy Framework. | New business or existing-business audit. |
| [`marketing-propel`](marketing-propel/SKILL.md) | Phase Two — strategy: tool stack, tracking, Ten Key Points marketing plan. | Foundation solid, ready for go-to-market. |
| [`marketing-perfect`](marketing-perfect/SKILL.md) | Phase Three — execution & refinement: Data Mastery Framework, 6-step execution plan, review cadence. | Campaigns live, need data discipline. |

## The 3P cycle

```
          ┌──────────────────────────┐
          │                          │
          ▼                          │
   PREPARE  ──►  PROPEL  ──►  PERFECT
   Foundation    Strategy    Data+Refine
   Awareness/    Consider/   Post-purchase/
   Discovery     Purchase    Loyalty
```

Insights from Perfect feed back into Prepare. "Prepare becomes Propel becomes Perfect becomes Prepare again."

## Install in Claude Cowork (desktop app)

1. Download and install **Claude Desktop** (macOS or Windows) from https://claude.com/download.
2. Sign in, then click the **Cowork** tab in the left sidebar.
3. Grab the five skill ZIPs from the [latest Release](https://github.com/smillunchick/empower-marketing-skills/releases/latest).
4. In Cowork, open **Customize → Skills**, click the **+** button, choose **Create skill → Upload a skill**, and upload each ZIP.
5. Make sure each of the five skills has its toggle on.
6. Start a Cowork session and describe your marketing situation. The trigger phrases in each skill's frontmatter match natural questions like *"walk me through the 3Ps,"* *"audit our marketing foundation,"* or *"we need a go-to-market plan,"* and route you to the right phase.

## Install in Claude Code (CLI)

Clone the repo and symlink each skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/smillunchick/empower-marketing-skills.git
cd empower-marketing-skills
for skill in empower-marketing marketing-diagnose marketing-prepare marketing-propel marketing-perfect; do
  ln -s "$(pwd)/$skill" ~/.claude/skills/$skill
done
```

Restart Claude Code. Invoke via slash: `/empower-marketing`, `/marketing-diagnose`, etc.

## Design notes

- **Cascade pattern, not monolith.** Each phase has its own SKILL.md plus `references/` for deep detail. Progressive disclosure keeps the SKILL.md navigational; reference files hold operational detail.
- **Branched on B2B/B2C and business stage.** Milestones, metrics, UVP framing, charter content, and budget allocation all diverge on these axes.
- **Hard gates enforced.** Every skill has explicit STOP conditions — the most important being "don't jump to tactics before the 4Ws are specified."
- **Failure modes named.** 31 specific anti-patterns from the book are catalogued across the skills (from "trying to be everything to everyone" to "trapped in proprietary dashboards").

## Provenance

The framework, named concepts (3Ps, 4Ws, Brand Strategy Framework's nine components, Ten Key Points, Data Mastery Framework, TAM/SAM/SOM, etc.), figures (3.1–3.7, 4.1–4.2), and decision criteria are all from Sacha Awwa's book. This repo operationalizes them for Claude; it does not extend, replace, or reinterpret the methodology.

If you find this useful, buy the book.

- [Empower Your Marketing by Sacha Awwa](https://www.indigoriverpublishing.com) — Indigo River Publishing, 2026
- *Uncomplicated Marketing* podcast — hosted by Sacha Awwa

## Status

Experimental. These skills were built from the book's advance copy by running Awwa's material through a structured skill-authoring pipeline (NotebookLM extraction → scaffold → eval). They have not been evaluated by Sacha Awwa yet; feedback welcome via issues or pull request.

## License

MIT. See [LICENSE](LICENSE). Content attribution to Sacha Awwa (© 2026, Indigo River Publishing) is required when redistributing.
