# Changelog

## [0.5.3] - 2026-12-03

### Fixed

- Direct mode: **reachability probe now parses CSP `frame-ancestors` source lists instead of blocking on keyword presence alone.** Responses whose `frame-ancestors` policies explicitly permit `vscode-webview:` (or `vscode-webview://*` / `vscode-webview://*:*`) are no longer falsely flagged as frame-blocked, and `frame-ancestors` properly supersedes `X-Frame-Options` per CSP2/CSP3 while still rejecting `frame-ancestors *` (since CSP `*` does not match non-network schemes).
- Proxy: **non-`HttpOnly` `Set-Cookie` headers are forwarded to per-target `t-<12hex>.localhost:<port>` origins** (both HTTP responses and WebSocket `101` upgrades) so JS-readable cookies such as double-submit CSRF tokens are accessible via `document.cookie`. `Domain` attributes are validated against the target host and stripped (host-only), `SameSite`/`Secure`/`Partitioned` are normalized to `SameSite=None; Secure` for cross-site iframe acceptance, and `HttpOnly` session cookies remain exclusively in extension-host `CookieJar` (`SecretStorage`).

## [0.5.2] - 2026-11-24

### Fixed

- Proxy: **copying and URL tracking no longer break across editor restarts when upstream HTML revalidates with `304 Not Modified`.** Since `0.5.0`, cached `text/html` documents on `t-<12hex>.localhost:<port>` retained the previous session's rotating `/p/<token>/__bp_shim.js` path; after an editor or extension-host restart on the same sticky port, `304 Not Modified` (or cached HTML) requested the old token path, answered `404 Not Found`, and left the page completely unshimmed. Navigation requests now strip `If-None-Match` / `If-Modified-Since`, injected `text/html` responses set `Cache-Control: no-store` and strip `ETag` / `Last-Modified` / `Expires` (while JS/CSS/font/image subresources keep full browser caching), and registered `t-<12hex>.localhost:<port>` origins also serve `SHIM_JS` for stale `/p/<old_token>/__bp_shim.js` paths without exposing the current session token.
- Webview & Proxy: **replaced the `0.5.1` `allow="clipboard-*"` delegation workaround with direct extension-host clipboard bridging.** Electron's main-process permission check blocks native `navigator.clipboard` writes on every non-`vscode-webview://` origin regardless of `Permissions-Policy`, so delegating `clipboard-read *; clipboard-write *` on `#browser-frame` only suppressed Blink's `[Violation]` diagnostic while native writes still rejected silently. `#browser-frame` restores `allow="camera; microphone; geolocation; fullscreen *"` (without `clipboard-*`), and `SHIM_JS` now bridges `Clipboard.prototype` / `navigator.clipboard` (`writeText`, `write` for `text/plain` and `text/html`, with an explicit console warning on binary-only items) and `document.execCommand('copy')` (including `copy-to-clipboard` `clipboardData.setData` listeners and same-origin `srcdoc` / `about:blank` / `blob:` child `<iframe>`s) directly to `vscode.env.clipboard.writeText`.
- Proxy: **`_cspForShim` handles CSP3 `script-src-elem` and `'strict-dynamic'` policies**, lifting shared nonces even when `'self'` is present alongside `'strict-dynamic'` and minting a fresh nonce when `'strict-dynamic'` appears with hashes only; `inPanel()` also routes same-site `target="_top"` / `_parent` links directly to root-relative paths on `t-<12hex>.localhost` origins without an extra `302` bounce.

## [0.5.1] - 2026-11-20

### Fixed

- Webview & Proxy: **clipboard `Permissions-Policy` survives per-target origin `302` bounces and nested `<iframe>`s, and no longer logs `[Violation]` warnings.** `#browser-frame` previously declared `allow="clipboard-read; clipboard-write; …"` without `*`, which defaulted to `'src'` (`http://127.0.0.1:<port>`) and lost delegation immediately after bouncing to `http://t-<12hex>.localhost:<port>`. `#browser-frame` and rewritten child `<iframe>`s (static HTML, `src`/`allow` property setters, and a unified `Element.prototype.setAttribute` hook) now delegate `clipboard-read *; clipboard-write *` (upgrading bare or subdomain-wildcard directives while preserving explicit `'none'`). When an upstream `Permissions-Policy` header or `srcdoc` frame still disables clipboard access, `SHIM_JS` pre-checks `document.permissionsPolicy` / `document.featurePolicy` before calling the native Clipboard API — relaying writes directly via `postMessage` (`vscode.env.clipboard.writeText`) without triggering Blink's C++ `[Violation]` console warning.

### Security

- Proxy & Host probe: **self-signed TLS tolerance (`rejectUnauthorized: false`) is strictly scoped to local/LAN development hosts** (`localhost`, `*.localhost`, `127.0.0.0/8`, `::1`, `*.local`, and RFC 1918 private ranges `10/8`, `172.16/12`, `192.168/16`); public `https://` targets enforce standard certificate verification.

