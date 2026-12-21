---
name: "web-app-explorer"
description: "Explore any web app behind SSO through its rendered UI only (any stack, any role), map pages and generate ranked stable locators; reuse vetted OSS before building."
---

# Web App Explorer

Explore a web application through what a signed-in user sees, map its pages and UI states, and produce ranked, stable locators for UI test automation.

Treat the app as a **black box**. The approach is identical whether the app is REST, Blazor, SignalR, WebSockets, long polling, MVC, WebForms, React or anything else. Never depend on APIs, endpoints, socket messages or framework internals; only the rendered DOM matters.

## Quick start: use the ready-made tool first
A tested implementation exists (Python + JavaScript, Playwright only, see its ADR). Use it instead of writing a new explorer; change it only for what it lacks.

1. **Get the tool.** Look for a `web-explorer/` folder (contains `explorer.config.json` and `setup.cmd`) in the workspace, the user's repo, or the "UI Automated Testing" Project docs under `web-explorer/` (`project_read` each file and recreate the folder). Otherwise ask the user for `web-explorer.zip`.
2. **Set up (one step).** Windows: double-click `setup.cmd` (or `.\setup.ps1`). macOS/Linux: `./setup.sh`. It picks Node 18+ or else Python 3.9+ (own `.venv`), installs Playwright, asks 6 questions and runs `wx doctor`. Non-interactive: `./setup.sh --url https://app/ --account alex --lang vi --yes`.
   - Windows uses the installed Microsoft Edge by default: nothing to download, works behind company proxies. Elsewhere use `--browser chrome|msedge` if the Chromium download is blocked.
   - App signs in with the Windows account (no login page)? Answer yes to "Windows sign-in": a persistent browser profile is used instead of a saved session.
   - App UI not in English? Use `--lang vi` (or add words to `extraDenyWords`) so the tool never clicks delete/save/logout in that language. Ask the user for words of other languages.
3. **Run:** `wx start` = doctor, then sign in by hand if there is no session, then explore. If the session expires mid-run (exit code 2) it asks the user to sign in again and restarts once.
4. **Read** `explore-output/<account>/report.html`; locators are in `locators/<page>.json` with ready code for Playwright JS and Python.

Other commands: `wx init` (change settings), `wx doctor`, `wx login`, `wx run --headed`, `wx offline <folder>`; add `--account <name>` for another account.

When `wx doctor` shows a ✖, fix that first: browser won't start → `npx playwright install chromium` / `python -m playwright install chromium`, or `wx init` and pick `msedge`/`chrome`; appUrl not set → `wx init`; old session → `wx login`. A loader not waited for → add its CSS class with `wx init` (or `busySelector`).

The steps below describe what the tool does and the rules for changing or rebuilding it.

## Principles
- **Black box:** rendered DOM + accessibility tree only.
- **Role-agnostic:** explore whatever the signed-in account can see. Never assume roles or permissions. If the user provides several accounts, run once per account and diff the results.
- **Read-only:** never change data in the app.
- **Reuse before building:** see Step 0.
- **No fixed sleeps:** always condition-based waits (Step 2).

## Step 0: Reuse before building (mandatory for unfamiliar or complex parts)
Before implementing anything unfamiliar or complex (crawler/queue, SSO session handling, selector generation, self-healing, diffing, report UI):
1. Search GitHub (and npm / PyPI) for maintained open-source projects that already solve it.
2. Compare 2–4 candidates in a table: approach, architecture, fit with the current stack (default: Playwright + TypeScript), license, maintenance (last release, open issues, activity; stars only as a weak signal), trade-offs.
3. License rule: prefer MIT / Apache-2.0 / BSD. Flag GPL / AGPL / SSPL / non-commercial licenses as needing the user's approval before use.
4. Decide: use as a dependency, borrow the idea, or build only the missing glue. State why in one or two sentences.
5. Record the decision as a short ADR next to the project code.

