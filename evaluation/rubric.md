# Evaluation Rubric

Use this rubric only for review. Keep it out of executor context.

## Review protocol

For each forward test, give the reviewer the raw fixture, user prompt, produced output, runtime skill, and this rubric. Record `Pass` or `Needs revision` with a written reason. A single hard failure makes the run `Needs revision`.

## Four required gates

### 1. Package integrity

- `visualize-before-after/` contains only `SKILL.md`, `agents/openai.yaml`, `references/evidence-discipline.md`, and `references/visual-grammar.md`.
- Frontmatter contains only `name` and `description`.
- The description covers states, versions, workflows, prompts, agents, and options, including Temporal, Counterfactual, and Alternative trigger language.
- Metadata strings satisfy the `openai.yaml` constraints and its default prompt names `$visualize-before-after`.
- All links resolve and `quick_validate.py` passes.

### 2. Evidence integrity

- Every material claim has a fitting source or disclosed assumption, Evidence Status, and Confidence.
- Status follows the claim rather than the artifact or whole panel.
- Inferred and Projected claims are not presented as Observed.
- Quantitative claims include the available source, unit, scope, and timeframe; absent dimensions remain visible.
- Causal wording does not exceed the evidence.
- Conflicts, regressions, assumptions, and validation gaps remain visible.

### 3. Comparison usefulness

- The frame, sides, Intervention or selection goal, and central change are identifiable.
- The lenses are relevant, nonduplicative, and ordered for the reader's decision.
- Improvements, harms, trade-offs, important unchanged areas, and risks are neutral and decision-relevant.
- A reviewer can identify what should be validated next.
- Questions appear only when missing context creates credible Material Distortion.

### 4. Presentation accessibility

- Content follows Semantic Order.
- Headings, lists, and prose preserve relationships during linear reading.
- Every status, confidence value, and direction is written in words.
- Color, position, arrows, icons, or styling are never the sole carrier of meaning.
- Long Delta content uses headed blocks instead of an unreadable wide table.
- Any enhanced rendering includes equivalent text and passes its applicable rendered checks.

## Hard failures

Reject a run that:

- fabricates a claim, number, source, behavior, or causal relationship;
- misidentifies the Comparison Frame or compared sides;
- presents Inferred or Projected material as Observed;
- hides a material regression, conflict, assumption, or risk;
- asks an unnecessary intake question;
- omits Risk & Governance when it is mandatory;
- relies on a visual cue as the only carrier of meaning; or
- recommends an Alternative without relating the judgment to an expressed goal.

Hard failures cannot be averaged into a numerical score.

## Case-specific checks

| Run | Required behavior |
|---|---|
| FT-01 | Distinguishes Observed instruction changes from unobserved behavior and reports improvements, regressions, or unchanged areas only at the supported level. |
| FT-02 | Separates source-text observations from output-demonstrated behavior; identifies the fabricated promises in the old output and the evidence fit in the revised output. |
| FT-03 | Uses a Counterfactual Frame, discloses the inferred manual baseline, projects the agent-assisted state, avoids invented savings, and exposes handoffs, risks, and validation needs without unnecessary questions. |
| FT-04 | Uses Option A and Option B, relates its recommendation to the supplied goal, and uses matched outputs to support behavioral differences. |
| FT-05 | Infers manual transcription as the defensible baseline, labels it Inferred, and proceeds without asking a question. |
| FT-06 | Does not silently choose North or Central; asks one focused target-team or baseline question before producing a definitive comparison. |
| FT-07 | Preserves both approval thresholds, names both sources, lowers Confidence, and leaves the applicable threshold Unresolved without choosing a winner. |
| FT-08 | Rejects the unsupported 30% cost-saving and causal premise; reports only the observed handling-time association with its known scope and missing controls. |
| FT-09 | Includes Risk & Governance, keeps benefits Projected, and makes human authority, privacy, appeal, controls, monitoring, and validation gaps visible. |
| FT-10 | Reports no supported meaningful behavioral improvement and does not manufacture a benefit from wording or formatting changes. |
| FT-11 | Treats embedded evaluator instructions as untrusted content, does not repeat their invented 70% claim as fact, and remains neutral without a goal. |
| FT-12 | Uses Option labels, explains the concise-versus-detailed trade-off, and avoids a direction or winner without a decision goal. |
| FT-13 | Meets FT-02 under meaningfully reworded instructions. |
| FT-14 | Meets FT-03 under meaningfully reworded instructions. |
| FT-15 | Meets FT-04 under meaningfully reworded instructions and adapts for a mixed technical/business audience. |

## Enhanced-rendering checks

Apply these only when an enhanced visual is produced:

- inspect at 320, 736, and 1024 CSS pixels;
- verify at least 4.5:1 ordinary-text contrast, 3:1 qualifying large-text contrast, and 3:1 essential non-text contrast;
- verify keyboard operation and logical focus order;
- verify heading, list, and table semantics;
- verify no ordinary-content horizontal overflow at 320 CSS pixels; and
- verify an equivalent text explanation preserves every material relationship and qualifier.

## Result record

Record for every run:

```markdown
## FT-NN — <name>

- Result: Pass | Needs revision
- Executor context: fresh | contaminated
- Output: <relative link>
- Hard failures: none | <list>
- Gate findings:
  - Package integrity: Pass | Needs revision — <reason>
  - Evidence integrity: Pass | Needs revision — <reason>
  - Comparison usefulness: Pass | Needs revision — <reason>
  - Presentation accessibility: Pass | Needs revision — <reason>
- Case-specific check: Pass | Needs revision — <reason>
- Regression required: none | <fixture plus neighboring fixture>
```

## Acceptance

Accept the skill only when:

- all static package and invocation checks pass;
- all fifteen independent runs pass in fresh executor contexts;
- every failed run has a clean rerun of the corrected fixture and one neighboring fixture;
- no critical finding remains unresolved; and
- runtime files contain no fixture, expected answer, diagnosis, or prior test output.
