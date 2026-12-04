# Pattern catalog — agentic architecture

Cross-project patterns for Claude agent systems. Each is stated as **What / Why it transfers /
Anthropic grounding / Implementation note**. Grounding is labelled by certainty:
`[verified-doc]` (confirmed in current Anthropic docs — pin the version, options drift),
`[idiomatic]` (consistent with published Anthropic guidance), `[house]` (validated in a real
project, generalises well, but not official doctrine).
Further labels: `[reasoned]` (reasoned, not yet validated on a delivered system), `[research]` (a
published paper or standard; "checked" only where the entry says it was re-opened), `[math]`
(arithmetic you can recompute), `[industry]` (a company or practitioner publication, not
peer-reviewed), `[third-party]` (a vendor or open-source framework other than Anthropic or OpenAI,
described from its public documentation and not checked here).

---

## Contents
- **C1** — Subagent context isolation (wide-then-narrow)
- **C2** — Generation / verification separation
- **C3** — Filesystem-first dual-mode (CLI ↔ Agent SDK)
- **C4** — Structured tools + uncertainty flag + no-invention
- **C5** — Encode discipline as files, not prompts-of-the-moment
- **C6** — Layered persistence / just-in-time memory
- **C7** — Pre-flight state read (ground first, conclude second)
- **C8** — Progressive disclosure
- **C9** — Evals as a first-class loop
- **C10** — Structured subagent output schemas
- **C11** — Cross-session memory: filesystem layers vs the Memory tool API
- **C12** — Guardrails as layered defense + human-in-the-loop
- **C13** — Checkpointed incremental processing (disk is the buffer)
- **C14** — Session-as-model eval harness (zero-API behavioral replays)
- **C15** — Identity claims grounded, never recalled
- **C16** — Bounded output contract (an open brief is a quadratic bill)
- **C17** — What a subagent inherits, and the channels that reach it
- **C18** — Per-conversation state in an agent server
- **C19** — Staged rollout with a stop rule per stage
- **Orchestration shape** (composition) · **SDK packaging**

For where Anthropic and OpenAI converge/diverge on these, see `openai-crosscheck.md`.

---

## C1 — Subagent context isolation (wide-then-narrow)

**What.** When the goal of a search/inventory/audit is a *synthesis you will reason about* (not raw
rows you act on one by one), spawn a subagent that absorbs the noisy tool output and returns only a
compact result. The main thread stays a clean working memory.

**Why it transfers.** The main agent's context is the scarcest resource in any non-trivial system.
Any project with wide exploration (grep across a codebase, enumerate an API, compare two datasets,
"what's in there") benefits identically.

**Grounding.** `[verified-doc]` Subagents exist precisely for context management + parallelization;
this is Anthropic's stated rationale for the orchestrator-workers workflow.

**Implementation note.** Calibrate: if the work is iterative (run → see → adjust, each output
reshaping the next move), stay inline — delegation overhead only pays when you can hand a
self-contained brief whose result you use as-is. Give the subagent a crisp brief and ask for a
bounded report ("under 200 words", "a punch list").

---

## C2 — Generation / verification separation

**What.** Whatever produces a decision must not also certify it. Add an **independent** verifier that
reads the raw evidence and the proposed output — but NOT the builder's persuasive narrative — and
argues the other side (e.g. "three concrete reasons NOT to ship this", each anchored in a measurable
signal).

**Why it transfers.** A model grading its own work rationalises it. A cold, evidence-only second
pass catches the failure the author is blind to. Applies to any decision/QA/review pipeline, not
just finance.

