# Tempo Worklog Operations — Full Reference

All examples assume env vars are set: `TEMPO_API_TOKEN`, `JIRA_ACCOUNT_ID`, `JIRA_SERVER`, `JIRA_API_TOKEN`, `JIRA_EMAIL`.

---

## Resolve Issue Key → Numeric ID

Tempo requires the numeric `issueId`, not the key string (e.g. `CRSOS-523`).

```bash
get_issue_id() {
  curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
    "$JIRA_SERVER/rest/api/3/issue/$1" \
    | python3 -c "import json,sys; print(json.load(sys.stdin)['id'])"
}

ISSUE_ID=$(get_issue_id "CRSOS-523")
```

---

## Create Worklog

```bash
curl -s -X POST "https://api.tempo.io/4/worklogs" \
  -H "Authorization: Bearer $TEMPO_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{
    \"issueId\": $ISSUE_ID,
    \"timeSpentSeconds\": 28800,
    \"startDate\": \"2026-04-14\",
    \"startTime\": \"09:00:00\",
    \"authorAccountId\": \"$JIRA_ACCOUNT_ID\",
    \"description\": \"Optional comment\"
  }" | python3 -c "
import json, sys
d = json.load(sys.stdin)
if 'tempoWorklogId' in d:
    print('Created:', d['tempoWorklogId'])
else:
    print('Error:', d.get('errors'))
"
```

**Key constraints:**
- `timeSpentSeconds` max: **28800** (8h). For more than 8h, create multiple entries on separate days.
- `startDate` format: `YYYY-MM-DD`
- `startTime` format: `HH:MM:SS`

---

## List Worklogs (by user)

```bash
curl -s "https://api.tempo.io/4/worklogs/user/$JIRA_ACCOUNT_ID?from=2026-04-01&to=2026-04-30&limit=100" \
  -H "Authorization: Bearer $TEMPO_API_TOKEN" | python3 -c "
import json, sys
data = json.load(sys.stdin)
logs = sorted(data['results'], key=lambda x: x['startDate'])
total_s = sum(w['timeSpentSeconds'] for w in logs)
print(f'{'ID':<10} {'Date':<12} {'Issue ID':<12} {'Time'}')
print('-' * 45)
for w in logs:
    h = w['timeSpentSeconds'] // 3600
    m = (w['timeSpentSeconds'] % 3600) // 60
    t = f'{h}h' + (f' {m}m' if m else '')
    print(f\"{w['tempoWorklogId']:<10} {w['startDate']:<12} {str(w['issue']['id']):<12} {t}\")
print(f'\nTotal: {total_s//3600}h {(total_s%3600)//60}m — {len(logs)} entries')
"
```

---

## List Worklogs (by issue)

```bash
curl -s "https://api.tempo.io/4/worklogs/issue/$ISSUE_ID?from=2026-04-01&to=2026-04-30&limit=100" \
  -H "Authorization: Bearer $TEMPO_API_TOKEN" | python3 -c "
import json, sys
data = json.load(sys.stdin)
for w in sorted(data['results'], key=lambda x: x['startDate']):
    h = w['timeSpentSeconds'] // 3600
    print(f\"{w['tempoWorklogId']} | {w['startDate']} | {h}h | {w['author']['accountId'][:16]}...\")
"
```

---

## Update Worklog

```bash
WORKLOG_ID=831640  # tempoWorklogId from list

curl -s -X PUT "https://api.tempo.io/4/worklogs/$WORKLOG_ID" \
  -H "Authorization: Bearer $TEMPO_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{
    \"issueId\": $ISSUE_ID,
    \"timeSpentSeconds\": 14400,
    \"startDate\": \"2026-04-14\",
    \"startTime\": \"09:00:00\",
    \"authorAccountId\": \"$JIRA_ACCOUNT_ID\"
  }" | python3 -c "
import json, sys
d = json.load(sys.stdin)
print('Updated:', d.get('tempoWorklogId'), '— time:', d.get('timeSpentSeconds','?'), 's')
"
```

---

## Delete Worklog

```bash
WORKLOG_ID=831640

HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" \
  -X DELETE "https://api.tempo.io/4/worklogs/$WORKLOG_ID" \
  -H "Authorization: Bearer $TEMPO_API_TOKEN")

[ "$HTTP_CODE" = "204" ] && echo "Deleted." || echo "Failed (HTTP $HTTP_CODE)"
```

---

## Bulk Log (date range, working days only)

```bash
ISSUE_ID=$(curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  "$JIRA_SERVER/rest/api/3/issue/PROJ-123" | python3 -c "import json,sys; print(json.load(sys.stdin)['id'])")

python3 -c "
from datetime import date, timedelta
start = date(2026, 4, 7)
end   = date(2026, 4, 13)
d = start
while d <= end:
    if d.weekday() < 5:
        print(d.isoformat())
    d += timedelta(days=1)
" | while read day; do
  result=$(curl -s -X POST "https://api.tempo.io/4/worklogs" \
    -H "Authorization: Bearer $TEMPO_API_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"issueId\":$ISSUE_ID,\"timeSpentSeconds\":28800,\"startDate\":\"$day\",\"startTime\":\"09:00:00\",\"authorAccountId\":\"$JIRA_ACCOUNT_ID\"}")
  id=$(echo $result | python3 -c "import json,sys; d=json.load(sys.stdin); print(d.get('tempoWorklogId','ERROR: '+str(d.get('errors',''))))")
  echo "$day => worklogId: $id"
done
```

---

## Common Errors

| Error | Cause | Fix |
|---|---|---|
| `Issue id cannot be null` | Passed issue key string instead of numeric ID | Resolve key → ID first |
| `Xh exceeds daily limit of 8h` | `timeSpentSeconds` > 28800 | Split across multiple days |
| `HTTP 401` | Invalid or missing `TEMPO_API_TOKEN` | Re-check token in `~/.zshrc` |
| `HTTP 404` on delete | Wrong `tempoWorklogId` | List logs first to confirm ID |
