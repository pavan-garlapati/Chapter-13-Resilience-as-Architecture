# Resilience as Architecture
## Durable Execution and the Replay Mechanism in Agentic Systems

> **Chapter 13 — Design of Agentic Systems with Case Studies**
> INFO 7375: Prompt Engineering for Generative AI

---

## Architectural Claim

Reliability is a workflow-layer property, not a model-layer property. Durable execution — separating deterministic orchestration logic from non-deterministic activities and persisting every activity result to a durable event history before returning it to the orchestration layer — is the engineering primitive that transforms experimental agents into production-grade systems.

A better model cannot prevent the failure this chapter demonstrates. Only the architecture can.

---

## The Failure This Chapter Proves

On March 14th, Haruto Nakamura submitted a $47,000 brokerage transfer. The transfer agent crashed mid-execution. The retry logic restarted from step one. The custodial bank received two hold instructions and froze $94,000 — nearly his entire liquid position — against a single $47,000 transfer. A margin call fired. An automated liquidation followed. Every system in the chain behaved correctly. The architecture produced the failure.

This is not a hypothetical. This is the guaranteed output of stateless retry applied to a non-idempotent workflow. The notebook demonstrates it in live code.

---

## Key Concepts

**Durable execution** — an architectural pattern that separates deterministic orchestration logic from non-deterministic activities, persisting every activity result to a durable event history before returning it to the orchestration layer. If the process crashes and restarts, the replay mechanism reconstructs state from the log without re-executing completed steps.

**Event history** — a sequential, append-only log of every external result the agent has received, written by the execution system before the result is handed to the orchestration layer. The log is always ahead of the agent's knowledge, never behind it.

**Replay mechanism** — the process by which a restarted workflow reconstructs its prior state by walking the same decision path with recorded results from the event history, resuming from exactly the point where the log ran out. No completed activity is re-executed.

**Idempotency** — a property of an operation that produces the same result whether executed once or ten times. Reading a balance is idempotent. Placing a bank hold is not — each call issues a new hold regardless of prior calls.

---

## The Three Risk Categories

**Sequencing risk** — a non-idempotent operation re-runs because the architecture has no record of the first execution. The bank hold in the Haruto scenario is sequencing risk.

**Side-effect risk** — duplication of an operation propagates into downstream systems that treat the duplicate as a new, independent instruction. The second hold triggering an automated margin liquidation is side-effect risk.

**Non-determinism risk** — orchestration logic reads a runtime-variable value (clock, live rate, flag) and makes a different decision on restart. Two runs of the same code produce structurally different outcomes even if no external API was called twice.

---

## Repository Structure

```
Chapter-13-Resilience-as-Architecture/
│
├── chapter/
│   └── Chapter 13 Durable Execution in Agentic Systems.pdf   # Publication-ready chapter prose
│
├── notebook/
│   └── ch13_resilience_as_architecture.ipynb                  # Companion demo notebook
│
└── figures/
    ├── figure_1_stateless_retry_dual_timeline.png             # Crash and duplication — two execution timelines
    ├── figure_2_event_history_write_sequence.png              # Write sequence — why step order is the guarantee
    ├── figure_3_stateless_vs_durable_replay.png               # Side-by-side replay comparison
    ├── figure_4_framework_comparison_stack.png                # Where the durability guarantee lives per framework
    └── figure_5_idempotency_profile_crash_position.png        # Six-step idempotency profile and crash-position consequence
```

---

## Figures

**Figure 1 — Stateless Retry: How a Single Crash Produces Duplicate Real-World Effects**
![Figure 1](figures/figure_1_stateless_retry_dual_timeline.png)
Two execution timelines showing how stateless retry, given a crash at step 4, re-executes non-idempotent steps 2 and 3 — producing two bank holds and $94,000 frozen against a single $47,000 transfer.

---

**Figure 2 — Event History Write Sequence: Why Step Order Is the Guarantee**
![Figure 2](figures/figure_2_event_history_write_sequence.png)
The three-step write sequence — activity executes, infrastructure writes result to log, result delivered to orchestration layer — showing why the write must precede the delivery and what happens when the order is reversed.

---

