---
name: empower-marketing
description: >
  Use when an entrepreneur or founder asks for help with their marketing
  strategy at the 30,000-foot level — not a single tactic but the whole
  cycle. Triggers on 'help me think about our marketing', 'we need a
  marketing plan', 'our marketing feels scattered', 'we keep throwing
  money at marketing without results', 'walk me through the 3Ps',
  'where should I start with marketing', 'audit our marketing foundation'.
user-invokable: true
tags: [marketing, strategy, empower-marketing, 3p-framework]
cluster: empower-marketing
related: [marketing-diagnose, marketing-prepare, marketing-propel, marketing-perfect]
---

# Empower Your Marketing — Orchestrator (3P Cycle)

Top-level entry point for Sacha Awwa's 3P marketing framework: **Prepare → Propel → Perfect**. Routes the user into the right phase based on where their business actually is, not where they think it is.

## Purpose

Marketing is not a line item or a tactic catalog — it's a cyclical relationship between a business and its audience. The 3P framework breaks that cycle into three fluid phases that reinforce each other. This skill diagnoses the current state, routes to the phase that unblocks progress, and keeps the loop honest when one phase's output should reshape another.

## The 3P cycle (mental model)

```
          ┌──────────────────────────┐
          │                          │
          ▼                          │
   PREPARE  ──►  PROPEL  ──►  PERFECT
   Foundation    Strategy    Data+Refine
   Awareness/    Consider/   Post-purchase/
   Discovery     Purchase    Loyalty
```

- **Phases are fluid, not sequential checkboxes.** An established business with a plateau circles back to Prepare as an *audit*. A Phase Three insight about new customer needs feeds back into Phase One brand positioning.
- **Every phase aligns with a stage of the customer journey.** Prepare ↔ Discovery/Awareness. Propel ↔ Consideration/Evaluation + Purchase. Perfect ↔ Post-purchase/Loyalty.
- **Foundation First.** You cannot skip Prepare. Even a 10-year-old business that's stuck must revisit the 4Ws before layering more tactics.

## Conditional routing

Use this table to decide which sub-skill to invoke. If multiple triggers apply, start with the earliest unresolved phase.

| Situation | Route to |
|---|---|
| Founder says "I'm the bottleneck" / team disengaged / paralyzed / not growing as expected | `marketing-diagnose` |
| Existing business hit a plateau / messaging convoluted / launching new product | `marketing-diagnose` (to check founder-vs-foundation) → `marketing-prepare` |
| New business, nothing built yet | `marketing-prepare` |
| Foundation solid but no go-to-market plan or tool stack | `marketing-propel` |
| Live campaigns running but no tracking, no optimization, no data discipline | `marketing-perfect` |
| Data surfaced a new customer need or market opportunity | `marketing-prepare` (as audit) |
| Seasonal dip / market volatility | `marketing-propel` + `marketing-perfect` first; `marketing-prepare` only if messaging drifted |
| User wants to evaluate an existing marketing effort | `marketing-diagnose` (business-audit mode) |

## Core process

1. **Identify where they are.** Ask: (a) new or existing business? (b) what's working? (c) what's broken? (d) have they done the 4Ws and a target profile?
2. **Diagnose roadblock source.** If the founder describes themselves as overwhelmed, paralyzed, or perfectionist, route to `marketing-diagnose` before any marketing work. The founder is often the bottleneck, not the marketing.
3. **Route to the phase that unblocks.** Use the table above. Do not try to do all three phases at once; that's what overwhelm looks like.
4. **Close the loop.** After any Phase Three insight, check whether Phase One or Phase Two needs updating. "Prepare becomes Propel becomes Perfect becomes Prepare again."
5. **Keep the customer-journey alignment visible.** If the user is planning post-purchase loyalty work but has no Prepare-phase messaging for those customers, the work will not stick.

## 4Ws — the spine of every phase

Every decision ties back to the 4Ws. Keep these visible throughout:

- **Why** — purpose or belief. Why does the business exist?
- **What** — products/services. What unique value do you offer?
- **Way** — unique process. In what way can you connect with the audience most effectively?
- **Who** — target audience. Who is the ideal customer? What do they care about? What are their needs?

**Warning:** The founder is *not* the audience. Many businesses skip the 4Ws because they built the product from their own perspective; then wonder why nothing resonates.

<important>
## Hard gates

1. STOP and route to `marketing-diagnose` if the user describes founder self-sabotage (overwhelm, perfectionism, paralysis, micromanagement) before doing any marketing work. You cannot outwork a roadblock founder.
2. STOP if the user wants to jump to Propel or Perfect without completing Prepare. The "Foundation First" rule is non-negotiable. Existing businesses: verify the 4Ws and customer profile are actually specified, not just assumed.
3. STOP if you find yourself recommending a tactic (run ads, post on LinkedIn, start a podcast) before the 4Ws are specified. Tactics without foundation waste budget.
4. STOP if the user is "stopping marketing" during a downturn. The framework says: scale back to channels with true ROI, but never stop the conversation.
5. STOP if you cannot name whether the business is B2B or B2C. Sales cycles, UVP framing, metrics, and charter content all diverge on this axis.
</important>

## Gotchas

1. **Chasing the loudest noise.** Founders bombarded with pitches buy solutions dominant companies use, even when they don't fit. Return to fundamentals: what keeps the line open with *your* audience.
2. **Treating marketing as a line item.** Marketing is an investment, not a cost. Focus on long-term value generation, not sticker price.
3. **Trying to be everything to everyone.** Unfocused messaging dilutes everything downstream. Home in on one high-impact issue and position with precision.
4. **Skipping the foundation because the business is years old.** Phase One is mandatory as an audit even for established companies hitting a plateau. Skipping causes constant backtracking.
5. **Routing too fast.** Ask the business stage (startup/growth/established) and B2B/B2C before routing — the sub-skills branch on these dimensions.
6. **Assuming linear progression.** Prepare → Propel → Perfect looks linear on paper but is cyclical in practice.

## Success criteria

1. The user can state which phase they're in and why.
2. The user has been routed to exactly one sub-skill as the current focus, not three in parallel.
3. The 4Ws and business stage (startup/growth/established) and B2B/B2C are explicit before any tactic is recommended.
4. Any Phase Three insight has been checked against Phase One and Phase Two for loop closure.
5. No "good enough" tactical answer has been offered before foundational questions are resolved.

## Attribution

Framework and content derived from *Empower Your Marketing* by Sacha Awwa (Indigo River Publishing, 2026). The 3P Framework, 4Ws, and all named patterns are Awwa's work; this skill operationalizes them for Claude (Cowork and Code).