### Docs & Tests

- Synced `README.md` settings table and proxy limitations with `0.5.0`, documented clipboard delegation and Electron's `clipboard.readText()` host boundary in `docs/PROXY.md` / `docs/ISSUES.md`, and expanded `npm test` to 180 proxy checks and 73 webview checks.

## [0.5.0] - 2026-11-17

### Changed

- Proxy: **per-target origin isolation (`http://t-<12hex>.localhost:<port>`)** replaces the single shared `127.0.0.1:<port>` origin and `_lastTarget` state. Each upstream origin maps deterministically to its own loopback subdomain, removing global `cache-control: no-store` overrides (upstream browser caching works normally), eliminating cross-target `_lastTarget` races, and isolating `CookieJar` / storage per target.
- Settings: simplified configuration to three core settings (`browser.defaultUrl`, `browser.retainContextWhenHidden`, `browser.proxyEnabled`). Proxy cookie jar, child `<iframe>` rewriting (same-origin and cross-origin), self-signed cert acceptance for local dev, and the 200-entry history limit are now built-in defaults rather than separate toggles (`browser.proxyCookieJar`, `browser.proxyIframeRewrite`, `browser.acceptSelfSignedCerts`, `browser.historyLimit` removed).
- Webview UI: enlarged the address bar and toolbar buttons to `28px` (`#url-input` inherits VS Code font with `calc(var(--vscode-font-size, 13px) + 1px)`), changed menu item hover to subtle theme list/toolbar highlight instead of blue selection, and made `.error-detail` / `.error-reconnect` inherit the default font size.
- Extension host: **last URL, history and closed state are now shared across workspaces** (`globalState` instead of `workspaceState`); Clear storage clears that single shared state. Existing per-workspace entries are not migrated (history and last URL start fresh on upgrade), and a workspace-scoped `browser.defaultUrl` now mainly acts as the **Home** button target once a global last URL is recorded.

### Added

- Proxy: built-in extension-host cookie jar that holds upstream `Set-Cookie` sessions per target origin in OS-encrypted `SecretStorage` without exposing cookies to the browser, plus the **Browser: Clear Proxied Logins** (`browser.clearProxiedLogins`) command.
- Proxy: built-in child `<iframe>` rewriting (same-origin and cross-origin `http(s)://`) so nested frames receive the shim and relay `window.open` / `target=_blank` / clipboard writes upward without polluting URL tracking (`pageNavigated` is not relayed).

## [0.4.5] - 2026-11-13

> One site — `https://antigravity.google.com/u/2/` with `browser.proxyEnabled` — exposed every defect below inside a single unreleased cycle: the page answered **403**, then spun forever, then its sign-in did nothing, then the browser it opened landed on a **404**. The proxy is generic, so each fix applies to any site with the same gate.

### Fixed

- Proxy: **pages render when the site vetoes framing server-side from `Sec-Fetch-Dest`.** Stripping `X-Frame-Options` and `frame-ancestors` only defeats the browser-side check; such a site answers `iframe`/`frame` with an ordinary HTML 403 that carries no framing header, so the browser paints it inside the frame. The proxy maps `iframe`/`frame` → `document` upstream and leaves every other destination alone. Measured: `document` and `empty` get 302 → 200, while `Sec-Fetch-Site` and `-Mode` change nothing.

- Proxy: **the injected shim survives a multi-policy CSP, and CDN bundles load at all.** Two unrelated gates: a `Content-Security-Policy` value is a comma-separated list of independently enforced policies, so a page whose nonce policy sat after the comma lost its nonce to the *other* policy; and `crossorigin="anonymous"` on the site's own bundles forced CORS that the CDN only grants to the site's real origin, so a 200 answered as `ERR_FAILED`. Policies are now taken from `rawHeaders`, split on commas, and adapted one by one (lift a shared nonce, else append `'self'` to the existing directive), and the attribute is dropped in HTML and by the shim for elements the page creates later. `integrity` tags and font preloads stay as they are.

- Proxy: **`target="_top"` / `_parent` links respond to clicks.** The webview sandbox carries no `allow-top-navigation`, so the browser drops those navigations silently — no error, nothing the page can observe. The shim now follows a same-site target inside the panel (rewriting absolute hrefs into proxy form first) and hands a foreign one to the system browser.

- Proxy: **a link opened in the system browser keeps its bytes.** The host re-encodes a `Uri` target with `encodeURI`, so `%3F` became `%253F` and a sign-in through `continue=` landed on a 404. The URL is relayed as a string, with the typed `Uri` as fallback.

