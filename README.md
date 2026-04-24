# hermes-langmem-memory-architecture-upgrade

A shareable Hermes skill for upgrading the bundled LangMem provider from a basic memory hookup into a structured local memory architecture.

## What it covers

- typed profile lane
- provenance metadata
- debounced background sync
- retrieval reranking
- episodic memory lane
- deterministic eval harness
- reviewed procedural-memory workflow stub

## Who it's for

Hermes users who already have the LangMem provider wired into their repo and want a more inspectable, testable, and disciplined memory system.

## Install

Copy this skill into:

```bash
~/.hermes/skills/software-development/hermes-langmem-memory-architecture-upgrade/
```

Then load it by name:

```text
hermes-langmem-memory-architecture-upgrade
```

## Main files

- `SKILL.md`
- `references/architecture.md`
- `references/test-matrix.md`
- `templates/langmem-eval-rubric.md`
- `templates/langmem-procedural-memory-loop.md`

## Assumption

This skill assumes a Hermes repo with the bundled LangMem provider already present. It is an implementation recipe, not a drop-in package.
