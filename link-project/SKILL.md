---
name: link-project
description: Step-by-step flow to link a project to a client in SGiQ Mission Control, connecting external service IDs (Retell agent, Railway service, Vercel project, GitHub repo). Use when the user wants to link, connect, or attach a project, add service IDs, connect a voice agent to a client, or set up monitoring for a client's service. Trigger on "link a project", "connect a project", "add project to client", "link retell agent", "connect railway", etc.
---

# link-project

Guide the user through linking a project (with all its external service IDs) to a client.

## Step 1: Identify the client

Ask which client this project belongs to. If they give a name instead of an ID, fetch the client list first:
```bash
curl -s http://localhost:3001/api/clients -H "Authorization: Bearer <token>"
```
Find the matching client and confirm with the user.

## Step 2: Collect project details

Ask for (all at once is fine):
```
For this project I need:
1. Project name (e.g. "Arms Atlanta Voice Agent")
2. Type: VOICE_AGENT, WEBSITE, AI_AGENT, WORKFLOW, or OTHER
3. Status: BUILDING, ACTIVE, INACTIVE, or ARCHIVED
4. Retell Agent ID (starts with agent_...) — for voice agents
5. Railway Project ID — for backend services
6. Railway Service ID — for backend services
7. Vercel Project ID — for frontend/websites
8. GitHub repo (format: owner/repo, e.g. sgiq-ai/client-bot)
9. Live URL (https://...)
10. Notes (optional)

Skip any that don't apply to this project.
```

## Step 3: Get auth token (if needed)
```bash
curl -s -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"shaunjgov1@gmail.com","password":"sessions1"}'
```

## Step 4: Create the project

```bash
curl -s -X POST http://localhost:3001/api/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "clientId": "<clientId>",
    "name": "<name>",
    "type": "<type>",
    "status": "<status>",
    "retellAgentId": "<or omit>",
    "railwayProjectId": "<or omit>",
    "railwayServiceId": "<or omit>",
    "vercelProjectId": "<or omit>",
    "githubRepo": "<or omit>",
    "liveUrl": "<or omit>",
    "notes": "<or omit>"
  }'
```

## Step 5: Confirm

- ✅ Project "[name]" linked to [client name] (ID: `<id>`)
- Cron jobs will start polling this project within 60 seconds
- Which services will be monitored: list the ones that have IDs

If the project is type VOICE_AGENT, remind them that call metrics will appear on the Voice Agents page within a minute once polling starts.
