# Agentic CLI Coding Tools — Deep Audit Report

> **Scope**: Claude Code, OpenCode, Hermes Agent, Kilo Code / Roo Code  
> **Date**: 2026-06-11  
> **Purpose**: Surface architectural strengths, failure modes, missing capabilities, and white-space opportunity for building a next-generation agentic CLI.

---

## 1. Greatest Strengths by Tool

| Tool | What It Does Better Than Anyone Else |
|---|---|
| **Claude Code** | Reasoning depth (87.6% SWE-bench Verified), scaffold quality, deny-first permission model, 27-event hook system, auto-compaction analytics, model-optional tool loop architecture |
| **OpenCode** | Provider freedom (75+ models), explicit Plan/Build agent separation, LSP diagnostics grounded in real compiler output, native multi-session concurrent architecture, Zig-native TUI renderer performance, Effect-TS structured concurrency |
| **Hermes** | Closed learning loop with skill auto-creation, 5-layer memory (file + FTS5 + vector + Honcho + session search), cache-preserving frozen snapshot architecture, 7 terminal backends (local/Docker/SSH/Singularity/Modal/Daytona/Vercel), cross-platform gateway design, Unix socket RPC sandboxed execution |
| **Kilo / Roo** | Superset model support (500+), transparent per-call cost accounting, Agent Manager with git worktree isolation, AGENTS.md standard adoption, sub-agent delegation in every agent mode, cross-platform (VS Code + JetBrains + CLI + Slack + mobile) |

---

## 2. Critical Weaknesses by Tool

### Claude Code

- **Provider monoculture**: Only Anthropic models. Every proxy/relay is unsanctioned.
- **Cost opacity + exponential context growth**: Long sessions burn tokens on full-history re-reads, but subscription UI obscures actual per-session spend.
- **Depth=1 subagents** (experimental depth=5 added June 2026 but undocumented).
- **CVEs in trust model**: Config + MCP OAuth + git hooks all execute before the trust dialog (CVE-2025-59536, CVE-2026-21852).
- **Memory is file-only**: No DB, no FTS, no session search — only community hacks fill the gap.
- **Context rot at scale**: Degradation documented at 60–70% of 200K window; `/compact` is reactive, not preventive.

### OpenCode

- **Systemic memory leaks**: Unbounded SSE/AsyncQueue growth (187GB RSS observed), Zig renderer O(n) rope walk per token, orphaned processes survive terminal death — OOM kills documented.
- **SQLite corruption class**: WAL + `-shm` fails on Docker/NFS/multi-server; three separate data-loss events across version upgrades.
- **LSP is diagnostics-only**: Completions, hover, go-to-definition all return "Unknown request" because the client never advertises those capabilities to strict LSP servers.
- **Effect-TS is a hiring filter**: Contributors without FP backgrounds take weeks before they can code-review Effect code; multiple PRs stalled 3+ months in review.
- **Plugin ecosystem fragility**: One plugin loading failure puts the TUI in a zombie state; hook errors kill all subsequent hooks; plugin API has no TUI bridge.
- **Cost calculator is wrong**: Cache-read tokens are ignored, OpenAI reasoning tokens double-counted — displayed cost can be 2–3× or 0.3× actual bill. Zen/OpenCode Go users billed 10× what the UI shows.

### Hermes

- **64K context floor is a hard block**: Models reporting ≤64K context cannot boot; auto-compression cannot fire at exactly 64,000 tokens — deadlock risk.
- **Memory system fights itself**: Honcho auto-injected context rewrites the cached system prompt every N turns, destroying Anthropic/OpenAI prefix caches and adding 60–190s cold-start latency.
- **Skill pollution with no metabolism**: Auto-creation triggers after just 5 tool calls; skills never expire, never get versioned, never validated — the agent is simultaneously author, executor, and sole QA.
- **Single adapter failure kills the gateway**: WhatsApp/Telegram crash → gateway exits → systemd restart loop kills cron.
- **ThreadPoolExecutor cap at 8 workers** under Python GIL; no request-ID protocol in UDS RPC causes response cross-matching under concurrency.
- **FTS5 grows ~600MB/month** with no retention policy; cron sessions dominate BM25 ranking, hiding human sessions from recall.

### Kilo / Roo

- **Agent Manager is <2 months old and session loss is a confirmed bug**: Worktree sessions silently disappear when the backend is "temporarily unhealthy."
- **Roo Code was archived May 15, 2026**: No maintained upstream; Kilo inherited the user base but not all the code.
- **Kilo Gateway silent failures**: Backend rewrite masked upstream errors as success responses; BYOK fallback doesn't activate on key failure.
- **Context drift in Orchestrator mode after ~30 minutes**: References earlier context as current; closed as "not planned" in Roo.
- **Cross-platform is shallow**: JetBrains plugin still running VS Code internals in v5; CLI is the only truly editor-independent surface.
- **Billing confusion**: Dual model (BYOK + Kilo Pass + Gateway credits) with no transparent breakdown; bonus credits expire silently.

---

## 3. Collective Features (All Four Share)

- LLM-native agentic loop (model decides tools, not a planner/executor DAG)
- Tool abstraction layer (built-in + extensible via MCP)
- Project-level instruction file (`CLAUDE.md` / `AGENTS.md` / `.opencode.json` / `HERMES.md`)
- Session persistence and resumability
- Sub-agent / worker delegation model
- Hook / lifecycle event system (Claude Code most complete; Hermes has periodic nudge)
- Permission / approval gating
- Multi-model support (except Claude Code, which is Anthropic-only)
- Git awareness (varying depth)
- Cost tracking (varying accuracy)
- IDE integrations (varies by platform)

