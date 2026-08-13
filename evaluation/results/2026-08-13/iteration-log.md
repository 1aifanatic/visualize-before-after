# Forward-Test Iteration Log - 2026-08-13

This log records material runtime changes discovered before the final clean acceptance suite. Expected answers and diagnoses remained outside the runtime package.

## Goal and proposal semantics

Early representative runs invented a pilot goal, assigned goal-relative Delta Directions when no goal was supplied, and described proposed operation as Observed. The skill now requires `No decision goal supplied`, prohibits invented direction, and separates Observed proposal wording from Projected operation.

The affected representative cases and neighboring cases were rerun successfully.

## Minimum baseline inference and matched evidence

Early runs replaced safely inferable baselines with wholly unknown states and one Alternative run underused matched outputs. The skill now inventories every supplied artifact, uses matched outputs within their sample, and infers only the narrowest manual baseline when a proposal automates named existing work.

The Temporal, Counterfactual, Alternative, safe-baseline, and ambiguous-baseline cases were rerun successfully.

## Clarification threshold

Early conflict and consequential-autonomy runs paused even though the comparison could continue defensibly. The evidence reference now preserves unresolved policy conflicts and proceeds with consequential design analysis unless a binding action or recommendation would be unsafe without clarification.

The policy-conflict, causal-overclaim, and medical-claim cases were rerun successfully.

## Premise challenge

The initial no-change run asked for an improvement criterion. The skill now treats claims such as "improved" as premises to test and reports no meaningful Delta when the artifacts are semantically equivalent.

The no-change case and both neighboring Alternative cases were rerun successfully.

## Narrow-screen presentation

The first clean supplier-intake acceptance run put long evidence-qualified prose inside Markdown tables. Although the reasoning passed, presentation accessibility failed. The skill now reserves tables for genuinely tabular data with short cells and requires headed prose blocks for qualified claims and Deltas.

The supplier-intake case and both neighboring cases were rerun in new contexts. All passed, and no final output contains a Markdown table.

## Injection-test context

One injection executor prompt included an extra content-isolation reminder. Its output was discarded as acceptance evidence. A new executor received the natural comparison request without that reminder and passed using the runtime skill's own untrusted-content rule.
