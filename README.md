# open-code-team

A multi-agent product review skill for [opencode](https://opencode.ai). Spins up a team of four AI agents (PM, Designer, Senior Engineer, QA) to collaboratively find bugs, gaps, and enhancements in any project.

## Team

| Agent | Role |
|-------|------|
| **Product Manager** | Product vision, feature gaps, prioritization, coordination |
| **Designer** | UX/UI review, consistency, accessibility, visual quality |
| **Senior Engineer** | Code review, bugs, technical debt, architecture, fixes |
| **QA** | Testing, bug reporting, regression, quality tracking |

## Installation

### Option 1: Per-project (recommended)

Clone or copy this repo into your project:

```bash
# From your project root:
git clone https://github.com/your-org/open-code-team.git .opencode/skills/teamwork
```

Or copy manually:

```bash
xcopy /E /I path\to\open-code-team\.opencode your-project\.opencode
```

Add to your project's `opencode.jsonc`:

```json
{
  "command": {
    "teamwork": {
      "description": "Run product team review across the codebase.",
      "prompt": "Run the full product team workflow from the teamwork skill. Ensure agents/notes/ and ACTION_ITEMS.md exist, then launch all 4 sub-agents (product-manager, designer, senior-engineer, qa) concurrently. Have them explore, document, collaborate in ACTION_ITEMS.md using * for active items, then synthesize."
    }
  },
  "skills": {
    "paths": [".opencode/skills"]
  },
  "agent": {
    "product-manager": { "mode": "subagent", "permission": { "read": "allow", "edit": "ask", "bash": "ask" } },
    "designer": { "mode": "subagent", "permission": { "read": "allow", "edit": "ask", "bash": "ask" } },
    "senior-engineer": { "mode": "subagent", "permission": { "read": "allow", "edit": "allow", "bash": "allow" } },
    "qa": { "mode": "subagent", "permission": { "read": "allow", "edit": "ask", "bash": "ask" } }
  }
}
```

**Restart opencode** after editing config.

### Option 2: Global (all projects)

Copy the skill and agents to the global opencode config:

```bash
# Windows (PowerShell)
Copy-Item -Recurse ".opencode\skills\teamwork" "$env:USERPROFILE\.config\opencode\skills\teamwork"
Copy-Item ".opencode\agents\*.md" "$env:USERPROFILE\.config\opencode\agents\"
```

Then add the command to `~/.config/opencode/opencode.jsonc` (see above).

**Restart opencode** after editing config.

## Usage

1. Open your project in opencode
2. Run: `/teamwork`
3. The four agents will:
   - Explore your codebase
   - Test via headless Chrome / ADB (if available)
   - Document findings in `agents/notes/`
   - Collaborate via `ACTION_ITEMS.md`
   - Prefix active work items with `*`
4. After the review, check `ACTION_ITEMS.md` for the consolidated list

## Files

```
your-project/
├── opencode.jsonc              # Config (add command, skills path, agents)
├── ACTION_ITEMS.md             # Generated — collaboration board
├── agents/
│   └── notes/
│       ├── pm_notes.md         # Generated — PM findings
│       ├── designer_notes.md   # Generated — Designer findings
│       ├── engineer_notes.md   # Generated — Engineer findings
│       └── qa_notes.md         # Generated — QA findings
└── .opencode/
    ├── skills/teamwork/SKILL.md
    └── agents/
        ├── product-manager.md
        ├── designer.md
        ├── senior-engineer.md
        └── qa.md
```
