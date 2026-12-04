---
name: agentic-architecture
description: "Best practices for DESIGNING and STRUCTURING Claude agent systems — anchored on Anthropic's 'Building Effective Agents' taxonomy (workflows vs agents; augmented LLM; routing, parallelization, orchestrator-workers, evaluator-optimizer) and Claude Code / Agent SDK guidance, extended with validated cross-project patterns. Use this whenever architecting a multi-agent or subagent system, deciding workflow-vs-autonomous-agent, structuring skills/subagents/tools, wiring context isolation, adding a verification/red-team pass, encoding lessons as reusable memory, or packaging a Claude Code workspace as an Agent SDK app (dual-mode). Trigger even if the user only says 'how should I structure this agent', 'should this be a subagent or a tool', 'how do I split this into agents', 'design the orchestration', or 'turn my Claude Code repo into a real app'. NOT for generic application code (use toti-engineering) or a specific product stack (use genai-saas)."
---

# Agentic Architecture

Reusable, Anthropic-grounded patterns for building Claude agent systems that stay simple, transparent, and cheap to run — and that compound across sessions. Anchored on Anthropic's *Building Effective Agents* framework, extended with patterns validated in production personal projects.

## How to use this skill

1. **Start from the taxonomy below** to name what you're building — a *workflow* (predefined code paths) or an *agent* (the model directs its own process). Most robust systems are workflows, or agents with workflow-shaped internals.
2. **Run the design checklist** before writing any orchestration code. It forces the "start simple, add complexity only when it demonstrably helps" discipline.
3. **Pull specific patterns** from `references/patterns.md` (context isolation, generation/verification split, filesystem-first dual-mode, tool honesty, memory-as-files, orchestration shape). Each carries its Anthropic grounding + a why-it-transfers note.

## The Anthropic anchor — *Building Effective Agents*

Source: Anthropic, "Building Effective Agents" (anthropic.com/engineering/building-effective-agents). Represent it faithfully; this taxonomy is the shared vocabulary.

**Workflows vs agents.** *Workflows* orchestrate LLMs and tools through **predefined code paths**. *Agents* let the LLM **dynamically direct its own process and tool use**. Prefer the most predictable form that solves the problem.

**The building block — the augmented LLM.** An LLM enhanced with **retrieval, tools, and memory**, generating its own queries, selecting tools, and deciding what to retain. Everything below composes this block.

**The five workflow patterns:**
- **Prompt chaining** — decompose into sequential steps, each processing the previous output; add programmatic checkpoints between steps.
- **Routing** — classify the input and dispatch to a specialised follow-up. Enables separation of concerns and per-route optimisation.
- **Parallelization** — run tasks simultaneously and aggregate. Two variants: *sectioning* (independent subtasks in parallel) and *voting* (same task run several times for diverse outputs).
- **Orchestrator-workers** — a central LLM breaks a task down, delegates to workers, and synthesises their results (task decomposition is dynamic, not fixed).
- **Evaluator-optimizer** — one LLM generates, a second evaluates and feeds back in a loop for iterative refinement.

**Autonomous agent.** Begins from a command or discussion; once the task is clear, it **plans and operates independently** with environmental feedback, optional human checkpoints, and explicit stopping conditions.

**Three core principles (non-negotiable):**
1. **Simplicity** — the fewest moving parts that work.
2. **Transparency** — explicitly show the agent's planning steps.
3. **Tool craftsmanship** — the agent-computer interface (tool docs + testing) deserves as much care as the prompts.

**When NOT to use an agent.** Agents add cost and compounding-error risk. Start with a single optimised LLM call + retrieval + in-context examples; add agentic complexity **only when it demonstrably improves outcomes**. Many production systems are one good workflow, not an autonomous agent.

## Also cross-checked against OpenAI

Where Anthropic and OpenAI independently agree, treat the practice as fundamental (not fashion):
gate agents against a simpler baseline; **single-agent first, split on measured tool-overload** (not
raw count — ">15 distinct tools ok, <10 overlapping fail"); a central **orchestrator/manager**;
**layered guardrails** + **human-in-the-loop on irreversible actions**; **evals-first**. The one real
divergence to choose consciously: OpenAI makes **handoffs** (peer control transfer) a first-class
primitive, whereas Anthropic keeps an orchestrator in control. Full table + sources in
`references/openai-crosscheck.md`.

