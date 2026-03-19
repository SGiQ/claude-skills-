---
name: check-health
description: Polls all SGiQ Mission Control project health endpoints and shows a full status report — clients, projects, voice agents, Railway/Vercel health, and any alerts. Use when the user wants to check if everything is healthy, see system status, view health of all projects, or audit what's running vs broken. Trigger on "check health", "system status", "what's healthy", "any alerts", "how are the projects doing", etc.
---

# check-health

Poll the SGiQ Mission Control API and produce a health status report.

## Step 1: Get auth token
```bash
TOKEN=$(curl -s -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"shaunjgov1@gmail.com","password":"sessions1"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")
```

## Step 2: Fetch data in parallel
```bash
curl -s http://localhost:3001/api/dashboard -H "Authorization: Bearer $TOKEN"
curl -s http://localhost:3001/api/retell/agents -H "Authorization: Bearer $TOKEN"
curl -s http://localhost:3001/api/clients -H "Authorization: Bearer $TOKEN"
```

## Step 3: Display the report

Format it like this:

```
╔══════════════════════════════════╗
║   SGiQ Mission Control — Health  ║
╚══════════════════════════════════╝

📊 OVERVIEW
  Clients:         X
  Active Projects: X
  Voice Agents:    X
  MRR:             $X

⚠️  ALERTS
  [list any health alerts, or "All systems healthy ✅"]

🎙️  VOICE AGENTS
  Agent Name        Status      24h Calls
  ─────────────────────────────────────
  [list each]

🚂 RAILWAY / VERCEL
  Project Name      Railway     Vercel
  ─────────────────────────────────────
  [list each with HEALTHY/DEGRADED/DOWN/UNKNOWN]
```

## Notes
- HEALTHY = green ✅, DEGRADED = yellow ⚠️, DOWN = red ❌, UNKNOWN = grey ❓
- If the API isn't running, tell the user to run /dashboard-start first
- If there are any DOWN services, call them out prominently at the top