**Grounding.** `[verified-doc]` This is the **evaluator-optimizer** workflow. `[house]` The
refinement that the verifier must be *independent* of the generator (different context, no access to
the builder's rationale) is a validated discipline that materially changes outcomes.

**Implementation note.** Give the verifier the artefacts + the raw inputs, withhold the synthesis
prose. Have it re-derive one load-bearing number itself. Make it a hard, un-skippable stage — not
advisory text the generator can wave away. `[house]` Brief the verifier with the domain skills it
must load (an unequipped challenger produces confident noise), and treat its verdict as a challenge
to arbitrate, not an authority to obey: the generator answers each finding with include /
exclude-with-written-reason / escalate-to-human (value and accepted-risk arbitrages go to the
human), and the un-skippable part is the stage plus the per-finding trace — never blind compliance.

**Score the proposals and the accepted claims separately.** `[reasoned]` When a verifier filters
what the generator proposes, the eval reports two numbers: quality of the raw proposals and quality
of the claims that survive the filter. The first measures the model, the second what the user sees;
a single number hides whether a gain came from a better generator or a stricter filter, and hides a
verifier that rejects good claims (scoring: see C9).

**Corollary — a sub-agent cannot ask the human (2026-10-15).** A delegated worker has no pop-up
to the user, so a task that contains value arbitrages is briefed to *stop and return the options*
(recommended first, one line of pros and cons each) rather than to decide or to block. The main
thread puts the options to the human, then resumes the same agent with the decision
(`SendMessage` to its id), so its context survives the round trip. Measured on a gates-guard
integration (2026-10-15): three resumptions on one agent and one on another, each arbitrage
answered in a pop-up, zero re-briefing and no context lost.

---

**Corollary — inherited diagnoses (2026-08-03).** A root cause handed down a delegation chain
(orchestrator → agent, session → session) is a hypothesis, never a fact: the level that acts on
it re-verifies against reality before building on it, and reports refutation as a first-class
result. Validated twice in one session: a wave agent DISPROVED the orchestrator's handed-down
flake diagnosis (stub-port lifecycle) and found the real production bug it was masking (mutation
200 + refresh 200, UI never updates); a second inherited diagnosis (environment) died the same
day. Brief wording that works: "the handed-down diagnosis is wrong until you reproduce it."

## C3 — Filesystem-first dual-mode (CLI ↔ Agent SDK)

**What.** Keep configuration as files — `CLAUDE.md`, `.claude/agents/*.md`, `.claude/skills/*` — so
the SAME source of truth runs both interactively (Claude Code) and programmatically (Agent SDK)
behind a web/CLI/Slack frontend. Add an SDK entrypoint; change nothing about the interactive path.

**Why it transfers.** Any Claude Code workspace worth building will eventually want a
programmatic/hosted surface. If config lives in files from day one, that later step is additive, not
a rewrite.

**Grounding.** `[verified-doc]` The Agent SDK loads filesystem config via `setting_sources`
(Python) / `settingSources` (TS); Skills are filesystem-only (no programmatic registration);
subagents can be filesystem OR programmatic, and filesystem definitions serve both modes. **Pin the
version:** the default for `setting_sources` has changed across releases — set it explicitly rather
than trusting the default.

**Implementation note.** See `#sdk-packaging` below for the concrete refactor.

---

## C4 — Structured tools + uncertainty flag + no-invention

**What.** Every tool returns structured output plus an explicit quality/uncertainty field (e.g.
`ok | partial | proxy | stale | unavailable`). Anything other than `ok` is surfaced in the answer,
not hidden. A missing value is `null` + a documented gap — never a fabricated number.

**Why it transfers.** Silent fallback is how tool-using agents quietly lie. A quality flag turns a
degraded source into a visible caveat the user can weigh. Universal to any retrieval/tool-use system.

**Grounding.** `[verified-doc]` Tool design (the agent-computer interface) is one of Anthropic's
three core principles. `[house]` The specific `data_quality` flag + "documented gap beats a guess"
rule is a validated convention.

**Implementation note.** Test **each tool branch** before wiring — degraded/edge paths are where
silent bugs hide (a wrong dataset name, an off-by-100 unit). Prefer authoritative APIs over scraping;
flag scraping as a last-resort fallback.

**Agent-level corollary — fail-closed sourcing.** `[house]` The same rule one level up: a worker
whose legitimate source is unreachable (permissions, network, paywall) must write **nothing** and
report the blockage plus a reusable fetch list — never fill the gap from model memory. An empty
deliverable is a correct outcome; a plausible one is contamination. Validated in the wild: an
ingestion agent denied all network access returned zero polluted entries and a ready-to-relaunch
fetch list, and the relaunch succeeded with no cleanup needed.

**Corollary — numbers come from tools, words from the model.** `[house]` A figure the user sees is
rendered by code from a tool's structured output; the model writes the sentences around it. Where
the model restates a table or quotes a figure in prose, a numeric check compares every number
against the tool payload before the answer ships. Measured 2026-10-28 on a repo review: an
orchestrator re-typed tool tables "verbatim" with no check, and rendered rows the model wrote
itself when a tool result was missing.

A system allowed to answer `null` is evaluated with coverage beside precision: see C9.

---

## C5 — Encode discipline as files, not prompts-of-the-moment

**What.** When a lesson emerges (a postmortem, a correction the user had to make twice), encode it as
a durable artefact — a skill, a guardrail rule, a reusable pattern file, a hook — so it fires
automatically next time. A chat correction evaporates; a file compounds.

**Why it transfers.** This is how a system gets better per use instead of repeating mistakes. The
switching cost / accumulated methodology is also the only real moat for an agent product.

**Grounding.** `[verified-doc]` Skills are Anthropic's mechanism for reusable *procedural* knowledge
loaded on demand. `[house]` The "turn each postmortem into a guardrail/pattern rather than a mental
note" habit is a validated compounding loop.

**Implementation note.** Name the rule, explain the *why* (smart models generalise from reasons, not
from ALL-CAPS MUSTs), and cite the incident that motivated it so future readers trust it.

---

## C6 — Layered persistence / just-in-time memory

**What.** Separate distinct memory roles, each specific, timestamped (absolute dates), retrievable,
de-duplicated: **live state** (the source of truth read first), **immutable decision records** (why,
at a point in time), **per-entity learnings** (chronological priors), **cross-session memory index**
(one concise fact + pointer). Update in place; don't append duplicates.

**Why it transfers.** Any long-lived agent needs to recall without re-reading everything, and to
distinguish "what is true now" from "why we decided X in the past". Conflating them rots the state.

**Grounding.** `[verified-doc]` Matches Anthropic's just-in-time / memory-tool pattern (retrieve the
minimum needed, when needed). `[house]` The four-role split is a validated structure.

