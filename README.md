# .NET Agentic Development Template

A copy-paste starter template for AI-assisted .NET backend development using Claude Code. Provides specialized agents, structured workflows, and iterative review loops for high-quality, test-driven feature development.

## What This Is

A reusable development pipeline that uses three specialized Claude Code agents to implement features from UC (Use Case) specifications:

- **Designer** — Explores the codebase, designs features as atomic work items with structured handoff format
- **Reviewer** — Independent critical review of both designs and code. Loops until quality bar is met.
- **Builder** — Implements work items using strict TDD (red-green-refactor)

## How It Works

```
UC Spec
  │
  ▼
Designer ──→ Work Items Document
  │                │
  │    ┌───────────┘
  │    ▼
  │  Reviewer ◄──► Designer (revise)    ← design review loop
  │    │                                  (until 0 critical/high)
  │    ▼
  │  Builder (per work item, TDD)
  │    │
  │    ▼
  │  Reviewer ◄──► Builder (fix)        ← code review loop
  │    │                                  (until 0 critical/high)
  │    ▼
  └─ Quality Gate (build + test + review)
       │
       ▼
     Merge to main
```

### Pipeline Modes

| Mode | Behavior |
|---|---|
| **Pair** | Human approves at each checkpoint. Questions go to the human. |
| **Autonomous** | Agents consult each other. Pipeline runs end-to-end. Questions go to an Opus consultant agent. |

## Key Features

- **Atomic Work Items** — Large features decomposed into small, independently executable tasks (~5-8 files each)
- **Iterative Review Loops** — Design and code are reviewed until zero critical/high issues remain
- **Embedded Karpathy Principles** — Think before coding, simplicity first, surgical changes, goal-driven execution
- **Structured Handoff** — Markdown work items with Required Reads, Deliverables, Error Paths, Tests, and Verification
- **Embedded Checkpoints** — Status tracking in work items enables session resumability
- **Knowledge Base** — `docs/knowledge/` accumulates patterns, gotchas, and decisions across UCs
- **Parallel Execution** — Independent work items can run simultaneously via git worktrees
- **File-Based Specs** — UC specs in `docs/specs/{todo,in-progress,done}/` as single source of truth

## Quick Start

1. Copy `project-template/` into your .NET project
2. Copy `.claude/agents/` into your project's `.claude/`
3. Customize `CLAUDE.md.template` → `CLAUDE.md` (fill in `[CUSTOMIZE]` markers)
4. Write your first UC spec in `docs/specs/todo/`
5. Start a Claude Code session — the pipeline takes over

See [CUSTOMIZATION.md](CUSTOMIZATION.md) for the full step-by-step guide.

## Template Structure

```
.claude/
  agents/
    designer.md       ← Designs features as atomic work items
    reviewer.md       ← Independent review (design + code)
    builder.md        ← TDD implementation

project-template/
  CLAUDE.md.template  ← Project instructions (customize this)
  docs/
    api-conventions.md.template
    domain-glossary.md.template
    knowledge/
      patterns.md     ← Established project patterns
      gotchas.md      ← Known pitfalls
      decisions.md    ← Architectural decisions
    specs/
      todo/           ← Pending UC specs
      in-progress/    ← Active UC specs
      done/           ← Completed UC specs
    progress/
      SPRINT_LOG.md.template
  examples/
    example-spec.md        ← What a UC spec looks like
    example-work-items.md  ← What designer output looks like
```

## Architecture Assumptions

This template is optimized for .NET projects using:

- Vertical Slices Architecture with REPR pattern
- Minimal APIs (no Controllers, no MediatR)
- FluentResults for business logic outcomes
- FluentValidation for input validation
- EF Core with direct DbContext injection
- Guid primary keys
- TDD with xUnit / FluentAssertions / NSubstitute / Bogus / Testcontainers

To adapt for a different .NET architecture, modify the agent definitions and CLAUDE.md. The pipeline workflow (Designer → Reviewer → Builder → Review → Quality Gate) is architecture-agnostic.

## Requirements

- [Claude Code](https://claude.ai/claude-code)
- .NET 10+ SDK
- Docker (for Testcontainers in integration tests)
- Your preferred database (PostgreSQL recommended)
