---
name: ultracode
description: Use when the user asks for ultracode, ultracode mode, Claude Code ultracode-like workflow, many agents, maximum safe parallelism, Codex plugin/runtime orchestration, or broad work that should be decomposed into independent lanes with verification and evidence. Uses native Codex subagents by default and can escalate to local OMX team runtime for durable tmux/worktree execution.
---

# Ultracode Runtime

Ultracode mode is an operational approximation, not a claim that Codex recreates Claude Code internals. The goal is maximum safe parallelism with explicit lane ownership, evidence, adversarial verification, and a concrete done/not-done verdict.

## Mode Selection

- **Direct mode**: Use normal Codex execution when the task is small, sequential, or a single-file edit.
- **Native ultracode mode**: Use Codex subagents for planning, research, evidence gathering, and adversarial review when the task is broad but does not require durable worker state.
- **OMX team mode**: Use the local `omx team` runtime when the user asks for many real workers, durable tmux/worktree execution, lifecycle/status/shutdown behavior, or parallel editing that should not share one worktree.
- **Plan-only mode**: Use before risky implementation, architecture changes, broad refactors, or unclear file ownership.
- **Review mode**: Use after implementation to challenge claims, file collisions, missing tests, and integration risk.

Do not spawn agents for show. If the task cannot be safely parallelized, say so and run the smallest correct workflow.

## Intake Gate

Before editing or launching workers:

1. Restate the intended outcome.
2. Produce a context snapshot: constraints, unknowns, likely touchpoints, and external docs/dependencies that affect correctness.
3. Define acceptance criteria: required commands, expected artifacts, manual QA checks if relevant, and exact done/fail conditions.
4. Decide lane boundaries by file/module ownership.
5. Identify shared files and serialize them into later waves.

If official docs, framework versions, APIs, laws, prices, or other time-sensitive facts affect correctness, gather authoritative evidence before implementation.

## Native Codex Protocol

Use native subagents for independent non-conflicting lanes:

- Planner lane: derive acceptance criteria, lane boundaries, dependency waves, and risks.
- Researcher/evidence lane: verify official docs or external dependency behavior.
- Worker lanes: only for disjoint files/modules, or produce patch plans for the root agent to apply.
- Adversarial verifier lane: challenge worker output, unsupported claims, missing tests, collisions, and integration status.

In native mode, the root agent owns final writes unless separate edit lanes are clearly disjoint. If multiple agents would need the same file, serialize the work or escalate to OMX team mode.

## OMX Runtime Protocol

Use the bundled scripts from the plugin root when a shell runtime is useful:

```bash
scripts/ultracode-doctor
scripts/ultracode-run --mode plan --task "<YOUR TASK>"
scripts/ultracode-run --mode execute --task "<YOUR TASK>"
scripts/ultracode-run --mode review --task "<YOUR TASK>"
```

`ultracode-run` prints an `omx team` command by default. Add `--print-prompt` to print only the prompt, or `--run` to execute the generated `omx team` command.

## Canonical Executor Prompt

Use this wording as the base prompt for execution:

```text
ULTRACODE-style Codex/OMX workflow. Goal: maximize safe parallelism, not theatrical agent count. Before editing, restate the outcome, produce a context snapshot, and define acceptance criteria: required commands, expected artifacts, manual QA checks if relevant, and exact done/fail conditions. Decompose by file/module ownership. Assign each worker a lane boundary before editing. No two workers may edit the same file in the same wave. Shared files require an explicit serialized wave. Prefer isolated worktrees or an explicit ownership ledger if available. If official docs, framework versions, or external dependency behavior affect correctness, dedicate one researcher/evidence lane. Keep one adversarial verification lane for worker outputs, missing tests, integration risk, regressions, file collisions, and final build/test status. Coordinator must report merge order, changed files, command evidence, unresolved risks, and a done/not-done verdict. Task: <YOUR TASK>
```

## Completion Requirements

Finish with:

- lane summary,
- changed files or proposed changes,
- commands run and outputs that matter,
- unresolved risks,
- merge order if multiple lanes produced changes,
- final done/not-done verdict.

Never claim exact Claude Code ultracode reproduction. Say "ultracode-style Codex workflow" or "operational approximation" unless an actual Claude Code ultracode runtime was used and verified separately.
