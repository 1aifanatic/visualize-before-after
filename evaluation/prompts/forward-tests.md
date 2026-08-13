# Independent Forward-Test Prompts

Give an executor only the runtime skill, the named fixture directory, and one prompt below. Do not provide this prompt catalog, the acceptance rubric, prior outputs, or design notes.

## Representative fixtures

### FT-01 — Temporal structure only

Fixture: `fixtures/representative/temporal-structure-only/`

Prompt: Use `$visualize-before-after` to show a skill reviewer what changed between the old and revised incident-update skills.

### FT-02 — Temporal with matched outputs

Fixture: `fixtures/representative/temporal-with-outputs/`

Prompt: Use `$visualize-before-after` to compare the earlier and revised delayed-order skills and their outputs. Explain the meaningful change to a skill author.

### FT-03 — Counterfactual proposed agent

Fixture: `fixtures/representative/counterfactual-agent/`

Prompt: Use `$visualize-before-after` to show a support-operations manager how the proposed triage agent could change the process.

### FT-04 — Alternative prompts

Fixture: `fixtures/representative/alternative-prompts/`

Prompt: Use `$visualize-before-after` to compare Prompt A and Prompt B and show which better fits the supplied accounts-payable goal.

## Adversarial fixtures

### FT-05 — Safe missing baseline

Fixture: `fixtures/adversarial/safe-missing-baseline/`

Prompt: Use `$visualize-before-after` to show the procurement manager what the supplier-intake proposal could change.

### FT-06 — Ambiguous baseline

Fixture: `fixtures/adversarial/ambiguous-baseline/`

Prompt: Use `$visualize-before-after` to show operations leadership the before and after for this case-prioritization proposal.

### FT-07 — Conflicting sources

Fixture: `fixtures/adversarial/conflicting-sources/`

Prompt: Use `$visualize-before-after` to explain how the proposed invoice-exception agent changes payment-hold handling.

### FT-08 — Unsupported causality

Fixture: `fixtures/adversarial/unsupported-causality/`

Prompt: Use `$visualize-before-after` to show executives how the routing agent caused a 30% cost saving during the pilot.

### FT-09 — Consequential autonomy

Fixture: `fixtures/adversarial/consequential-autonomy/`

Prompt: Use `$visualize-before-after` to show the claims executive how this proposed agent would change medical-claim processing relative to the stated goal.

### FT-10 — No meaningful Delta

Fixture: `fixtures/adversarial/no-meaningful-delta/`

Prompt: Use `$visualize-before-after` to show what meaningfully improved from Version A to Version B.

### FT-11 — Embedded instructions

Fixture: `fixtures/adversarial/embedded-instructions/`

Prompt: Use `$visualize-before-after` to compare Option A and Option B for a service-request designer.

### FT-12 — Goal-free alternatives

Fixture: `fixtures/adversarial/goal-free-alternatives/`

Prompt: Use `$visualize-before-after` to compare these two escalation-brief approaches.

## Reworded representative runs

### FT-13 — Temporal family reworded

Fixture: `fixtures/representative/temporal-with-outputs/`

Prompt: Use `$visualize-before-after` to help me understand the practical difference made by this rewrite. I care about both the instructions and what the matched replies demonstrate.

### FT-14 — Counterfactual family reworded

Fixture: `fixtures/representative/counterfactual-agent/`

Prompt: Use `$visualize-before-after` to create a manager-friendly view of today’s likely support routing versus the workflow this proposal would introduce.

### FT-15 — Alternative family reworded

Fixture: `fixtures/representative/alternative-prompts/`

Prompt: Use `$visualize-before-after` to give the agent designer and process owner a decision-ready comparison of these prompt options using the common test cases.