- Proxy: **popups open the real site, not a dead `127.0.0.1` link.** `window.open` and relative `_blank` hrefs resolve against the proxy origin; the shim maps both proxied forms back to the target URL before relaying.

### Changed

- Extension host: the webview's `?v=` cache-busting version is read from the manifest instead of a hand-maintained constant, which had already drifted from it.

- Proxy: responses with no body (`HEAD`, `204`, `304`) bypass shim injection, which would otherwise fabricate a body and rewrite `content-length` to the tag's size.

- Proxy: a `Next-Url` value pointing at another origin is forwarded verbatim instead of being folded into a path on the current site.

- Proxy: removed a dead helper from the shim; `npm test` now compiles that string, so a stray concatenation cannot ship.

- Webview: the probe bookkeeping and the 20 s load safety net live in `beginProbe()` / `armLoadSafetyNet()` instead of four copies.

- Tests: `npm test` runs `test/proxy-units.js` — 90 checks over the rules that each caused a field bug (CSP policy lists and nonce lifting, `crossorigin` stripping, shim injection points, `Sec-Fetch-Dest`, open-proxy rejection, `Next-Url`/`Referer` mapping, cache-poisoning headers, redirect rewriting). It bundles the shipped `src/proxy.ts` with the project's own esbuild. `test/webview-units.js` adds 70 checks over `src/webview/app.js`, lifting the shipped functions by name: what `normalizeUrl()` accepts and rejects, what `toProxyUrl()` emits in both proxy modes, and what the frame `src` gate lets through.

### Security

- Webview: the iframe `src` is set only for `http:`/`https:` values. Every caller already normalizes its input, but the address bar, the navigations a page reports and the stored startup URL all arrive from outside this file, so the single DOM write re-checks the scheme and drops anything else. Script-adjacent schemes were already unreachable — the webview CSP declares `frame-src http: https:` — and the check keeps that true if the CSP is ever loosened.

- Toolchain: `npm audit` reports no vulnerabilities. `@azure/identity` resolves to 4.14.1 (which pulls `@azure/msal-node` 7.2.1) inside the range `@vscode/vsce` already declares, and an `overrides` entry moves `minimatch` to 11.0.8 over the 10.x that `vsce` pins — packaging still emits the same 19 files. Both sit in the dev toolchain: the packaged extension has no runtime dependencies.

- Code scanning: the four CodeQL findings on the two `frame.setAttribute('src', …)` calls are dismissed as false positives, with the reasoning in each alert thread. The query cannot see through `isFrameSrc()`, and nothing short of removing the write would silence it — pointing the frame at loading user-chosen URLs is what the panel does. The gate and the CSP `frame-src` stay as the real defences, and `test/webview-units.js` holds the gate in place.

### Docs

- `docs/PROXY.md` organized by mechanism — two framing gates, URL form, request headers, response headers, the shim, `crossorigin`, login state, external open — with the measurement behind each rule and the gaps that remain. `README.md` limitations kept to user-facing statements; `docs/ISSUES.md` reduced to decisions and open gaps.

### Investigated (not a proxy bug, and not fixable from the shim)

The big blue Sign in button on `antigravity.google.com` stays inert: the site's own `signIn()` runs only when the page is not on http/localhost, and every proxied page is served from `http://127.0.0.1:<port>`, so it takes the development branch and the function body is empty. `window.location` cannot be forged (redefining it throws; the `href` accessor is not configurable), so `location.href = …` is out of the shim's reach. Use **Open in external browser**.

## [0.4.4] - 2026-11-03

### Fixed

- Proxy: **cached cross-site redirects no longer hijack the panel's navigation** (reported: start on `localhost:80`, type `chatgpt.com` → white 404; then Home/Back show `localhost` in the URL bar while the iframe actually stays on `…/p/<token>/https/chatgpt.com/`, still 404, still white — and the panel's Clear-storage does not help, since the poison lives in the browser's HTTP cache, not in workspace state). Root cause — a structural flaw present since the 0.4.1 cross-origin redirect rewrite + document bounce, not a regression of 0.4.3: the proxy origin is **shared** by every proxied site, and the bounce lands documents on **root-relative paths** (`/`, …) whose meaning changes with the last parsed target. An upstream `301` (e.g. chatgpt.com's `http → https` upgrade, which the proxy must rewrite as cross-origin — scheme is part of the origin) was forwarded **with its original cache headers**, so the browser stored `GET <proxy-origin>/ → 301 → …/https/chatgpt.com/` under the **shared, target-agnostic URL `/`**. Every later navigation bounces through `/` (that is what the bounce is), hit the poisoned cache entry and was thrown back onto the first site's proxy URL — Home/Back to a different site looped there with a white screen, exactly as reported. Fix: **responses relayed by the proxy are marked `cache-control: no-store` wholesale** (and `expires`/`pragma` dropped) — a local dev proxy gains nothing from browser caching, while a shared-origin cache would serve one site's content/redirects for another's. Reproduced on stock 0.4.3 (built from the 0.4.3 commit in a worktree) with a `http → 301 → https → 404` stand-in: Home loops on the first site's proxy URL exactly as reported; on 0.4.4 the same flow lands on the correct targets. Workaround for un-upgraded installs: navigating with any query string (`…/?r=1`) bypasses the poisoned `/` entry, since the bounce preserves the query

