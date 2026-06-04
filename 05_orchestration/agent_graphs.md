# Agent Graphs

Agent graphs describe repeatable routes through the system.

## Simple Build Graph

```text
User task
-> Orchestrator
-> Architect
-> Implementer
-> Evaluator
-> Memory Curator
```

## Research-To-Skill Graph

```text
User task
-> Researcher
-> Architect
-> Skill draft
-> Eval case
-> Memory Curator
```

## Failure Improvement Graph

```text
Failure
-> Evaluator
-> Root cause
-> Skill update or routing update
-> Regression eval
-> Memory Curator
```

