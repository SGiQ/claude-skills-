---
name: dashboard-start
description: Starts both SGiQ Mission Control dev servers (API on port 3001, frontend on port 3000). Use this whenever the user wants to start, launch, or boot up the dashboard, spin up the servers, or begin a dev session. Also trigger when the user says "start the dashboard", "run the servers", "boot up", or any variation of wanting the app running locally.
---

# dashboard-start

Start both SGiQ Mission Control servers using the preview_start tool.

## API Server
- Name: `SGiQ API`
- Command: `npm --prefix "/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control-api" run dev`
- Port: 3001

## Frontend Server
- Name: `SGiQ Frontend`
- Command: `npm --prefix "/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control" run dev`
- Port: 3000

## Steps

1. Start the API server first using preview_start. Wait for confirmation it's running.
2. Start the frontend server using preview_start. Wait for confirmation.
3. Wait 3 seconds for both to fully initialize.
4. Report back:
   - ✅ API running at http://localhost:3001
   - ✅ Frontend running at http://localhost:3000
   - Login: shaunjgov1@gmail.com / sessions1

If either server says `reused: true`, it was already running — mention that.
If either fails, check logs with preview_logs and report the error.
