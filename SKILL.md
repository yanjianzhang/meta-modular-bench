---
name: meta-modular-bench
description: Designs module-level micro-benchmarks for modular AI pipelines, evaluates each module's strength, importance, and optimization difficulty, and produces priority quadrants. Use when the user asks for modular benchmarks, module ablation follow-up, per-module evaluation, meta-bench generation, or prioritizing which pipeline modules to optimize.
---

# Meta Modular Bench

## Purpose

Create an agnostic module-level benchmark plan for any modular pipeline. The goal is to move beyond end-to-end scores and identify:

- which module is strong or weak,
- which module matters most to final quality,
- which module is easy or hard to optimize,
- which modules deserve immediate work.

## Inputs To Gather

Before designing the bench, identify:

1. The pipeline modules and data flow.
2. The final task metric and known failure cases.
3. The available artifacts for each module: inputs, outputs, debug traces, prompts, intermediate JSON, or logs.
4. The evaluation oracle: gold labels, pseudo-gold labels, deterministic checks, or LLM judge.
5. Constraints: budget, judge model, sample count, desired confidence, and whether results must be publishable.

If a module is missing artifacts, define the minimum instrumentation needed to capture them.

## Benchmark Design Workflow

1. Decompose the pipeline into modules.
   - Treat every module as a function with inputs, outputs, invariants, and downstream consumers.
   - Include evaluators and routers as modules if their decisions affect results.

2. For each module, define a micro-benchmark.
   - Fix a representative input set.
   - Define expected behavior as gold or pseudo-gold.
   - Score outputs with module-specific metrics.
   - Add at least one stress case that targets a known failure mode.

3. Define judge prompts and rubrics.
   - Use deterministic checks when possible.
   - Use an LLM judge for semantic coverage, specificity, support, and usefulness.
   - Require itemized judgments, not only free-form summaries.
   - Record judge model, batch size, retry policy, and cache location.

4. Classify module health.
   - Strong: high score, low variance, no major downstream harm.
   - Mixed: useful in some cases but unstable or task dependent.
   - Weak: lowers downstream score, fails its micro-bench, or creates unrecoverable errors.
   - Unknown: no reliable module-level evidence yet.

5. Estimate optimization difficulty.
   - Easy: prompt, threshold, invariant, or scoring aggregation change.
   - Medium: module logic or data contract change.
   - Hard: upstream representation, extraction quality, model capability, or expensive annotation issue.

6. Produce the priority quadrant.
   - High importance / easier wins: optimize first.
   - High importance / harder bets: roadmap items; need focused experiments.
   - Lower importance / easy hygiene: add tests and guardrails.
   - Lower priority / avoid over-investing: do not spend major effort unless new evidence changes the ranking.

## Recommended Module Metrics

| Module Type | Primary Metrics |
| --- | --- |
| Extractor | fact coverage, unsupported extraction rate, quote fidelity, normalization quality |
| Planner | obligation recall, duplicate obligation rate, section balance, priority calibration |
| Router / Controller | top-k missing-item recall, wasted slots, stop-decision accuracy, budget efficiency |
| Generator / Expander | target coverage, specificity, unsupported output rate, redundancy rate |
| Reviewer | issue detection recall, false-positive critique rate, actionable critique rate |
| Repairer | coverage delta, precision delta, invariant preservation, destructive edit rate |
| Deduper / Rollup | duplicate detection F1, semantic loss rate, id stability, leaf preservation |
| Evaluator / Judge | false-positive match rate, false-negative match rate, specificity penalty, many-to-one match rate |

## LLM Judge Requirements

For semantic judging:

- Ask the judge to return structured JSON.
- Include clear positive and negative criteria.
- Separate topical relatedness from true coverage.
- Require evidence quotes or rationale for positive coverage claims.
- Track many-to-one matches when a single broad output covers many gold items.
- Include adversarial broad-output cases to detect over-crediting.

Default judge dimensions:

```json
{
  "covered": true,
  "specific_enough": true,
  "supported_by_input": true,
  "actionable": true,
  "overbroad": false,
  "rationale": "short reason"
}
```

## Output Template

Use `templates/module-bench-plan.md` for the full report structure and `templates/module-scorecard.json` for machine-readable summaries.

## Validation Checklist

Before finalizing:

- [ ] Every module has a defined input, output, metric, and oracle.
- [ ] At least one benchmark targets a known end-to-end failure.
- [ ] Evaluator artifacts are tested for overbroad false positives.
- [ ] Priority labels separate importance from optimization difficulty.
- [ ] The plan distinguishes measured results from hypotheses.
- [ ] The next experiments are small enough to run independently.