**Figure 3 — Stateless Retry vs. Durable Replay: Same Crash, Divergent Real-World Effects**
![Figure 3](figures/figure_3_stateless_vs_durable_replay.png)
Side-by-side comparison of both architectures given an identical crash at step 4. Stateless retry re-executes all steps; durable replay returns recorded results for steps 1–3 and executes step 4 for the first time.

---

**Figure 4 — Framework Comparison: Where the Durability Guarantee Lives in the System Stack**
![Figure 4](figures/figure_4_framework_comparison_stack.png)
Temporal, LangGraph, and DBOS compared as architectural stacks, showing where each framework places the durability guarantee and what the developer must configure for it to hold.

---

**Figure 5 — Six-Step Haruto Transfer: Idempotency Profile and Crash-Position Consequence**
![Figure 5](figures/figure_5_idempotency_profile_crash_position.png)
The Haruto workflow annotated with idempotency classification per step and a crash-position consequence axis showing how harm severity escalates with crash timing under stateless retry.

---

## Notebook Overview

The companion notebook implements the Haruto transfer workflow across two architectures — stateless retry and durable execution with replay — using the same orchestration logic, the same crash injection, and the same external system simulators. The only structural difference between the two is the event history.

### What the Notebook Demonstrates

| Cell | Purpose |
|---|---|
| Cell 1–2 | Dependencies and imports |
| Cell 3 | External systems setup — bank holds and settlement notifications (both append-only, non-idempotent) |
| Cell 4 | Activity definitions — six workflow steps with idempotency documented per step |
| Cell 5 | CrashAt class and effects observer |
| Cell 6 | Architecture A — stateless retry implementation |
| Cell 7 | **Run Architecture A** — crash at step 4, observe $94,000 frozen |
| Cell 8 | **Mandatory Human Decision Node** — idempotency audit checklist |
| Cell 9 | Architecture B — durable execution with EventHistory and execute_or_replay() |
| Cell 10 | **Run Architecture B** — same crash, observe $47,000 frozen |
| Cell 11 | Side-by-side comparison table |
| Cell 12 | **Vary the crash step** — observe Architecture B's output invariance |
| Cell 13 | **Exercise: Checkpoint Ablation** — break the guarantee deliberately |

### What to Look For

**Cell 7 — Architecture A output:**
- `bank_holds` table: 2 rows — same transfer, two hold instructions
- `total_frozen`: $94,000.00
- Both rows have different `run_number` values — proof the second execution re-called the bank

**Cell 10 — Architecture B output:**
- `bank_holds` table: 1 row
- `total_frozen`: $47,000.00
- The replay log shows steps 1–3 marked as replayed — the bank API was never called a second time

**Cell 12 — Crash step variation:**
- Architecture A: harm profile changes with crash timing — later crash, more duplicates
- Architecture B: output is identical regardless of crash step — one bank hold, $47,000, every time
- This invariance is the architectural guarantee made visible

**Cell 13 — Checkpoint ablation:**
- After commenting out the two write lines: Architecture B output matches Architecture A exactly
- Restore the lines: Architecture B output returns to one row, $47,000
- The guarantee lives in those two lines and nowhere else

---

## Setup

### Requirements

```bash
pip install rich
```

No other dependencies. No API keys. No external services. Runs entirely in-memory.

### Running the Notebook

```bash
git clone https://github.com/pavan-garlapati/Chapter-13-Resilience-as-Architecture.git
cd Chapter-13-Resilience-as-Architecture/notebook
jupyter notebook ch13_resilience_as_architecture.ipynb
```

Run cells sequentially. Do not skip Cell 8 — it is the Mandatory Human Decision Node and must be completed before proceeding to Architecture B.

---

## The Triggerable Failure

The chapter's central claim — that the entire correctness guarantee of Architecture B rests on two lines of code — is demonstrated in **Cell 13**.

### How to Trigger It

1. Open Cell 9 in the notebook
2. Find the `EventHistory.record()` method
3. Comment out exactly these two lines:
```python
# self.db.execute(
#     "INSERT OR REPLACE INTO event_log (step_name, result_json, timestamp) VALUES (?, ?, ?)",
#     (step_name, json.dumps(result), ts)
# )
# self.db.commit()
```
4. Run `reset_all()` to clear all external systems
5. Create a fresh `EventHistory` and run `run_durable_workflow()` with `crash=CrashAt(step=4)`
6. Run it again without a crash
7. Call `show_effects()`

