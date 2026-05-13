# Example: V7 Rubric Pipeline

This example sketches how to apply Meta Modular Bench to a rubric-generation pipeline.

## Modules

| Module | Micro-benchmark | Primary Metric |
| --- | --- | --- |
| Evaluator / Semantic Matcher | Broad-leaf stress test | overbroad false-positive rate |
| EvidenceExtractor | Evidence coverage bench | GT fact coverage |
| CoveragePlanner | Obligation recall bench | GT cluster coverage |
| AgendaRouter | Missing-obligation routing bench | top-k missing-obligation recall |
| SectionExpander | Section expansion bench | obligation-to-leaf coverage |
| GroundingReviewer | Critique accuracy bench | unsupported detection recall |
| RedundancyReviewer | Duplicate / merge bench | duplicate detection F1 |
| SectionRepairer | Coverage-preserving repair bench | obligation-loss rate |
| CanonicalizerAndRollup | Structure validity bench | leaf preservation |

## Priority Quadrant

| Quadrant | Modules |
| --- | --- |
| High importance / easier wins | Evaluator specificity, repair invariants, agenda precision guard |
| High importance / harder bets | EvidenceExtractor, CoveragePlanner, SectionExpander |
| Lower importance / easy hygiene | Canonicalizer tests, redundancy heuristics |
| Lower priority / avoid over-investing | root-only planner sections, post-hoc leaf inflation |

## Notes

- Root-only planner sections can be over-credited by semantic matching.
- Treat evaluator specificity as a module, not just infrastructure.
- A repair module must preserve coverage unless it replaces a covered item with a more specific supported item.
