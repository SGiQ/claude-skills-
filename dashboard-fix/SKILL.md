---
name: dashboard-fix
description: Fixes common SGiQ Mission Control dashboard issues by restarting servers, clearing caches, and reinstalling dependencies. Use when the dashboard is broken, servers are crashing, styles aren't loading, there are stale build errors, modules are missing, or anything feels stuck. Trigger on "fix the dashboard", "something's broken", "restart everything", "clear cache", "not loading", etc.
---

# dashboard-fix

Full reset and restart of both SGiQ Mission Control servers.

## Paths
- API: `/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control-api`
- Frontend: `/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control`

## Fix Sequence

### Step 1: Stop all running servers
Use preview_list to find all running servers, then preview_stop each one. Clear any stale processes.

### Step 2: Clear Next.js build cache
```bash
rm -rf "/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control/.next"
```
This fixes stale build artifacts, CSS not loading, and module-not-found errors.

### Step 3: Check for missing modules
Look at recent error logs. If you see "Cannot find module" errors:
```bash
cd "/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control-api" && npm install --legacy-peer-deps
cd "/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control" && npm install --legacy-peer-deps
```
Only run npm install if there are actual missing module errors — it's slow.

### Step 4: Restart both servers fresh
Use preview_start:
- API: `npm --prefix "/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control-api" run dev` → port 3001
- Frontend: `npm --prefix "/Users/wiz/Desktop/Projects/SGiQ Dashboard/sgiq-mission-control" run dev` → port 3000

### Step 5: Verify
Wait 4 seconds, then check preview_logs for both. Report status:
- ✅ or ❌ for each server
- Any remaining errors

## Common issues and causes
| Symptom | Cause | Fix |
|---|---|---|
| 404 on a route that exists | tsx watch didn't reload | Restart API |
| CSS not applying | Stale .next cache | Clear .next, restart frontend |
| "Cannot find module" | npm install wasn't run after package.json change | npm install |
| Logo returns 307 | Middleware catching static files | Check middleware.ts matcher |
| "reused: true" but dead | Stale preview entry | preview_stop then preview_start |