### Expected Observation

Architecture B degrades to Architecture A. The bank holds table will contain two rows. The total frozen will read $94,000.00. The architectural guarantee existed only in those two lines. Comment them out and the guarantee disappears — not degrades, disappears.

Restore the two lines. Run again. One row. $47,000. The guarantee returns.

---

## The Mandatory Human Decision Node

**Cell 8** is the Human Decision Node. Before proceeding to Architecture B, the reader must audit their own workflow against four idempotency questions:

1. Does any step call an external API that appends state?
2. Does any step dispatch notifications, webhooks, or emails?
3. Does any step write to a financial or legal record?
4. Does any step trigger an automated downstream process?

A YES to any of the above means stateless retry is architecturally unsafe for that workflow. The decision must be documented in the cell before proceeding.

---

## Architecture Decision

### Why a Lightweight Mock Instead of the Temporal SDK

The Temporal Python SDK is the production-grade implementation of durable execution. It was considered and rejected for this demo. Temporal hides the event history inside the framework — the guarantee is enforced but the mechanism is invisible to the reader. The pedagogical goal of this chapter is to make the mechanism inspectable: to show that the guarantee lives in a specific write operation, and that removing that write removes the guarantee.

The lightweight mock using SQLite makes `EventHistory.record()` visible, `execute_or_replay()` explicit, and the checkpoint ablation exercise possible. The notebook references Temporal throughout as the production equivalent. The mock is the teaching instrument. Temporal is the production destination.

---

## Bloom's Taxonomy Coverage

| Outcome | Bloom's Level | Cell(s) |
|---|---|---|
| Distinguish deterministic orchestration from non-deterministic activities | Remember/Understand | Cell 6, Cell 7 |
| Explain how replay enforces correctness via event history | Understand | Cell 9, Cell 10 |
| Audit a workflow for sequencing, side-effect, and non-determinism risk | Analyze | Cell 8 |
| Construct a durable execution architecture with explicit failure recovery paths | Apply | Cell 9, Cell 12 |
| Defend durable execution to a stakeholder favoring operational mitigation | Evaluate | Cell 13 |

---

## The Book's Master Argument

**Architecture is the leverage point, not the model.**

This chapter is a specific instance of that claim: reliability is not a property you ask the model to provide. It is a property you build into the workflow layer. The Haruto failure cannot be prevented by a better model, a more careful prompt, or a faster operations team. It can only be prevented by an architecture that makes the question "has this step already run?" answerable before any external system is contacted — and answers it from a durable log, not from process memory that no longer exists.

---

## Why This Chapter

This chapter was selected because it solves a problem I am actively building against. I am currently developing the **Synthetic QA Engineer** — a four-stage agentic pipeline where an LLM generates adversarial test cases, AST validation checks syntax, a relevance filter scores domain fit, and a self-refinement loop critiques categorical diversity. Every stage involves a non-deterministic operation that can fail mid-execution — an API timeout, a sandbox crash, a rate limit. During development I have already observed what happens when a stage fails silently and the pipeline returns results that look complete but were never filtered. That is not a model failure. That is exactly the architectural failure this chapter formalizes.

Writing this chapter gave me the theoretical framework to understand why the Synthetic QA pipeline needs stage boundaries, what correct checkpoint placement looks like, and what goes wrong when replay re-executes a non-deterministic LLM call and gets a different result than the first run. The chapter teaches the principle. The project is where that principle gets tested in production.

---

## Tools Used

| Tool | Role |
|---|---|
| **Bookie the Bookmaker** | Prose generation — all six sections across six sequential prompts |
| **Eddy the Editor** | Five full audit rounds — 20 findings, 9 targeted fixes applied |
| **Figure Architect** | Figure zone detection and prompt generation |
| **Courses** | Bloom's Taxonomy learning outcomes and Show-and-Tell lesson sequence |
| **Eddy the Storyboarder** | Video storyboard |

---

## Course

INFO 7375: Prompt Engineering for Generative AI
Chapter 13 — Design of Agentic Systems with Case Studies