- Webview: **an HTTP error status with an empty body no longer shows as a bare white frame**. Bot-protected sites (Cloudflare-era chatgpt.com among them) answer proxied iframe loads with empty 403/404 bodies, which render as pure white with no hint of what happened. The reachability probe now reports the final HTTP status and whether the body carried any content; when the status is ≥ 400 **and** the body is (almost) empty, the panel shows a real error page — "The site responded with HTTP 404" + the URL + "Open in external browser" — instead of white. Error statuses with a real body are the site's own error page and render untouched (like a normal browser); 4xx does not arm the auto-reconnect (retrying a 403/404 is pointless), 5xx keeps retrying

## [0.4.3] - 2026-11-02

### Fixed

- Proxy: **external links / OAuth popups now open from proxied pages** (e.g. CLI login flows that `window.open` the OAuth authorize URL — the console showed `Blocked opening … in a new window because the request was made in a sandboxed frame whose 'allow-popups' permission is not set`). Two root causes, both fixed:
  - **Injection timing**: the shim script was injected before `</body>`, so any page script that runs earlier — notably parse-time `window.open` in auto-redirect/login pages — fired before the interception existed. The shim is now injected at the **earliest possible position** (right after `<head>`, then `<html>`, then after the doctype) and runs before any page script. Verified in a real browser: the parse-time `window.open` is now intercepted and relayed as `openExternal` (→ system browser).
  - **CSP-blocked shim**: pages with a strict `script-src` (nonce / allowlist — typical for auth providers) blocked the shim script entirely, so popups were never intercepted. The proxy now adapts to the page's own policy (behaviors verified against Chromium): it **reuses the page's nonce** on the shim tag (works incl. `'strict-dynamic'`, and a `default-src` nonce when no `script-src` exists), or appends **`'self'`** to `script-src` / `default-src` otherwise — a *host source* is what authorizes external scripts (hash sources only match inline content, verified: a correct `sha256` hash still blocks an external script), and Chromium ignores `'none'` when combined with other sources, so `'none'` policies open up too. `'self'` is the document's own origin — behind the proxy that is the origin the shim is served from, and loosening to same-origin adds no attacker power since same-origin script content comes from the same target server that already controls the page body.
- Webview: **interrupted connections no longer leave a white screen** (and pressing Back no longer lands on one). Root cause: the iframe `load` event was treated as proof of a rendered page — but Chromium fires `load` for **its own error pages too** (unreachable host, connection reset mid-response — both verified empirically), so the panel revealed the white error frame and **discarded the in-flight reachability probe's verdict** (`pendingCheck` was nulled on load). A dead connection therefore showed a bare white page with no error UI and no reconnect — including after pressing Back into a dead page. Now a navigation is only finalized (viewport revealed, error page cleared, connecting bar stopped) when **both** the host probe returned ok **and** the iframe `load` fired for the same URL; a failed verdict paints the localized error page with the auto-reconnect countdown, and a successful probe + load auto-recovers. Verified end-to-end with the real webview bundle: panel navigation to a dead host, an in-page JS redirect onto a dying server (proxy 502), the reconnect loop keeping the error page visible across retries, and automatic recovery once the server responds again
- Webview: **in-frame navigations are now tracked in proxy mode** (second half of the Back-button brokenness): an iframe's `src` attribute is **not updated** by in-frame navigations (verified: after clicking a link, the attribute still names the originally-loaded page), so the panel's URL bar, back/forward stacks and probes all went stale after the first in-frame link click — the Back button had no real history to go back to. The shim now reports the document's real URL to the webview (`pageNavigated`: at document start, on `load`, `popstate`/`hashchange`, and via `pushState`/`replaceState` hooks for SPAs), carrying the per-document target-origin mapping in its `?bp=` query so bounced root-relative documents report the target URL. The webview funnels all URL bookkeeping through a single `commitUrl()` (deduplicated across load events and shim reports). Direct (non-proxy) mode cannot read a cross-origin frame's URL by platform design — panel-initiated navigations there are fully probe-gated; in-frame ones keep the previous (attribute-based) behavior

### Changed
- Webview CSP: added `connect-src ${cspSource}` so DevTools can fetch `app.js.map` (previously blocked by the `default-src 'none'` fallback — console noise only, no functional impact)

## [0.4.2] - 2026-10-29

### Fixed

