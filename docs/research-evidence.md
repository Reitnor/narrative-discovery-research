# Selected research evidence

December 2026, working local prototype. Counts are drawn from internal historical snapshots and isolated test reports. The underlying reports, row-level data and evaluation keys remain private. These published-review summaries are not independently reproducible from this showcase alone.

| Evidence category | Observed result | Meaning and limitation |
|---|---:|---|
| Catalog inventory | 380,000+ | Historical merged local title records, not a claim of equal record quality, searchable coverage or current worldwide completeness. |
| Precomputed recommendation reference | 31,000+ | Source titles with a prepared recommendation reference in a historical snapshot. List presence does not guarantee relevance. |
| Benchmark inventory | 1,200 | Curated source-title inventory. Not every item has complete human judgments or comparable vectors. |
| Search evaluation | 80/81 | Expected identity ranked first on a selected owner-diagnostic set in an isolated preview. Not aggregate recall over the catalog. |
| Diagnostic export | 81 sources / 1,602 candidates | Selected visible recommendation lists used for failure analysis. Not independent user ratings. |
| Blinded candidate pack | 60 sources / 300 candidates | A new frozen evaluation set with hidden comparison metadata. Preparation completed; full independent evaluation remained in progress. |
| Comparative offline evaluation | 44/48 | Majority preference for a precomputed ranking approach across 48 head-to-head cases judged by three models. Model judgments are not independent human preference data. |

## Quality evaluation discipline

- Freeze samples, version inputs and define acceptance criteria before a comparison.
- Separate known regression examples, exploratory observations and protected evaluation cases.
- Investigate whether an error originates from candidate selection, ranking, record identity or presentation.
- Review both improvements and regressions, including excluded and uncertain cases.
- Retain the baseline until evidence supports the proposed change.
- Report denominators and selection limits. Avoid extrapolating a selected comparison to the full catalog.

## Known limitations

The project is still in research and development. Coverage differs across records. Strong performance on a prepared comparison does not guarantee strong performance on every fallback query. A model-generated review is a useful signal rather than ground truth. No public traffic, customers, revenue, or production-scale availability is claimed.
