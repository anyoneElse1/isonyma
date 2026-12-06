# isonyma in a Next.js app (OpenAI or Anthropic)

Catch account farms and free credit abuse in a Next.js app router project. Server-side
only, no SDK, shadow mode: nothing is blocked until you decide to act.

## 1. Key and snippet

```sh
npx -y isonyma login        # one click with GitHub, writes ISONYMA_API_KEY to .env.local
mkdir -p lib && curl -fsSL https://api.isonyma.com/isonyma.ts -o lib/isonyma.ts
```

## 2. Signup and free credits

Where the user record is created (a server action, a route handler, or an auth webhook such
as Clerk `user.created`):

```ts
import { after } from "next/server";
import { headers } from "next/headers";
import { isonymaEvent, isonymaRequestSignals } from "@/lib/isonyma";

export async function onSignup(user: { id: string; email: string }) {
  const signals = { ...isonymaRequestSignals(await headers()), email: user.email };
  // after(): runs once the response is sent, so isonyma adds no latency (Next.js 15.1+).
  after(() => isonymaEvent({ type: "signup", account_id: user.id, signals }));
  after(() => isonymaEvent({ type: "credit_grant", account_id: user.id, amount_usd: 5, signals }));
}
```

The email, IP and user agent are hashed on your server; only keyed hashes are sent.

## 3. LLM calls (Prompt DNA)

Pass the exact request object you send to the model as `llm`. isonyma turns it into keyed
hashes of the prompt template and request setup; the prompt text never leaves your server.

```ts
// app/api/chat/route.ts
import { after } from "next/server";
import OpenAI from "openai";
import { isonymaEvent, isonymaRequestSignals } from "@/lib/isonyma";

const openai = new OpenAI();

export async function POST(request: Request) {
  const user = await requireUser(request); // your auth
  const { messages } = await request.json();

  const llm: OpenAI.ChatCompletionCreateParamsNonStreaming = { model: "gpt-4.1-mini", messages };
  const completion = await openai.chat.completions.create(llm);

  const signals = { ...isonymaRequestSignals(request.headers), email: user.email };
  after(() =>
    isonymaEvent({ type: "llm_call", account_id: user.id, amount_usd: 0.002, signals, llm, plan: user.plan }),
  );
  return Response.json(completion.choices[0].message);
}
```

Anthropic works the same way: pass the `messages.create` request object as `llm`.

## 4. Bans

```ts
import { isonymaLabel } from "@/lib/isonyma";

after(() => isonymaLabel(user.id, "banned")); // on an abuse or fraud ban
after(() => isonymaLabel(user.id, "normal")); // on unban
```

People who come back after a ban with new accounts are then held.

## 5. Verify

```sh
npx -y isonyma doctor     # checks key, network, a test event and the call sites
npx -y isonyma simulate   # synthetic farms as test data: see what gets caught
```

Full guide for coding agents: https://api.isonyma.com/agent.md
