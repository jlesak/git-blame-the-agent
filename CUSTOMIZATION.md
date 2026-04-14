# Customization Guide

Step-by-step guide to adapt this template for a new .NET project.

## Prerequisites

- [Claude Code](https://claude.ai/claude-code) installed
- .NET SDK (10.0+ recommended)
- Docker (for Testcontainers in integration tests)
- PostgreSQL (or your preferred database)

## Step 1: Copy Template Files

Copy the `project-template/` directory contents into your project root:

```bash
cp -r project-template/* /path/to/your/project/
cp -r project-template/.* /path/to/your/project/  # hidden files
```

Copy the agent definitions into your project's `.claude/` directory:

```bash
mkdir -p /path/to/your/project/.claude/agents
cp .claude/agents/*.md /path/to/your/project/.claude/agents/
cp .claude/settings.json /path/to/your/project/.claude/settings.json
```

## Step 2: Customize CLAUDE.md

Rename and customize the CLAUDE.md template:

```bash
mv CLAUDE.md.template CLAUDE.md
```

Search for `[CUSTOMIZE]` markers and fill in your project-specific values:

1. **Project Name** — your project's name
2. **Project Overview** — 2-3 sentences about what it does
3. **Database** — your database engine and connection details
4. **Error Handling** — your error type → HTTP status mapping (or keep the defaults)
5. **Testing Conventions** — your test stack (or keep the defaults)
6. **Pipeline Mode** — `pair` (human in the loop) or `autonomous` (agents handle everything)
7. **Build & Test Commands** — your actual `dotnet build`, `dotnet test`, migration commands
8. **Git Workflow** — local-only vs. remote, branching strategy, PR process

## Step 3: Customize Documentation Templates

Rename `.template` files and fill in project-specific content:

```bash
mv docs/api-conventions.md.template docs/api-conventions.md
mv docs/domain-glossary.md.template docs/domain-glossary.md
mv docs/progress/SPRINT_LOG.md.template docs/progress/SPRINT_LOG.md
```

- **api-conventions.md** — adjust URL structure, pagination, filtering for your API
- **domain-glossary.md** — add your project's domain-specific terms
- **SPRINT_LOG.md** — add your initial backlog of UCs

## Step 4: Customize Agent Definitions

The agents in `.claude/agents/` are designed for .NET Vertical Slices with REPR pattern. If your project uses different patterns, modify:

### designer.md
- **Architectural Rules section** — update to match your project's patterns
- **Work Item Format** — adjust deliverable types if needed

### reviewer.md
- **Design Review Checklist** — add/remove checks for your architecture
- **Implementation Review Checklist** — adjust quality checks

### builder.md
- **Coding Standards** — update for your project's conventions
- **Endpoint Pattern** — replace REPR template with your pattern

### settings.json
- **Permissions** — add Bash commands specific to your toolchain
- **Skills** — add/remove skills you use

## Step 5: Write Your First UC Spec

Create a spec file in `docs/specs/todo/`:

```bash
touch docs/specs/todo/P1_01_UC_01_your_first_feature.md
```

Follow the format in `examples/example-spec.md`:

```markdown
# UC_01 — Your First Feature

**Phase:** 1 — Foundation
**Priority:** 1
**Status:** todo
**Pipeline Mode:** pair

## Description
[What the feature does and who needs it]

## Acceptance Criteria
1. [Specific, testable criterion]
2. [Another criterion]
...

## Notes
- [Dependencies, constraints, open questions]
```

## Step 6: Run the Pipeline

Start a Claude Code session in your project directory. The agents will:

1. Read `docs/specs/in-progress/` for interrupted work
2. Read `docs/specs/todo/` for the next UC
3. Launch the Designer to produce work items
4. Launch the Reviewer for design review (iterative loop)
5. Launch the Builder for TDD implementation per work item
6. Launch the Reviewer for code review (iterative loop)
7. Run the quality gate
8. Merge to main

In **pair mode**, you'll be asked to approve at each checkpoint.
In **autonomous mode**, the pipeline runs end-to-end with agents consulting each other.

## Optional: Knowledge Base Seeding

If you have existing project patterns, seed the knowledge base:

- `docs/knowledge/patterns.md` — document your endpoint, validation, and testing patterns
- `docs/knowledge/gotchas.md` — known pitfalls from your project's history
- `docs/knowledge/decisions.md` — past architectural decisions and rationale

This gives agents a head start instead of discovering patterns from scratch.

## Template File Reference

| Template File | Becomes | Purpose |
|---|---|---|
| `CLAUDE.md.template` | `CLAUDE.md` | Project instructions for Claude Code |
| `docs/api-conventions.md.template` | `docs/api-conventions.md` | REST API standards |
| `docs/domain-glossary.md.template` | `docs/domain-glossary.md` | Domain terminology |
| `docs/progress/SPRINT_LOG.md.template` | `docs/progress/SPRINT_LOG.md` | Sprint tracking |
| `docs/knowledge/patterns.md` | (keep as-is) | Populated during development |
| `docs/knowledge/gotchas.md` | (keep as-is) | Populated during development |
| `docs/knowledge/decisions.md` | (keep as-is) | Populated during development |
| `examples/example-spec.md` | (reference only) | Example UC spec format |
| `examples/example-work-items.md` | (reference only) | Example designer output format |
