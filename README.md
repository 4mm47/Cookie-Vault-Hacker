<div align="center">

# 🍪 Cookie Vault Hacker

### Session Inspector & Exporter for Chrome

**Review, filter and export the cookies your browser already holds: read-only, local-only, no telemetry.**

`v2.1.0` · `Manifest V3` · `Chrome / Edge 105+` · `No telemetry` · `Offline`

[Features](#-features) ·
[Install](#-install) ·
[Usage](#-usage) ·
[Export formats](#-export-formats) ·
[Privacy](#-privacy--security) ·
[Changelog](#-changelog)

</div>

---

## 📖 Overview

**Cookie Vault** is a developer, QA and security-review tool in the same family as
Cookie-Editor and EditThisCookie. It reads the cookies your browser already stores,
explains what each flag means, and writes them to a file or the clipboard, but only
when you ask it to.

Use it to debug authentication flows, audit a site's cookie hygiene, attach a
redacted cookie report to a bug ticket, or hand a `cookies.txt` to `curl`, `wget` or
`yt-dlp`.

<table>
<tr>
<td width="50%" valign="top">

### ✅ What it is

- **Read-only:** never creates, edits, deletes or replays cookies
- **Local-only:** no server, no analytics, no `fetch`, no telemetry
- **Transparent:** every export carries a self-describing banner
- **Locked down:** strict CSP blocks remote code and network access

</td>
<td width="50%" valign="top">

### ❌ What it is not

- **Not a remote stealer:** no upload path, no callback URL, no background exfiltration
- **Not an automation tool:** it will not sign you in anywhere or replay a session
- **Not a cookie editor:** it inspects and exports; it does not modify

</td>
</tr>
</table>

> [!WARNING]
> **Treat every export like a password.** A cookies file can impersonate a signed-in
> session. Store it securely and delete it when you are done. If you only need to
> review or share cookie *metadata*, tick **Hide cookie values** before exporting.

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| ⚡ | **Scans on open** | The popup reads the current tab immediately, so there is no empty state. |
| 🎯 | **Three scopes** | Exact URL, whole site (sub- *and* parent-domains), or a full-profile audit with a clear warning. |
| 🙈 | **Masked by default** | Values show as `•••••• (43 chars)` until you expand a row. |
| 🔍 | **Search & filter chips** | All · Session · Persistent · Secure · HttpOnly · Expiring ≤ 7 days |
| 📊 | **Live statistics** | Session vs persistent, `Secure`, `HttpOnly`, `SameSite=None`, CHIPS-partitioned, domain count, payload size and largest cookie. |
| 📤 | **Five export formats** | Netscape, JSON, CSV, Cookie header and JavaScript, to file or clipboard. |
| 🛡️ | **Redacted audit export** | "Hide cookie values" produces a file that is safe to attach to a ticket. |
| 💾 | **Remembers preferences** | Scope, format and options persist in `chrome.storage.local`. Changing any output option invalidates the preview, so "Copy again" never reproduces a stale configuration. |
| ♿ | **Accessible** | Radiogroups, `aria-live` status, `aria-expanded` / `aria-pressed`, preserved keyboard focus, full keyboard navigation. |
| 🌗 | **Adaptive theming** | Light/dark via `prefers-color-scheme`; honours `prefers-reduced-motion` and `prefers-contrast`. |

---

## 🖼️ The popup

```
┌──────────────────────────────────────────────────────┐
│ 🍪 Cookie Vault                         [ read-only ] │
│ Session inspector · v2.1.0                            │
├──────────────────────────────────────────────────────┤
│ ⭐ shop.example.com           Cart - Example shop     │
├──────────────────────────────────────────────────────┤
│ 1. CHOOSE WHAT TO READ                                │
│   ◉ This tab      cookies sent to this exact URL      │
│   ○ Whole site    + sub- and parent-domain cookies    │
│   ○ Everything    every cookie in the profile  ⚠      │
├──────────────────────────────────────────────────────┤
│ 2. CHOOSE THE OUTPUT                                  │
│   Format [ Netscape cookies.txt (curl/wget/yt-dlp) ▾] │
│   ☑ Hide cookie values     ☐ Include expired          │
│   ☐ Ask where to save                                 │
├──────────────────────────────────────────────────────┤
│   [ Rescan ]      [ Download file ]      [ Copy ]     │
├──────────────────────────────────────────────────────┤
│ SUMMARY: This tab only · shop.example.com             │
│   5 cookies   │ 2 session   │ 3 persistent            │
│   2 secure    │ 1 HttpOnly  │ 2 expiring ≤ 7d         │
│   2 domains · 91 B of cookie data · 1 partitioned     │
├──────────────────────────────────────────────────────┤
│ COOKIES                              [ filter…      ] │
│ (All) (Session) (Persistent) (Secure) (HttpOnly) …    │
│ Showing 5 of 5 cookies                                │
│ ┌─────────────┬──────────────┬──────────┬──────────┐  │
│ │ Cookie      │ Value        │ Flags    │ Expires  │  │
│ ├─────────────┼──────────────┼──────────┼──────────┤  │
│ │ sessionid   │ ••••• (43 c… │ Secure H │ 23 h     │  │
│ │ theme       │ ••••         │ host     │ session  │  │
│ └─────────────┴──────────────┴──────────┴──────────┘  │
│ ↳ click a row to reveal its value, domain, path,      │
│   size and per-cookie copy buttons                    │
├──────────────────────────────────────────────────────┤
│ OUTPUT PREVIEW                  [ Copy again ] [Hide] │
├──────────────────────────────────────────────────────┤
│ Privacy & responsible use                             │
└──────────────────────────────────────────────────────┘
```

---

## 📦 Install

> **Requirements:** Chrome or Edge **105+** (Manifest V3; the `:has()` styling needs 105).

```bash
git clone https://github.com/4mm47/Cookie-Vault-Hacker.git
cd Cookie-Vault-Hacker
```

1. Open `chrome://extensions` (or `edge://extensions`).
2. Toggle **Developer mode** on (top right).
3. Click **Load unpacked** and select the cloned folder.
4. Pin the 🍪 icon to your toolbar.

---

## 🚀 Usage

1. Open the site you want to inspect and click the 🍪 icon. The popup scans right away.
2. **Pick a scope:** *This tab*, *Whole site* or *Everything*.
3. **Pick a format** and decide whether to hide values or include expired cookies.
4. Click **Download file** or **Copy**.

Exports are named with scope, format and a local timestamp, so nothing is ever
overwritten:

```
cookies_example.com_netscape_20260924-153000.txt
```

### Using an export from the command line

```bash
# curl: send cookies from a Netscape jar
curl -b cookies.txt https://example.com/account

# curl: send a single Cookie header
curl -H "Cookie: $(cat cookie-header.txt)" https://example.com/account

# wget
wget --load-cookies cookies.txt https://example.com/file.zip

# yt-dlp
yt-dlp --cookies cookies.txt "https://example.com/watch?v=..."
```

> [!TIP]
> Export with the narrowest scope that does the job. *This tab* is almost always
> enough; *Everything* exports every session in your profile.

---

## 📄 Export formats

| Format | Ext. | Best for |
|---|---|---|
| **Netscape cookies.txt** | `.txt` | `curl -b`, `wget --load-cookies`, `yt-dlp --cookies` and most HTTP clients. Seven TAB-separated fields; HttpOnly cookies use curl's `#HttpOnly_` domain prefix. |
| **JSON** | `.json` | Structured audit records: metadata, summary and normalised cookie objects (API-only fields such as `storeId` are stripped). |
| **CSV** | `.csv` | Spreadsheet review, with RFC 4180 escaping and one row per cookie. |
| **Cookie header** | `.txt` | A single pasteable `name=value; …` line for DevTools or `curl -H "Cookie: …"`. |
| **JavaScript** | `.js` | `document.cookie` assignments for local testing. HttpOnly cookies are emitted as comments (JavaScript cannot set them), and `expires` uses the RFC 1123 form `document.cookie` requires. |

**Every export is self-describing.** Each file opens with a banner naming the
generator, version, timestamp, scope, source URL, record count and a warning that the
values are live credentials. If the list hit the **5,000-cookie** ceiling, text formats
add a `TRUNCATED:` line and JSON sets `truncated: true` with a `truncationNote`.

---

## 🔒 Privacy & security

Cookie Vault is designed so that it *cannot* leak your data, not merely so that it
*doesn't*.

- **No network access.** An explicit Content Security Policy forbids remote scripts,
  remote styles and any connection beyond the extension itself:

  ```
  default-src 'self'; object-src 'none'; connect-src 'self';
  form-action 'none'; frame-ancestors 'none'; …
  ```

- **No markup injection.** Cookie values are attacker-controlled input, so the popup
  builds its DOM exclusively with `createElement` / `textContent`. A test fails the
  build if `innerHTML`-style APIs reappear.
- **Minimal permissions.** The `tabs` permission was removed in v2.1.0: the
  `http://*/*` and `https://*/*` host permissions already expose the tab URL and title
  for web pages, so the install prompt no longer implies access to your browsing history.
- **Safe filenames.** Export names are slugged to prevent path traversal.
- **Sanitised output.** Values containing tabs or newlines are escaped per format so
  they cannot corrupt a cookie jar.

### Responsible use

Only export cookies from accounts and systems you own or are authorised to test.
Never share an un-redacted export, and delete exported files when you have finished
with them.

---

## ⚠️ Known limitations

- Exports are capped at **5,000 cookies**; the file says so when this happens.
- **HttpOnly cookies** cannot be recreated by the JavaScript export, because browsers do
  not allow scripts to set them. They appear as comments instead.
- **Expired cookies** are excluded unless you tick *Include expired*.
- Requires **Chrome / Edge 105+**. Older engines fall back to `:focus-within` styling
  where `:has()` is unavailable, but are not officially supported.

---

## 📝 Changelog

<details open>
<summary><b>v2.1.0: security hardening & correctness fixes</b></summary>

#### Security & permissions

| # | Before | After |
|---|---|---|
| 1 | `tabs` permission requested only to read `url`/`title`/`favIconUrl`, which host permissions already grant. | **Removed.** The install prompt no longer implies history access. |
| 2 | MV3's default CSP left `connect-src`, `img-src`, `form-action` and `base-uri` unrestricted. | Explicit `content_security_policy.extension_pages` added. |
| 3 | ~178-char `description` would be rejected by the Web Store (132-char limit). | 122-char description with the same claims. |
| 4 | No `author` or `homepage_url`. | Both added. |

#### Correctness

| # | Before | After |
|---|---|---|
| 1 | `.btn-primary` was missing a closing brace; Chrome 105+ parsed the rest of `popup.css` as nested CSS, disabling the stats grid, chips, table and toast. | Rule restored; the popup renders as designed. |
| 2 | The message listener's `result === undefined` check could never fire on an `async` function, leaving channels open. | Synchronous `ROUTES[type]` check before the async hop. |
| 3 | `buildJsSnippet` wrote ISO 8601 `expires`, silently turning every cookie into a session cookie. | Uses `toUTCString()` (RFC 1123). |
| 4 | `payload.bytes` counted UTF-16 code units. | True UTF-8 bytes via `TextEncoder`. |
| 5 | `totalFetched` reported the post-truncation count. | Pre-slice count plus `truncated: true`. |
| 6 | `expirationDate: 0` was indistinguishable from a session cookie. | `Number.isFinite()` check; only `session: true` means session. |
| 7 | `toIsoString()` threw on years outside 0..9999, killing the whole export. | Wrapped; returns `null`. |
| 8 | Netscape `includeSubdomains` was inferred from a leading dot. | Uses `cookie.hostOnly`. |
| 9 | Truncated exports gave no indication. | `TRUNCATED:` banner line / `truncationNote`. |
| 10 | "Copy again" could re-copy a payload made under old settings. | `invalidateOutput()` on every output-affecting change and rescan. |
| 11 | Preview read `"undefined records"`. | Both `count` and `records` returned. |
| 12 | Expanding a row destroyed keyboard focus. | Focus restored after render. |
| 13 | Chips and help toggle lacked ARIA state. | `aria-pressed` / `aria-expanded` maintained. |
| 14 | `[hidden]` could be overridden by `display` rules. | `[hidden] { display: none !important; }` |

#### Polish

- `prefers-reduced-motion` disables hover lift and toast slide; `prefers-contrast: more` thickens borders.
- Thin, theme-aware scrollbars on the table, preview and body.
- Frosted `backdrop-filter` masthead with an opaque fallback.
- `noscript` banner, `aria-live` site-host label, `role="region"` on the scrollable table.

</details>

<details>
<summary><b>v2.0.0: from broken prototype to working extension</b></summary>

The previous revision could not load at all, and its documentation described
behaviour the code never had. Everything below was fixed and covered by tests.

| # | Was broken | Now |
|---|---|---|
| 1 | `manifest.json` contained `//` comments (invalid JSON), so Chrome refused to load it. | Strict JSON, verified by the test suite. |
| 2 | `"default_icon": "🍪"`: an emoji is not a file path. | Real PNG icons (16/32/48/128) from `tools/generate-icons.ps1`. |
| 3 | Popup and background disagreed on the response shape, so every success was reported as a failure. | One documented `{ok, …}` / `{ok: false, error: {code, message}}` envelope, locked by tests. |
| 4 | `content.js` shipped but was never registered. | Dead file removed. |
| 5 | Status text written with `innerHTML` while handling attacker-controlled values. | `createElement` / `textContent` only, enforced by tests. |
| 6 | A fictional export format no tool could import. | A real Netscape cookie jar accepted by curl, wget and yt-dlp. |
| 7 | Every export overwrote `cookies.txt`. | Scoped, timestamped filenames. |
| 8 | Expired cookies, duplicates and tab/newline values corrupted output. | Expired excluded by default, per-format sanitising, slugged filenames. |
| 9 | No stats, search, filters, redaction, dark mode or keyboard support. | All added. |
| 10 | README advertised a "deep session intrusion tool". | Documentation now matches the code. |

</details>

---

## 🙏 Credits

Originally created by **[@4mm47](https://github.com/4mm47)**.

<div align="center">

<sub>Built for developers, testers and security reviewers. Handle exports with care. 🍪</sub>

</div>