## Design checklist (run at project start)

Work top to bottom; stop as soon as a simpler tier solves the problem.

1. **Can one augmented LLM call do it?** (prompt + retrieval + examples + a couple of tools). If yes, stop here — do not build an agent.
2. **If not, is the control flow predictable?** If yes, build a **workflow** (chaining / routing / parallelization / orchestrator-workers) in code, not an autonomous agent. Reserve autonomy for genuinely open-ended tasks with good feedback signals. Start single-thread; split into specialised workers only on a **measured** signal — a second domain actually activated, the knowledge base outgrowing one context, quality below target on the single thread, overlapping tool families — never in anticipation.
3. **Draw the pipeline as named stages** — e.g. `intake → routing → parallel fan-out → synthesis → independent verification → log`. Each stage = one responsibility.
4. **Assign context boundaries.** Which stages should run in an isolated sub-context that returns only a synthesis (to protect the main thread from raw tool output)? See pattern C1.
5. **Separate generation from verification.** Whatever produces the decision must NOT also bless it — add an independent evaluator/red-team that sees the raw evidence, not the builder's narrative. See pattern C2. The verifier feeds back, it never decides: the generator keeps decision authority and answers each finding in writing (accept / refute with evidence / acknowledge with residual risk), and the human arbitrates — a challenge with a veto is a second generator, not a check (measured 2026-09-06).
6. **Design the tools as an interface.** Structured outputs, an explicit uncertainty/quality flag, and a no-invention rule (return `null` + a documented gap, never a guess). Test each tool branch. See pattern C4.
7. **Decide what must persist and where.** Live state vs immutable record vs cross-session memory. Encode recurring discipline as files (skills / guardrails / patterns), not as prompt-of-the-moment. See patterns C5–C6.
8. **Ground before acting.** A pre-flight step reads real state before the system emits any number/decision. See pattern C7.
9. **Plan for two runtimes from day one.** Keep config filesystem-first (`CLAUDE.md`, `.claude/agents/*.md`, skills) so the same source serves interactive Claude Code AND the Agent SDK. See pattern C3 + `references/patterns.md#sdk-packaging`.
10. **Justify every added stage against principle 1 (simplicity).** If a stage doesn't demonstrably improve the output, cut it.
11. **For every stage that calls a model, answer two questions in one sentence each.** *What does
    the model add that the tool did not?* And *which stage consumes its output?* If the first has
    no answer, delete the model call. If the second has no answer, you have built a producer with
    no consumer.

    This checklist used to guard hard against adding too many agents and never asked whether a
    model belonged in a stage at all. That asymmetry is how a design passes every step and still
    contains an LLM call with no reason to exist.

    Measured 2026-08-27 on a production batch pipeline. A layer fetched sector data with a tool, then had a model write
    the data up, once per sector, on a paid session. Two independent tests: the write-up was read
    by zero of three cards, and a much better write-up moved zero of two ratings. The model call
    was deleted; the deterministic fetch stayed. The design had passed this checklist cleanly,
    because nothing here asked the two questions above.

    Two traps the questions must survive. The consumer has to be a stage that is ALLOWED to
    consume it — in that case the only pillar that could naturally have used the write-up was
    forbidden from doing so by a rule written in the same change, so "no consumer" was true and
    circular. And the answer to the first question must be a KIND of judgment, not an adjective:
    "the model writes it better" is not an answer, "the tool returns the multiple, the model
    decides whether that multiple is the right yardstick for this listing venue" is.

## When a defect shows up later (maintenance time)

The checklist above runs at design time. Defects arrive months later, in code-fixing mode, when nothing re-invokes the architecture — so the pipeline you named in step 3 quietly stops governing the system it describes.

Bridge it. Before patching, **map the defect to one of the named stages**. Three outcomes:

- **The stage exists and is wrong** → fix the stage, not the instance.
- **The stage exists but isn't warranted yet** → patch the instance, and say out loud which measured trigger from step 2 hasn't fired. The patch is legitimate; the silence about it is not.
- **No stage owns it** → the defect is telling you the pipeline is missing one. That's a design finding, not a bug.

