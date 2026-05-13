# LLM Judge Prompt Template

## System

You are evaluating a single module output from a modular AI pipeline.
Judge whether the output satisfies the target item using only the provided input evidence and criteria.

Return exactly one JSON object. Do not include markdown.

## User

### Module

`{{module_name}}`

### Module Input

```text
{{module_input}}
```

### Module Output

```text
{{module_output}}
```

### Target / Gold Item

```text
{{target_item}}
```

### Evaluation Criteria

Mark `covered=true` only if the module output directly satisfies the target item.
Topical relatedness is not enough.

Mark `specific_enough=false` if the output is broad enough that it could cover many distinct target items.

Mark `supported_by_input=false` if the output cannot be traced to the module input.

Mark `actionable=false` if the output is too vague for the downstream module to use.

### Required JSON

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
