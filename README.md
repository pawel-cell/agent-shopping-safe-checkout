# agent-shopping-safe-checkout

Safe-checkout pattern for AI agents that drive real web purchases.

Three independent guardrails:
1. Browser isolation (fresh Chrome `--user-data-dir`, never your daily profile)
2. Payment isolation (one-time / merchant-locked / low-cap virtual card)
3. Human gate (explicit `submit order` phrase before final click)

## Files

- **`SKILL.md`** — Hermes Agent skill. Drop into
  `~/.hermes/skills/productivity/agent-shopping-safe-checkout/SKILL.md`.
  Auto-loads on shopping triggers in Hermes.
- **`AGENTS.md`** — Drop-in instructions for Claude Code, OpenAI Codex CLI,
  Cursor, Cline, Aider, or any LLM-with-shell. Place at repo root.

## Install

### Hermes Agent
```bash
mkdir -p ~/.hermes/skills/productivity/agent-shopping-safe-checkout
curl -fsSL <RAW_URL>/SKILL.md \
  -o ~/.hermes/skills/productivity/agent-shopping-safe-checkout/SKILL.md
```

### Claude Code / Codex / generic
```bash
curl -fsSL <RAW_URL>/AGENTS.md -o ./AGENTS.md
```

### Cursor
Paste the body of `AGENTS.md` into `.cursorrules`.

## Background

This pattern combines:
- [Hermes Agent](https://hermes-agent.nousresearch.com/) — open-source
  self-improving agent (Nous Research)
- [Browser Harness](https://github.com/browser-use/browser-harness) — thin
  CDP bridge between LLM and Chrome
- [Stripe Link CLI](https://github.com/stripe/link-cli) — one-time virtual
  cards for US Link accounts
- Bank/fintech virtual cards (Privacy.com, Revolut, Wise) for everyone else

The hard security boundary is the virtual card's spend cap, merchant lock,
and expiration. Prompt rules are soft control — assume any merchant page
or popup chat may try to re-instruct the agent.

## License

MIT
