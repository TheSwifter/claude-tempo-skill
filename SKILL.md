---
name: tempo
description: >
  Manage Tempo (Jira time tracking) worklogs from the CLI.
  Trigger when the user wants to log time, add/update/delete worklogs,
  list hours for a period, or configure Tempo credentials.
  Keywords: tempo, worklog, log time, log hours, time tracking, jira time, worked on.
progressive_disclosure:
  entry_point:
    summary: "Create, list, update, and delete Tempo worklogs via the Tempo REST API v4"
    when_to_use: "When the user wants to log work hours, manage time entries, list their Tempo logs, or set up Tempo credentials for the first time"
    quick_start: "1. Check credentials 2. Resolve issue key → ID 3. Call Tempo API 4. Verify result"
  references:
    - setup.md
    - worklog-operations.md
---

# Tempo Worklog Skill

## Step 1 — Check Credentials (always run first)

```bash
missing=0
for var in TEMPO_API_TOKEN JIRA_ACCOUNT_ID JIRA_SERVER JIRA_API_TOKEN JIRA_EMAIL; do
  if [ -z "${!var}" ]; then
    echo "MISSING: $var"
    missing=$((missing + 1))
  else
    echo "OK:      $var"
  fi
done
[ $missing -gt 0 ] && echo "\n$missing variable(s) missing. Run setup before continuing." || echo "\nAll credentials OK."
```

**If any `MISSING:` line appears** → load `references/setup.md` and guide the user through each missing variable before proceeding.

**If all `OK:`** → continue with the requested operation.

---

## Agent Rules

1. **Run the credential check before every operation** — never attempt an API call with missing credentials.
2. **Resolve issue key → numeric ID before calling Tempo** — Tempo requires `issueId` (integer), not the key string (e.g. `CRSOS-523`).
3. **Enforce the 8h daily limit** — split entries exceeding 28800 seconds across separate days.
4. **Skip weekends by default** — when logging a date range, omit Saturday/Sunday unless the user says otherwise.
5. **Confirm before deleting** — display what will be deleted and wait for explicit confirmation.
6. **Display results as a table** — always summarise date, issue key, time, and worklog ID after any operation.
7. **Default timezone: Europe/Paris** — override only if the user specifies another.

---

## Decision Tree

1. **Log time for one day** → [Single Day](./references/worklog-operations.md#single-day)
2. **Log time for a date range** → [Date Range](./references/worklog-operations.md#date-range-working-days)
3. **List my worklogs** → [List Logs](./references/worklog-operations.md#list-worklogs-by-user)
4. **Fix / update a wrong entry** → [Update](./references/worklog-operations.md#update-worklog)
5. **Delete an entry** → [Delete](./references/worklog-operations.md#delete-worklog)
6. **First-time setup or missing credentials** → [Setup Guide](./references/setup.md)

---

## Tempo API — Quick Reference

| Operation | Method | Endpoint |
|---|---|---|
| Create | POST | `https://api.tempo.io/4/worklogs` |
| List by user | GET | `https://api.tempo.io/4/worklogs/user/{accountId}` |
| List by issue | GET | `https://api.tempo.io/4/worklogs/issue/{issueId}` |
| Update | PUT | `https://api.tempo.io/4/worklogs/{tempoWorklogId}` |
| Delete | DELETE | `https://api.tempo.io/4/worklogs/{tempoWorklogId}` |

**Auth:** `Authorization: Bearer $TEMPO_API_TOKEN`
**Daily limit:** 28800 seconds (8h) per entry
**Date format:** `YYYY-MM-DD`

---

## Jira — Resolve Issue Key → ID

```bash
curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  "$JIRA_SERVER/rest/api/3/issue/PROJ-123" \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['id'])"
```

---

## Navigation

- **[Setup Guide](./references/setup.md)** — Get tokens, find account ID, persist to `~/.zshrc`, verify connectivity
- **[Worklog Operations](./references/worklog-operations.md)** — Full curl patterns for create, list, update, delete, bulk date-range, and error table

---

## Verification Checklist

- [ ] Credential check shows all `OK:`
- [ ] API returned `tempoWorklogId` (create/update) or HTTP `204` (delete)
- [ ] List confirms entry appears or is removed
- [ ] Total hours for the period are correct
