---
name: add-client
description: Guided flow to add a new SGiQ client to the Mission Control dashboard. Use when the user wants to add, create, or onboard a new client. Trigger on "add a client", "new client", "create client", "onboard [company name]", etc. Collects all required info then posts to the API.
---

# add-client

Walk the user through adding a new client to SGiQ Mission Control.

## Step 1: Collect info

Ask the user for the following (you can ask all at once):

```
To add a new client, I need:
1. Company name
2. Contact email
3. Phone number (optional)
4. Tier: STANDARD or LEGACY (legacy = OG customer with price breaks)
5. Any notes about this client (optional)
```

## Step 2: Get auth token

The API requires a Bearer token. Get it by checking the session — if you don't have it, ask the user to provide their API token or log in first. The token comes from the NextAuth session's `apiToken` field.

Alternatively, you can get a token by POSTing to the login endpoint:
```bash
curl -s -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"shaunjgov1@gmail.com","password":"sessions1"}'
```
Extract the `token` field from the response.

## Step 3: Create the client

```bash
curl -s -X POST http://localhost:3001/api/clients \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "<name>",
    "email": "<email>",
    "phone": "<phone or omit>",
    "tier": "<STANDARD or LEGACY>",
    "notes": "<notes or omit>"
  }'
```

## Step 4: Confirm

Show the user the created client's ID and name. Tell them:
- ✅ Client "[name]" created successfully (ID: `<id>`)
- Next step: go to Clients → click the client → Add Project to link their voice agents, Railway/Vercel services, and GitHub repos.

If there's an error, show the full error message and suggest fixes (duplicate email, missing required field, server not running, etc.).
