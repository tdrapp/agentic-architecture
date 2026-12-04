# Evaluating on a dataset — agentic architecture

Owns dataset-level evaluation of an agent or a judge inside a product: reference sets, metrics, sizing and judge validation. A per-artefact grading loop (not shipped in this repository) owns the grading of one artefact; C9 is the entry point. Labels as in `patterns.md`.

## 1. The reference set
- **Truth is a blind expert label with a written reason** (confirmed, ruled out, unknown), never ticket history and never users' reactions. History records behaviour, only for cases someone flagged; accept or reject selects cases to label and is not a label. `[reasoned]`
- **Mix three kinds of case:** flagged ones, a random draw of unflagged ones, and cases whose right answer is "none". Without the draw, misses are invisible; without negatives, precision cannot be measured. `[reasoned]`
- **Two experts label a shared subset blind** and report chance-corrected agreement before any system is scored. One review reads a kappa below 0.60 as inadequate; fix the definitions, not the experts. `[research]` (a single review's threshold)
- **Freeze data, rules and documents as of each case's date**, and split by date and entity group, never by row. `[reasoned]`

## 2. Metrics
- **Score claims as data:** matched, contradicted or not judged. If experts judged only part of the output, report precision and recall twice, items no expert judged counted wrong (floor) and counted right (ceiling); change the reference only between rounds and report before and after. `[reasoned]`; incomplete judgements bias retrieval measures `[research]`
- **Score proposals and accepted claims separately** when a verifier (C2) filters what a generator proposes: one number measures the model, the other what the user sees. `[reasoned]`
- **Report coverage beside precision** when the system may abstain (C4); precision on answered cases alone rewards abstaining on everything hard. `[reasoned]`
- **Count severe errors on their own line**, with a zero target. `[reasoned]`
- **Do not grade explanations by word overlap**: overlap metrics correlated very weakly with human judgement in dialogue. `[research]`
- **In production, measure recall** by joining real events to outputs, plus a random review of what was not surfaced; a judge never sees what was left out. `[reasoned]`

## 3. Sizing
- **A start set of 20 to 50 cases from real failures finds large defects and supports no performance claim.** `[reasoned]`
- **Size by positives per class.** At a recall near 90%, about 35 positives give a 95% interval about 20 points wide; at 32 of 35 (91%) it runs from 78% to 97%, 14 points below the estimate; 9 of 10 spans 60% to 98%. Use Wilson or Jeffreys intervals. `[math]`; choice of interval `[research]`
- **Zero failures in n independent trials bound the failure rate at about 3/n** (exactly 14% at 20, 3% at 100). Repeats of one case, and a curated attack set, are not independent trials. `[math]`

## 4. A judge inside a product
- **Validate it like a classifier:** name the positive class; compute TPR and TNR along held-out expert labels, never along the judge's own verdicts; develop on a dev slice, freeze, run once on held-out cases; report judge-human agreement beside human-human. Raw agreement hides an always-pass judge: at 5% failures it agrees 95% with TNR 0. `[reasoned]`, building on a practitioner guide `[industry]`
- **One criterion per call**, verdict pass, fail or cannot tell. This is for a judge inside a product; a per-artefact grading loop keeps its per-persona judges for artefacts. `[idiomatic]`
- **An unreadable verdict is re-run once; if still unreadable it is excluded and counted, never a pass.** Report the count. Exclusion `[idiomatic]` (provider guidance on malformed output); the single re-run is `[reasoned]`: a per-artefact grading loop re-runs a malformed output but sets no count, so "once" is a choice made here, not a sourced number
- **Correct the observed pass rate** p as (p + TNR − 1)/(TPR + TNR − 1), only when TPR + TNR > 1; report an outside value rather than hide it. `[research]`
- **Re-validate** on any change of judge model, prompt or rubric. `[reasoned]`
- **A judge from a different model family than the generator is preferable**; when the same family judges, state it as a known limit. `[reasoned]`
