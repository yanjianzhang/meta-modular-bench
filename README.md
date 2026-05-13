# Meta Modular Bench

Meta Modular Bench is a Cursor Agent Skill and starter toolkit for designing module-level micro-benchmarks for modular AI pipelines.

It helps turn an end-to-end pipeline score into a module scorecard:

- what each module is supposed to do,
- how to benchmark it independently,
- which judge or oracle to use,
- whether the module is strong, mixed, weak, or unknown,
- how important the module is,
- how hard it is to optimize,
- and which modules belong in each priority quadrant.

## Repository Layout

```text
.
├── SKILL.md
├── README.md
├── examples/
│   └── v7-rubric-pipeline.md
└── templates/
    ├── judge-prompt.md
    ├── module-bench-plan.md
    └── module-scorecard.json
```

## Use Cases

Use this skill when you need to:

- design per-module micro-benchmarks,
- follow up on an ablation study,
- diagnose which module caused an end-to-end regression,
- compare module importance against optimization difficulty,
- design LLM-judge prompts for coverage, specificity, support, and overbroadness,
- produce a priority quadrant for modular pipeline optimization.

## Core Output

The skill produces three artifacts by default:

1. A module scorecard.
2. A micro-benchmark plan for every module.
3. A priority quadrant:
   - high importance / easier wins,
   - high importance / harder bets,
   - lower importance / easy hygiene,
   - lower priority / avoid over-investing.

## Installation As A Cursor Skill

Place this repository at a skill path such as:

```text
.agents/skills/meta-modular-bench-repo/
```

Cursor can then discover the root `SKILL.md`.
