# isonyma for apps on OpenRouter

If your LLM requests go through OpenRouter, isonyma can read the real cost of every
generation per account from OpenRouter Broadcast, with no `llm_call` events in your code.

## 1. Tag each request

`isonymaOpenRouter()` returns OpenRouter's `user` field (your account id) and a `trace` with
Prompt DNA hashes. The prompt text never leaves your server.

```ts
import OpenAI from "openai";
import { isonymaOpenRouter } from "@/lib/isonyma";

const openrouter = new OpenAI({ baseURL: "https://openrouter.ai/api/v1", apiKey: process.env.OPENROUTER_API_KEY });

const request = { model: "openai/gpt-4.1-mini", messages };
const completion = await openrouter.chat.completions.create({
  ...request,
  ...(await isonymaOpenRouter({ account_id: user?.id, llm: request, plan: user?.plan })),
});
```

Keep the `signup` and `credit_grant` events (see the [Next.js example](nextjs.md)). Do not
also send `llm_call` events with `amount_usd` for these requests: the cost would count twice.

## 2. Connect the feed

With the live key:

```sh
npx -y isonyma openrouter
```

With `OPENROUTER_MANAGEMENT_KEY` set, it adds the isonyma webhook in OpenRouter for you with
Privacy Mode on. Otherwise it prints the four settings to enter under Settings, Observability,
Webhook. OpenRouter gets a feed token that can only write LLM usage, never your API key.
Check later with `npx -y isonyma openrouter --status`.
