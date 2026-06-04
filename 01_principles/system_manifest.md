# Personal Agentic System Manifest

## Purpose

Create a personal system of agents, skills, knowledge, memory, and evaluation loops that helps solve tasks in a way that adapts to the user's context and working style.

## Operating Principles

- Understand the task before choosing agents.
- Convert repeated work into skills.
- Convert mistakes into eval cases.
- Convert stable preferences into memory.
- Keep decisions explicit and reviewable.
- Prefer small reliable loops over large opaque automation.
- Treat orchestration as a product, not a pile of prompts.

## Learning Loop

```text
Input task
-> classify task
-> select skills and agents
-> execute
-> critique output
-> record what happened
-> update memory, skills, or evals
```

## Karpathy-Style Progression

1. Manual mode: solve tasks by hand and write down good examples.
2. Assisted mode: let the system suggest agents, skills, and next steps.
3. Harness mode: run tasks through repeatable scenarios.
4. Eval mode: compare outputs against rubrics and expected behavior.
5. Improvement mode: update skills, memory, and routing rules based on failures.

## Non-Goals

- Do not start with a complex autonomous framework before workflows are clear.
- Do not let memory become an unstructured dump.
- Do not add agents unless they have distinct responsibility.
- Do not treat "multi-agent" as automatically better than one good agent with tools.

