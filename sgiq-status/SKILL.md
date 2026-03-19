---
name: sgiq-status
description: Full SGiQ Mission Control system overview — checks both servers, database connection, API keys, cron job health, client/project counts, and any alerts. The go-to command for a morning status check or when something feels off. Use when the user wants a system overview, morning check, status of everything, or to verify the whole stack is running. Trigger on "sgiq status", "system check", "everything ok?", "morning check", "how's everything", "full status", etc.
---

# sgiq-status

Complete system health overview for SGiQ Mission Control.

## Checks to run

### 1. Server availability
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3001/api/auth/login -X POST \
  -H "Content-Type: application/json" -d '{"email":"x","password":"x"}'
# 200 or 401 = API is up, anything else or connection refused = down

curl -s -o /dev/null -w "%{http_code}" http://localhost:3000
# 200 or 307 = frontend is up
```

### 2. Get auth token & fetch dashboard data
```bash
TOKEN=$(curl -s -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"shaunjgov1@gmail.com","password":"sessions1"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")

curl -s http://localhost:3001/api/dashboard -H "Authorization: Bearer $TOKEN"
```

### 3. Check .env API keys
Read `/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control-api/.env` and verify these are set (not empty):
- RETELL_API_KEY
- RAILWAY_API_TOKEN
- VERCEL_ACCESS_TOKEN
- VERCEL_TEAM_ID
- GITHUB_TOKEN
- DATABASE_URL
- NEXTAUTH_SECRET

### 4. Check cron job health
```bash
# See if health snapshots are being created (crons are working)
curl -s "http://localhost:3001/api/dashboard" -H "Authorization: Bearer $TOKEN"
# Look at recentActivity — if there's activity in the last 5 min, crons are firing
```

## Output format

```
╔════════════════════════════════════════╗
║      SGiQ Mission Control — Status     ║
║      [current date/time]               ║
╚════════════════════════════════════════╝

🖥️  SERVERS
  API  (port 3001):      ✅ Online
  App  (port 3000):      ✅ Online

🔑 API KEYS
  Retell AI:             ✅ Set
  Railway:               ✅ Set
  Vercel:                ✅ Set
  GitHub:                ✅ Set
  Database:              ✅ Set

📊 DATA
  Clients:               X
  Active Projects:       X
  Voice Agents:          X
  Monthly MRR:           $X

⚡ CRON JOBS
  Last activity:         X minutes ago
  Status:                ✅ Firing

⚠️  ALERTS
  [any alerts, or "None — all systems healthy ✅"]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Overall: ✅ All Good  (or list issues)
```

If servers are down, end with: "Run /dashboard-start to spin up the servers."
If API keys are missing, tell the user which ones to add to the .env file.
