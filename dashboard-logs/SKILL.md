---
name: dashboard-logs
description: Shows live logs from both SGiQ Mission Control servers (API and frontend). Use when the user wants to see logs, debug errors, check what the servers are doing, view console output, or troubleshoot issues with the dashboard. Trigger on "show logs", "check logs", "what's the error", "see server output", etc.
---

# dashboard-logs

Fetch and display recent logs from both running SGiQ Mission Control servers.

## Steps

1. Use preview_list to find the running server IDs for the API (port 3001) and frontend (port 3000).
2. Fetch logs from both using preview_logs.
3. Display them clearly with headers:

```
═══ API LOGS (port 3001) ═══
[logs here]

═══ FRONTEND LOGS (port 3000) ═══
[logs here]
```

4. Highlight any errors (lines with "error", "Error", "ERR", "WARN") so they stand out.
5. If no servers are running, tell the user and suggest running /dashboard-start.

## What to look for

- Prisma errors → usually a DB or JSON stringify issue
- 401/403 → auth token problem
- 404 → missing route, server didn't reload
- 500 → backend crash, check the stack trace
- "tsx watch" restarts → file change was detected and server reloaded
