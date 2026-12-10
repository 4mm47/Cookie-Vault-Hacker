# 🍪 Cookie Vault Hacker — Session Inspector & Exporter

**Read-only cookie inspector for Chrome (Manifest V3).**
Review, filter and export the cookies of the current site — or of your whole browser
profile — as Netscape, JSON, CSV, Cookie-header or JavaScript.

Originally by **[@4mm47](https://github.com/4mm47)** · **v2.1.0**

---

## What this is (and what it is not)

Cookie Vault is a **developer, QA and security-review tool**, in the same category as
Cookie-Editor or EditThisCookie. It shows you the cookies your browser already holds,
explains their flags, and writes them to a file or the clipboard when you ask it to.

| | |
|---|---|
| ✅ **Read-only** | It never creates, edits or deletes cookies, and never replays them for you. |
| ✅ **Local-only** | No server, no analytics, no `fetch`, no telemetry. Nothing leaves the browser unless *you* save or copy it. |
| ✅ **Transparent** | Every exported file carries a banner saying what it is, when it was made and that the values are live credentials. |
| ✅ **Locked down** | Explicit `content_security_policy` forbids remote scripts, remote styles and any network connection beyond the extension itself. |
| ❌ **Not a remote stealer** | There is no upload path, no callback URL and no background exfiltration anywhere in the codebase. |
| ❌ **Not an automation tool** | It will not sign you in anywhere or replay a session for you. |

> Treat every export like a password. A cookies file can impersonate a signed-in
> session, so store it securely and delete it when you are finished. If you only need
> to review or share cookie *metadata*, tick **Hide cookie values**.

---

## What changed in v2.1.0

This release hardens the extension's security posture and fixes several correctness
bugs that a careful reader would have hit during a real audit.

### Security & permissions

| # | Was | Now |
|---|-----|-----|
| 1 | The `tabs` permission was requested solely to read `url`/`title`/`favIconUrl` — all of which the existing `host_permissions` already grants for http/https tabs. | `tabs` **removed**. The install prompt no longer implies the extension can read browsing history across the browser. `chrome.tabs.query` still returns full tab data for web pages because `http://*/*` + `https://*/*` cover them. |
| 2 | MV3's default CSP left `connect-src`, `img-src`, `form-action` and `base-uri` unrestricted — a future XSS could still phone home. | Explicit `content_security_policy.extension_pages` (`default-src 'self'; object-src 'none'; connect-src 'self'; form-action 'none'; frame-ancestors 'none'; …`) added. |
| 3 | `description` was ~178 chars and would have been **rejected by the Web Store** (132-char limit). | 122-char description that keeps the same claims. |
| 4 | `author` and `homepage_url` were absent, leaving the Web Store listing and privacy notes with nowhere to point. | Both fields added. |

### Correctness bugs fixed

| # | Was | Now |
|---|-----|-----|
| 1 | `.btn-primary` had no closing brace — its `background` / `border-color` declarations sat orphaned at the end of `popup.css`. Chrome 105+ parsed them as **nested CSS**, silently disabling every rule from `.stats` onward (stats grid, filter chips, cookie table, toast). | Rule restored. The popup actually renders as designed. |
| 2 | The `content script listener` in `background.js` used `if (result === undefined) return false`, which can never fire on an `async` function. Unknown message types left the channel open, producing *"message channel closed without a response"* warnings when the worker recycled. | Sync `ROUTES[type]` check runs **before** the async hop, so unknown messages are declined properly. |
| 3 | `buildJsSnippet` emitted `expires=<ISO 8601>`. `document.cookie` requires an **RFC 1123** date; every exported line silently became a session cookie regardless of the original expiry. | Uses `Date.prototype.toUTCString()`. |
| 4 | `payload.bytes` was `text.length` (UTF-16 code units), then labelled as bytes. Non-ASCII cookies were mis-reported. | `textByteLength()` via `TextEncoder`; reports true UTF-8 bytes. |
| 5 | `totalFetched` in scan/export responses was the **post-truncation** count, so you could never tell from the response whether `MAX_COOKIES` capped the list. | Reports the pre-slice count alongside `truncated: true`. |
| 6 | `expirationDate: 0` was treated as `|| null` and became indistinguishable from a real session cookie in exports. | `Number.isFinite()` check; only `session: true` triggers the session path. |
| 7 | `toIsoString()` threw `RangeError` for years outside 0..9999 — a hostile `Expires` header could kill an entire export. | Wrapped, returns `null`. |
| 8 | Netscape `includeSubdomains` was inferred from `domain.indexOf('.') === 0` instead of `cookie.hostOnly`. Worked by accident; wrong source of truth. | Uses `cookie.hostOnly`. |
| 9 | Exports with `MAX_COOKIES` truncation silently contained only 5000 cookies, with no note. | Every text format carries a `TRUNCATED:` line in its comment banner; JSON carries `truncated: true` + `truncationNote`. |
| 10 | The popup's `lastPayload` survived settings changes, so **"Copy again"** would silently re-copy a payload generated under the *previous* format / redaction setting. | `invalidateOutput()` runs on format, hide-values and include-expired changes, and at the start of every rescan. |
| 11 | `payload.records` was read by `renderPreview()` but never returned — the preview line read `"undefined records"`. | Both `count` and `records` are returned. |
| 12 | Toggling a cookie row re-rendered the table and destroyed keyboard focus — pressing Enter to expand a second row required tabbing back from the top. | Focus is restored on the rebuilt row after render. |
| 13 | Filter chips didn't reflect their toggled state to screen readers; the help button had no `aria-expanded`. | `aria-pressed` and `aria-expanded` now maintained. |
| 14 | `[hidden]` on `.chips` / `.panel` could be overridden by their own `display` rules. | `[hidden] { display: none !important; }` added. |

### Polish

- `prefers-reduced-motion` disables the hover lift and toast slide; `prefers-contrast: more` thickens borders.
- Thin theme-aware scrollbars on the cookie table, preview and body.
- `backdrop-filter` frost on the sticky masthead, with an opaque fallback for older engines.
- `:has()` support kept at Chrome 105 as the floor; the checked-scope styling has a `:focus-within` fallback for engines without `:has()`.
- `noscript` banner, `aria-live` on the site-host label, `role="region"` on the scrollable table.

---

## What changed in v2.0.0

The previous revision could not run at all, and its own documentation described
behaviour the code never had. Everything below was fixed and covered by tests:

| # | Was broken | Now |
|---|------------|-----|
| 1 | `manifest.json` contained `//` comments → **invalid JSON**, so Chrome refused to load the extension | Valid strict JSON, verified by the test suite |
| 2 | `"default_icon": "🍪"` — an emoji is not a file path | Real PNG icons (16/32/48/128) rendered by `tools/generate-icons.ps1` |
| 3 | The popup checked `response.success`/`response.message` while the background returned a bare string, so **every success was reported as a failure** | One documented `{ok: true, …}` / `{ok: false, error: {code, message}}` envelope, with tests locking the contract |
| 4 | `content.js` shipped but was never registered in the manifest | Dead file removed |
| 5 | Status text was written into the popup with `innerHTML` — and cookie values are attacker-controlled input | The DOM is built only with `createElement`/`textContent`; a test fails the build if markup APIs reappear |
| 6 | A fictional `Name="x"; Value="y"` "format" that no tool can import | A real Netscape cookie jar (7 TAB-separated fields, `#HttpOnly_` prefix) that curl, wget and yt-dlp actually accept |
| 7 | Every export overwrote the same `cookies.txt` | Filenames carry scope, format and a local timestamp: `cookies_example.com_netscape_20260924-153000.txt` |
| 8 | Expired cookies, duplicate names and values containing tabs/newlines silently corrupted the output | Expired cookies are excluded by default, values are sanitised per format, filenames are slugged against path traversal |
| 9 | No stats, search, filters, redaction, dark mode or keyboard support | Everything described in *The popup* below |
| 10 | The README advertised a "deep session intrusion tool" with session-replay payloads | Documentation matches the code, including an honest limitations list |

---

## The popup

┌────────────────────────────────────────────────────┐
│ 🍪 Cookie Vault [ read-only ] │
│ Session inspector · v2.1.0 │
├────────────────────────────────────────────────────┤
│ ⭐ shop.example.com Cart - Example shop │
├────────────────────────────────────────────────────┤
│ 1. CHOOSE WHAT TO READ │
│ ◉ This tab cookies sent to this exact URL │
│ ○ Whole site + sub- and parent-domain cookies│
│ ○ Everything every cookie in the profile ⚠ │
├────────────────────────────────────────────────────┤
│ 2. CHOOSE THE OUTPUT │
│ Format [ Netscape cookies.txt (curl/wget/yt-dlp)]│
│ ☑ Hide cookie values ☐ Include expired │
│ ☐ Ask where to save │
├────────────────────────────────────────────────────┤
│ [ Rescan ] [ Download file ] [ Copy ] │
├────────────────────────────────────────────────────┤
│ SUMMARY — This tab only: shop.example.com │
│ 5 cookies │ 2 session │ 3 persistent │
│ 2 secure │ 1 HttpOnly │ 2 expiring ≤7d │
│ 2 domains · 91 B of cookie data · 1 partitioned │
├────────────────────────────────────────────────────┤
│ COOKIES [ filter… ] │
│ (All) (Session) (Persistent) (Secure) (HttpOnly)… │
│ Showing 5 of 5 cookies │
│ ┌────────────────┬──────────┬─────────┬──────────┐ │
│ │ Cookie │ Value │ Flags │ Expires │ │
│ │ sessionid │ ••••• (… │ Secure H│ 23 h │ │
│ │ theme │ •••• │ host │ session │ │
│ └────────────────┴──────────┴─────────┴──────────┘ │
│ ↳ click a row to reveal the value, its domain, │
│ path, size and per-cookie copy buttons │
├────────────────────────────────────────────────────┤
│ OUTPUT PREVIEW [Copy again] [Hide] │
├────────────────────────────────────────────────────┤
│ Privacy & responsible use │
└────────────────────────────────────────────────────┘

Highlights:

- **Scans on open** — the popup reads the current tab immediately, so there is no empty state to fight with.
- **Three scopes** — the exact URL, the whole site (sub-domains *and* parent domains), or a full profile audit (which the UI warns about).
- **Value masking by default** — the table shows `•••••• (43 chars)`; values appear only when you expand a row.
- **Live search + filter chips** — All / Session / Persistent / Secure / HttpOnly / Expiring ≤7d.
- **Statistics** — totals plus session vs persistent, `Secure`, `HttpOnly`, `SameSite=None`, CHIPS-partitioned counts, payload size, domain count and the largest cookie.
- **One-click audit export** — "Hide cookie values" produces a file that is safe to attach to a ticket or share with a colleague.
- **Preferences remembered** — scope, format and options persist in `chrome.storage.local`. Changing any output-affecting option **invalidates the preview** so "Copy again" can never silently reproduce an older configuration.
- **Accessible** — `role="radiogroup"`, a polite `aria-live` status region, focusable rows with `aria-expanded` and preserved keyboard focus on toggle, `aria-pressed` on filter chips, `aria-expanded` on the help toggle, and light/dark themes via `prefers-color-scheme` (with `prefers-reduced-motion` and `prefers-contrast` honoured).

---

## Export formats

| Format | Extension | Use it for |
|--------|-----------|------------|
| **Netscape cookies.txt** | `.txt` | `curl -b`, `wget --load-cookies`, `yt-dlp --cookies` and most HTTP clients. Seven TAB-separated fields; HttpOnly cookies use the `#HttpOnly_` domain prefix curl understands. |
| **JSON** | `.json` | Structured audit records: metadata, summary and normalised cookie objects (API-only fields such as `storeId` are stripped). |
| **CSV** | `.csv` | Spreadsheet review (RFC 4180 escaping, one row per cookie). |
| **Cookie header** | `.txt` | A single pasteable `name=value; …` line for DevTools or `curl -H "Cookie: …"`. |
| **JavaScript** | `.js` | `document.cookie` assignments for local testing. HttpOnly cookies are emitted as comments, because JavaScript genuinely cannot set them. The `expires` attribute is written as an RFC 1123 date (`Thu, 01 Jan 1970 00:00:00 GMT`), which is the only form `document.cookie` accepts. |

Every export begins with a banner naming the generator, version, timestamp, scope,
source URL, record count and a warning that the values are live credentials. If the
list was truncated at the 5,000-cookie ceiling, a `TRUNCATED:` line is added so the
file is self-describing.

---

## Install

1. Open `chrome://extensions` (or `edge://extensions`).
2. Toggle **Developer mode** on.
3. Click **Load unpacked** and select this folder.
4. Pin the 🍪 icon to the toolbar.

Requires Chrome 105+ (Manifest V3 is required; the `:has()` styling needs 105).

```bash
git clone https://github.com/xyphoscyber/Cookie-Vault-Hacker.git
cd Cookie-Vault-Hacker
