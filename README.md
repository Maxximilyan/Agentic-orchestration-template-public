# Agentic Orchestration Template

This repository is a public starter template for building a personal operating system for AI agents, skills, memory, orchestration, harnesses, and eval-driven self-improvement.

## Goal

Help builders organize an evolving agentic system that can understand a task, choose the right skills and agents, execute the work, evaluate the result, and update knowledge over time.

## Core Loop

```text
Task -> Routing -> Execution -> Evaluation -> Memory Update -> Skill Update
```

## Directory Map

```text
00_inbox/          Raw ideas, notes, links, prompts, and unprocessed systems.
01_principles/     Operating principles, manifest, decision rules.
02_knowledge/      Curated knowledge about agents, orchestration, memory, RAG, tools.
03_skills/         Reusable capabilities with triggers, process, examples, and tests.
04_agents/         Agent role definitions and responsibilities.
05_orchestration/  Routing rules, task taxonomy, agent graphs, escalation logic.
06_harness/        Scenario runners, fixtures, outputs, and test environments.
07_evals/          Evaluation cases, rubrics, scorecards, regression tests.
08_memory/         User profile, preferences, recurring patterns, decisions, corrections.
09_projects/       Concrete projects that use the shared system.
10_playground/     Experiments and prototypes.
11_logs/           Run logs, decisions, observations, failures.
12_references/     External articles, papers, frameworks, and saved resources.
scripts/           Utilities for maintenance, parsing, indexing, and automation.
```

## First Principle

Do not automate unclear thinking. First make the process visible, then make it repeatable, then make it autonomous.

## How To Use This Template

1. Create a new repository from this template.
2. Replace the example memory files in `08_memory/` with your own working preferences.
3. Add 5-10 real tasks to `06_harness/scenarios/`.
4. Turn repeated workflows into skills in `03_skills/`.
5. Convert failures into eval cases in `07_evals/`.
6. Keep routing rules in `05_orchestration/` explicit and reviewable.

## Public Example Note

This repository contains example memory and decision files to show the intended structure. Before using it for private work, review `08_memory/` and replace placeholders with your own context.
