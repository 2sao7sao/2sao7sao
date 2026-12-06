<img src="assets/profile-hero.png" alt="7SAO — Agents that evolve only on evidence: EvolveMemory, EvolveKB, Lean-4-Agent-Eval" width="100%" />

<p align="center">
  <a href="README.zh.md"><strong>简体中文</strong></a> ·
  <a href="#the-capability-stack">The Stack</a> ·
  <a href="#vision-how-to-build-a-self-evolving-agent-system">Vision: Self-Evolution</a> ·
  <a href="#state-today">State Today</a> ·
  <a href="#what-this-does-not-prove">Boundaries</a> ·
  <a href="#working-rules">Working Rules</a>
</p>

<p align="center">
  <a href="https://github.com/2sao7sao/EvolveMemory"><img src="https://img.shields.io/badge/01_memory-EvolveMemory-F2A2C7" alt="Layer 01 EvolveMemory" /></a>
  <a href="https://github.com/2sao7sao/EvolveKB"><img src="https://img.shields.io/badge/02_knowledge-EvolveKB-A3D5C6" alt="Layer 02 EvolveKB" /></a>
  <a href="https://github.com/2sao7sao/Lean-4-Agent-Eval"><img src="https://img.shields.io/badge/03_verification-Lean--4--Agent--Eval-E8B78D" alt="Layer 03 Lean-4-Agent-Eval" /></a>
  <a href="#vision-how-to-build-a-self-evolving-agent-system"><img src="https://img.shields.io/badge/loop-governed_self--evolution-B8B3F2" alt="Governed self-evolution" /></a>
</p>

---

## The Capability Stack

An agent working alongside a person over weeks and months is bounded by three things at once: **what it believes about the person**, **what reviewed knowledge it is allowed to execute**, and **what independent evidence proves the work was actually done**.

Each repository below takes one layer of that stack. All three follow a single discipline: **a green test suite, a fluent explanation, or a single lucky sample is not proof of the capability it resembles.**

<p align="center">
  <a href="https://github.com/2sao7sao/EvolveMemory"><img src="assets/pcard-memory.png" alt="01 Memory — EvolveMemory" width="32%" /></a>
  <a href="https://github.com/2sao7sao/EvolveKB"><img src="assets/pcard-knowledge.png" alt="02 Knowledge — EvolveKB" width="32%" /></a>
  <a href="https://github.com/2sao7sao/Lean-4-Agent-Eval"><img src="assets/pcard-verdict.png" alt="03 Verification — Lean-4-Agent-Eval" width="32%" /></a>
</p>

<a id="state-today"></a>

### State today & explicit boundaries

