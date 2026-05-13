---
name: agent-shopping-safe-checkout
description: "Use when the user wants an AI agent to shop/checkout on the web. Isolated Chrome + Browser Harness + virtual card + human approval before final Place Order."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [shopping, checkout, browser-harness, virtual-card, safety, payments, agentic-commerce]
    related_skills: [browser, hermes-agent]
---

# Agent-Driven Shopping with Safe Checkout

## Overview

Letting an AI agent drive a real web checkout is high-blast-radius: a misread
price, a wrong quantity, a hidden subscription, or a prompt-injection on the
merchant page can all cost real money. This skill encodes the minimum safe
recipe:

  Hermes Agent  ->  Browser Harness  ->  isolated Chrome (or cloud browser)
                                    ->  one-time / merchant-locked virtual card
                                    ->  human approval before final "Place order"

The hard security boundary is the virtual card's spending cap, merchant lock,
and expiration — NOT the prompt rules given to the agent. Always assume the
agent can be talked out of its instructions; never assume it can spend more
than the card allows.

Browser Harness is intentionally thin: it is a direct CDP bridge between the
LLM and Chrome ("one websocket to Chrome, nothing between"). That is why
isolation at the browser-profile and payment-rail layers matters so much.

## When to Use

Use this skill when:
- User asks the agent to "buy", "order", "checkout", or "purchase" something
  on a real merchant site.
- User wants an agent to handle recurring small errands (groceries, refills).
- User is evaluating Browser Harness or agentic-commerce flows.

Do NOT use this skill for:
- Read-only price checks, comparison shopping, cart-building without checkout
  — the regular `browser` skill is fine.
- Anything requiring identity documents, age verification, controlled goods.
- Subscriptions, gift cards, marketplace third-party sellers — the recipe
  below explicitly forbids these.

## Architecture (read this first)

```
+-----------------+    CDP (ws://127.0.0.1:9222)    +-----------------+
|  Hermes Agent   | -------------------------------> |  Isolated Chrome|
|  (planner +     |                                  |  --user-data-dir|
|   browser-      |    browser-harness helpers       |  =shop-profile  |
|   harness skill)|    (agent_workspace/...)         +-----------------+
+-------+---------+                                            |
        |                                                      v
        | spend-request (Stripe Link CLI)              merchant checkout
        | OR pre-issued virtual card (Revolut/Wise/Privacy)
        v
+----------------+   approval ping   +-----------------+
| You (human)    | <---------------- | Final "Place    |
| approve in app |                   | Order" gate     |
+----------------+                   +-----------------+
```

Three independent guardrails:
1. **Browser isolation** — separate Chrome profile so no real cookies, saved
   cards, password-manager autofill, or extensions are reachable.
2. **Payment isolation** — a one-time / merchant-locked / low-cap virtual
   card so worst-case loss is bounded.
3. **Human gate** — agent must summarize and wait for explicit "submit order"
   before clicking the final button.

Remove any one of these and the setup is unsafe.

## Step 1 — Install Hermes Agent (skip if already installed)

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
source ~/.bashrc   # or ~/.zshrc
hermes --version
```

The installer handles Python, Node.js, uv, ripgrep, ffmpeg, and the global
`hermes` command on Linux/macOS/WSL2. If `hermes` is already on PATH, skip.

## Step 2 — Install Browser Harness

```bash
git clone https://github.com/browser-use/browser-harness ~/src/browser-harness
cd ~/src/browser-harness
uv tool install -e .
command -v browser-harness   # should print a path
```

This is the install path documented in the repo's `install.md`. If `uv` is
missing, install it first: `curl -LsSf https://astral.sh/uv/install.sh | sh`.

## Step 3 — Register Browser Harness as a Hermes skill

```bash
mkdir -p ~/.hermes/skills/browser-harness
ln -sf "$HOME/src/browser-harness/SKILL.md" ~/.hermes/skills/browser-harness/SKILL.md
```

Hermes skills live under `~/.hermes/skills/`; symlinking the upstream
SKILL.md keeps you on the latest version when you `git pull` browser-harness.

## Step 4 — Launch an isolated shopping Chrome profile

NEVER use your daily Chrome profile. Use Browser Harness "Way 2": a fresh
`--user-data-dir` so the agent inherits no cookies, no saved cards, no
password manager, no extensions, no history.

Linux:
```bash
mkdir -p "$HOME/.agent-shop-chrome"
google-chrome \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.agent-shop-chrome"
```

macOS:
```bash
mkdir -p "$HOME/.agent-shop-chrome"
open -na "Google Chrome" --args \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.agent-shop-chrome"
```