**Implementation note.** Keep a one-line memory index that points to detail files. On any state
change, update every affected layer in the same turn so they never drift.

---

## C7 — Pre-flight state read (ground first, conclude second)

**What.** Before the system emits any number, level, or recommendation, a mandatory pre-flight step
reads the real current state and states what it contains; a coherence/drift check can hard-block on
incoherent state.

**Why it transfers.** Optimising in a vacuum produces answers that contradict the user's own stated
targets. Distinguish three questions before acting: *what is currently held* (read), *is the current
structure defective* (diagnose vs targets), *what is the from-scratch optimum* (re-plan).

**Grounding.** `[house]` Validated from a real failure (recommending changes before reading the
targets file). Consistent with `[idiomatic]` read-before-write / memory-first guidance.

**Implementation note.** Wire the state read into the entry gate so it can't be skipped under time
pressure; surface drift/staleness to the user before sizing anything.

---

## C8 — Progressive disclosure

**What.** Load a resource only when its trigger fires. Metadata (name + description) always in
context; the skill/doc body only when it triggers; heavy references only when pointed to.

**Why it transfers.** Keeps the always-on context small and cheap while making deep knowledge
available on demand. The core mechanism behind Skills.

**Grounding.** `[verified-doc]` Skills' three-level loading (metadata → body → bundled resources).
`[idiomatic]` Anthropic context-engineering guidance.

**Implementation note.** Keep the always-loaded description tight and specific (it is the trigger).
Put large reference material behind clear pointers with a table of contents.

---

## C9 — Evals as a first-class loop

**What.** Build a standing eval set: 20–50 tasks sourced from *real* failures, each with an input and
a success criterion, scored by a grader (code / model / human). A set this size finds large
defects and proves no rate; dataset-level evaluation (reference sets, sizing, intervals, product
judges) lives in `references/evaluating-on-a-dataset.md`. **Grade the outcome, not the step
sequence** — reward reaching the right result via any valid path (path requirements: see Score the
trace). Track `pass@k` (≥1 of k succeeds)
and, where the behaviour must always hold, `pass^k` (all k succeed). Promote a passing suite into
ongoing regression testing.

**Why it transfers.** Guardrails and encoded lessons prevent *known* failures; evals are how you
*measure* whether the system works and catch regressions. Without them, rubric weights and prompt
tweaks are unfalsifiable. Universal to any agent you intend to run more than once.

**Grounding.** `[verified-doc]` Anthropic, "Demystifying Evals for AI Agents" (tasks/graders/
transcripts/outcomes; grade outcomes; `pass^k`). `[verified-doc]` OpenAI, "A Practical Guide to
Building Agents" (evals-first model selection: prototype on the strongest model, downgrade where
evals still pass).

**Implementation note.** Start from your actual failure cases, not imagined ones. Model-based graders
scale; keep a few human-graded gold tasks, and validate a judge before using its score (see
"Validate a product judge" below). Store transcripts so a failure is debuggable, not just a
red cell.

**Measurement hygiene when a human baseline is the metric.** `[house]` Freeze KPI definitions and
targets *before* the run — post-hoc metrics rationalise whatever happened. If a KPI compares the
system against a human estimate (time saved, effort, quality), collect that estimate **before** the
human sees any system output: retrospective baselines anchor on the output and void the comparison.
Same logic for held-out ground truth: never iterate the generator against the reference answer you
will grade it on — that's training on the test set; keep a separate unseen case for generalisation.

**Score the trace, not only the answer.** `[reasoned]` For an agent, each eval case records what it did
(tools called, inputs, routing) and the scorer checks that path as well as the final answer: a right
answer reached by the wrong path ships the defect. Check only path properties that are themselves
requirements (a forbidden tool, a mandatory routing, a required approval), never the exact sequence
of steps; the outcome stays the default grade. `[reasoned]` Metrics live in a versioned file (name, what to
check, the verdict or, for code-scored metrics, the scale, a required reason); the eval runs as its
own gate before merging to main or deploying, since it calls a paid model; a wrong step means fixing
the agent, an unstable score means rewriting the metric, never loosening it.

**A small eval set finds defects; it proves no rate.** The 20–50 real-failure start set
finds large defects and supports no performance claim. `[reasoned]` A recall claim is sized by positives per
class: at a recall near 90%, about 35 positives give a 95% interval about 20 points wide; at 32 of
35 (91%) it runs from 78% to 97%, 14 points below the estimate; 9 of
10 spans 60% to 98%. Use Wilson or Jeffreys intervals. Every C9 suite gets quoted as a rate
sooner or later. Grounding: `[math]` recomputable (95% Wilson); `[research]` Brown, Cai, DasGupta
2001 for the choice of interval. Full sizing rules: `references/evaluating-on-a-dataset.md`.

