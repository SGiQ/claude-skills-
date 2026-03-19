---
name: call-stats
description: Pulls live Retell call metrics for all SGiQ voice agent projects and displays a formatted table with 24h/7d/30d call counts, success rates, and average duration. Use when the user wants call stats, call metrics, how many calls happened, success rates, voice agent performance, or Retell data. Trigger on "call stats", "how many calls", "success rate", "call metrics", "retell stats", "voice agent performance", etc.
---

# call-stats

Fetch and display Retell call metrics for all active voice agent projects.

## Step 1: Authenticate
```bash
TOKEN=$(curl -s -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"shaunjgov1@gmail.com","password":"sessions1"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")
```

## Step 2: Fetch metrics
```bash
curl -s http://localhost:3001/api/retell/metrics/overview \
  -H "Authorization: Bearer $TOKEN"
```

## Step 3: Display formatted table

```
🎙️  SGiQ Voice Agent Call Stats
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Agent               Client        24h   7d    30d   Success   Avg Dur
───────────────────────────────────────────────────────────────────────
Armanda_ArmsATL     Arms Atlanta   12   84   310    94.2%     2m 14s
[...]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOTAL                              XX   XXX  XXXX
```

## Formatting notes
- Convert avgDurationMs to minutes and seconds (e.g. 134000ms → 2m 14s)
- Success rate as percentage with 1 decimal
- Sort by 24h call volume descending (busiest agent first)
- If success rate < 80%, flag it with ⚠️
- If no projects have a retellAgentId, tell the user to link projects first via /link-project
