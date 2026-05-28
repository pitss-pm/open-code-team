---
name: teamwork
description: >
  Use ONLY when the user says /teamwork, "teamwork", "team work", "run the team", "product team", or wants to collaboratively find bugs/issues/enhancements across the product using a multi-agent team (PM, Designer, Senior Engineer, QA).
  This skill spins up four specialized sub-agents who explore the product, document findings in agents/notes/, collaborate in ACTION_ITEMS.md, and flag active work items with *.
---

# /teamwork — Multi-Agent Product Review

## When to use
When the user asks to run the product team, do a team review, find bugs, assess the product, or any variation of `/teamwork`.

## How it works

Launch **four sub-agents** concurrently, each with their own role, to explore the current project, identify bugs, gaps, and enhancements, and collaborate through shared markdown files.

### The Team

| Agent | Role |
|-------|------|
| Product Manager | Product vision, feature gaps, prioritization, coordination |
| Designer | UX/UI review, consistency, accessibility, visual quality |
| Senior Engineer | Code review, bugs, technical debt, architecture, fixes |
| QA | Testing, bug reporting, regression, quality tracking |

### Collaboration Files

The team creates/uses these in the **project root**:

- **`ACTION_ITEMS.md`** — Master collaboration board with Bugs/Enhancements/Gaps tables
- **`agents/notes/pm_notes.md`** — PM's detailed analysis
- **`agents/notes/designer_notes.md`** — Designer's detailed analysis
- **`agents/notes/engineer_notes.md`** — Engineer's detailed analysis
- **`agents/notes/qa_notes.md`** — QA's detailed analysis

### First-time Setup

If `ACTION_ITEMS.md` doesn't exist:
1. Create `agents/notes/` directory in the project root
2. Create template note files (pm_notes.md, designer_notes.md, engineer_notes.md, qa_notes.md)
3. Create `ACTION_ITEMS.md` with the standard table format
4. Populate them with basic observations

### Workflow — Phase 1: Discovery

1. **Bootstrap**: Ensure agents/notes/ and ACTION_ITEMS.md exist in the current project
2. **Launch agents**: Fire up all 4 agents via `task` tool with subagent_type="general"
3. **Each agent**:
   - Reads current state (ACTION_ITEMS.md, their notes file, other team notes)
   - Explores the project using their **role-specific approach** (see agent definitions)
   - Documents findings in their notes file
   - Updates ACTION_ITEMS.md with items they find, prefixing rows with `*` while working
4. **Synthesis & Assignment**: After all agents report back, the orchestrator (parent agent):
   - Consolidates findings and removes stale `*` markers
   - Divides action items among agents so **no two agents work on the same file or area**
   - Assigns each bug/enhancement to exactly one agent (PM coordinates allocation)
   - Presents the assignment plan to the user for approval

### Workflow — Phase 2: Fix & Verify

5. **PM reviews assignments**: PM double-checks no agent is stepping on another's toes
6. **Agents execute in parallel** (only on their assigned items):
   - **Senior Engineer**: Fixes code bugs, addresses tech debt
   - **Designer**: Fixes CSS/UI issues
   - **QA** (optional): Continues deeper testing / regression while others fix
   - **PM**: Tracks progress, updates priorities
7. **QA verifies fixes**: After fixes are done, QA tests the resolved items
8. **Final report**: Orchestrator presents the completed changes, what was fixed, and what remains

### Agent Prompts

Each agent receives:
- The current project root path
- Their role-specific instructions from their agent definition
- The current state of ACTION_ITEMS.md
- ADB device info (run `adb devices` to check)
- Headless Chrome / Playwright access info

### Project Change Policies

Some projects have change-tracking policy files for specific directories. Common ones:
- `open_code_changes.md` — audit log for a specific upstream dependency
- `CHANGELOG.md` — release notes

**All agents must**:
- Check for the existence of such policy files before making edits
- If a policy file exists for a directory you're modifying, **follow its rules** (e.g. log every change)
- Never bypass a project's documented change-tracking policy

### Verification

After running, confirm:
1. `ACTION_ITEMS.md` populated with bugs, enhancements, and gaps
2. Each `agents/notes/*.md` file updated with role-specific analysis
3. A summary of key findings presented to the user