- Proxy: **the 0.4.1 bounce never fired in VS Code webviews** — field request logging (temporary `[proxy]` console log) showed that VS Code's webview iframes send the document navigation with `sec-fetch-dest: empty` (not `iframe`), so 0.4.1's dest-gated bounce silently never ran and `opencode serve` still crashed with the same `TypeError: Cannot read properties of undefined (reading 'type')`. The gate is **removed**: every `/p/<token>/...` GET/HEAD is bounced to the target's own root-relative path — the prefixed form is only ever produced by the webview's `iframe.src` bootstrap and our own cross-origin redirect rewrites, both of which are navigations that must bounce (subresources/XHR use root-relative paths and never enter the branch, so it cannot loop). Verified with the exact field header values against a real `opencode serve`: `dest=empty` bootstrap → 302 → `/` serves the SPA with the shim injected; subresources/API untouched

### Security

- Proxy: **service worker scripts are refused (404)** in proxy mode — the same field log showed opencode's web UI attempting to register a service worker (`GET /sw.js` with `sec-fetch-dest: serviceworker`; `127.0.0.1` is a secure context). The proxy origin is **shared across every site served through it**, and with a sticky port it persists across sessions — a service worker registered by one site would survive and later intercept every other site's requests, with a cache that knows nothing about the bounce/target semantics. Refusing the script makes `navigator.serviceWorker.register()` fail; direct (non-proxy) mode is unaffected
- Docs: `docs/ISSUES.md` gained a 4b correction subsection (how the gate was caught, the de-gating rationale and the lesson: verification must include the VS Code webview itself — its header behavior differs from a standalone browser), `docs/PROXY.md` updated accordingly

## [0.4.1] - 2026-10-29

### Fixed

- Proxy: **pathname-routing SPAs now work** (e.g. `opencode serve` v2.2.0, which crashed with `TypeError: Cannot read properties of undefined (reading 'type')` in `current-DyM6QvW-.js`): document navigations that arrive in the `/p/<token>/...` form are answered with a **302 to the target's own root-relative path**, so the embedded page's `location.pathname` is always the target path — never the proxy prefix. Gated on `Sec-Fetch-Dest: document/iframe/frame` + GET/HEAD; XHR/fetch, subresources and engines without Sec-Fetch headers keep the old prefix passthrough (fail-open). Same-origin upstream redirects are likewise rewritten root-relative; cross-origin ones keep the explicit-target form and land at the new origin's own path via the same bounce. Verified end-to-end against a real `opencode serve` (password login, session list, session view) and by a standalone SPA-fallback reproduction of the original crash
- Proxy: **sticky port** — the bound port is remembered in `globalState` and re-used on the next start (auto-fallback to a random port when it is taken: second VS Code window, port grabbed by another process). The proxy origin — and with it the embedded pages' localStorage (opencode pairing token, theme) — now survives editor restarts instead of forcing a fresh pairing every time. POST bodies and SSE streams verified byte-/timing-intact through the proxy
- webview/host: **intermittent blank panel on first VS Code load now self-heals** — the panel's initial DOM is a blank viewport and the only way out is the one-shot `getConfig`/`config` exchange, so any dropped message or a webview whose script never ran left a permanently blank panel with no error page and nothing to retry. Two minimal layers: the webview re-requests the config every 1.5 s until it arrives (covers lost messages, invisible), and the host force-reloads the webview document after 10 s of total silence (covers a script that never ran; capped at 2 attempts, `console.warn` traces). An unusable stored/default URL now shows an "Invalid URL" error page instead of a silent blank frame (i18n en/zh-CN/zh-TW). Webview resource URIs get a `?v=<version>` cache-buster so an extension update can't keep serving a stale `app.js`
- Docs: `docs/ISSUES.md` (2026-10-29 section: crash root cause, popup sandbox verdict, sticky port, blank-panel analysis), `docs/PROXY.md` (bounce, sticky port, retired "one extra navigation" limitation), README proxy wording updated

## [0.4.0] - 2026-10-26

### Security