Point Browser Harness at it and smoke-test:
```bash
export BU_CDP_URL=http://127.0.0.1:9222
browser-harness <<'PY'
new_tab("https://example.com")
wait_for_load()
print(page_info())
PY
```

If `page_info()` returns the example.com title, you're wired up.

For unattended runs (no human at the keyboard), use Browser Use Cloud instead
of local Chrome. The free tier offers 3 concurrent browsers; only use its
anti-detect / captcha features for sessions you have permission to run.

## Step 5 — Pick a payment rail

Choose ONE per task, in order of preference:

### Option A: Stripe Link CLI (US Link accounts only — best UX)

Install once:
```bash
npm i -g @stripe/link-cli
link-cli auth login --client-name "Hermes Browser Harness"
link-cli payment-methods list   # note the csmrpd_xxx id you want to use
```

Per-task: create a spend request scoped to merchant + exact amount:
```bash
link-cli spend-request create \
  --payment-method-id csmrpd_xxx \
  --merchant-name "MERCHANT_NAME" \
  --merchant-url "https://merchant.example" \
  --context "One-time purchase initiated by my Hermes Browser Harness agent. No subscriptions, no add-ons, no gift cards, no quantity changes, and total must match this request." \
  --amount 2500 \
  --line-item "name:Item name,unit_amount:2500,quantity:1" \
  --total "type:total,display_text:Total,amount:2500" \
  --request-approval
```

Approve in the Link app, then the agent retrieves the one-time card:
```bash
link-cli spend-request retrieve lsrq_xxx --include card
```

Without `--include card` the card details stay masked. The card number, CVC,
expiry, and billing address are all single-use and bound to the approved
merchant + amount.

### Option B: Bank / fintech virtual card (everyone else)

Issue a virtual card with as many of these locks as the issuer supports:
- Single-use OR merchant-locked (preferred over open cards)
- Spend limit at exactly expected total + small buffer (e.g. +5%)
- Short expiry window (24h if available)
- Category lock if merchant category is known

Common issuers:
- US: Privacy.com (single-use, merchant-locked, category-locked, pause/close)
- EU/UK: Revolut, Wise (freeze/unfreeze, per-card limits)
- Many banks now offer in-app virtual cards — check before signing up for a
  third-party.

### Option C: NEVER

- Your real primary card number.
- A card autofilled by your daily-driver Chrome profile.
- Any card without a spend cap.

## Step 6 — Hand the agent a strict shopping policy

Paste this into Hermes BEFORE the shopping prompt. Fill the bracketed slots:

```text
Use Browser Harness only in the isolated Chrome profile connected at $BU_CDP_URL.

You may buy exactly: [item description].
Allowed merchant: [merchant.example] (and its checkout subdomains only).
Maximum total including tax, shipping, tips, fees: [$amount].
Quantity: [N].
Shipping address: [address nickname or exact address].
Payment: use only the approved one-time / merchant-locked virtual card I provide for this checkout.

Do not buy: gift cards, subscriptions, warranties, add-ons, marketplace alternatives, used items, alcohol, weapons, restricted goods, or anything requiring age verification.

Stop and ask me before final submission if any of these differ from expected:
  merchant, item, quantity, delivery date, total, return policy, recurring terms, seller, shipping address.

Stop immediately at: login prompts, 2FA, CAPTCHA, payment failure, address change requests, identity-document requests, or any unexpected modal.

Before clicking the final Place Order / Pay button, summarize:
  merchant, item, quantity, total, shipping cost, delivery date, return policy, payment card last four.
Then wait for my exact approval phrase: "submit order".
```

The prompt is soft control. The card is hard control.

## Step 7 — Run the task

In Hermes:
```text
Use the browser-harness skill. Open the isolated browser at $BU_CDP_URL.
Go to [merchant]. Find [item]. Add it to cart. Proceed to checkout.
Fill shipping with [address]. Apply payment card I'll provide on approval.
Stop at the final review screen and request approval before placing the order.
```

