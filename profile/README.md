<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./logo-dark.svg">
    <img alt="Senvor" src="./logo-light.svg" width="260">
  </picture>
</p>

<p align="center"><b>Email for developers and AI agents.</b></p>

<p align="center">
  <a href="https://usesenvor.com">Website</a> ·
  <a href="https://usesenvor.com/docs">Docs</a> ·
  <a href="https://status.usesenvor.com">Status</a>
</p>

---

Senvor sends your product's email: login codes, receipts, alerts, newsletters and drip sequences, from one API.

- **Transactional email** over a simple HTTP API or SMTP, with idempotency keys and test-mode keys.
- **Broadcasts and workflows** with contacts, segments, templates and event-triggered sequences.
- **Delivery you can see:** deliveries, bounces, complaints and signed webhooks for every message.
- **Built for coding agents:** connect Claude, ChatGPT or Cursor over MCP, or use the CLI. Risky actions always ask first.

```sh
curl https://app.usesenvor.com/api/transactional \
  -H "Authorization: Bearer $SENVOR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"to":"ada@example.com","from_address":"hello@yourapp.com","subject":"Welcome","text":"Your account is ready."}'
```

## Open source here

| Repository | What it is |
|---|---|
| [`cli`](https://github.com/senvor-org/cli) | The `senvor` command line: sign in, send email, call the API and run the MCP bridge for local AI tools |

The Senvor platform itself is closed source.

## Contact

Questions or support: [support@usesenvor.com](mailto:support@usesenvor.com). Security reports: see [SECURITY.md](https://github.com/senvor-org/.github/blob/main/SECURITY.md).