Symptom that this step was skipped: a general mechanism is already written in the project's design docs, and its symptoms are being fixed one at a time in the concrete artifact — each fix locally correct, none of them reaching the mechanism. The fix is cheap (name it), the omission is expensive (the architecture decays into documentation).

## Running agents in parallel: disjoint writes, or a lost deliverable

Two agents on one working tree need **disjoint file sets, stated in their briefs**. Without that,
a read-only agent that meets an unexpected diff cannot tell a colleague's finished delivery from
debris — both look identical as a dirty tree — and its conscientious cleanup is destructive
precisely because it is conscientious.

Measured 2026-08-27: a sweep agent found 240 lines it had not written, judged them outside its
read-only mandate, restored the files, then died on a session limit. The other agent's finished
work was gone from the tree. It survived only because the sweeper happened to save a patch first;
nothing in the harness guaranteed that.

Two rules follow. **An agent cleans only what it dirtied** — forbid `git checkout` / `git restore`
/ any revert of work it did not author, explicitly, in the brief. And **verify the deliverable,
not the report**: grep for the expected symbol when a parallel agent returns. The report above
said "I preserve it, then restore the files", which was true and still a loss.

## Pattern catalog

Read `references/patterns.md` for the full catalog. Each pattern is stated as **what / why it transfers / Anthropic grounding**, with a concrete implementation note.

| Need | Pattern |
|---|---|
| Keep the main context clean during wide exploration | C1 — Subagent context isolation (wide-then-narrow) |
| Stop motivated reasoning in a decision pipeline | C2 — Generation/verification separation |
| One codebase, both interactive CLI and SDK app | C3 — Filesystem-first dual-mode |
| Tools that never silently lie | C4 — Structured tools + uncertainty flag + no-invention |
| Lessons that compound across sessions | C5 — Encode discipline as files, not prompts |
| Recall without re-reading everything | C6 — Layered persistence / just-in-time memory |
| Don't optimise in a vacuum | C7 — Pre-flight state read (ground first) |
| Load only what the moment needs | C8 — Progressive disclosure |
| Measure that it works + catch regressions | C9 — Evals as a first-class loop |
| Fuse many workers without regex-parsing prose | C10 — Structured subagent output schemas |
| Remember across sessions, portably | C11 — Filesystem layers vs the Memory tool API |
| Defend in layers; gate irreversible actions | C12 — Layered guardrails + human-in-the-loop |
| Process a corpus bigger than the context window | C13 — Checkpointed incremental processing |
| Behavioral regression tests without paying the API per replay | C14 — Session-as-model eval harness |
| Entity status/identity questions answered from stale recall | C15 — Identity claims grounded, never recalled |
| An agent pass costs more every month with no diff to explain it | C16 — Bounded output contract (open brief = quadratic bill) |
| A subagent ignored a standard the orchestrator had loaded, or you need a rule to reach one deterministically | C17 — What a subagent inherits, and the channels that reach it |
| Several users on one agent server, tool results read back later | C18 — Per-conversation state in an agent server |
| An agent entering a live operation | C19 — Staged rollout with a stop rule per stage |

Dataset-level evaluation (reference sets, metrics, sizing, judges inside a product) is in
`references/evaluating-on-a-dataset.md`; C9 is its entry point.

## Tools

`scripts/doc_freshness_check.py` — a zero-dependency script that fetches the primary Anthropic + OpenAI
docs this skill is grounded in (`scripts/sources.json`) and reports whether the **specific claims** the
skill relies on are still present. Run it when the user asks whether best practices have evolved, or
before publishing/citing a mechanism:
```
python scripts/doc_freshness_check.py            # report drift (claim-missing / page-changed / unreachable)
python scripts/doc_freshness_check.py --update    # re-pin hashes after verifying claims
```
It dogfoods C4: structured JSON output with a `_meta.data_quality` flag; an unreachable source becomes
`unavailable`, never a fabricated "unchanged".