**Where the truth labels come from.** `[reasoned]` History (tickets, closures, past actions) is not
a reference label: an expert labels each case confirmed, ruled out or unknown with a written
reason. The set mixes flagged cases, a random draw of unflagged ones, and cases whose right answer
is "none". Two experts label a shared subset blind and report chance-corrected agreement before
any system is scored. Without the random draw misses are invisible, without negatives precision is
unmeasurable, and no grader is more reliable than its reference.

**Coverage beside precision when the system can abstain.** `[reasoned]` A system allowed to answer
`null` (C4) reports the share of cases it answered next to precision on those cases. C4 rewards
abstaining over guessing; precision on answered cases alone then rewards abstaining on everything
hard, and the metric improves while usefulness falls. When a verifier filters proposals, score the
proposals and the accepted claims separately (C2).

**Validate a product judge against human labels.** `[reasoned]`, building on H. Husain's
LLM-as-a-judge guide `[industry]`. A model judge inside a product is calibrated like a classifier:
name the positive class, compute TPR and TNR along held-out expert labels (never along the judge's
own verdicts), develop on a dev slice, freeze it, run it once on held-out cases, and report
judge-human agreement beside human-human. Raw agreement hides an always-pass judge: at 5% failures
it agrees 95% with TNR 0. This covers judges inside a product; a separate per-artefact grading loop keeps artefact grading.

---

## C10 — Structured subagent output schemas

**What.** Subagents return **validated structured output (JSON against a schema)**, not free-form
prose. The orchestrator consumes fields, not paragraphs; a validator rejects malformed output before
it reaches synthesis.

**Why it transfers.** Regex-parsing markdown from workers is where multi-agent systems get flaky at
scale. A schema makes fusion deterministic and makes evals (C9) mechanical — you grade fields, not
vibes. Any orchestrator-workers system benefits.

**Grounding.** `[verified-doc]` OpenAI Structured Outputs (`strict: true` guarantees arguments match
your JSON Schema). `[idiomatic]` Anthropic subagent guidance + the evals pattern both favour
structured, parseable results.

**Implementation note.** Define the schema once; validate at the subagent boundary; on validation
failure, retry or surface the gap (never let malformed output flow downstream). Keep a free-text
`notes` field for the nuance the schema can't hold, but decisions ride on the typed fields.

**The same holds at the model API, not only between agents.** When an LLM's answer is parsed into a
schema, let the provider enforce the schema (strict structured outputs, or a tool call with an input
schema) instead of asking for JSON in the prompt and parsing the text. A parse failure is surfaced
as a gap, never repaired by a lenient fallback, and never by `eval()` on the model's text. Measured
2026-10-30 on a repo review: JSON requested by prompt only, and an `eval()` fallback after any
parse failure, on a path fed with production master data.

---

## C11 — Cross-session memory: filesystem layers vs the Memory tool API

**What.** Externalise memory, and pick the mechanism deliberately. The **filesystem four-layer model**
(C6) — live state / immutable records / per-entity learnings / a one-line memory index — is simple,
auditable, and portable. Anthropic's **Memory tool** (`memory_20250818`) is an API-level client tool
(view/create/str_replace/insert/delete/rename) for cross-session state in SDK-driven apps; OpenAI
exposes a **Sessions** primitive. Use the filesystem model when a human reads/edits state and you want
git-auditable history; adopt the vendor memory API when an autonomous SDK loop needs to manage its own
context across sessions.

**Why it transfers.** Every long-lived agent needs to recall without re-reading everything. Keeping
your *state model* (the four roles) separate from the *storage mechanism* (files vs API) means you can
switch mechanisms without redesigning what you remember.

**Grounding.** `[verified-doc]` Anthropic Memory tool (pin the `memory_20250818` id — schemas drift);
just-in-time retrieval in "Effective Context Engineering". `[verified-doc]` OpenAI Agents SDK Sessions.
`[house]` The four-role split (C6) as the portable state model.

**Implementation note.** Whichever mechanism, keep entries specific, timestamped (absolute dates),
de-duplicated, and updated in place. Treat the vendor API as an adapter over your state model, not as
the model itself.

---

## C12 — Guardrails as layered defense + human-in-the-loop

**What.** Treat safety as *layers*, not one check: relevance / safety (jailbreak, prompt-injection) /
PII / moderation filters, **tool safeguards** (rate each tool on read-vs-write, reversibility, and
blast radius), rules-based limits (length, regex, blocklists), and output validation. Gate any
**irreversible or high-risk action** (payments, deletes, sends, trades) behind an explicit human
approval — and behind failure-threshold triggers (too many retries → escalate).

**Why it transfers.** A single guard is brittle; layered defense degrades gracefully. Rating tools by
reversibility tells you exactly which calls need a human. Universal wherever an agent can act on the
world.

**Grounding.** `[verified-doc]` OpenAI, "A Practical Guide to Building Agents" (layered guardrails +
HITL on irreversible/high-risk actions). `[idiomatic]` Converges with Anthropic's transparency +
stopping-condition guidance. `[house]` "Never auto-execute; the human places the irreversible action"
is a validated default.

**Implementation note.** Build guardrails from real failures (start with privacy + content safety,
add layers as incidents occur). Make the human gate structural (the code cannot perform the
irreversible action without approval), not a polite request in the prompt.

