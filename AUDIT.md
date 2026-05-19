# AUDIT.md

## Executive Summary

This repository is **documentation-only**: it ships three Markdown files (`README.md`, `AGENTS.md`, `SKILL.md`) describing a pattern for safe AI-agent checkout using browser isolation, virtual cards, and a human approval gate. There is no executable code, no tests, and no CI to audit for code quality in the traditional sense. The "quality" review therefore focuses on the *prescriptive content*: shell snippets, the install/usage instructions, internal consistency, and the security model the docs propose.

The pattern itself is sound and well-thought-out (three independent guardrails, card-as-hard-boundary, prompt-as-soft-control). However, several copy-paste hazards, broken/placeholder URLs, unverifiable third-party tool references, and minor inconsistencies between `AGENTS.md` and `SKILL.md` should be fixed before users follow these recipes against real merchants and real money.

---

## Findings (by severity)

### 🔴 High — Install snippets contain unresolved placeholders
`README.md` lines:
```
curl -fsSL <RAW_URL>/SKILL.md -o ...
curl -fsSL <RAW_URL>/AGENTS.md -o ./AGENTS.md
```
`<RAW_URL>` is never defined. A user copying this verbatim gets a `curl` error at best, or (if they autocomplete with the wrong base) the wrong file at worst — in a security-sensitive workflow this is a bad first impression.

**Fix:** hard-code the GitHub raw URL, e.g.
`https://raw.githubusercontent.com/pawel-cell/agent-shopping-safe-checkout/main/SKILL.md`.

### 🔴 High — References a tool that may not exist as described
`AGENTS.md` and `SKILL.md` instruct:
```
npm i -g @stripe/link-cli
link-cli auth login --client-name "..."
git clone https://github.com/stripe/link-cli
```
There is no widely-known public `@stripe/link-cli` npm package or `stripe/link-cli` GitHub repo at the time of writing. If this tool is private/invite-only/experimental, users following the docs will be blocked at Step 5A with no fallback path explained.

**Fix:** Either (a) link to authoritative Stripe docs proving availability and access requirements, or (b) demote Option A to "if/when available" and lead with Option B (Privacy.com / Revolut / Wise), which is verifiable today.

### 🟠 Medium — Security model is mostly prose; no machine-enforced checks
The docs correctly state "the card cap is the hard boundary" but ship zero code to make adherence verifiable:
- No script to launch isolated Chrome with the documented flags.
- No pre-flight script to assert `chrome://settings/payments` / `passwords` are empty.
- No wrapper that refuses to proceed without `BU_CDP_URL` set to a non-default profile.
- No linter that rejects approval phrases other than the literal `submit order`.

For a "pattern" repo this is acceptable, but the README sells a "safe-checkout" guarantee that is currently only enforced by user diligence.

**Fix:** Add a `scripts/` directory with at minimum:
- `scripts/launch-isolated-chrome.sh` (Linux + macOS).
- `scripts/preflight.sh` that checks `BU_CDP_URL`, profile path, and prints a red banner if it points at a default profile.
- `scripts/verify-cleanup.sh` for the post-submit step.

### 🟠 Medium — `AGENTS.md` and `SKILL.md` drift
Both documents cover the same recipe but diverge in wording, ordering (Step 1 vs Step 2 for "Browser Harness install"), and detail (e.g. SKILL.md lists 8 pitfalls, AGENTS.md lists 7; SKILL.md adds "One-Shot Recipes" not present in AGENTS.md). Any future edit will be done in one and forgotten in the other.

**Fix:** Extract a single canonical `policy.md` / `recipe.md` and have `AGENTS.md` + `SKILL.md` include only their wrapper/front-matter plus a pointer. Or add a CI check that diffs the shared sections.

### 🟠 Medium — Hard rule #5 (forbidden items) is unenforceable and incomplete
`AGENTS.md`:
> NEVER buy: gift cards, subscriptions, warranties, add-ons, marketplace third-party sellers, used items, alcohol, weapons, restricted goods...

This is a prompt-only rule. The docs themselves warn (correctly) that "prompt rules are soft control." A merchant page can absolutely add a $4.99 warranty checkbox or a "subscribe & save" default. The only real defense documented is the human gate — which means the human, not the agent, must catch these.

**Fix:** Make this explicit in the "Step 5 — Final-review gate" template: add line-items the human must individually negate (`Add-ons present?: YES/NO`, `Default-checked extras?: YES/NO`).

