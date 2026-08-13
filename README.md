# Visualize Before & After

See what changed, why it matters, and what is still uncertain.

This is a reusable instruction set for Codex, also called a skill. It compares two versions, a current process and a proposal, or two different options. It explains the result in clear language.

**You do not need to know how to code.**

## Start here

### 1. Install the skill

You need [Node.js](https://nodejs.org/) because it provides the installer used below. If you are unsure whether you have it, open **PowerShell** on Windows or **Terminal** on Mac or Linux and run:

```bash
npx --version
```

If you see a version number, you are ready. If you see an error, install the current **LTS** version of Node.js, reopen PowerShell or Terminal, and continue.

Copy this command and press Enter:

```bash
npx --yes skills add 1aifanatic/visualize-before-after --skill visualize-before-after --global --agent codex --yes --copy
```

This copies only the skill's instruction files from this public GitHub page into Codex's shared skills folder on your computer. The word `global` means the skill will be available in every Codex project. It does not change your documents or projects.

### 2. Restart Codex

Close Codex completely and open it again. Start a new conversation.

### 3. Try it

Attach or paste the two things you want to compare. Then say:

```text
Use $visualize-before-after to compare these.
Explain what changed in simple language.
```

That is all you need.

## What can I compare?

You can compare almost anything with a meaningful difference.

- An old document and a revised document
- An old prompt and a new prompt
- A manual process and a proposed AI agent
- Two possible workflows
- Prompt A and Prompt B
- A product or process before and after a change

## Ready-to-use examples

### Show what changed

Attach the earlier and revised files, then paste:

```text
Use $visualize-before-after to show what changed between these files.
Explain the important differences, trade-offs, and anything that stayed the same.
```

### Explain a proposed AI agent

Attach the agent proposal, then paste:

```text
Use $visualize-before-after to show how this proposed agent could change our current process.
Write it for a business manager. Clearly label assumptions, risks, and expected results.
```

You can still use this when you do not have a written description of the current process. The skill will infer only a safe, limited starting point and tell you what it assumed.

### Choose between two options

Attach or paste Option A, Option B, and what matters to you. Then paste:

```text
Use $visualize-before-after to compare Option A and Option B.
Our goal is: <write your goal here>.
Show the trade-offs and recommend the option that best fits this goal.
```

Example goal: `Keep human approval for payments above $10,000.`

## What will Codex show me?

The comparison normally shows:

1. The starting state or first option
2. The new state or second option
3. The important changes
4. Benefits, problems, and trade-offs
5. Important things that did not change
6. Assumptions and risks
7. What should be tested next

## How does it avoid misleading claims?

Important statements receive a simple evidence label:

- **Observed**: directly shown by the files or information you supplied
- **Inferred**: a reasonable conclusion based on a clearly stated assumption
- **Projected**: something expected in the future but not proven yet
- **Unresolved**: the available information cannot support a clear answer

The skill does not assume that the new option is better. It can show improvements, regressions, mixed results, unchanged areas, and uncertainty.

It also avoids inventing time savings, cost savings, performance numbers, or causal claims.

## A small example

Imagine you provide a proposal for an AI support-triage agent but no current-process document.

The skill may show:

- **Current process:** People probably read and route incoming requests (**Inferred**)
- **Proposed process:** The agent is designed to classify and route requests (design is **Observed**; future operation is **Projected**)
- **Possible change:** Less routine sorting work (**Projected**)
- **Risk:** Important cases could be routed incorrectly (**Projected**)
- **Validate next:** Test routing accuracy and human-review controls

It will not invent a claim such as "this saves 40%" unless real evidence supports it.

## If the install command does not work

### "npx is not recognized"

Install the current **LTS** version of [Node.js](https://nodejs.org/), reopen PowerShell or Terminal, and run the install command again.

### The skill does not appear in Codex

Close Codex completely, reopen it, and start a new conversation.

### Confirm that it installed

Run:

```bash
npx --yes skills list --global --agent codex
```

Look for `visualize-before-after` in the list.

## For reviewers and contributors

The runtime skill is in [`visualize-before-after/`](visualize-before-after/). Its test cases are separate so the skill cannot learn the expected answers.

- [Evaluation rubric](evaluation/rubric.md)
- [Final test review: 15 of 15 passed](evaluation/results/2026-08-13/forward-test-review.md)

The skill explains and visualizes change. It does not implement the agent, workflow, prompt, or process being compared.
