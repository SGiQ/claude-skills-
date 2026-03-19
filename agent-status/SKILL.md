---
name: agent-status
description: Quick check on all Retell voice agents linked in SGiQ Mission Control — shows name, agent ID, health status, voice, and last activity. Use when the user wants to see their voice agents, check agent status, list all agents, or verify an agent is connected. Trigger on "agent status", "check agents", "list agents", "are the agents running", "retell agents", "voice agents", etc.
---

# agent-status

Quick status check on all Retell voice agents.

## Step 1: Authenticate
```bash
TOKEN=$(curl -s -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"shaunjgov1@gmail.com","password":"sessions1"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")
```

## Step 2: Fetch agents
```bash
curl -s http://localhost:3001/api/retell/agents -H "Authorization: Bearer $TOKEN"
```

## Step 3: Display status

```
🎙️  Retell Voice Agents
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Armanda_ArmsATL
   ID:     agent_4ed663a495d6e972fb9b24ecfd
   Voice:  11labs-Susan
   Status: HEALTHY

[list each agent]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
X agents total | X healthy | X unknown
```

## Notes
- An agent is HEALTHY if it appears in the Retell API response
- UNKNOWN means the agent ID is in our DB but wasn't returned by Retell (might be deleted or wrong ID)
- If there are duplicates in the raw Retell response, deduplicate by agent_id before displaying
- If no agents are linked yet, tell the user to add a project with a Retell Agent ID via /link-project