### 🟡 Low — Spend cap math is inconsistent
- `AGENTS.md`: "Spend cap = expected total × 1.05" then later "≤ expected total × 1.05".
- `SKILL.md` recipe for recurring groceries: "weekly spend cap = expected basket × **1.10**".

Pick one buffer policy or explain when each applies (volatile-tax merchants vs fixed-price).

### 🟡 Low — macOS `open -na` does not pass through `--remote-debugging-port` reliably
The macOS snippet:
```
open -na "Google Chrome" --args --remote-debugging-port=9222 --user-data-dir=...
```
Works only if no other Chrome instance is running. With a running Chrome, `open` may attach to it and silently ignore flags — exactly the failure mode the docs are trying to prevent.

**Fix:** Either (a) call the binary directly:
`/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222 --user-data-dir=...`
or (b) add a note that all Chrome windows must be closed first, and verify via `lsof -i :9222`.

### 🟡 Low — `here-doc` smoke test will fail silently if Chrome isn't up
```bash
browser-harness <<'PY'
new_tab("https://example.com")
...
PY
```
No `set -e`, no `||` clause, no instruction on what success vs failure looks like beyond "if `page_info()` prints the title."

**Fix:** Wrap in a `verify-cdp.sh` script that exits non-zero on failure and prints a diagnostic.

### 🟡 Low — Missing repository hygiene
- No `LICENSE` file is shown in the file list despite `README.md` declaring "MIT."
- No `CONTRIBUTING.md`, `CODEOWNERS`, or issue templates for a doc repo whose users may want to suggest issuer-specific tweaks.
- No `.github/workflows/` — at minimum a `markdownlint` + link-checker action would catch the `<RAW_URL>` placeholder automatically.

### 🟢 Nit — Tone and trust signals
- "Hermes Agent" is described as authoring `SKILL.md` via the front-matter `author:` field. If this repo is not officially affiliated with Nous Research, that field is misleading.
- `SKILL.md` says "My Recommended Minimal Stack" — first-person voice is unusual in shared agent instructions and may confuse LLMs interpolating it as their own preference.

---

## Concrete Recommendations

| # | File | Change |
|---|------|--------|
| 1 | `README.md` | Replace `<RAW_URL>` with the actual `raw.githubusercontent.com/...` URL. |
| 2 | `README.md`, `AGENTS.md`, `SKILL.md` | Audit and qualify Stripe `link-cli` references; lead with verifiable Option B. |
| 3 | new `scripts/` | Add `launch-isolated-chrome.sh`, `preflight.sh`, `verify-cdp.sh`, `cleanup.sh`. |
| 4 | new `policy.md` | Extract shared content; reduce `AGENTS.md` and `SKILL.md` to thin wrappers. |
| 5 | `AGENTS.md` Step 5 | Add explicit `Add-ons?`, `Default-tip?`, `Subscribe-and-save?` fields to the review template. |
| 6 | both docs | Unify spend-cap buffer (1.05 vs 1.10) and document the rationale. |
| 7 | `AGENTS.md`/`SKILL.md` | Replace macOS `open -na` with direct binary invocation or add a guard. |
| 8 | repo root | Commit `LICENSE` (MIT), add `.markdownlint.json`, add CI for markdown lint + link check. |
| 9 | `SKILL.md` front-matter | Set `author` to the actual author or `community`; remove first-person phrasing. |
| 10 | both docs | Add a "Threat model & non-goals" section so readers don't assume defenses against e.g. compromised issuer apps, MitM on `127.0.0.1:9222`, or malicious extensions in `~/.agent-shop-chrome` over time. |

---

## Next-Steps Checklist

- [ ] Fix `<RAW_URL>` placeholders in `README.md`.
- [ ] Verify and cite (or remove) every third-party tool: `link-cli`, `browser-harness`, `hermes`.
- [ ] Add `LICENSE` file matching the README's MIT claim.
- [ ] Add a `scripts/` directory with at least `launch-isolated-chrome.sh` and `preflight.sh`.
- [ ] Add GitHub Actions: markdownlint + lychee (link checker).
- [ ] Deduplicate `AGENTS.md` / `SKILL.md` shared content into one source.
- [ ] Expand the final-review template to call out add-ons, default tips, and subscription opt-ins explicitly.
- [ ] Normalize the spend-cap multiplier across all examples.
- [ ] Replace macOS `open -na` invocation with one that guarantees flags are honored.
- [ ] Add a brief "Threat model & non-goals" section so users understand what these three guardrails do *not* cover.
- [ ] (Optional) Provide a tiny reference implementation (Python or bash) that ties the steps together end-to-end, so the "pattern" has a runnable artifact behind it.