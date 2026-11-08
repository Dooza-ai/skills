---
name: dooza-crew
description: Hand business tasks to your Dooza Crew AI employees (support, sales, admin, marketing agents) through the Crew Task API and read back the result. Use when the user asks to delegate work to their Crew, to "ask my Crew/agent to ...", or to run a task on a named Crew agent.
---

# Dooza Crew

Dooza Crew is a free app of AI employees for small businesses (https://dooza.ai). Each Crew has named agents.
This skill lets you send a task to one of them and wait for the answer.

## Setup (once)

1. The user installs the Crew app from https://crew.dooza.ai and signs in.
2. In the app: account menu > API key. The key starts with `dz_`.
3. Store it as an environment variable: `export DOOZA_CREW_API_KEY=dz_...`
   Never print the key, paste it into chat, or commit it to a file.

If `DOOZA_CREW_API_KEY` is not set, stop and tell the user the two steps above.

## Send a task

```bash
curl -s -X POST https://crew.dooza.ai/v1/tasks \
  -H "Authorization: Bearer $DOOZA_CREW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agent": "master", "text": "Draft a polite reply to this customer email: ..."}'
```

- `text` (required, max 20,000 chars): the task, written the way you would brief a person. Include all context the agent needs.
- `agent` (optional, default `master`): the agent's name or display name. If the user names an agent, use that name.
- Reply `202` returns a task object with `id` and `status: "running"`.

## Wait for the result

Poll every 5 seconds until `status` is `completed` or `failed` (stop after 5 minutes and report the task id):

```bash
curl -s https://crew.dooza.ai/v1/tasks/TASK_ID \
  -H "Authorization: Bearer $DOOZA_CREW_API_KEY"
```

- `completed`: show the user `result`.
- `failed`: show `error`.

## List recent tasks

```bash
curl -s "https://crew.dooza.ai/v1/tasks?limit=10" -H "Authorization: Bearer $DOOZA_CREW_API_KEY"
```

## Errors

| Code | Meaning | What to do |
|---|---|---|
| 400 | Bad request (missing or too long `text`) | Fix the body |
| 401 | Invalid API key | Ask the user to create a new key in the app |
| 404 | Unknown agent | Retry with `agent: "master"` or ask which agent |

API reference: https://crew.dooza.ai/v1/openapi.json
