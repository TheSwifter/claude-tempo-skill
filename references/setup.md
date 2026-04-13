# Tempo Skill — First-Time Setup

Follow these steps to configure all required credentials. You only need to do this once.

---

## Step 1 — Get a Tempo API Token

1. In Jira, click **Apps** in the top navigation
2. Open **Tempo** → **Settings**
3. Go to **API Integration**
4. Click **New Token**, give it a name, copy the token

---

## Step 2 — Get a Jira API Token

1. Go to: https://id.atlassian.com/manage-profile/security/api-tokens
2. Click **Create API token**
3. Give it a label (e.g. "CLI"), copy the token

---

## Step 3 — Find Your Jira Account ID

Run this (replace with your email and Jira server URL):

```bash
curl -s -u "your@email.com:YOUR_JIRA_API_TOKEN" \
  "https://yourcompany.atlassian.net/rest/api/3/myself" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print('accountId:', d['accountId'])"
```

---

## Step 4 — Save Everything to ~/.zshrc

Add these lines to `~/.zshrc`:

```bash
# Jira / Tempo
export JIRA_EMAIL="your@email.com"
export JIRA_SERVER="https://yourcompany.atlassian.net"
export JIRA_API_TOKEN="your-jira-api-token"
export JIRA_ACCOUNT_ID="712020:xxxx-xxxx-xxxx-xxxx"
export TEMPO_API_TOKEN="your-tempo-api-token"
```

Then reload:

```bash
source ~/.zshrc
```

---

## Step 5 — Configure jira-cli (optional but recommended)

```bash
mkdir -p ~/.config/.jira
cat > ~/.config/.jira/.config.yml << EOF
installation: cloud
server: https://yourcompany.atlassian.net
login: your@email.com
project: YOURPROJECT
EOF
```

---

## Verify Setup

```bash
echo "Tempo token: ${TEMPO_API_TOKEN:0:8}..."
echo "Account ID:  $JIRA_ACCOUNT_ID"
echo "Jira server: $JIRA_SERVER"

# Test Tempo API connectivity
curl -s "https://api.tempo.io/4/worklogs/user/$JIRA_ACCOUNT_ID?from=$(date +%Y-%m-01)&to=$(date +%Y-%m-%d)&limit=5" \
  -H "Authorization: Bearer $TEMPO_API_TOKEN" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print('Connected. Entries found:', len(d.get('results',[])))"
```

Expected output: `Connected. Entries found: N`
