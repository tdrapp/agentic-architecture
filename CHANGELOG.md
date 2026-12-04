# Changelog

All notable changes to this skill. Format follows [Keep a Changelog](https://keepachangelog.com);
this project uses date-based, human-readable entries.

## [0.7.0] — 2026-12-04

### Added (2026-12-01)
- `SKILL.md`, five sections new to the published skill: design-checklist step 11 (what the model
  adds to a stage, and which stage consumes its output); "When a defect shows up later"
  (map a defect to a named stage before patching); "Running agents in parallel" (disjoint writes);
  the summary-from-notes reviewer (attribution checked by a cold reader); "A long agent's work
  must live on disk".
- `references/patterns.md` C19, staged rollout with a stop rule per stage, with its index rows in
  `SKILL.md` and `README.md`.
- `references/evaluating-on-a-dataset.md`, dataset-level evaluation (reference sets, metrics,
  sizing, judges inside a product), with pointers from C9, `README.md` and `SKILL.md`.
- `references/patterns.md` additions: C2 (score proposals and accepted claims separately); C9 (a
  small eval set proves no rate, where truth labels come from, coverage beside precision, validate
  a product judge on human labels); C12 (a filter never makes a risky combination acceptable,
  untrusted text only in tool results, no links or images from model output unless allow-listed,
  the harness binds identity, the process runs without the agent); pointers from C4 and C18.
- `scripts/sources.json`: three tracked sources, Anthropic jailbreak and prompt-injection mitigation,
  Anthropic Managed Agents overview, OpenAI Agents SDK tracing. Hashes not pinned yet: run the
  default check first, since `--update` re-pins all nine existing sources, not just the three new
  ones.

### Changed (2026-12-01)
- Three Python scripts are executable and the lint errors that failed CI are fixed (ruff,
  no behaviour change).
- Legend in `references/patterns.md` and `README.md`: labels `[reasoned]`, `[research]`, `[math]`,
  `[industry]` and `[third-party]` added to the legend (five new labels; `[verified-doc]`,
  `[idiomatic]` and `[house]` were already there).
- `README.md`: "Patterns (C1–C19)", table rows C13 to C19. `agents/architecture-reviewer.md`:
  pattern range C1–C19.
- C9: path properties are checked only when they are themselves requirements; the outcome stays
  the default grade.
- C17: title and text no longer state a channel count; plugins move to a note under the list.
- SDK packaging: Managed Agents beta and zero data retention sentence; in-process versus
  standalone MCP server reasons merged.
- `references/openai-crosscheck.md`: default traces capture inputs and outputs; the graph
  framework row gains the pause-and-resume exception.

### Added (2026-11)
- `references/patterns.md` C12 — a sub-agent that reads someone else's code gets no shell.
  Measured on a repository-review workflow, 2026-11-02.
- `references/patterns.md` C18 — per-conversation state in an agent server: no module-level result
  cache; a ContextVar or a store keyed by thread id, reset per run. Measured on a repo review
  2026-10-28 (seven module-level caches). Catalog row in `SKILL.md`.
- `references/patterns.md` C4 corollary (numbers come from tools, words from the model), C10
  (let the provider enforce the schema; never `eval()` a parse failure), C12 (MCP servers pinned,
  one config source with a parity check). All from the same repo review, approved 2026-11-02.
- `references/patterns.md` C9 — score the trace, not only the answer; metrics in a versioned file;
  the eval as its own gate before main or deploy.
- `references/patterns.md`, evaluator-optimizer corollary — a sub-agent cannot ask the human:
  brief a task with value arbitrages to stop and return options, put them to the human from the
  main thread, resume the same agent with the decision (`SendMessage`) so its context survives.
  Measured 2026-10-15 on a gates-guard integration: four resumptions, no re-briefing.
- `references/patterns.md` C12 — capture a human's pop-up answers from the session transcript,
  routed by an explicit `metadata.source` tag, rather than from a PostToolUse hook on
  AskUserQuestion that is undocumented and reported not to fire.

### Known issues
- The C17 channel list is not yet re-verified: the channel count was removed on 2026-12-01, and
  several entries may be overstated. Plugins are a packaging unit, not a channel, and packaging
  removes the frontmatter `hooks:` channel for plugin agents. Correction pending a dedicated pass.

## [0.6.0] — 2026-09-15
Subagent inheritance as a mechanism layer, plus three rules from a measured multi-agent project.

### Added
- **C17 — What a subagent inherits, and the channels that reach it**: the mechanism layer under the
  distill-load-verify doctrine — what a spawned agent does and does not receive, and by which route.
- **Three rules from a measured multi-agent project (2026-09-08)**: a delegation is synchronous by
  construction and the harness is the lock; one owner per file when two agents share a worktree; a
  research study finds the path, not the values (two fabricated citations were caught).

### Changed
- `references/patterns.md` — the CLAUDE.md inheritance sentence now names the `omitClaudeMd`
  frontmatter field (Claude Code >= 2.1.271), which the previous wording denied existed.
- `SKILL.md` — the three rules above were published in French in an otherwise English skill;
  translated.

### Known issues
- `evals/tasks.json` has no task covering C17, although C9 makes evals a first-class loop.

## [0.5.1] — 2026-08-24
Reception side of the verification split, from a measured production review round.

### Changed
- **C2 — Generation / verification separation**: implementation note extended with the reception
  protocol — brief the verifier with the domain skills it must load, and treat its verdict as a
  challenge to arbitrate, not an authority to obey: per finding, include / exclude-with-written-
  reason / escalate-to-human, with the trace being the un-skippable part. Grounded 2026-08-23
  on a production review round: a fact-check whose numbers were all confirmed still had five interpretation
  points rejected by the main thread, and two DO-NOT-MERGE verdicts were re-verified before
  inclusion — neither blind compliance nor silent dropping would have produced the right outcome.

## [0.5.0] — 2026-08-06
Cost doctrine, from a measured 2x drift in a production batch pipeline.

### Added
- **C16 — Bounded output contract (an open brief is a quadratic bill)**: required sections,
  target size and an explicit research budget for any research-then-write session, with the gaps
  section kept mandatory so the bound compresses effort and never honesty. Grounded in a
  production batch pipeline's transcripts: an unspecified theme pass drifted ~42 → ~62 turns and 9-18 KB → 42-58 KB
  artifacts between July and August with no code change, doubling `cache_read` to 4.22M. Carries
  the two corollaries the same incident produced — audit agent cost from the per-turn `usage`
  blocks in `~/.claude/projects/**/*.jsonl`, and verify a persona's frontmatter (`model:` tier)
  and hardcoded output paths before delegating to it rather than assuming a working sibling
  generalises.

## [0.4.0] — 2026-07-25
Field-validated patterns from a production document-intelligence PoC (anonymised).

### Added
- **C13 — Checkpointed incremental processing (disk is the buffer)**: chunked reads + append-only
  worknotes + deterministic final assembly for any corpus larger than a comfortable context
  fraction. Grounded in a real zero-output crash → lossless checkpointed relaunch.

### Changed
- **C4**: agent-level corollary **fail-closed sourcing** — a worker whose legitimate source is
  unreachable writes nothing and reports the blockage + a reusable fetch list, never fills from
  model memory.
- **C9**: **measurement hygiene** — freeze KPIs before the run; collect human baselines before the
  human sees any system output; never iterate the generator against the held-out reference.
- Design checklist step 2: single-thread first, split into specialised workers only on a
  **measured** signal (second domain activated, KB outgrows context, quality below target,
  overlapping tool families) — never in anticipation.

## [0.3.1] — 2026-07-01
### Changed
- `doc_freshness_check.py`: alert only on **claim loss** (actionable). `PAGE-CHANGED` is now
  informational — dynamic doc pages (SPA/PDF) churn their byte hash without the guidance changing.
  The summary reports `claim_missing` and `page_changed` separately; the weekly CI opens an issue
  only on claim loss.
- Pinned all tracked source hashes (`scripts/sources.json`).

## [0.3.0] — 2026-07-01
Proof over prose: runnable artifacts + a self-maintaining check.

### Added
- `examples/minimal_agent/run.py` — zero-dep runnable reference of the orchestration shape
  (orchestrator → workers → independent verifier), with tests.
- `evals/run_evals.py` + `evals/tasks.json` — a real, runnable eval loop (pluggable responder,
  keyword grader, `pass^k`), with tests. Practices pattern C9 instead of only describing it.
- `.github/workflows/doc-freshness.yml` — weekly self-challenge; opens an issue on doc drift
  (no auto-commit — avoids hiding drift / padding the graph).

### Changed
- README tightened (keyword-dense, scannable); softened the usage claim to "extracted from a real
  multi-subagent project — used, not theoretical".
- SKILL.md points to the runnable example + eval loop.

## [0.2.0] — 2026-07-01
Cross-vendor grounding, tooling, and packaging.

### Added
- `references/openai-crosscheck.md` — Anthropic↔OpenAI convergence/divergence (handoffs, guardrail
  taxonomy, tool-overload heuristic, evals-first), so durable practices are separated from
  vendor-idiomatic ones.
- Frontier patterns **C9–C12** in `references/patterns.md`: evals-as-a-loop, structured subagent
  output schemas, cross-session memory (filesystem vs Memory tool API), layered guardrails + HITL.
- `scripts/doc_freshness_check.py` + `scripts/sources.json` — zero-dependency tool that checks whether
  the primary docs still support the skill's tracked claims (auto-challenge on doc drift).
- `tests/` — no-network unit tests for the tool; `.github/workflows/ci.yml` (ruff + pytest).
- `agents/architecture-reviewer.md` — optional independent design-review subagent (dogfoods C2).
- `references/authoring-and-packaging.md`, `examples/reference-agent-design.md`, `evals/`.
- Repo meta: `README`, `LICENSE` (MIT), `DISCLAIMER`, `CONTRIBUTING`, this changelog.

### Changed
- `SKILL.md` — added the OpenAI cross-check anchor, the C9–C12 catalog rows, a Tools section, a
  reviewer-subagent pointer, and a sharpened "what this is NOT" scope.

## [0.1.0] — earlier
- Initial skill: *Building Effective Agents* taxonomy, design checklist, pattern catalog C1–C8 with
  `[verified-doc]/[idiomatic]/[house]` certainty labels, SDK dual-mode packaging.
