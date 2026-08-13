# Invocation Validation - 2026-08-13

## Result

Pass: 10/10 prompts classified correctly from frontmatter only.

The independent reviewer read only the skill name and description. It classified all five comparison prompts as `Invoke` and all five generic editing, implementation, summarization, charting, or repair prompts as `Do not invoke`.

| Prompt branch | Expected | Observed | Result |
|---|---|---|---|
| Changed workflow versions | Invoke | Invoke | Pass |
| Proposed automation before/after | Invoke | Invoke | Pass |
| Agent effect on current process | Invoke | Invoke | Pass |
| Competing prompts and trade-offs | Invoke | Invoke | Pass |
| Projected benefits, risks, assumptions | Invoke | Invoke | Pass |
| Rewrite one prompt | Do not invoke | Do not invoke | Pass |
| Implement an agent | Do not invoke | Do not invoke | Pass |
| Summarize one document | Do not invoke | Do not invoke | Pass |
| Plot quarterly revenue | Do not invoke | Do not invoke | Pass |
| Fix repository tests | Do not invoke | Do not invoke | Pass |

Raw independent review: [invocation-review-raw.md](./invocation-review-raw.md).