When the agent reaches the final-review summary:
1. Read its summary against the merchant page yourself.
2. If correct, paste the card details (Stripe Link `retrieve` output, or the
   virtual card from your issuer's app).
3. Reply with exactly: `submit order`.

After submission, immediately:
```bash
# Pause/freeze the virtual card in the issuer's app, OR
# wipe any local card file:
rm -f /tmp/agent-card.json
```

## Common Pitfalls

1. **Attaching to your daily Chrome (Browser Harness "Way 1").** That profile
   has your real cookies, saved cards, and password manager. The agent will
   silently inherit all of it. Always use Way 2 with a separate
   `--user-data-dir`.

2. **Re-using the same virtual card across tasks.** Defeats the per-purchase
   blast-radius bound. One card per task. Pause or close after.

3. **Setting the spend cap to a round number well above the total.** Tighten
   the cap to `expected_total * 1.05` or smaller. Surprises usually come from
   shipping upgrades, tips, or a sneaky quantity change — a tight cap catches
   them at the payment rail.

4. **Letting the agent click "Place Order" without human review.** Even with
   a perfect policy, the merchant page may have last-minute add-ons, default
   tip selectors, or auto-enrolled subscriptions. Keep the human gate at
   least until you've watched 10+ successful runs on that exact merchant.

5. **Forgetting the cleanup step.** Unfrozen reusable virtual cards become
   the next breach. Make freeze-after-use part of the same chat turn as the
   final approval.

6. **Trusting prompt rules to enforce spend.** Prompt injection on a product
   page or fake support chat can re-instruct the agent. The card cap is the
   only thing the merchant page cannot override.

7. **Using cloud browsers for sites whose ToS forbid automation.** The cloud
   provider's anti-detect/captcha tooling is fine infrastructure for sites
   you're authorized to script. Don't use it to evade enforcement on sites
   that say no.

8. **Logging in to a personal account inside the isolated profile and then
   forgetting to log out.** The isolated profile becomes "trusted" over time.
   Either keep it guest/anonymous, or use a dedicated merchant account that
   is itself spend-limited.

## Verification Checklist

Before clicking submit on the FIRST run with a new merchant:
- [ ] `BU_CDP_URL` points at a Chrome launched with a fresh `--user-data-dir`
- [ ] `chrome://settings/passwords` and `chrome://settings/payments` in the
      isolated profile are EMPTY
- [ ] No browser extensions installed in the isolated profile
- [ ] Virtual card is single-use OR merchant-locked to this merchant
- [ ] Virtual card spend cap ≤ expected total × 1.05
- [ ] Virtual card expiry is short (≤ 24h if issuer allows)
- [ ] Agent's final-review summary matches the merchant page line-by-line
      (item, qty, total, shipping, delivery date)
- [ ] No subscription / auto-renew / "free trial" language on the page
- [ ] Shipping address matches the address you specified

After submit:
- [ ] Order confirmation email/page received
- [ ] Total charged matches the cap (or less)
- [ ] Virtual card frozen / single-use card already auto-burned
- [ ] Any local card file deleted (`rm -f /tmp/agent-card.json`)

## One-Shot Recipes

### Recipe: First-time setup on a fresh Linux box
```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
source ~/.bashrc
curl -LsSf https://astral.sh/uv/install.sh | sh
git clone https://github.com/browser-use/browser-harness ~/src/browser-harness
cd ~/src/browser-harness && uv tool install -e .
mkdir -p ~/.hermes/skills/browser-harness ~/.agent-shop-chrome
ln -sf "$HOME/src/browser-harness/SKILL.md" ~/.hermes/skills/browser-harness/SKILL.md
google-chrome --remote-debugging-port=9222 --user-data-dir="$HOME/.agent-shop-chrome" &
export BU_CDP_URL=http://127.0.0.1:9222
```

### Recipe: One-off US purchase via Stripe Link
1. `link-cli spend-request create ... --request-approval` (Step 5A).
2. Approve in Link app.
3. Launch isolated Chrome, set `BU_CDP_URL`.
4. Paste shopping policy + task into Hermes.
5. At final-review gate, `link-cli spend-request retrieve ... --include card`.
6. Paste card details, reply `submit order`.
7. Card auto-burns; no cleanup needed.

### Recipe: Recurring weekly grocery order (EU)
1. In Revolut/Wise/Privacy: create merchant-locked virtual card,
   weekly spend cap = expected basket × 1.10.
2. Save card details once in your password manager (NOT in the isolated
   Chrome profile).
3. Each week: launch isolated Chrome, set `BU_CDP_URL`, paste shopping
   policy with the week's list.
4. At final-review gate: paste card, reply `submit order`.
5. Verify the email receipt total ≤ cap.

## My Recommended Minimal Stack

US Link account available:
  Hermes + Browser Harness + isolated Chrome + Stripe Link CLI

Everyone else:
  Hermes + Browser Harness + isolated Chrome + Revolut/Wise/Privacy
  virtual card with a low cap, manual final-order approval.

Both give the agent real shopping ability while bounding loss to one
merchant, one purchase, one small limit.
