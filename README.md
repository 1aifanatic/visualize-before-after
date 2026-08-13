# Visualize Before & After

Make change easy to see without inventing certainty.

`visualize-before-after` is a Codex skill that turns two states, versions, workflows, prompts, agents, or options into a clear comparison.

It answers questions such as:

- What actually changed?
- What could this proposed agent change?
- Which differences are supported by evidence?
- What is only inferred or projected?
- What improved, regressed, stayed unchanged, or remains uncertain?
- What should we validate next?

## Why this skill exists

AI can quickly create a new prompt, agent, workflow, or document. But showing its real value is harder.

A normal text diff shows changed words. It does not explain the change in behavior, effort, risk, control, quality, or outcomes. It can also make a proposed future sound like a proven result.

This skill creates a more honest and useful picture:

```text
Before State
    ↓
Intervention or decision
    ↓
After State

For every meaningful change:
evidence + confidence + trade-offs + validation
```

The new state is not assumed to be better. The comparison can show benefits, harms, mixed effects, unchanged areas, and unresolved questions.

## What it can compare

The skill supports three comparison frames.

### 1. Temporal

Compare an earlier version with a later version.

Examples:

- An old and revised `SKILL.md`
- A workflow before and after a redesign
- Outputs from two releases

### 2. Counterfactual

Compare the likely state without an intervention with the projected state with it.

Examples:

- A manual process and a proposed agent-assisted process
- Current triage and a proposed automation
- A process with and without a new control

### 3. Alternative

Compare two options without pretending one came before the other.

Examples:

- Prompt A and Prompt B
- Two agent designs
- Two workflow approaches

## What the output contains

A typical comparison includes:

1. A one-sentence transformation summary
2. The first state or Option A
3. The intervention or decision goal
4. The second state or Option B
5. The most meaningful differences
6. Trade-offs and important unchanged areas
7. Assumptions and evidence gaps
8. What to validate next

Material claims are labeled with an evidence status:

- **Observed** — directly supported by the supplied material
- **Inferred** — derived from evidence plus a disclosed assumption
- **Projected** — an expected future effect that is not yet verified
- **Unresolved** — the available evidence cannot support a defensible conclusion

Each material claim also receives **High**, **Medium**, or **Low** confidence with a short reason.

## Example

Ask:

```text
Use $visualize-before-after to compare the old and revised support-triage prompts.
Show what changed, what the supplied outputs demonstrate, the trade-offs,
and which option fits our approval-control goal.
```

The skill will distinguish:

- Changes visible in the prompt text
- Behavior demonstrated by matched outputs
- Expected effects that still need validation
- Risks and approval boundaries
- A recommendation only when a decision goal was supplied

## How to use it

You can invoke the skill explicitly:

```text
Use $visualize-before-after to show what changed between these two artifacts.
```

You can also ask naturally:

```text
Show me the before and after for this proposed automation.
```

```text
What could this agent change in our current support process?
```

```text
Compare these two prompts and explain their trade-offs.
```

Give Codex the artifacts or point it to their files. Useful evidence can include:

- Earlier and revised source files
- Matched inputs and outputs
- Logs or records
- Measurements with scope and timeframe
- Process descriptions
- A decision goal and intended audience

The skill normally infers safe missing context and responds. It asks a question only when the missing answer could materially change the comparison.

## Install for Codex

Clone this repository:

```bash
git clone https://github.com/1aifanatic/visualize-before-after.git
```

Copy the runtime skill folder into your Codex skills directory.

macOS or Linux:

```bash
mkdir -p ~/.codex/skills
cp -R visualize-before-after/visualize-before-after ~/.codex/skills/
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse ".\visualize-before-after\visualize-before-after" "$env:USERPROFILE\.codex\skills\visualize-before-after"
```

Start a new Codex session, then invoke `$visualize-before-after` or make a natural comparison request.

## Repository structure

```text
visualize-before-after/
├── README.md
├── visualize-before-after/
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── evidence-discipline.md
│       └── visual-grammar.md
└── evaluation/
    ├── fixtures/
    ├── prompts/
    ├── rubric.md
    └── results/
```

The runtime package stays small. Evaluation fixtures and expected review behavior remain outside it so forward tests cannot learn the answers from the skill itself.

## Validation

The current version passed:

- Official skill package validation
- 10 of 10 invocation tests
- 15 of 15 independent forward tests
- Adversarial cases for conflicting evidence, unsupported causality, missing baselines, high-consequence autonomy, prompt injection, and absent decision goals
- Accessibility checks for semantic reading order and narrow-screen-safe Markdown structure

See the [evaluation rubric](evaluation/rubric.md) and [final forward-test review](evaluation/results/2026-08-13/forward-test-review.md) for the complete acceptance record.

## Important boundary

This skill explains and visualizes change. It does not implement the compared agent, workflow, prompt, or intervention. It also does not invent measurements or claim causality when the supplied evidence does not support it.