| Layer | Repository | Verified state today | Where the proof stops |
| --- | --- | --- | --- |
| **01 · Person & Memory** | [**EvolveMemory**](https://github.com/2sao7sao/EvolveMemory) | Research prototype ([`v0.5.0`](https://github.com/2sao7sao/EvolveMemory/releases/tag/v0.5.0), [live docs](https://2sao7sao.github.io/EvolveMemory/)): governed v2 writes, hard read controls, permissioned use gates, real 24-turn DeepSeek host on `main`; **263** unit/HTTP tests + **11** deterministic suites | Polarity fix stopped negated preferences turning positive (`2026-11-18` re-run), but T23 durable project-fact review still fluctuates ([#19](https://github.com/2sao7sao/EvolveMemory/issues/19)) and experience criteria `U01–U08` are not passed ([#14](https://github.com/2sao7sao/EvolveMemory/issues/14)) |
| **02 · Executable Knowledge** | [**EvolveKB**](https://github.com/2sao7sao/EvolveKB) | Local prototype ([`v0.5.0`](https://github.com/2sao7sao/EvolveKB/releases/tag/v0.5.0), [live docs](https://2sao7sao.github.io/EvolveKB/)); **104** pytest checks, **12/12** seed evals, chunk-quote gate, measured `0.60` playbook delta | On its first real-corpus pilot (`2026-11-27`), plain chunk-level BM25 beat summary-indexed EvolveKB (`8/9` vs `4/9` recall@4; `pass^5` `0.10` vs `0.00`) — tracked in [#20](https://github.com/2sao7sao/EvolveKB/issues/20) |
| **03 · Verification** | [**Lean-4-Agent-Eval**](https://github.com/2sao7sao/Lean-4-Agent-Eval) | M0–M2 offline ([`v0.3.0`](https://github.com/2sao7sao/Lean-4-Agent-Eval/releases/tag/v0.3.0), [live docs](https://2sao7sao.github.io/Lean-4-Agent-Eval/)): **70** Python tests, **55** stratified CSV cases (`19/18/18`), dual Decimal + SQLite recomputation, **60** grader controls, **11** Lean 4 theorems | Lean theorems prove mandatory verdict aggregation only; real agent execution, runtime traces, and `.pptx` inspection belong to M3 ([#1](https://github.com/2sao7sao/Lean-4-Agent-Eval/issues/1)) |

### Inspect each layer

- **01 · EvolveMemory — memory that revises itself:** Writes pass extraction, polarity/retention checks, and semantic review into normalized storage; reads pass scope controls and permissioned gates (`direct`, `style`, `follow-up`, `constraint`, `clarify`, `suppress`) before anything reaches a prompt. *Retrieval is not usage.*
  [Repository](https://github.com/2sao7sao/EvolveMemory) · [Documentation site](https://2sao7sao.github.io/EvolveMemory/) · [Live 24-turn evaluation](https://github.com/2sao7sao/EvolveMemory/blob/main/docs/live-evaluation-results.md) · [Release v0.5.0](https://github.com/2sao7sao/EvolveMemory/releases/tag/v0.5.0)
- **02 · EvolveKB — knowledge that executes, not just retrieves:** Compiles policies and SOPs into quote-grounded claims, usage playbooks, and `SKILL.md` procedures with step traces; updates arrive as reviewable proposals with impact metadata, regression gates, and rollback paths.
  [Repository](https://github.com/2sao7sao/EvolveKB) · [Documentation site](https://2sao7sao.github.io/EvolveKB/) · [2026-11-27 real-corpus review](https://github.com/2sao7sao/EvolveKB/blob/main/docs/code-review-2026-11-27.md) · [Release v0.5.0](https://github.com/2sao7sao/EvolveKB/releases/tag/v0.5.0)
- **03 · Lean-4-Agent-Eval — acceptance as a checkable contract:** Turns an ambiguous task request into a hash-bound acceptance contract, builds leak-checked evaluation splits with two independent reference oracles, and checks mandatory verdict combinators in Lean 4 so `UNKNOWN` or missing receipts can never silently pass.
  [Repository](https://github.com/2sao7sao/Lean-4-Agent-Eval) · [Documentation site](https://2sao7sao.github.io/Lean-4-Agent-Eval/) · [Verification boundary](https://github.com/2sao7sao/Lean-4-Agent-Eval/blob/main/docs/verification-boundary.md) · [Release v0.3.0](https://github.com/2sao7sao/Lean-4-Agent-Eval/releases/tag/v0.3.0)

---

<a id="vision-how-to-build-a-self-evolving-agent-system"></a>

## Vision: How to Build a Self-Evolving Agent System

Most "self-improving" agents fail quietly for a structural reason: **they let the same unverified loop that made an error rewrite its own state.** When an agent mutates prompts, memories, or skills on single-sample model confidence, errors compound—a negated preference reinforces the wrong profile, a lucky `pass@1` masks `pass^5 = 0.00`, and an unreviewed skill patch breaks three older workflows to fix one new turn.

The thesis behind this stack is that **self-evolution is a governed engineering loop, not unconstrained self-modification**. An agent earns the right to update itself only when three conditions hold at the same time:

1. **State is externalized into inspectable artifacts, never opaque prompt drift.** User understanding lives in versioned, source-linked memory records (`EvolveMemory`); domain execution lives in grounded claims, playbooks, and `SKILL.md` procedures (`EvolveKB`).
2. **Every candidate update is judged outside the generator.** `Lean-4-Agent-Eval` separates requirement confirmation, independent oracle recomputation, repeated-trial reliability (`pass^k`), and formally verified mandatory verdict rules (`PASS` / `FAIL` / `UNKNOWN` / `ERROR`).
3. **Changes ship through reversible gates—or the loop halts.** Failed runs do not silently edit weights or instructions; they emit a typed **memory correction** or **playbook proposal** that must clear replay regressions, quote-grounding checks, and contract verdicts while preserving a one-step rollback path.

<img src="assets/profile-loop.png" alt="The governed self-evolution loop: Run, Trace, Judge, Propose, Gate" width="100%" />

### Why each failure already observed in the prototypes matters for the loop

| What broke in real trials | Why unconstrained self-evolution would amplify it | Architectural guardrail in the stack |
| --- | --- | --- |
| Negated preference (`"这次别展开讲"`) recorded as `+0.78` support (`EvolveMemory` T13) | Next session adapts in the opposite direction and treats user pushback as further engagement | Quote-anchored polarity check + `ephemeral_only` turn boundary + explicit retraction audit trail |
| Occasional right answer (`pass@1 = 0.16`) with zero 5-run stability (`pass^5 = 0.00`, `EvolveKB`) | A single-run self-critique promotes a brittle playbook as "learned" | Gate capability upgrades on `pass^k` consistency and chunk-verified quotes, never single-run scores |
| Missing or `UNKNOWN` evidence mixed with high prose fluency (`Lean-4-Agent-Eval`) | Weighted rubric averages let fluent summaries hide a 1-cent calculation error or missing tool receipt | Lean-verified mandatory verdict dominance: any required `FAIL`, `UNKNOWN`, or missing receipt blocks `PASS` |

### Four-stage path from independent layers to governed self-evolution

<img src="assets/profile-roadmap.png" alt="Roadmap from Stage 0 (Three layers, Now) to Stage 3 (Self-evolving)" width="100%" />

| Stage | Milestone | Exit criterion |
| --- | --- | --- |
| **Stage 0 · Now** | **Three independent layers** | Honest local & bounded-live prototypes for memory (`EvolveMemory`), executable knowledge (`EvolveKB`), and contract verification (`Lean-4-Agent-Eval`), each with explicit proof boundaries. |
| **Stage 1 · Next** | **Shared trace & live M3 harness** | Unify step-level `RunTrace` across memory gates and playbook procedures so `Lean-4-Agent-Eval` M3 grades real agent runs, tool receipts, and deliverables end to end. |
| **Stage 2** | **Closed-loop failure attribution** | Failed contract clauses automatically attribute errors to missing chunk evidence, stale playbooks, or mis-scoped memories, and draft gated proposals tested against historical replay suites. |
| **Stage 3** | **Governed self-evolution** | Longitudinal work synthesizes candidate `SKILL.md` procedures and memory schema refinements—promoted only when dual-oracle checks, `pass^k` reliability, and rollback invariants hold. |

---

<a id="what-this-does-not-prove"></a>

## What This Does Not Prove

- **Three repositories are not yet one connected runtime.** Today they share design rules and trace concepts, not a live Stage 1–3 closed loop.
- **Green unit suites do not prove lived collaboration.** `EvolveMemory` passes 263 tests on `main` while durable project-fact review still exhibits model variance on T23, and user-experience criteria `U01–U08` remain unaccepted.
- **A structured playbook runtime does not automatically beat plain RAG.** On `EvolveKB`'s own docs (`2026-11-27`), chunk-level BM25 still outperforms summary-level KB indexing until chunk-body retrieval ([#20](https://github.com/2sao7sao/EvolveKB/issues/20)) and sufficiency gating land.
- **Formal theorems prove only the model they state.** `Lean-4-Agent-Eval`'s 11 Lean theorems verify mandatory verdict combinators—not Python parsers, slide aesthetics, or live agent execution.
- **None of these prototypes is production-hardened:** no authentication, multi-tenant isolation, encrypted storage, or longitudinal human study.

---

<a id="working-rules"></a>

## Working Rules & Visual Identity

| Rule | Practice across every repository |
| --- | --- |
| **Reproduce before claiming** | Every reported count names the command, date, and commit that produced it—or states explicitly that an expensive model run was not re-executed. |
| **Separate evidence layers** | Deterministic unit tests, live-model trials, formal theorems, and human acceptance are reported apart, never collapsed into one composite score. |
| **State where the proof stops** | Every README, release note, and evaluation report documents what its evidence does *not* cover. |

The mint-scarf penguin (**Tongtong / 童童**) across these banners and cards comes from a unified personal design system (`7sao-design`, private) that pairs this dark-ink developer palette with warm picture-book interfaces and automated browser/audio acceptance for companion apps.

- **Documentation sites:** [EvolveMemory](https://2sao7sao.github.io/EvolveMemory/) · [EvolveKB](https://2sao7sao.github.io/EvolveKB/) · [Lean-4-Agent-Eval](https://2sao7sao.github.io/Lean-4-Agent-Eval/)
- **Contact:** Open an issue in the repository matching the topic; issues are the only channel I answer in.

<p align="center">
  <img src="assets/profile-strip.png" alt="Confirmed Tongtong character poses across the 7SAO design system" width="92%" />
</p>