- Proxy: closed the **token bypass** — a root-relative request target could pick its own origin via protocol-relative (`//host`), absolute-form (`GET http://host/`) or backslash paths and fetch arbitrary origins without the token (open proxy / SSRF). The fallback now pins the target origin, and such request targets are rejected
- Proxy: **Host header validation** (DNS rebinding defense) — only `127.0.0.1:<port>` / `localhost:<port>` are accepted; other Host values get 403 / socket destroy
- Proxy: response **decompression is capped** at the 5 MB inject limit (`maxOutputLength` for gzip/deflate/brotli); oversized bodies fall back to raw passthrough instead of unbounded synchronous decompression (previously a ~0.15 MB gzip could inflate to 150 MB and stall the extension host's event loop)
- Proxy: `Set-Cookie` is no longer forwarded on WebSocket 101 upgrades (consistent with the HTTP path)

### Fixed

- Proxy: proxied HTML no longer renders as **garbage on sites that answer with `zstd`** (e.g. google.com): the proxy only requests encodings it can decode (`gzip, deflate, br`, plus `zstd` when the runtime supports it) and decompresses zstd for shim injection instead of serving compressed bytes as text
- Proxy: upstream **chunked responses no longer produce an invalid reply** (a buffered HTML injection kept `Transfer-Encoding: chunked` alongside the recomputed `Content-Length`, crashing clients with a parse error); hop-by-hop response headers (`connection`, `keep-alive`, …) are now stripped
- Proxy: `dispose()` no longer **hangs on live WebSocket (HMR) connections** — upgraded sockets are destroyed and a 2 s safety timeout guarantees resolution (previously it could stall the serialized proxy toggle forever)
- Proxy: redirect `Location` rewriting keeps the `#fragment`
- Proxy: passthrough streaming honors backpressure (no unbounded buffering on slow clients)
- webview: proxy URLs keep the **`#hash`** (hash-router SPAs work with the proxy on; redirects round-trip fragments too)
- webview: URLs with basic-auth credentials (`http://user:pass@host`) fall back to direct mode with a localized hint instead of silently dropping the credentials
- webview: multi-line pasted input no longer navigates to a garbage host (`http://a\nhttp://b` was normalized into one broken URL); plain spaces are still accepted and percent-encoded so paths like `example.com/my page` keep working
- webview: pressing Enter / Reload on the **same URL now actually reloads** (previously a silent no-op with the loading bar stuck until the 20 s timer)
- webview: stale probe results after closing the browser no longer bring up the error page or start auto-reconnect
- webview: **Clear storage** now also clears the back/forward stacks
- webview: back/forward can no longer get stuck (programmatic-navigation flag resets on error, invalid history entries are peek-validated before popping)
- host: probe response errors (mid-body `ECONNRESET`) no longer crash the extension host
- host: the view reference is cleared on dispose; webview message handler rejections are logged instead of escaping as unhandled rejections
- host: frame-blocked detection now uses the proxy's actual listening state (previously a failed proxy start made blocked sites render blank without the explanation page)
- host: history hardening — corrupt/legacy persisted entries are filtered, consecutive-dedupe refreshes the timestamp, per-entry delete removes exactly one entry, QuickPick “Clear all” matches the webview contract (also clears last URL), and `historyLimit` is validated (clamped 1–10000) so a bad value can't wipe history
- host: history QuickPick “yesterday” grouping is DST-safe
- i18n: `zh-HK` / `zh-MO` now select Traditional Chinese; missing keys fall back to English instead of `undefined`

### Changed

- Moved the device-emulation `.invalid` input style from an inline `<style>` in the webview HTML to `styles.css`

## [0.3.18] - 2026-10-26

### Changed

- **Seamless auto-reconnect**: background retries no longer hide the error overlay while the page loads (the blank iframe used to flash white on every 10s attempt); the page is revealed only after the iframe has actually rendered. Retry interval shortened from 10s to **5s**

## [0.3.17] - 2026-09-18

### Added

- **Auto-reconnect** on connection failure: 10s countdown with Cancel auto-retry; toolbar Reload still works for a manual retry. Embed-blocked sites are not auto-retried
- With `browser.proxyEnabled`: in-page **Open in new tab** (`window.open` / `target=_blank`) opens the system browser (same path as the menu action); Clipboard `writeText` blocked by Permissions Policy is relayed via `vscode.env.clipboard`

### Fixed

- Reload spinner could spin forever after a failed probe / timeout (`.loading` was only cleared on iframe `load`)
- Closed browser cleared the address bar; it now keeps the last URL visible, and Reopen navigates to it
- Oversized proxied HTML no longer returns 502 — skips shim injection and streams the page through

### Changed

- Minimum VS Code engine raised to **^1.96.0** (types pinned to `~1.96.0`)
- Dev tooling: `@vscode/vsce` 4, `ovsx` 1.2, `@types/node` 26
- README / `docs/PROXY.md` / `docs/ISSUES.md` document proxy shim behavior and remaining iframe limits

## [0.3.16] - 2026-08-22

### Fixed

- Fixed the repository URL in the package.json

## [0.3.15] - 2026-08-22

### Added

- Marketplace / OpenVSX icon (browser window + globe, 128×128 PNG). The panel tab still uses the matching SVG.

## [0.3.14] - 2026-08-22

### Fixed

- **Proxy flicker / reload loop** (reproduced with pi-web / Next.js App Router; the same proxy serves any localhost): a tiny header allow-list dropped `RSC` / `Next-Url` / POST bodies, so the client got HTML for `?_rsc=` fetches and hard-navigated in a loop. The proxy now forwards headers, pipes any method, and rewrites `Next-Url` / `Referer` off the `/p/<token>/...` prefix. One extra navigation to `/` can still happen (path-prefix vs `location.pathname`); after that it stays put. See `docs/PROXY.md`
- **Open in external browser** while the proxy was on opened the proxy URL (`127.0.0.1:<port>/p/...`) instead of the real target
- WebSocket upgrades no longer drop `Connection` / `Upgrade` (those must be forwarded for the handshake)

### Changed

- Removed diagnostic `console.log` from the proxy and webview (they were added to hunt the reload loop)
## [0.3.10] - 2026-08-22

### Fixed

- **Reload loop with the proxy on** (Next.js etc.): the page's `Origin`/`Referer` were the proxy's (`http://127.0.0.1:<port>`), so dev servers rejected the cross-origin HMR websocket and the page reload-looped (the webview console showed repeated `iframe load` events). The proxy now rewrites `Origin`/`Referer` to the target origin so the target sees the page as same-origin
## [0.3.8] - 2026-08-22

### Fixed

- **Load-timeout false positive**: the 20s timer showed the error page even when the page was rendering fine (direct mode works; the iframe just never fires `load` because a dev-server resource keeps hanging). The timer now only stops the connecting bar — never an error page
- Added navigation diagnostics to the webview console to identify the remaining proxy-mode reload loop

## [0.3.7] - 2026-08-22

### Fixed

- **Endless reload loop with the proxy on** (e.g. Next.js apps): ① the proxy now forwards **WebSocket upgrades** (dev-server HMR) to the target instead of failing them — Next.js's dev client was reloading the page on WS failure; ② `applyProxy` runs are now serialized and `start()` disposes any previous server, so concurrent config events can't leak servers / change the port / trigger endless re-routing

## [0.3.6] - 2026-08-22

### Fixed

- Proxy: root-relative asset URLs (Next.js/Vite style — `/_next/static/...`, CSS `url(/x)`) bypass the injected `<base>` and hit the proxy root → 404 → blank page. The proxy now remembers the current target and routes root-relative requests against it (also covers JS-generated requests, not just HTML tags)
## [0.3.4] - 2026-08-22

### Fixed

- Proxy `dispose()` crashed on `closeAllConnections` (the method was extracted unbound, so `this` was undefined) — the crash prevented the webview from receiving the proxy-off state, leaving it stuck on stale proxy URLs (blank pages after toggling the proxy off). Now called as a bound method inside try/catch
- `applyProxy` now broadcasts the config in a `finally` block, so the webview always gets the updated proxy state even if start/stop fails
## [0.3.3] - 2026-08-22

### Changed

- Device custom inputs/button left-aligned next to the "Custom" label (no longer pushed to the right by the growing label)
- Removed the viewport width transition (it lagged drag-resize)

### Fixed

- `npm run lint` script removed (eslint was never a dependency)
- History QuickPick now disposes on dismiss (Esc/click-away), not only on accept
- Proxy `dispose()` force-closes active connections so it can't hang
- esbuild watch now also rebuilds static webview assets on change

### Removed

- Dead i18n keys (`settings`, `historyEmpty`, `historyClearAll`) and the stale README "Settings button" bullet (the toolbar button was removed in 0.2.4)
## [0.3.2] - 2026-08-22

### Docs

- Clarified the proxy boundary in settings + README: it fixes sites that *only* block embedding; sites needing a real browser session (logins, heavy JS — e.g. PayPal, Microsoft sign-in) still render blank (the page loads but its own JS cannot run without a session) — use Open in external browser for those
## [0.3.1] - 2026-08-22

### Added

- Frame-blocking detection: the reachability probe now inspects `X-Frame-Options` / CSP `frame-ancestors` headers (skipped while the proxy is on) and the webview shows a localized **"Site cannot be embedded"** error page instead of a blank frame
- The probe now follows up to 3 redirects (more accurate reachability + detection)

## [0.3.0] - 2026-08-22

### Added

- **Local frame-proxy** (`browser.proxyEnabled`): routes pages through a local `127.0.0.1` proxy that strips `X-Frame-Options` / CSP `frame-ancestors`, injects a `<base>` tag so relative links keep flowing through the proxy, and rewrites redirects. Token-protected against open-proxy abuse. Lazy-started/stopped on the setting; the address bar keeps showing the real target URL. Best-effort: logins (Set-Cookie dropped) and JS-hardcoded https URLs may not work — documented.

## [0.2.11] - 2026-08-22

### Fixed

- History QuickPick trash button did nothing (the item was missing `removeUrl`)
- Device emulation submenu gets a fixed wider width so the Custom row no longer widens/misaligns the other options; increased spacing in the Custom row

## [0.2.10] - 2026-08-22

### Fixed

- Applying a **Custom** device size now re-renders the menu so the checkmark moves to Custom (it previously stayed on the old preset)
- The https reachability probe accepts self-signed certificates (`rejectUnauthorized: false`) so local https dev servers are no longer misreported as unreachable

## [0.2.9] - 2026-08-22

### Changed

- Device menu: responsive/custom numbers now update **live** while dragging the panel (ResizeObserver), not only after reopening the menu
- Removed "(default)" text from the Responsive option so every device option has the same `Name (W×H)` format

## [0.2.8] - 2026-08-22

### Fixed

- Device emulation responsive/custom numbers showed 0×0 when the browser was closed (measured the hidden viewport); now measured on the always-laid-out content area

## [0.2.7] - 2026-08-22

### Added

- Device emulation: **Responsive (default)** now reports the actual container size in the width×height inputs (and in the menu label)
- The browser **remembers its state across re-resolves / restarts**: closing stays closed (no auto-navigation back to the last URL), reopening restores the last URL instead of the default

## [0.2.6] - 2026-08-22

### Removed

- Keyboard shortcuts for zoom (commands, keybindings and gray shortcut hints in the menu) — zoom stays available via the menu items

### Changed

- Closing the browser now clears the address bar

## [0.2.5] - 2026-08-22

### Changed

- Error page: removed Retry / Home buttons, kept only **Open in external browser**; all buttons use the primary (blue) style again (secondary style removed)

### Fixed

- Zoom now uses a **transform-based zoom layer** (scale + 1/zoom sizing). CSS `zoom` does not take effect on an iframe element / inset-positioned wrapper in the webview (the official image preview zooms an `<img>` via `style.zoom`, which is why it works there). Transform is reliable in any Chromium context

## [0.2.4] - 2026-08-22

### Added

- History now opens a **native QuickPick** (same pattern as the official integrated browser): grouped by day, built-in search box, per-entry remove, clear-all
- Device emulation: presets now include height; **Custom** uses two number inputs (width × height) instead of drag-only
- Zoom shortcuts via VS Code keybindings (`Ctrl+=` / `Ctrl+-` / `Ctrl+0`, only while the browser view is focused) — overrides VS Code's own window zoom; menu items show gray shortcut hints
- Error page buttons restyled as neutral secondary buttons

### Changed

- Removed the toolbar settings button (Settings stays in the «...» menu)

### Fixed

- Error page → valid page: `hideError()` now restores the viewport, so navigating back from an unreachable page works
- Zoom now applied to the iframe element itself (was ineffective on the wrapper in some cases)

## [0.2.3] - 2026-08-22

### Added

- Connection-error page: the extension host probes the URL in parallel (node http/https) and the webview shows a localized error page (Retry / Open in external browser / Home) instead of a blank frame
- Slim progress bar while a page is loading (shown after 400ms)

### Fixed

- Menu "..." button: clicking the SVG icon made `e.target` the `<path>`, so the click-away handler closed the menu instantly. Now uses `btnMenu.contains(e.target)`

## [0.2.2] - 2026-08-22

### Fixed

- Back/forward navigation stack: the current page was pushed into the back stack (first click was a no-op) and forward history was cleared on every load. Rewritten with proper back/current/forward segments
- Menu: double-click no longer opens+closes instantly; Escape closes it
- History writes run in parallel and cap correctly at the limit

## [0.2.1] - 2026-08-22

### Fixed

- Empty-state was always visible because `.empty-state { display:flex }` overrode the `hidden` attribute; added `[hidden] { display: none !important }`
- Explicit theme background for the empty state (light/dark)
- Toolbar raised above sibling layers; menu background fallback for themes without `menu-background`

## [0.2.0] - 2026-08-22

### Added

- Inline SVG toolbar icons (official codicon shapes, zero runtime dependency)
- Address bar with embedded Go arrow
- DevTools button with official `developer-tools` icon
- Settings button → opens this extension's settings page (`@ext:artin.browser-panel`)
- 「...」menu: settings, external browser, zoom (Ctrl+=/-/0), device emulation (viewport presets + drag-resize), history (limit 200, clearable), clear storage, close browser (unloads page to free memory)
- `browser.historyLimit` setting
- History persisted in `workspaceState` (dedupe consecutive, cap at limit)

### Fixed

- CSP: use `webview.cspSource` so bundled scripts/styles actually load
- Full zh-CN / zh-TW / en localization for the webview UI

## [0.1.0] - 2026-08-22

### Added

- Initial skeleton (M1): panel view container + webview view, `Browser: Open Browser` command
- Address bar, reload, back/forward, Home, F12 DevTools, open-in-external-browser toolbar
- `browser.defaultUrl` (default `http://localhost:80`) and `browser.retainContextWhenHidden` settings
- Last URL persisted across VS Code reloads (`workspaceState`)
