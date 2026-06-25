# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Qiushi (求是, "Seek Truth") is an **ethical constraint skill** for AI coding agents. It encodes the "Eight Honors and Eight Disgraces" — a set of behavioral rules that ensure coding agents follow rigorous engineering practices: query before guessing, confirm before assuming, test before claiming success, and understand before modifying.

This repo is designed to be installed as an AgentSkill in OpenClaw, Claude Code, or any compatible agent system that supports SKILL.md conventions.

## Repository Structure

```
skill-qiushi/
├── SKILL.md          # Core skill definition (loaded by the agent)
├── CLAUDE.md         # This file — guidance for contributors
├── README.md         # Human-facing documentation
├── LICENSE           # MIT
├── .gitignore
└── .openclaw/        # Skill metadata registry
```

## Skill Architecture

The skill is stateless — it acts as a constraint layer on top of the agent's existing coding behavior. It does not:

- Execute scripts
- Call external APIs
- Require dependencies
- Modify files

It only injects behavioral rules into the agent's context window. Each rule follows a consistent pattern:

```
触发 → 行为 → 失败模式 (Trigger → Action → Failure Mode)
```

## Editing Guidelines

- Keep the eight rules atomic and non-overlapping
- Each rule must have a clear trigger condition
- Failure modes should be concrete and recognizable
- The self-check checklist must stay in sync with the eight rules
- No external dependencies — the skill must work with zero install
