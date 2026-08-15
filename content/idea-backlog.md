# Idea Backlog

Ranked. Pull from the top. Each idea is built on work already done — the receipts exist, which is why these can ship fast.

Ranking logic: **searchable pain × having an artifact ready × nobody else can make this video.**

---

### 1. The supply-chain hole in your agent setup
**Pillar:** Governance · **Format:** Long-form (10 min) · **Artifact:** the `PreToolUse` quarantine hook
An agent installing a package published 40 minutes ago is a real attack surface, and almost nobody has a control for it. Build the hook live, show it blocking, discuss the age threshold trade-off and the developer-friction cost.
*Why it ranks first:* unique angle, working code, security topics index well, and it's the clearest "you should do this today" in the backlog.

### 2. I gave 92 developers AI agents. Here's the bill.
**Pillar:** Cost engineering · **Format:** Long-form (12 min) · **Artifact:** cost-tracker hook + weekly reporter
The spend curve over the rollout: what spiked, why, and the four levers that bent it (routing, caching, context discipline, loop prevention). Reconstructed figures, labelled as such.
*Why:* the single question every engineering leader is being asked right now.

### 3. Why we left GitHub Copilot
**Pillar:** Rollout reality · **Format:** Long-form (11 min) · **Artifact:** migration checklist
Not a versus video — a migration post-mortem. The repo restructure, what broke, the adoption curve week by week, who resisted and why, what would be done differently.
*Why:* migration stories are rare and disproportionately trusted.

### 4. Your agent is reading the same file nine times
**Pillar:** Cost engineering · **Format:** Long-form (8 min) · **Artifact:** repeat-read guard + loop preventer
The invisible cost pattern nobody instruments. Show the observability first, then the two hooks that kill it.
*Why:* immediately actionable, strong Shorts material, very quotable numbers.

### 5. MCP servers are a governance problem, not a plumbing problem
**Pillar:** Governance · **Format:** Long-form (12 min) · **Artifact:** evaluation matrix
Gateway/registry patterns, why per-developer MCP sprawl fails an audit, what a regulated org actually has to prove.
*Why:* owns a term the audience searches, and almost all existing content is vendor marketing.

### 6. Build a long-form → Shorts pipeline in n8n
**Pillar:** Build-along · **Format:** Long-form (14 min) · **Artifact:** the workflow JSON
Meta and legitimate: build the exact pipeline this channel runs on. Drive trigger → Whisper → Claude clip selection → FFmpeg → captions → scheduling.
*Why:* crosses over to the n8n audience; the artifact is genuinely reusable.

### 7. The permission scope that killed our integration review
**Pillar:** Governance · **Format:** Long-form (9 min) · **Artifact:** least-privilege scoping worksheet
How a "no" from a data-protection review turned into a scoped read-only pilot. Reframing risk conversations is a skill engineering leaders don't have and need.
*Why:* nobody makes this video. High trust, low competition.

### 8. Everything I know about agents, in one self-healing file
**Pillar:** Build-along · **Format:** Long-form (10 min) · **Artifact:** CLAUDE.md template
Why a project instruction file decays, and the pattern that makes it repair itself.
*Why:* evergreen, high save rate, strong description-link conversion.

### 9. Model routing is not a cost strategy
**Pillar:** Cost engineering · **Format:** Long-form (9 min) · **Artifact:** routing decision table
The contrarian one: routing everything to the cheap model raised cost because of retries and context re-reads. Where it does work — subagents with narrow, verifiable tasks.
*Why:* contradiction hook, and it's true.

### 10. What ISO 42001 actually asks you to prove
**Pillar:** Governance · **Format:** Long-form (11 min) · **Artifact:** control-mapping starter
AI governance certification translated from standards language into engineering controls.
*Why:* narrow audience, very high intent, near-zero competition.

### 11. Agentic CI: I let an agent run in the pipeline
**Pillar:** Build-along · **Format:** Long-form (12 min) · **Artifact:** pipeline config
Agents in CI, BYO key, cost ceilings, what happens when it loops on the build machine.
*Why:* the frontier topic; being early on it compounds.

### 12. Six hooks every team should ship before scaling agents
**Pillar:** Governance · **Format:** Long-form (10 min) · **Artifact:** all six hook files
The consolidation video. Best made *after* 1, 2 and 4 so it can link out to them.
*Why:* the flagship. Hold it until there's a catalogue to point at.

---

## Shorts derived automatically
Every long-form yields 3 Shorts via the `clip-selector` skill and the n8n pipeline. Do not write Shorts from scratch — the failure moments in the long-form are already the best 40 seconds available.

## Parking lot
- Hebrew-language version of #2 for the local engineering-leadership community
- Reaction/teardown of a public agent-security incident (only with a real technical angle)
- Live cost-review session, unedited
