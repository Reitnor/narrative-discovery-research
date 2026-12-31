<p align="center">
  <img src="assets/cover.svg" alt="Narrative Discovery Research" width="100%">
</p>

# Narrative Discovery Research

**Applied AI research into content-based discovery for film and television.** A working local prototype, independently developed, exploring what makes one story a genuinely worthwhile next watch after another. The project does not require personal viewing histories.

[Technical presentation (PDF)](docs/technical-presentation.pdf) · [Interactive HTML](docs/technical-presentation.html) · [Research evidence](docs/research-evidence.md) · [Research overview](docs/research-overview.md)

<p align="center">
  <img src="assets/research-metrics.svg" alt="Selected research scale: 380,000+ historical catalog records, 31,000+ prepared source titles, 1,200 benchmark sources. Separate offline evaluations: 80/81 search identity first; 44/48 majority model preference." width="100%">
</p>

> **Research status:** working local prototype, pre-release. These are selected internal measurements from December 2026, not adoption, revenue or full-catalog quality metrics. Each figure has a different measurement scope.

## 1. The research problem

When someone loves a story, what should they watch next?

A shared genre can conceal decisive differences in tone, pacing, characters and narrative purpose. A thriller set in the mountains might have more in common with a claustrophobic science-fiction story than with another mountain adventure. The same title may also appeal to different viewers for completely different reasons.

The goal is **meaningful viewing-experience discovery**: strong immediate recommendations, credible alternatives deeper in a list, and room for lesser-known international titles. The problem is both technical and editorial.

## 2. System-level research architecture

<p align="center">
  <img src="assets/research-architecture.svg" alt="Conceptual architecture showing catalog integrity, semantic candidates, narrative ranking and independent evaluation" width="100%">
</p>

The diagram describes research responsibilities, not the private implementation.

### Catalog and identity

- Multiple records can describe one work; similar titles can also represent unrelated works. Reconciliation must distinguish these cases rather than equate title similarity with identity.
- Multilingual aliases, format differences and incomplete metadata complicate retrieval. Missing evidence and contradictory evidence are tracked separately.
- Search success, record accuracy and recommendation usefulness are evaluated as separate concerns.

### Retrieval and ranking

- Semantic representations support cross-language and cross-format candidate discovery.
- Candidate generation is assessed independently of ordering. A strong work already in the candidate set needs a different remedy from one that never enters it.
- Narrative similarity considers themes, atmosphere, story structure and likely viewing motivations. Distribution across a list matters in addition to pairwise proximity.
- Repeated adaptations, unrelated works with shared metadata, and audience mismatch are treated as distinguishable failure modes.

### Evaluation and serving

- Freeze inputs and comparison populations before an experiment. Track changed, retained, missing and uncertain outcomes rather than selecting only successful cases.
- Keep development observations separate from protected evaluation cases. Use blinded judgments where appropriate and qualify model-generated labels.
- Validate an isolated change against existing behavior before considering promotion. Preserve reproducibility and a known-good fallback.

## 3. Engineering challenges and evaluation design

| Challenge | What must be measured | Why it matters |
|---|---|---|
| Entity ambiguity | Correct work identity after retrieval | A plausible title is not necessarily the intended title. |
| Multilingual discovery | Result identity across original and alternate queries | Catalog presence alone does not establish discoverability. |
| Candidate coverage | Whether relevant alternatives enter the pool | Reordering cannot repair a missing candidate. |
| Ranking relevance | Highest positions and serious mismatches | Weak early recommendations erode trust in the whole list. |
| List quality | Meaningful alternatives and repeated experiences | Ten close duplicates can reduce discovery value. |
| Evidence quality | Missing, conflicting and unverified metadata | False certainty is worse than transparent uncertainty. |
| Change safety | Reproduction, regression checks and bounded cost | A local gain must not silently damage established behavior. |

A concrete **illustrative** failure: a source centered on isolation and suspicion retrieves a candidate because both share a remote setting, even though their tone and central conflict diverge. The investigation asks whether that candidate should have entered the pool, whether ordering failed to account for experience, or whether the source evidence misrepresented a story. This illustration is fictional; it is not a real recommendation export.

## 4. Empirical progress

Selected historical internal measurements, December 2026:

| Scope | Evidence | Interpretation |
|---|---:|---|
| Merged local inventory | **380,000+** | Historical title-record inventory; coverage and quality vary. |
| Prepared recommendations | **31,000+** | Historical source-title reference coverage, not validated quality at scale. |
| Curated benchmark inventory | **1,200** | Source titles prepared for research; not uniformly human-labeled. |
| Selected search diagnostic | **80 / 81** | Expected identity ranked first in an isolated preview. |
| Recommendation failure analysis | **81 / 1,602** | Sources and visible candidate records in a selected diagnostic export. |
| Frozen blinded pack | **60 / 300** | Source titles and candidate cards prepared; full evaluation in progress. |
| Offline comparison | **44 / 48** | Majority preference for the precomputed ranking approach across cases judged by three models. |

The 44/48 result represents a selected model-based comparison, not a human preference survey. The search result concerns a distinct, selected evaluation population. Neither can be generalized to all title records. See [research evidence and limitations](docs/research-evidence.md).

## 5. Agentic research and engineering

<p align="center">
  <img src="assets/research-loop.svg" alt="Controlled engineering loop: question, frozen baseline, isolated implementation, independent review and decision" width="100%">
</p>

A solo developer manages the research. Coding agents assist with implementation, reproducible analysis, test design and failure reproduction. Independent review examines critical conclusions against saved evidence. The developer determines the scope, acceptance and release decision.

**Where additional agent capacity would help:**

| Workstream | Proposed use |
|---|---|
| Reliability | Targeted regression harnesses, data-integrity checks and failure diagnosis. |
| Evaluation | Reproducible, read-only comparisons and tooling for blinded assessments. |
| Representation research | Small controlled experiments across candidate evidence and semantic retrieval. |
| Engineering efficiency | Reduce repeated work, isolate changes, review code and document decisions. |

Compute and agent usage are bounded by pilot outcomes. Larger experiments follow validated improvement rather than consuming available quota for its own sake.

## 6. Project status and next steps

- Working local prototype with ongoing research and development; the product has not launched publicly.
- Independent, pre-revenue development. No customer, investor, revenue or adoption claims.
- Near-term focus: improve relevance, expand trustworthy catalog coverage, and improve evaluation tooling.
- Long-term work: content-based discovery across countries, languages, formats and viewing preferences.

The showcase includes a [technical presentation](docs/technical-presentation.pdf) and [research overview](docs/research-overview.md). All diagrams are conceptual. Raw data, private source code, exact ranking mechanisms, proprietary prompts, configurations and evaluation keys are outside the scope of this repository.
