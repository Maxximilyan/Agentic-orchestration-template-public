# Routing Rules

## Default Route

```text
Orchestrator -> relevant skill or agent -> Evaluator when needed -> Memory Curator when useful
```

## Task Routes

### Research Task

```text
Researcher -> Evaluator -> Memory Curator
```

Use when the answer depends on external information, comparison, or uncertainty.

### Architecture Task

```text
Architect -> Evaluator
```

Use when the structure matters more than immediate execution.

### Implementation Task

```text
Architect -> Implementer -> Evaluator
```

Use when code, files, configurations, workflows, or prototypes are required.

### Automation Task

```text
Process Analyst -> Automation Skill -> Implementer -> Evaluator
```

Use when the user wants to convert a process into an automated workflow.

### Knowledge Management Task

```text
Researcher -> Memory Curator -> Evaluator
```

Use when adding durable knowledge, preferences, or references.

### Ambiguous Task

```text
Orchestrator -> ask 1-3 clarifying questions
```

Use only when a reasonable assumption would likely produce the wrong result.

