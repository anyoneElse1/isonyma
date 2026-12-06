---
name: isonyma
description: Integrate isonyma to catch account farms, multi-accounting and free trial or free credit abuse in an AI app or SaaS. Use when the user asks to stop free trial abuse, fake or duplicate signups, account farming, people abusing free credits or reselling free access, or to integrate isonyma.
---

# Integrate isonyma

isonyma flags account farms that abuse free credits and trials. The app sends one
server-side HTTP call at signup, at free credit grant and at each LLM call, and gets back a
recommendation with a one-line reason and the dollars at risk. It starts in shadow mode:
nothing is blocked.

## Steps

1. Fetch the integration guide and follow it step by step, without asking the user
   questions it does not ask:

   ```sh
   curl -fsSL https://api.isonyma.com/agent.md
   ```

   It is the source of truth and is updated with every release. The rest of this skill is
   a summary in case it cannot be fetched.

2. Key: if `ISONYMA_API_KEY` is not set, run `npx -y isonyma login` from the project root
   (the user approves once in the browser with GitHub; the key is written to `.env.local`
   or `.env` and git-ignored). Never print, hardcode or commit the key.

3. Snippet: `mkdir -p lib && curl -fsSL https://api.isonyma.com/isonyma.ts -o lib/isonyma.ts`
   (or `src/lib/`). Server-side only.

4. Call `isonymaEvent()` at the three places, after the response where the framework
   allows (`after()` in Next.js 15.1+):

   ```ts
   import { isonymaEvent, isonymaRequestSignals } from "@/lib/isonyma";

   const signals = { ...isonymaRequestSignals(request.headers), email: user.email };
   isonymaEvent({ type: "signup", account_id: user.id, signals });
   isonymaEvent({ type: "credit_grant", account_id: user.id, amount_usd: 5, signals });
   isonymaEvent({ type: "llm_call", account_id: user.id, amount_usd: cost, signals, llm: request, plan: "free" });
   ```

   `account_id` is the app's internal user id, never an email. `llm` is the request object
   sent to the LLM: only keyed hashes of it leave the server, never the prompt text.

5. Verify with `npx -y isonyma doctor` (exit code 0), then show what is caught on
   synthetic farms with `npx -y isonyma simulate`.

6. Report to the user: doctor and simulate output, files changed, which events were wired,
   and that isonyma is in shadow mode and blocks nothing.

## Rules

- Fail-open: the snippet never throws and times out after 300 ms. Never let an isonyma
  error break the app.
- Do not add blocking logic or act on `recommendation` unless the user asks.
- Do not add new data collection; pass the signals already at hand.
- Loading existing users (Leak Scan, `npx -y isonyma backfill`) reads user data: ask the
  user once before doing it.

## Reference

- Guide for agents: https://api.isonyma.com/agent.md
- Docs: https://isonyma.com/docs
- OpenAPI: https://api.isonyma.com/openapi.json
- MCP server (docs search, Leak Scan report): https://api.isonyma.com/mcp
