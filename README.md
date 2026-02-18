# Agentic Coding Commands

This repository contains reusable agentic coding commands for building and maintaining high-quality software systems.

The command set is designed to improve:

- architecture decisions and system boundaries
- backend implementation quality and reliability
- frontend structure, consistency, and maintainability

## Goals

- reduce ambiguity before implementation
- enforce clear specs and review checkpoints
- standardize delivery quality across projects

## Current Scope

- command prompts and directives for spec creation
- project planning and implementation gates
- documentation and workflow standards

## Suggested Repository Layout

```
commands/
  spec-creator.md
  architecture-*.md
  backend-*.md
  frontend-*.md
examples/
docs/
```

## Usage

1. Copy or reference a command file in your coding session.
2. Provide the feature/context details.
3. Let the agent execute the command workflow and produce artifacts.

## Contribution Guidelines

- keep commands deterministic and testable
- avoid vague instructions and placeholders
- include explicit verification and review gates