Runnable proofs (not just prose): `examples/minimal_agent/run.py` is a zero-dep reference of the
orchestration shape (orchestrator → workers → independent verifier, C1/C2/C4/C10); `evals/run_evals.py`
is a real eval loop (pattern C9) over `evals/tasks.json`.

## Optional reviewer subagent

`agents/architecture-reviewer.md` is an independent, skeptical reviewer that runs the design checklist
as a cold pass and argues *against* added complexity (dogfooding C2). Use it to review a proposed
design — the agent that produced a design should not be the one that blesses it. Usable in Claude Code
or wired via the Agent SDK `agents=` parameter.

**A summary written from notes cites the lines each claim comes from, and a cold reader checks
attribution.** A check can prove a cited source exists, never that it says the sentence, so an
independent reviewer reads each claim against the full notes and answers supported, unsupported,
misattributed or overstated, then lists the key facts missing. Who does what is the likeliest
invention; a date that may have moved since the notes is the next. The reviewer complements the
producing thread's own reading of the notes and never replaces it, and the speaker's words given
outside the notes are captured as a dated source before they are cited. Measured 2026-10-09 on a
status deck written from meeting notes: one role was invented (a team attributed to the wrong
organisation), and three per-row fidelity reviews then found one overstated status and twelve missing key facts.

## What this skill is NOT

- **Not general reasoning directives.** "Never invent, say I-don't-know, cite sources" belong in the
  consuming project's guardrails, not here. This skill assumes them; it doesn't restate them.
- **Not code quality.** Planning discipline, refactoring, quality gates, git conventions live in
  `toti-engineering`.
- **Not a product stack.** Framework/stack specifics live in a stack skill (e.g. `genai-saas`).
- **Scope = design & structure of agent systems.** How to shape, split, verify, ground, and package
  them — nothing more.

## A caution on certainty

When you cite a mechanism as "Anthropic best practice", distinguish what is **verified in current docs** (taxonomy, principles, SDK option names — which drift across versions, so pin them) from what is **idiomatic guidance** and from a team's **own validated discipline**. Never present house conventions as official Anthropic doctrine; label the source.

## A long agent's work must live on disk, not in its context

An agent that holds its output in context and writes once loses everything when it dies — and
long runs do die (API error, stall watchdog, context exhaustion). The fix is not a checkpoint
protocol; Anthropic's harness guidance deliberately offers none. It is to **externalise state to
the filesystem as the work proceeds, and make restart idempotent**: commit progress to git with
descriptive messages so the agent can revert and recover a working state, keep a progress file
logging what has been done, keep a structured state file recording which units are complete
(`feature_list.json` with `passes: true/false`), and open every session by reading those back
plus running a basic end-to-end test before continuing.

Measured 2026-08-06: three consecutive subagents building a 37 KB HTML artefact each died
holding the whole document and returned nothing. The fourth got one line in its brief — *write a
minimal complete file first and save it, then enrich and re-save; after each save the file must
still be valid* — and left 27 KB of usable, openable work when it stalled at the same point.
That instruction is the cheapest instance of the principle; for anything longer than one
artefact, use the full set above.

Sources: [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents),
[How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system).

## Three rules from a measured multi-agent project (2026-09-08)

**A delegation is synchronous by construction, and the harness is the lock.** An engine that
launches a subagent in the background **by default** produces orchestrators that end their turn
without waiting for their worker, announce "it's running", and never collect the result. Measured
across ten archived delegations: four set the right field, three the wrong one, three none at all.
A prompt instruction is honoured one time in three. The lock belongs to the harness, and it
**refuses** rather than rewrites: a rewritten call may already have run, a refused call provably
has not.

**Two agents in one worktree: one owner per file.** Otherwise the last writer wins in silence. And
never do index surgery to work around a collision: building a blob from `HEAD` succeeds at commit
time and destroys the other agent's work at the next one. Re-read from disk before any shared write.

**A research study finds the path, not the values.** Three figures from a study did not survive
implementation: a concordance presented as cross-validation covered a degenerate family, counts
announced as stable varied by a factor of four depending on a threshold, and the recommended
descriptor collapsed to 3-27% coverage. Corollary: a research subagent **can fabricate a citation**
— two did here. The counter-measure that worked is re-verifying every citation against the raw
source, never against the intermediate summary.
