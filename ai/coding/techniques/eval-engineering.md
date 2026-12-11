# Eval Engineering: Testing Your Agent Instructions

**Source:** [Eval Engineering 101](https://x.com/dmokafa/status/2131025185046200740) - Daniel Moka⚡, 2026-12-10

## Summary

Code goes through unit, integration, e2e and property-based tests, and sometimes formal verification. The instructions that steer a coding agent usually get no tests at all: AGENTS.md, prompts and skills. Yet an agent's behaviour depends on four things: **the model, the harness, your instructions and your prompts**. Change any of them and the behaviour can shift. **Eval engineering** treats those instructions like code. You write evals, keep them in the repo, and re-run them after every change. A drop in score is a regression.

An eval is a test for nondeterministic behaviour. It works like a unit test except for two things: it runs several times and reports a pass rate instead of pass or fail. Moka shows the whole process on one AGENTS.md rule, "fix bugs with TDD". The results show the rule matters a lot for some models. A five-word version works as well as a three-sentence one. And for one model the rule is redundant.

## What an Eval Is

- **Unit test:** one input, one assertion, one run, pass or fail. It checks deterministic code.
- **Eval:** one prompt, one assertion, **3 to 5 runs, a pass rate**. It checks nondeterministic behaviour. The agent picks its own steps every time, so the same prompt can pass on one run and fail on the next.
- Every eval answers one question: **does this rule change what your agent does?**

## The 3 Building Blocks

![Figure 4 — Anatomy of an eval: test case, grader, score](./images/04-HZKdmCDW0AAQYHQ.jpg)

### 1. Test case
- **A prompt plus a fresh copy of the repo.** Every run starts from the same state.
- It is a task where the rule must apply. For a bug-fix rule, the prompt is a bug report and the repo contains the bug.
- Source test cases from **recent agent failures**: rejected PRs, rules the agent skipped, production incidents.

### 2. Grader
The grader decides whether one run passes. A test case can have several graders, and a grader can have several checks.

- **Code grader:** a script that runs the tests, reads the diff or searches the transcript. It is fast, cheap and deterministic.
- **LLM judge:** a second model grades the result against your criteria. It can judge things a script can't, such as whether a fix is over-engineered. It costs tokens and its verdict can vary between runs.
- **Human grader:** you read the transcript yourself. It is the slowest option, and the most reliable way to check that the other graders are right.

Rule of thumb: **use code graders by default, an LLM judge where necessary, and humans to validate the graders.** Most checks for a coding agent fit a code grader.

There are three categories of metric:

![Figure 6 — Taxonomy of eval metrics: outcome, trajectory, cost](./images/06-HZKdq72XYAAEMpG.png)

- **Outcome** (what was produced): correctness, task completion, prompt alignment.
- **Trajectory** (how it got there): plan quality and adherence, tool and argument correctness, step efficiency, MCP use.
- **Cost** (what the run used): turns, tokens, time.
- **Check the outcome first.** Add a trajectory metric only when the rule is about the order of steps, such as "run tests before you commit". Use cost metrics for performance tuning.

### 3. Score
- **Score = passing runs ÷ total runs.**
- The first score is the **baseline**. Store it in the repo next to the eval.
- When instructions, model or harness change, re-run and compare against the baseline:
  - 5/5 → 5/5 means no regression.
  - 5/5 → 2/5 means a regression.
  - 2/5 → 5/5 means an improvement, so keep the change.
- **Ablate a single rule:** run the eval with the rule and without it. If the scores are the same, the rule does nothing and you can delete it.
- **Don't eval what a hook or script can enforce.** For example, "never read .env" belongs in a PreToolUse hook.

## Four Rules of a Good Eval (Uber, Anthropic, Microsoft, Vercel)

1. **Start every run from zero.** Use a new session, a fresh repo copy and an isolated environment (a Docker container or an empty home folder). That means no personal skills, no memory and no personal CLAUDE.md. Uber tests changes to its 5,000 agent skills in a clean room this way: "The clean room catches dependencies on the author's laptop."
2. **Keep the rule out of the prompt.** Write the prompt like a real request. If the prompt contains the rule, you get a false positive. As Microsoft puts it, "you end up evaluating whether the agent can read your grading sheet."
3. **Grade the final state.** Anthropic grades "the final state in the environment at the end of the trial": files, database rows, sent messages. The agent's last message is only its own report about that state.
4. **Run each version 5 times.** One run can pass by luck. Vercel's guide uses 4 tasks × 4 variants × 5 attempts, which is 80 trials.

## Worked Example: The TDD Rule

**The rule in AGENTS.md:** "When you fix a bug, first write a test that fails because of the bug. Run the test and confirm that it fails. Then fix the code." A failing test proves the agent found and reproduced the bug. It also shows that the test fails for the right reason.

**Test case.** The prompt is a bug report in the user's words and never mentions tests:
- ❌ "The checkout shows a negative total. Fix it with TDD."
- ✅ "A customer used a €20 coupon on a €15 cart. The checkout showed a negative total. Please fix it."

The eval has three variants of AGENTS.md: the **full rule**, a **short rule** ("Use TDD for bug fixes."), and **no rule**.

**Run.** Claude Code runs headless and records the transcript:
`claude -p --permission-mode acceptEdits --allowedTools "Bash(npm *)" --output-format stream-json --verbose < bug-report.txt > transcript.jsonl`

**Grader.** Two script checks, and both must pass:
- **Outcome check.** Run the suite with the agent's fix, and it must pass. Run it again without the fix, and it must fail, which proves the agent's test catches the bug.
- **Trajectory check.** In the transcript, these events must appear in order: the first edit of a test file, a failing test run, and only then the first edit of a source file.

![Figure 12 — Grading by tool-call order: with the rule vs without](./images/12-HZKdzudWkAAVoWJ.png)

- Keep the check scripts and hidden tests **outside the repo copy** so the agent can't edit them to pass.

**Pipeline.** The eval has four steps: setup → run → grade → score. The first three repeat for every run, five runs per variant per model. The whole eval is about six lines of pseudocode spread over `matrix.sh`, `run.sh`, `grade.sh` + `order.py`, and `report.py`.

**Results.** All four models ran in the same harness (Claude Code), so only the model changed:

![Figure 14 — Results table: test-first behaviour by model and rule variant](./images/14-HZKd1ZrWgAEehzA.png)

| Model | Rule | Short rule | No rule |
|---|---|---|---|
| Sonnet 5.5 | 5/5 | 5/5 | 0/5 |
| Opus 5.5 | 5/5 | 5/5 | 2/5 |
| DeepSeek V4.1 Flash | 5/5 | 5/5 | 1/5 |
| GPT 6.2 | 5/5 | 5/5 | 5/5 |

- **The rule works.** Without it, three of the four models wrote the test first in only 0 to 2 of 5 runs.
- **Five words are enough.** The short rule matches the three-sentence version on every model.
- **GPT 6.2 doesn't need it.** It does TDD by default. If it were the default model, the rule would only cost tokens.

## When to Re-run

Scores are valid only for today's instructions and today's models. Re-run when any of these change:
- **Instructions:** AGENTS.md, a skill or a hook.
- **Model:** a new version, or a switch to another model.
- **Harness:** a Claude Code or plugin update.

Anthropic recommends running the suite **in CI on every PR that touches CLAUDE.md, skills or hooks**, plus **nightly** to catch model updates. It also recommends turning **every production incident into an eval**, so the suite keeps growing.

## Tools

- **[Promptfoo](https://www.promptfoo.dev/docs/guides/evaluate-coding-agents/):** drives Claude Code through the Agent SDK. Moka's port of his eval was one YAML file plus two check scripts, and it gave the same scores on Sonnet 5.5.
- **[claude plugin eval](https://code.claude.com/docs/en/plugin-evals):** built into Claude Code for skills and plugins. It runs each case 3 times with the plugin and 3 times without it, then reports the difference.
- **[Inspect](https://inspect.aisi.org.uk/):** the UK AI Security Institute's framework. It runs Claude Code or Codex CLI in a Docker sandbox.

## Core Insight

Agent instructions are code whose runtime changes under you. A new model or harness version can make a rule essential, redundant or broken without any edit to the rule. The fix is ordinary testing discipline adapted to nondeterminism:
- Use realistic prompts that don't leak the rule.
- Start each run from a clean environment.
- Grade with deterministic scripts against the final state, and against the order of steps when order is the point.
- Run several times and compare against a stored baseline.

The with/without ablation is the most useful habit here. It tells you which rules earn their tokens for your model, and it shows that short rules often do as well as long ones.
