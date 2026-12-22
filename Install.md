# Install

Pick **one** of the two methods. If you install both in Claude Code, every skill shows up twice.

### Claude Code (plugin)

```bash
claude plugin marketplace add dopeboy0608/skills
claude plugin install dopeboy0608-skills
```

Or inside a session: `/plugin marketplace add dopeboy0608/skills`, then `/plugin install dopeboy0608-skills`, then `/reload-plugins`. In one step: `/plugin install dopeboy0608-skills --marketplace dopeboy0608/skills`.

Plugin skills are namespaced: they show up and run as `/dopeboy0608-skills:feature-analysis`, `/dopeboy0608-skills:feature-strategy`, `/dopeboy0608-skills:fowler-refactor` and `/dopeboy0608-skills:code-organizer`.

### Any agent (npx)

Works with Claude Code, OpenCode, Cursor, Codex, Windsurf and more. Requires **Node.js >= 22.20.0** (`nvm install 22 && nvm use 22`).

```bash
# Interactive: pick skills and agents (installs into the current project)
npx skills@latest add dopeboy0608/skills

# Global: available in every project
npx skills@latest add dopeboy0608/skills -g

# A single skill
npx skills@latest add dopeboy0608/skills --skill fowler-refactor

# A specific agent
npx skills@latest add dopeboy0608/skills --skill code-organizer --agent opencode
```

Skills installed this way run as `/feature-analysis`, `/feature-strategy`, `/fowler-refactor` and `/code-organizer`. In Claude Code, restart the session or run `/reload-skills` after installing.

### Update

```bash
# Plugin
claude plugin marketplace update dopeboy-skills
claude plugin update dopeboy0608-skills

# npx
npx skills@latest update
```

### Uninstall

```bash
# Plugin
claude plugin uninstall dopeboy0608-skills
claude plugin marketplace remove dopeboy-skills

# npx
npx skills@latest remove fowler-refactor
npx skills@latest remove --global code-organizer
```