Candidates worth evaluating first (verify current status and license; don't trust this list blindly):
- Playwright built-ins: codegen's locator generator, `locator.ariaSnapshot()`, `storageState` auth setup projects.
- Crawlee (`PlaywrightCrawler`) for request queue, limits, retries.
- `@medv/finder` or similar for short unique CSS selectors.
- Healenium for self-healing locator ideas.

## Step 1: Authentication (SSO, any identity provider)
- Never ask for, store, log or type passwords, MFA codes or secrets in scripts, config or this skill.
- With the tool this is `wx login` (or automatic inside `wx start`).
- **One-time headed login:** open a headed browser at the app URL; the user completes SSO (IdP, MFA, consent) manually. Wait until the URL is back on the app origin and the page is fully loaded (Step 2), then save `storageState` to `.auth/<account>.json`. Add `.auth/` to `.gitignore`.

```ts
const browser = await chromium.launch({ headless: false });
const context = await browser.newContext();
const page = await context.newPage();
await page.goto(APP_URL);
await page.waitForURL(u => u.origin === new URL(APP_URL).origin && !/login|signin|sso/i.test(u.pathname),
  { timeout: 5 * 60_000 }); // user signs in manually
await waitFullyLoaded(page);
await context.storageState({ path: `.auth/${ACCOUNT}.json` });
```

- Reuse the saved state for every run: `browser.newContext({ storageState })`.
- **Session expiry:** if any navigation lands on another origin (e.g. login.microsoftonline.com, *.okta.com, ADFS, accounts.google.com, a Keycloak realm) or on a login page, stop immediately and report "session expired, re-run login for <account>". Never try to log in automatically.
- If the app keeps tokens in `sessionStorage` (not saved by `storageState`), capture it with `page.evaluate` at login and re-inject with `addInitScript`.
- If SSO uses Windows integrated auth or device certificates, use `launchPersistentContext` with a dedicated profile, or the Edge channel, instead of `storageState`.

## Step 2: Wait until the page is fully loaded (transport-agnostic)
The page is ready only when **all** of these hold together for `quietMs` (default 500 ms):
- `document.readyState === 'complete'`
- `document.fonts.status !== 'loading'`
- every visible, non-lazy `<img>` is `complete`
- no visible busy element: `[aria-busy="true"]`, `[role="progressbar"]`, spinner / loading / skeleton classes, reconnect or blocking overlays, plus app-specific loader classes the user names
- DOM unchanged (MutationObserver installed via `addInitScript`, records last mutation time)
- no pending HTTP request, excluding:
  - `websocket` and `eventsource` resource types
  - analytics / telemetry URLs
  - **long-lived requests:** any request open longer than `longLivedMs` (default 5 s) is a polling/streaming connection; ignore its origin + path from then on (learned automatically)

On timeout, report which conditions failed and the pending URLs. Never use fixed sleeps, and never rely on `networkidle` alone. Elements that change forever (clocks, tickers, carousels) must be excluded from the observer or the user asked about them.

## Step 3: Explore
- BFS queue from the start URL(s). Same origin only. Limits: `maxPages` (200), `maxDepth` (5), and a time budget; report when a limit is hit.
- **Discover targets:**
  - `a[href]` links
  - clickable navigation without `href`: items inside `nav`, `aside`, `header`, `[role=navigation|menu|menubar|tablist|tree]`, buttons and tabs. Click, wait (Step 2), record the new URL or UI state, then go back or reset.
- **Page identity:** normalize URLs (numbers / GUIDs → `:id`, drop volatile query params) and add a DOM fingerprint (hash of headings, landmarks, form field names), so 500 customer detail pages count as one page type.
- **Safety denylist:** never click elements whose text, aria-label or title matches delete, remove, save, submit, approve, reject, send, pay, post, confirm, cancel order, deactivate, reset, import, upload, logout, sign out (plus local-language equivalents; ask the user for extra words). Never submit forms. Only open dialogs or expanders when the trigger is clearly read-only (view, details, open, expand, filter, tab, show). When unsure, skip and list it in the report.
- **For each page or state save:** `page.content()` HTML, a full-page screenshot, and `page.locator('body').ariaSnapshot()`.

## Step 4: Locators
For every interactive element (`input`, `select`, `textarea`, `button`, `a`, `[role]`, `[onclick]`, `[tabindex]`, `[contenteditable]`):
1. Build candidates in this order: `getByRole` + name → `getByLabel` → `getByPlaceholder` → `data-testid` / `data-test` / `data-qa` → `id` → `name` → visible text → short CSS → XPath (last resort).
2. Reject volatile values: hash-like tokens (e.g. `b-x7k2p9`), GUIDs, long digit runs, auto-generated prefixes (`ctl00_`, `_bl_`, `ember123`, `react-select-3`, `mat-input-7`), index-based paths (`nth-child`, `[3]`).
3. Score: unique (`count() === 1`), visible, stable (re-scan after a reload; mark anything that changed as unstable), readable.
4. Keep a primary locator + 2 fallbacks + a fingerprint (tag, role, accessible name, label, nearby text) for self-healing.
5. Flag elements with no good locator as "needs data-testid" for the developers.

The same scanner must also run **offline** on saved HTML files: load each with `page.setContent(html)` and score candidates with Playwright locators (skip visibility checks there; CSS is missing).

## Step 5: Outputs
Write to `explore-output/<account>/`:
- `pages.json`: page id, URL pattern, title, parent, how it was reached (link / click path)
- `locators/<page>.json`: elements with ranked locators, fallbacks, fingerprint, quality score
- `snapshots/<page>.html`, `.png`, `.aria.yml`
- `report.html`: pages found, elements per page, locator quality %, elements needing test ids, skipped risky actions, limits hit
- optional: generated Page Object classes

**Diff mode:** compare with a previous run and report added/removed pages and broken, changed or newly ambiguous locators.

## Final report to the user
Keep it short: pages explored, limits hit, session problems, risky actions skipped, top locator problems, and which OSS was chosen in Step 0 and why.