---

## 4. What ALL of Them Lack — The Opportunity Space

### 4.1 Context Engineering as a First-Class System

Every tool treats context as a passive byproduct of the conversation. None of them have:

- Predictive context compaction *before* degradation (all are reactive: `/compact` after quality drops, compaction triggered at 75–92% window fill)
- Attention-aware context routing — surfacing what the model will actually attend to vs. what gets "lost in the middle"
- Token budget as a managed resource with real-time cost accounting (OpenCode's calculator is broken; Kilo is opaque at the model layer; Claude Code shows subscription bars, not per-session real spend)

### 4.2 Structured Cross-Session Memory (Beyond Files)

- No tool has a proper embedded DB for session state, preferences, and architectural decisions that *automatically* surfaces the right thing at the right time
- Hermes comes closest (FTS5 + Honcho) but its auto-injection destroys prefix caches and cron sessions pollute BM25 recall
- Claude Code's auto-memory is semi-reliable and personal-only; nothing team-shareable without manual scaffolding

### 4.3 Model-Native Verification Loops

- Claude Code added self-verification in Opus 4.7 but it's model-dependent
- No tool has a *deterministic* verification-and-revert-on-fail loop as a built-in primitive — all rely on the model being honest about its own correctness
- No tool has sandboxed execution that validates changes atomically before committing them to the workspace

### 4.4 True Fault-Tolerant Parallelism

- Claude Code: subagents return only summaries; no inter-agent messaging
- OpenCode: concurrent sessions but shared SQLite is a corruption risk; no backpressure
- Hermes: `ThreadPoolExecutor` at 8 workers with GIL + no request-ID protocol in RPC (response cross-matching under concurrency)
- Kilo: worktree isolation but sessions silently disappear on backend blips
- None have: tree-of-thought DAG orchestration with approval gates at each node, checkpoint-resume for crashed subagents, structured progress observability

### 4.5 Deterministic Reproducibility

- No tool guarantees: given the same inputs + model, you get the same output
- No tool has: immutable execution snapshots that can be compared, diffed, and replayed
- Hermes's skills are closest but lack provenance timestamps, source run IDs, or versioning

### 4.6 Graceful Degradation Under Failure

- OpenCode: one orphaned process → 13 idle instances → OOM kills
- Hermes: single adapter failure → gateway exits → systemd restart loop kills cron
- Claude Code: context overflow → compaction that preserves confused summaries alongside good ones
- Kilo: backend hiccup → session silently lost
- None have: circuit breakers with state recovery, process supervision with backoff, crash-safe session persistence

### 4.7 Skill / Capability Governance

- Hermes auto-creates skills with no quality gate, no conflict detection, no expiration
- No tool has: a skill registry with provenance, success-rate scoring, dry-run validation, or composition (skills calling skills)
- Skill pollution is a known Hermes problem; Claude Code and OpenCode have no equivalent learning loop at all

### 4.8 Usability Surface for Non-Experts

- Hermes explicitly requires commitment: "you'll know within an hour whether it's for you"
- OpenCode requires Effect-TS literacy to extend; TUI has no Guide Mode
- Claude Code requires knowing `/compact`, `/clear`, hook setup, permission modes to be productive
- Kilo requires per-provider configuration and the dual-model confusion
- None have: a structured onboarding flow that adapts to the user's experience level

---

## 5. White-Space Opportunity: What a New Tool Should Do Differently

Based on this audit, the highest-leverage differentiators are:

1. **Go-native single binary** — avoids the Bun/TypeScript/Effect-TS complexity and Python GIL constraints both current tools struggle with
2. **Deterministic, auditable execution with checkpoints** — git-tree snapshots outside the project + atomic revert on verification failure
3. **Context budget as a managed resource** — pre-emptive compaction, real cost accounting per-call, hard-budget kill switch
4. **Real LSP for the agent** — completions + hover + go-to-definition, not just diagnostics (OpenCode's deliberate gap)
5. **Skill system with governance** — provenance + success-rate scoring + dry-run validation before promotion + expiration/curation
6. **Fault-tolerant sub-agent orchestration** — depth > 1, inter-agent messaging, progress observability, crash-safe resume
7. **Memory that doesn't fight the model** — frozen snapshot at session start + per-turn injection for fresh data only + prefix-cache-aware updates
8. **Provider-agnostic from day one** — OpenCode's 75+ adapter layer, but with a working cost calculator
9. **Graceful degradation everywhere** — circuit breakers, process supervision, SQLite corruption prevention, SIGUSR1 introspection

The agent-loop architecture itself doesn't need reinventing — Claude Code's simple `while` loop with 5 context shapers is the right shape. The opportunity is at the edges: memory, sub-agent orchestration, verification, cost discipline, and failure recovery.

---

## 6. Source Index

- `anthropic.com/engineering/april-23-postmortem` (April 23, 2026)
- GitHub issues: anthropics/claude-code, anomalyco/opencode, NousResearch/hermes-agent, Kilo-Code/Kilo-Code
- DEV Community, Morph LLM, utilo.io, Towards AI, theorydelta.com, BSWEN, Devdigest, Artifilog, Syntax Dispatch
- Open Design, Iceberg Lakehouse, Tembo, WeTheFlywheel, CoderSera
- arXiv paper: "Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems" (VILA Lab, Apr 2026)
- Effect Miami 2026 (Dax Raad, keynote)
- macwright.com (2026-03-18)
- OpenCode docs, Hermes docs, Kilo docs
- Product Hunt, Reddit (r/ClaudeCode, r/OpenCode, r/HermesAgent)