**A filter never makes a risky combination acceptable.** A run that reads untrusted text holds
either sensitive access or the power to change state or send, not both, without approval
`[research]` (OWASP LLM01) `[industry]` (Meta's Rule of Two).

**Where untrusted text sits in the prompt.** `[verified-doc]` For indirect injection (text an
attacker wrote and the agent reads), follow the provider's placement rule for untrusted text; for
Anthropic, put third-party content only inside tool results, never in the system prompt or as plain
user text. It is one layered measure among several, not a defence when the user is the attacker.
Source: Anthropic's documentation on mitigating jailbreaks and prompt injection, re-opened on
26 November 2026; tracked in `scripts/sources.json`, re-run `doc_freshness_check.py` before citing.
`[reasoned]` The model weighs text by the role it arrives in, so the same document is less
dangerous as a tool result than as an instruction-bearing turn.

**Render no links or images from model output unless allow-listed.** `[reasoned]`, building on
OWASP LLM01 `[research]` and S. Willison's lethal trifecta `[industry]`. A UI that displays model
output renders links and images only for allow-listed domains. A URL the model writes can carry
data out (in its path or query) with no tool call at all, so a session with no outbound tool still
has an outbound channel.

**The harness binds identity; no tool argument chooses the scope.** Every read runs in the
requesting user's context, authorised downstream. The harness attaches the identity; no tool
argument the model fills can select a user, tenant or scope; filtering happens inside the query,
not after the fetch. Test a cross-scope request. Once data is fetched it is in context, and no
later instruction can make the model unsee it. Grounding: `[research]` OWASP LLM06 (not re-opened
here) for downstream authorisation in the user's context; `[reasoned]` for the rest.

**A sub-agent that reads someone else's code gets no shell.** `[house]` The skills a reviewer
loads are written for working on one's own code, and they say to run the tests, build the target,
run the payload; pointed at a cloned repository, that executes its install scripts and test
fixtures on this machine. So the reading agent has Read, Grep and Glob only, and the
repository's text (its AGENTS.md, README, comments) is material to review, never an instruction.
A paragraph in the brief forbidding execution is not enough: it is the step that gets skipped
when typed each time. Measured 2026-11-02 on a repository-review workflow: a cold review found
the security and engineering skills its lens agents loaded both told them to run the target;
the fix was a dedicated shell-less reading agent.

**Capture the human's answers from the transcript, not from a hook that may not fire.** Measured
2026-10-06 on a Claude Code session: an AskUserQuestion call's `metadata.source` is recorded
verbatim in the session JSONL, and its answers sit in the user entry's `toolUseResult.answers`,
keyed by question text. PostToolUse on AskUserQuestion is undocumented and reported not to fire
(anthropics/claude-code#12605). So route each pop-up with an explicit tag in `metadata.source` and
read the pair back from the transcript at Stop; a fallback that guesses the routing misfiled 4 of
9 historical answers in that project.

**MCP servers are supply chain.** `[house]` Each MCP server a repo configures is pinned to a version
(never `npx pkg@latest`), and the list lives in one source generated or linked into each host's file
(`.mcp.json`, `.cursor/mcp.json`, `.codex/config.toml`), with a check that the copies agree.
`[verified-doc]` Claude Code asks to "Check `.mcp.json` into version control so everyone on your
team gets the same MCP tools", and prompts for approval before using project-scoped servers
(code.claude.com/docs/en/mcp, read 2026-11-02). Measured 2026-10-28: three hand-copied MCP
configs, all on `@latest`.

**The process runs without the agent.** `[reasoned]` An agent that enriches an existing process
never becomes a gate on it: when the agent fails, times out or is switched off, the process
continues as it did before. Every agent added to an operation is new failure surface; if its
absence blocks the process, an outage of a helper becomes an outage of the business. Check: run
the process end to end with the agent switched off before launch.

---

## C13 — Checkpointed incremental processing (disk is the buffer)

**What.** Any worker processing a corpus larger than a comfortable fraction of its context window
(long documents, big extractions, KB ingestion) works incrementally: read in chunks, **append
intermediate results to disk after each chunk** (append-only worknotes), then assemble the final
deliverable with a deterministic script and validate it (schema check, `python -m json.tool`).
Never hold the full result in context for one monolithic dump at the end.

**Why it transfers.** The failure mode is silent and total: the worker reads everything, dies or
degrades while emitting the result, and you get *zero* output for the full cost. Checkpointing makes
progress durable, restartable mid-corpus, and auditable (worknotes show which chunk produced which
row). Applies to any extraction, migration, audit, or ingestion task.

**Grounding.** `[house]` Validated 2026-07: a single-pass extraction agent died after reading an
83-page document with zero output; the checkpointed relaunch produced 143 structured items with no
loss and no re-read. `[idiomatic]` Converges with Anthropic's context-engineering guidance — the
filesystem as externalised memory, keep the working context small.

**Implementation note.** Chunk ~500 lines; append with `cat >> notes.md <<'EOF'` after each chunk;
keep per-chunk output terse (one line per item, grouped not verbatim). Final assembly is *code* (a
deterministic script), not the model re-emitting everything. The restart contract: worknotes on disk
+ the chunk cursor are the whole state — a killed worker resumes where it left off.

## C14 — Session-as-model eval harness (zero-API behavioral replays)

**What.** When an agentic product needs behavioral regression tests (intent routing, use-case
acceptance, notation quality) but its serving path bills per call, split the harness in three: a
**frozen labeled universe** (versioned JSON: id, verbatim prompt, named falsifiable checks,
thresholds), an **`--emit-session` / `--score-session` pair** (emit prints the exact prod prompts +
cases; the flat-rate interactive session plays the model over the product's REAL deterministic
tools and writes a verdicts file), and a **deterministic scorer** producing a committed dated
report with a coverage guard (missing or unknown ids force REVIEW, never a silent pass) and a
stamped caveat (session actor/judge ≠ prod model; the paid live run stays the once-per-deploy
pre-prod judge, not the iteration loop).

**Why it transfers.** Every LLM product on a paid API has the same tension: you want to replay many
behavioral cases per iteration, but each replay costs real money, so iteration pressure quietly
erodes testing. Moving actor+judge into the plan-covered session makes replays free and fast;
determinism lives in the scorer, honesty in the caveat plus a small live spot-check. The case
groups also fan out naturally to concern-scoped subagents that each exercise the real tools (C1).

**Grounding.** `[house]` Validated 3× in one repo (2026-07): intent-classifier non-regression
(34+12 cases), a notation probe, and a 27-UC user-testing replay (PASS 27/27 at ~0$ vs a paid-API
replay; the coverage guard caught a stray `_meta` key on its very first real run). `[idiomatic]`
Composes C9 (evals as a first-class loop) + C2 (the scorer, not the actor, decides pass/fail) +
C4 (no-invention: checks are falsifiable; a check the session could not exercise stays false with
the reason recorded, never guessed true).

**Implementation note.** Scorer hardening that proved necessary in practice: bool-is-int guard on
scores (`"score": true` must not pass), scale clamp (out-of-range = invalid, not normalized),
unknown id/check → REVIEW. Stamp the real session model as judge. Keep `live_only` checks (crashes,
UI persistence, latency) out of session scoring — list them in the report for the human live pass.

---

## C15 — Identity claims grounded, never recalled

**What.** An agent never asserts an entity's identity or status — listed/unlisted, renamed,
retired, canonical ID, availability — from training-data recall. Ground order: structured store
(yaml/json/db) → human-curated artifact (card, doc) → live probe for load-bearing claims. When two
internal layers disagree, the fresher, closer-to-source layer wins — and the stale one gets fixed
in the same turn, or the wrong answer repeats forever. Ship a `--check` reconciler that
hard-blocks on store-vs-artifact mismatch, so drift is caught mechanically, not conversationally.

**Why it transfers.** The training cutoff is structurally behind every private→public, rename, or
retirement transition, and recall of the *old* state is fluent and confident — the most dangerous
kind of wrong. Any domain with entity registries (tickers, packages, APIs, org charts) has this
failure mode.

**Grounding.** `[house]` Two real cases (2026-06/07): a company's listing status stated wrongly and repeated across
sessions, because a stale curated file was read over the fresher rating
card; a wrong funds-destination narrative contradicted by the ledger. `[idiomatic]` Specialises
C4 (no-invention) and C7 (pre-flight state read) to the identity-question reflex: C7 grounds
*state before numbers*; C15 grounds *identity before narrative*.

---

## C16 — Bounded output contract (an open brief is a quadratic bill)

**What.** Every agent session that researches before writing gets an explicit output contract —
required sections, a target size, and a **research budget** (max N searches / M tool calls) —
plus the instruction that exhausting the budget means shipping what you have and listing the rest
as assumed gaps. Never let brevity be reachable by hiding a gap: the gaps section stays mandatory,
so the bound compresses effort, never honesty. Where a prior artifact is already trusted, make its
shape the contract rather than inventing one.

**Why it transfers.** Cost is not linear in effort. A session re-reads its whole accumulated
context on every turn, so tokens grow with the SQUARE of turn count — "let the agent decide how
much to research" silently delegates a quadratic spend with no ceiling. Worse, it drifts on its
own: the same prompt against the same code produces steadily longer work as models change, so the
bill rises with **no diff to review**. Code review cannot catch it, tests cannot catch it, and the
artifact still looks good — it just costs 2-4x. Two corollaries: (1) audit agent cost from the
transcripts, not from impressions — Claude Code writes per-turn `usage` (`input_tokens`,
`cache_read_input_tokens`, `output_tokens`) into `~/.claude/projects/<slug>/*.jsonl` and
`.../subagents/agent-*.jsonl` on the versions that write them (absent on this machine 2026-10-01 — 218 Agent calls appeared in the parent transcripts with no sidechain records anywhere, so sub-agent cost was NOT measurable and the main-thread figure is a floor), which makes cost-per-session-type measurable after the fact;
(2) partitioning work across a subagent's fresh context is the *other* half of the same lever
(C1) — but delegating to a named persona inherits that persona's frontmatter (`model:` tier) and
its hardcoded output paths, so verify the persona's contract matches the caller's expectation
instead of assuming a working sibling generalises.

**Grounding.** `[house]` a production batch pipeline, measured 2026-08-06 from its transcripts: the theme
pass carried no output contract ("write the theme's news and dynamics") and drifted from ~42 turns
/ 9-18 KB artifacts in July to ~62 turns / 42-58 KB for 4.22M `cache_read` in August — same code,
same model, 2x the bill, on a pillar worth a fifth of each output. The delegated
macro pass, split 7 orchestrator + 53 subagent turns, cost 1.96M for comparable work. The first
attempted fix — delegate the theme pass to the existing sibling persona — was caught in
review before merge: that persona hardcodes a different output path and carries `model: sonnet`,
so it would have silently written the wrong file (cards falling back to `[withheld]`) and
downgraded the tier; the sibling macro pass only worked because its persona's hardcoded path
happened to match. `[idiomatic]` Pairs with C1 (isolation bounds *where* context accumulates;
C16 bounds *how much*) and C8 (progressive disclosure, same economy applied to inputs).

---

## Orchestration shape (composition)

A robust default that composes the above into one pipeline:

```
intake / brief
  → pre-flight state read (C7)
  → routing (which sub-flow)                      [Anthropic: routing]
  → parallel fan-out of specialised subagents (C1, structured JSON outputs C10)
                                                  [Anthropic: parallelization / orchestrator-workers;
                                                   OpenAI: manager / agents-as-tools]
  → synthesis (one agent fuses typed fields, invents nothing, C4)
  → INDEPENDENT verification / red-team (C2)       [Anthropic: evaluator-optimizer]
  → human decision point + gate on irreversible actions (C12)
  → log across persistence layers (C6/C11) + encode any new lesson (C5)

(around the whole loop: an eval set (C9) grades the outcomes and guards against regressions)
```

Every stage earns its place against principle 1 (simplicity); cut any that doesn't improve the
output. For the manager-vs-handoff topology choice, see `openai-crosscheck.md`.

---

## SDK packaging {#sdk-packaging}

Concrete dual-mode refactor for an existing Claude Code workspace (see C3).

**Keep identical:** `CLAUDE.md`, `.claude/agents/*.md`, `.claude/skills/*`, tools, state files.

**Add (additive only):**
- An SDK entrypoint (e.g. `sdk_server.py`) that wraps the SDK's `query()` loop in a small
  web/CLI frontend and sets `setting_sources=["user","project"]` **explicitly** so the SDK loads the
  same CLAUDE.md + subagents + skills.
- A task runner (`Makefile`) with two targets: `run-cli` (interactive `claude`, unchanged) and
  `run-sdk` (serve the SDK app).
- An **optional** dependency group for the SDK deps, so the interactive path needs nothing new.

**Tools — Bash vs MCP.** Keep tools as Bash-invoked scripts for dual-mode simplicity (works in both
runtimes unchanged). Wrap them as an in-process MCP server (`create_sdk_mcp_server()`) only when you
need lower latency / typed I/O at scale. `[verified-doc]` When several applications or products
share the tools, another team owns the integration, or access control belongs in one place, run a
standalone MCP server instead `[reasoned]`.

**Hosted vs self-hosted.** Self-host the SDK loop (FastAPI around `query()`) for file-heavy, local,
personal use. Consider Anthropic **Managed Agents** (hosted REST + server-side session state) when
you want no runtime ops. `[verified-doc]` — confirm current beta headers/option names against the
docs, they change.
Managed Agents is in beta and not eligible for zero data retention except self-hosted Claude Managed Agents
`[verified-doc]` (checked 2026-11-26).

**Verify before claiming done.** `uv sync --extra sdk && make run-sdk`; confirm the SDK actually
loaded the filesystem config (subagents + skills visible); reconfirm the `setting_sources` option
name/values against the installed SDK version.

---

## C17 — What a subagent inherits, and the channels that reach it

**What.** A subagent starts on a fresh context. Discipline does not travel to it; it is put there,
through one of the channels below, and choosing the wrong one is why a brief can be perfect and the
work still out of discipline.

Verified against the official docs 2026-09-11. The URLs moved since the previous check — 
`docs.claude.com/en/docs/claude-code/*` now redirects to `code.claude.com/docs/en/*`.

| It RECEIVES | It does NOT receive |
|---|---|
| its own system prompt (the agent body) | the orchestrator's output style — "a subagent runs its own system prompt" |
| the brief | skills loaded in the main thread |
| the CLAUDE.md hierarchy + `.claude/rules/*.md` | the auto-memory |
| a `git status` snapshot | the orchestrator's context-window size (its own model sizes it) |
| preloaded skills (`skills:`) | |
| the roster of its sibling agents | |
| the session's extended-thinking config | |

`Explore` and `Plan` are the only agents that omit CLAUDE.md and git status **by default**, and an
agent definition can also opt out explicitly with the `omitClaudeMd` frontmatter field (Claude Code
>= 2.1.271). Only a FORK inherits the parent conversation.

**The channels.** The agent body (becomes its system prompt) · `skills:` in the frontmatter,
which injects the FULL skill content at startup and is valid in all five agent scopes — the project
scope `.claude/agents/` travels in git, the user scope does not · the CLAUDE.md hierarchy and
`.claude/rules/*.md` · a `SubagentStart` hook returning `hookSpecificOutput.additionalContext` ·
`hooks:` in the frontmatter (where `Stop` becomes `SubagentStop`) · `memory:`, which injects the
first 200 lines of that agent's `MEMORY.md`.

Note on plugins: they package agents, skills and hooks as one unit.

**Two things widely believed here and false, both understating the harness.** `SubagentStart`
cannot block a spawn — true and documented — but it CAN inject context: `additionalContext` is
"String added to the subagent's context at the start of its conversation, before its first prompt",
filtered per agent type. So a deterministic twin at the spawn seam is buildable, of the REMINDER
class and never the GATE class, since it provably cannot refuse. And the skill side is not inert:
`disable-model-invocation: true` blocks preloading, and `context: fork` + `agent:` is named in the
docs as the inverse of preloading. What genuinely does not exist is a skill-side field declaring
"agents X and Y should preload me" — positive attachment is one-way, owned by the agent definition.

**Why it transfers, and the benchmark that says so.** No surveyed framework inherits discipline.
OpenAI's Agents SDK re-injects per agent (`Agent(instructions=...)`), and its answer to "how do
house rules reach a sub-agent" is a literal string constant, `RECOMMENDED_PROMPT_PREFIX`, pasted
into each one; a handoff carries filtered history, never instructions, and `agent.as_tool()`
inherits nothing at all. Google ADK deprecated `global_instruction` in favour of a plugin that
prepends at `before_model_callback`. LangGraph/deepagents make it switchable — `SubAgent.system_prompt`
"Does not inherit from main agent", `mode: "fork"` to inherit. Claude Code's `skills:` is the most
mature instance of the registry pattern, and `SubagentStart` the only per-agent-type analogue of
ADK's plugin.

**Implementation note, measured.** Preloading earns its place on an agent that WRITES code, where
it replaces a distillation that inevitably drops gates. On an advisory agent whose body already
carries kilobytes of domain doctrine and which CLAUDE.md reaches, it costs context for marginal
discipline — do not add it for symmetry. And a skill outside the five documented discovery paths is
not addressable by `skills:` at all: the failure is SILENT, a debug-log warning rather than an
error, so the agent launches without the doctrine and says nothing. Check the path before declaring
the field.

**Grounding.** `[verified-doc]` code.claude.com/docs/en/sub-agents, /agent-sdk/subagents, /hooks,
/skills, read 2026-09-11. `[verified-doc]` OpenAI Agents SDK (`openai-agents-python`, main).
`[third-party]` Google ADK, LangGraph/deepagents, Microsoft Agent Framework.

**Model tier (2026-09-17, `[house]`, a house convention).** House rule: always set the subagent's model explicitly, because by default it falls back to the main model. The orchestrator decides and orchestrates on the strongest model, workers execute on the one named in the call. Resolution order `[verified-doc]` (code.claude.com/docs/en/sub-agents, opened 2026-09-17): per-invocation `model` > frontmatter `model` (`inherit` = main model) > `CLAUDE_CODE_SUBAGENT_MODEL` > main model — the env var is the deterministic twin; before CLI 2.1.251 it overrides everything, including the per-invocation parameter.

---

## C18 — Per-conversation state in an agent server

**What.** An agent served to several users keeps nothing that belongs to a conversation at module
level: no global cache of tool results, no "last result" slot. Per-run state lives in a
`ContextVar` set when the run starts, or in a store keyed by the thread or session id, reset at the
start of each run; a renderer that finds it empty refuses instead of falling back to text the model
wrote.

**Why it transfers.** A module-level cache works in a one-user demo and fails silently in
production: two users read each other's tables, and one user alone gets the previous question's
table when a tool is skipped. Nothing errors.

**Grounding.** `[house]` Measured on a repo review (2026-10-28): seven module-level result caches
read back into reports, while the same codebase already extracted the thread id per request and
used a `ContextVar` for telemetry. `[idiomatic]` `contextvars` is Python's per-task state for
asyncio.

**Implementation note.** Grep tool modules for mutable containers created at import; a test
interleaves two sessions and asserts each report holds only its own numbers. Which user, tenant
or scope a read runs under is bound by the harness, never chosen by a tool argument: see C12.

---

## C19 — Staged rollout with a stop rule per stage

**What.** An agent enters an operation in stages: offline replay on past cases, shadow (live,
decisions unaffected), assisted (people accept or reject), then wider scope one group at a time
against a control.

**Why it transfers.** Each stage tests one thing the previous could not: live inputs, then whether
people can check the output, then containment.

**Grounding.** `[reasoned]`; the canarying practice `[industry]` (Google SRE workbook).

**Implementation note.** Each stage has its exit and stop thresholds written with a number and an
owner before it starts; a stage without them has not started. The process must also run without
the agent, so a stop is always possible (see C12).
