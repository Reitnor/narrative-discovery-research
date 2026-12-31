# Research overview

## Problem

Two titles can share genre labels while offering very different experiences. Conversely, stories across languages, release eras and formats can resonate for the same narrative reason. A content-to-content discovery system should expose that relationship without personal profiling.

## Conceptual layers

1. **Catalog evidence.** A local, merged catalog supports entity reconciliation, multilingual aliases and work-level metadata. Incomplete and conflicting evidence are treated separately.
2. **Candidate retrieval.** Semantic representations help identify plausible neighbors among the catalog. Signals must be tested for coverage and relevance.
3. **Ranking and list construction.** Different viewing motivations matter. Preserve high-quality candidates while reducing repetitive or inappropriate suggestions.
4. **Evaluation.** Isolate retrieval from ranking and presentation. Compare controlled alternatives, use blinded candidate labels, and report uncertainty alongside any gains.
5. **Serving readiness.** Keep known-good releases available while testing in isolation. A passing technical test alone does not establish product quality.

This is an architectural overview, not a specification of the proprietary system. Component names describe general responsibilities only.

## Four separate meanings of coverage

| Dimension | Evidence required |
|---|---|
| Inventory | A reconciled, distinct title record exists |
| Discoverability | A relevant query retrieves the intended title |
| Presentation integrity | The displayed record is sufficiently accurate and reliable |
| Recommendation quality | Independent evaluation supports the usefulness of the resulting list |

Counts from one dimension cannot stand in for another.

## Why agentic development matters

The engineering loop spans implementation, data consistency, evaluation, performance and multi-step debugging. Agents accelerate work across each layer, but their conclusions require verification. The developer owns product intent and signs off changes only after reviewing the evidence.

Planned work includes regression harnesses, reproducible pilot experiments, batch-friendly data processing, and independent technical audits. These are future work directions, not completed results.

## Scope and privacy

The prototype uses content-to-content discovery; it does not require personal viewing histories. This showcase has no external service connection, model credentials, datasets, prompts, production source code, operator identity or private test keys. Any conceptual illustrations are illustrative and not visualizations of actual embeddings.
