# Fork Notes — aicreator-byte/my-virtual-office

Fork of [eliautobot/my-virtual-office](https://github.com/eliautobot/my-virtual-office),
maintained for personal use. Original LICENSE (AGPL-3.0) and all copyright
notices are retained unchanged.

## Changes

### 2026-12-06 — Raise demo agent limit 3 → 11, unlock Agent Studio / Edit in demo

Reason: the demo roster must fit 11 YouTube production divisions in one
office. No license was purchased; the Lemon Squeezy license system was NOT
bypassed, forged, or altered — activation/validation logic is untouched, and
no secret or credential was read or changed.

1. `app/license.py` — `DEMO_LIMITS["maxAgents"]`: `3` → `11`.
   This is the single source of truth for the demo roster limit: the server
   enforces it via `get_agent_limit()` → `_apply_agent_limit_balanced()` in
   `app/server.py`. All other `DEMO_LIMITS` flags (browserPanel, smsPanel,
   cronManager, whisper, watermark) are unchanged, so those features stay
   locked in demo mode exactly as upstream.
2. `app/ui-modern.js` — `gateLocked('agents' | 'edit')` now returns `false`
   instead of `!!lic.demo`, so the lock badge no longer shows on Agent Studio
   and Edit Office. Upsell copy updated from "up to 3 agents" to
   "up to 11 agents" to match the new limit. Cron/SMS/browser gates unchanged.
3. `app/game.js` — removed the three demo-mode upsell early-returns that
   blocked the features in the client only:
   - `toggleEditMode()` (office editing),
   - `toggleAgentPanel()` (Agent Studio panel),
   - agent menu "Look and desk" item (was `locked: 'upsell'` in demo).
   These were client-only blocks: the server never gated office editing or
   Agent Studio — layout/desk/branch assignment is saved via
   `POST /api/office-config`, which has no license check upstream. No
   server-side gating was removed or weakened.

### Known stale copy (not changed — out of scope for this fork edit)

- `app/index.html` demo pill fallback text still reads "3 agents max"
  (replaced at runtime by `applyLicense()` from `lic.limits.maxAgents`, so
  the live UI shows 11).
- `app/setup.html` still says "up to 3 agents" in the demo-mode paragraph.

## Verification (2026-12-06)

- `python3 -m py_compile app/license.py app/server.py` — passed.
- `node --check app/ui-modern.js` and `node --check app/game.js` — passed.
- `python3 -m pytest tests/test_v08_backend_http.py tests/test_life_core.py` — see FORK-EDIT-REPORT.md for results.
