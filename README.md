# isonyma

**Catch account farms and free trial abuse in AI apps.** isonyma finds the one person behind
many free accounts: it links new accounts by hashed email, network, card, ban memory and
**Prompt DNA**, a fingerprint of how each account calls your LLM. Farms that rotate cards
and IPs but run one script still link. Every answer comes with a one-line reason and the
dollars of free credit at risk.

- Website: https://isonyma.com
- Docs: https://isonyma.com/docs
- Integration guide for coding agents: https://api.isonyma.com/agent.md
- MCP server: https://api.isonyma.com/mcp ([setup](https://isonyma.com/mcp))
- Benchmark on 1.27 million accounts: https://isonyma.com/prompt-dna-benchmark

## Quick start

Tell your coding agent (Claude Code, Cursor, Codex, Windsurf):

```
Integrate isonyma using https://api.isonyma.com/agent.md
```

The agent gets a key (`npx -y isonyma login`, one click with GitHub), adds one server-side
call in three places and verifies it with `npx -y isonyma doctor`. About five minutes, no
SDK.

Or install the skill so your agent knows when to use isonyma:

```sh
npx skills add anyoneElse1/isonyma --skill isonyma
```

## How it works

| Moment | Event | What isonyma does |
| --- | --- | --- |
| A user signs up | `signup` | Links the account to others by hashed email (Gmail dots and plus aliases folded), network, device and card; holds members of banned clusters who come back |
| Free credits or a trial are granted | `credit_grant` | Counts the dollars at risk |
| The account calls your LLM | `llm_call` | Prompt DNA: keyed hashes of the prompt template and request setup link accounts that run one script; flags resold or relayed free access |

Answers look like this:

```json
{
  "recommendation": "hold",
  "applied": false,
  "mode": "shadow",
  "summary": "47 accounts share one card and one script. $1,240.00 at risk. Shadow mode: nothing was blocked.",
  "reasons": [{ "code": "linked_accounts", "text": "47 accounts share one card and one script" }],
  "suggested_action": { "action": "require_card", "text": "Ask for a card before more free usage; real users pass in a minute", "params": {} },
  "usd_at_risk": 1240
}
```

- **Shadow mode by default**: decisions are recorded, nothing is blocked.
- **Fail-open**: 300 ms timeout, every error caught; your app works as before if isonyma
  does not answer.
- **Private by design**: raw emails, IPs and prompt text never leave your server. The
  snippet sends keyed hashes only.
- **Soft actions instead of bans**: fewer free credits, a cheaper model, a card check.

## Examples

- [Next.js with OpenAI or Anthropic](examples/nextjs.md)
- [Apps on OpenRouter](examples/openrouter.md)
- [Express or any Node.js server](examples/express.md)
- [Leak Scan of existing users](examples/leak-scan.md)

## Pricing

Free up to 500 new accounts a month, $59 up to 5,000, $199 up to 25,000. Every feature on
every plan, never per check. https://isonyma.com/pricing

## License

The examples and the skill in this repository are MIT licensed. isonyma itself is a hosted
service: https://isonyma.com/terms
