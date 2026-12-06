# isonyma in Express or any Node.js server

The snippet needs Node 20+ (or any runtime with Web Crypto and fetch). It never throws and
times out after 300 ms, so you can call it without `await` on hot paths.

```sh
npx -y isonyma login
mkdir -p lib && curl -fsSL https://api.isonyma.com/isonyma.ts -o lib/isonyma.ts
```

Behind a proxy, set `app.set("trust proxy", true)` so `req.ip` is the client IP.

```ts
import express from "express";
import { isonymaEvent } from "./lib/isonyma";

const app = express();
app.use(express.json());

app.post("/signup", async (req, res) => {
  const user = await createUser(req.body); // your code
  const signals = { email: user.email, ip: req.ip, userAgent: req.get("user-agent") };
  void isonymaEvent({ type: "signup", account_id: user.id, signals });
  void isonymaEvent({ type: "credit_grant", account_id: user.id, amount_usd: 5, signals });
  res.json({ id: user.id });
});

app.post("/chat", async (req, res) => {
  const user = await requireUser(req); // your auth
  const llm = { model: "claude-sonnet-5-5", max_tokens: 1024, messages: req.body.messages };
  const message = await anthropic.messages.create(llm);
  const signals = { email: user.email, ip: req.ip, userAgent: req.get("user-agent") };
  void isonymaEvent({ type: "llm_call", account_id: user.id, amount_usd: 0.004, signals, llm, plan: user.plan });
  res.json(message);
});
```

`account_id` is your internal user id, never an email. Verify with `npx -y isonyma doctor`.
