# Claude Tempo Skill

A [Claude Code](https://claude.ai/code) skill for managing **Tempo** (Jira time tracking) worklogs directly from your terminal — no browser needed.

## What It Does

- **Log time** on any Jira issue for a single day or a date range
- **List your worklogs** for any period
- **Update** incorrect entries
- **Delete** entries
- **First-time setup** — guides you through credential configuration if anything is missing

---

## Installation

```bash
npx skills add https://github.com/TheSwifter/claude-tempo-skill -g -y
```

---

## Requirements

The skill checks for these environment variables on every invocation and walks you through setup if any are missing:

| Variable | Description |
|---|---|
| `TEMPO_API_TOKEN` | Tempo API token (Apps → Tempo → Settings → API Integration) |
| `JIRA_ACCOUNT_ID` | Your Jira account ID (e.g. `712020:xxxx-xxxx`) |
| `JIRA_SERVER` | Your Jira instance URL (e.g. `https://yourcompany.atlassian.net`) |
| `JIRA_API_TOKEN` | Jira REST API token |
| `JIRA_EMAIL` | Your Jira login email |

Add them to your `~/.zshrc` or `~/.bashrc`:

```bash
export TEMPO_API_TOKEN="your-tempo-token"
export JIRA_ACCOUNT_ID="712020:xxxx-xxxx-xxxx-xxxx"
export JIRA_SERVER="https://yourcompany.atlassian.net"
export JIRA_API_TOKEN="your-jira-token"
export JIRA_EMAIL="you@company.com"
```

---

## Example Prompts

### Log time — single day

```
Log 8h on PROJ-123 for today
```
```
Add 4h worklog on PROJ-456 for April 10
```
```
I worked on PROJ-789 yesterday, log 8 hours
```

### Log time — date range

```
From April 7 to April 13, log 8h per day on PROJ-123
```
```
Add work logs for PROJ-456 all this week, 8h each day
```
```
Log 8h/day on PROJ-123 from 2026-04-01 to 2026-04-30
```

### List worklogs

```
Show my Tempo logs for April
```
```
List my hours this week
```
```
How many hours did I log in March?
```
```
Show all worklogs for PROJ-123 this month
```

### Update a log

```
Fix the worklog on PROJ-123 from April 10 — change it to 4h
```
```
Update my time entry on PROJ-456 on April 3 to 6h
```

### Delete a log

```
Delete the 8h entry on PROJ-123 from April 3
```
```
Remove the wrong worklog on PROJ-456 from last Monday
```

### First-time setup

```
Set up my Tempo credentials
```
```
Configure Jira time tracking
```

---

## How It Works

1. **Credential check** — runs a bash script to verify all env vars are set; guides setup if any are missing
2. **Issue resolution** — automatically resolves Jira issue keys (e.g. `PROJ-123`) to numeric IDs required by the Tempo API
3. **API calls** — uses the [Tempo REST API v4](https://apidocs.tempo.io/) with your token
4. **Constraints enforced automatically**:
   - Max **8h (28800s)** per entry (Tempo daily limit)
   - **Weekends skipped** by default for date ranges
   - **Europe/Paris timezone** used by default

---

## File Structure

```
claude-tempo-skill/
├── SKILL.md                      # Skill entry point (loaded by Claude Code)
└── references/
    ├── _index.md                 # Reference navigation index
    ├── setup.md                  # Credential configuration guide
    └── worklog-operations.md     # Full CRUD API patterns with error table
```

---

## Compatibility

Works with any AI agent that supports the [skills standard](https://skills.sh):

- Claude Code
- Cursor
- GitHub Copilot
- Gemini CLI
- OpenCode
- and more

---

## License

MIT
