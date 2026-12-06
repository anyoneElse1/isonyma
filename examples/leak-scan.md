# Leak Scan: what farms already cost you

Load your existing users once and isonyma shows the clusters of accounts run by one person,
ranked by dollars of free credit, plus the monthly rate. Values are normalized and hashed on
your machine before anything is sent. Use the live key.

```sh
umask 077 && f=$(mktemp) && trap 'rm -f "$f"' EXIT
# write your users to "$f" as CSV with a header row (psql \copy, prisma, a script)
npx -y isonyma backfill "$f" --dry-run   # shows which columns were recognized
npx -y isonyma backfill "$f" --free-credit-usd 5
```

Useful columns, by any common name: `id` (required), `created_at`, `email`, `signup_ip`,
`user_agent`, `device_id`, `card_fingerprint` (Stripe), `phone`, `credits_usd`,
`llm_cost_usd`, `banned`. Missing columns are fine; `--map field=column` fixes a wrong guess.
`--free-credit-usd` sets what one new account gets for free when the export has no money
columns.

The output starts with "Isonyma Leak Scan" and a line like "312 accounts in 41 farm
clusters took $4,210.00". isonyma repeats the scan daily; your coding agent can read the
latest report through the MCP server (https://isonyma.com/mcp).
