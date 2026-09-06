<!-- Explicitly named English edition. GitHub renders profile/README.md as the organization profile; keep this file in sync with it. -->
<div align="center">
  <a href="https://mystack-framework.github.io">
    <img src="https://mystack-framework.github.io/assets/og-mystack.png" alt="MyStack — One stack. Complete applications." width="900">
  </a>

  <br><br>

  [![Website](https://img.shields.io/badge/Website-Explore_MyStack-22d3ee?style=for-the-badge&logo=googlechrome&logoColor=07111f)](https://mystack-framework.github.io)
  [![Framework](https://img.shields.io/badge/Framework-Source-3b82f6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mystack-framework/mystack)
  [![Extension](https://img.shields.io/badge/VS_Code-Extension-a78bfa?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://github.com/mystack-framework/mystack-extension)

  **One PHP stack. Routing, security, database, UI, browser runtime, auth, payments, realtime, AI, observability and a CLI — with zero Composer or NPM dependencies.**

  [বাংলা পরিচিতি](README_BN.md)
</div>

## So… what actually is MyStack?

MyStack is a complete application framework that runs from a single `index.php`. You drop it on any Apache/LiteSpeed host — domain root, subdomain or nested subfolder — and build a full product: pages, APIs, dashboards, webhooks, push notifications, payments, courier tracking, realtime chat, AI tools — without wiring together a dozen third-party packages ever again.

```php
<?php
require_once 'library/library.php';

PHDE::debug(false);
PHRO::guard();
PHRO::key('replace-with-a-long-secret', false);

PHRO::get('/', fn () => PHUI::page('landing'));
PHRO::listen();
```

There is no `composer install`. No Node build step. No framework config files scattered across five directories. One loader, thirty libraries that know each other, and a CLI that can diagnose, test and safely update itself.

**What you no longer assemble yourself:** a router package, an ORM, an auth library, a queue worker, a mailer SDK, a push-service SDK, a monitoring package, a UI component kit, a Tailwind build pipeline, an SPA framework, a JWT library, a TOTP library, an OAuth client, payment gateway SDKs, courier SDKs, an AI provider SDK, an MCP server, a sitemap/robots generator and a release tool — MyStack ships all of them as one coherent, internally tested codebase.

## The honest story

MyStack was designed, built and tested over **5+ years of continuous development** by one developer — [Sakibur Rahman (`sakibweb`)](https://github.com/sakibweb) — because every alternative meant accepting one of two trades: pull 40+ Composer packages and their transitive churn, or hand-roll everything and trust nothing.

Everything in the framework is written against one rule: **the code that ships is the code that is tested.** The regression suite, the production audit, the documentation and the editor intelligence are all generated from the same executable source — so what you read, what your IDE suggests and what actually runs can never silently disagree.

| Verified today | |
| --- | --- |
| Framework source | 31 library files · ~50,500 lines of PHP · 103 classes · 918 public methods |
| UI system | 3,523-entry theme-aware PHUI registry · PHP-native Tailwind-style CSS engine · ~500 KB self-contained PHJS browser runtime |
| Integrations | 24 OAuth/OIDC provider modes · 17+ fully wired payment gateways · 20 courier profiles (10 Bangladesh + 10 international) · SMTP/IMAP/POP3 mail · WebSocket/SSE · ntfy + VAPID Web Push · AI providers + MCP server |
| Validation | 120+ declarative rules including IBAN, BIC, ISBN, IMEI, JWT, Bengali text and UTF-8 integrity |
| Quality gates | 64-check smoke suite · read-only production audit · `doctor` with bounded self-repair · transactional updater with SHA-256 verification and rollback |
| Editor companion | 4,722 snippets · source-derived PHP stubs · 11 VS Code commands · workspace-trust and path-traversal guards |
| Requirements | PHP 8.1+ · nothing else mandatory |

## Capability tour

### Routing, security and APIs

`PHRO` is a fluent router with middleware, route groups, named routes, cache headers, sitemap/robots/manifest generation, channels and a layered request guard. `PHAP` collapses a validated, authenticated REST endpoint into one call.

```php
PHRO::post('/orders', [OrderController::class, 'store'])
    ->name('orders.store')
    ->middleware(AuthMiddleware::requireRole(['admin']))
    ->header('Cache-Control', 'no-store, private')
    ->disallow();

PHAP::api('POST /api/subscribers', 'auth',
    ['email' => 'required|email'],
    fn(array $data) => PHDB::insert('subscribers', $data),
    'Subscribed');
```

### Data, state and sessions

`PHDB` gives prepared CRUD, aggregates, pagination, transactions, unbuffered streaming, JSON/array columns and automatic schema synchronization across **MySQL/MariaDB (default), SQLite and PostgreSQL**. `PHLS` is an atomic WAL-mode SQLite store for cache-aside, TTL, counters, rate limits, tags and locks. `PHSE` adds expiring session values; `PHCO` adds secure, project-namespaced cookies.

```php
foreach (PHDB::fast('SELECT id, email FROM users WHERE status = ?', ['active']) as $row) {
    PHLS::remember('digest:' . $row['id'], 300, fn() => buildDigest($row['id']));
}
```

### UI, CSS and the browser runtime

`PHUI` renders 3,523 theme-aware components through three equivalent paths — `PHUI::ui()`, `@component`, `<x-ui-*>` — all following semantic theme tokens, so light/dark/custom themes restyle automatically. `PHCS` compiles Tailwind-style utility classes (plus an arbitrary `[prop:value]` fallback) in PHP, with no Node. `PHJC` is a Blade-style view compiler with auto-escaping `{{ }}`. `PHJS` is a self-contained browser runtime: declarative HTML actions, state, components, SPA navigation, prefetch, offline queue, keymaps, toasts, accessibility and Web Push — without Alpine, HTMX, React or Vue.

```html
<button x-on:click="toggle #panel; toast 'Opened'">Panel</button>
```

```php
echo PHUI::element('button:primary', [
    'slot' => 'Save',
    'class' => 'w-full md:w-auto',
    'phjs' => ['click' => 'toast "Saved"'],
]);
```

### Identity, cryptography and 2FA

`PHAU` covers identity creation/checking and a 24-mode OAuth/OIDC matrix with state, PKCE, DNS-pinned token exchange and normalized profiles. `PHTP` runs the full Authenticator lifecycle — enrollment, confirmation, replay-safe TOTP, bcrypt-hashed single-use recovery codes. `PHJT` issues HMAC JWTs; `PHED` provides versioned AES-GCM authenticated encryption.

```php
$enrollment = PHTP::enroll($userId, ['issuer' => 'My App']);   // inactive until confirmed
$qr = PHQR::make($enrollment['url']);                          // memory-safe PNG data URI
```

### Payments, couriers, mail and notifications

`PHPA` is a capability-checked facade: verify what a gateway supports before calling it, validate webhook signatures, keep fulfillment idempotent. Couriers ship 20 provider profiles with OAuth token caching. `PHEM` speaks SMTP/IMAP/POP3 natively and can queue deliveries into the local worker with retry/backoff. `PHFY` delivers ntfy public/private notifications and self-contained VAPID Web Push that survives closed tabs.

```php
$payment = PHPA::bkash()->setKeys(...)->sandbox(true)->charge(500.00, 'BDT', 'ORDER-1001');
$courier = PHPA::courier('pathao')->configure(['token' => $token])->track('CONS-1001');
PHEM::queue($from, $name, $to, '', '', 'Receipt', $html, $delay = 0, $tries = 3);
PHFY::private('Your export is ready', ['users' => ['me@example.com']]);
```

### Realtime, AI and media

`PHEV` serves a native WebSocket server, SSE streams and StreamUI. `PHAI` clusters multiple AI providers with fallback and exposes an MCP server with tools, prompts and resources. `PHOP` handles image/ZIP/text work (video through host FFmpeg), `PHQR` generates bounded QR images, `PHTR` translates through multiple providers.

```php
PHAI::tool('get_user', 'Fetch one user', ['id' => ['type' => 'integer']],
    fn(int $id) => PHDB::find('users', $id));
PHAI::routes('/mcp');
```

### Observability and operations

`PHMO` provides request/trace IDs, structured JSON logs with rotation and 90-day retention, `/health` and `/ready` probes, latency/error metrics, bounded reports and a debug-only dashboard. `PHCD` installs browser packages atomically with authorization, path containment and rollback. `PHDE` gates every debug surface behind one boolean.

## Security model

- **Ten request shields** behind `PHRO::guard()`: content-type, SQL injection, XSS, rate limit, attempt lockout, file upload (finfo MIME), header inspection, honeypot, open redirect and CSRF — with recursive URL/unicode/entity normalization.
- **Hardened sessions**: strict mode, HttpOnly, SameSite=Lax, automatic Secure, `regenerateId()` for fixation defense.
- **Proxy truth**: `REMOTE_ADDR` by default; `X-Forwarded-For`/Cloudflare headers honored only after CIDR validation of the immediate peer, walked right-to-left.
- **Prepared everywhere**: every PHDB identifier passes an allowlist regex; every value is bound; destructive deletes need explicit intent.
- **Crypto discipline**: AEAD (AES-GCM, PBKDF2-SHA512) with versioned envelopes; constant-time comparisons in JWT, TOTP, CSRF and webhook paths; separate keys per purpose.
- **OAuth integrity**: single-use state, PKCE S256, TLS-pinned DNS-resolved token exchange with private-network rejection.
- **SSRF boundaries**: AI bridge and remote fetches are HTTPS-only, allowlistable, timeout- and size-bounded, redirect-free.
- **HTTP denial by default**: `.htaccess` blocks dotfiles, all non-`index.php` PHP, runtime stores, CLI files and extension development files.
- **Updater trust chain**: pinned HTTPS to `codeload.github.com`, strict path allowlist, per-file SHA-256 + byte compare, staging validation (`php -l`, `node --check`, VSIX zip-slip scan), atomic activation, smoke gate, rollback that retains backups if restoration itself fails.

## The CLI: 84 commands that know the framework

| Category | Examples |
| --- | --- |
| Scaffolding (22 `make:*`) | `make:crud Product`, `make:command Report`, `make:migration CreateProducts`, `make:module Shop` |
| Inspection | `route:list`, `library:check PHDB`, `ui:search commerce`, `config:show`, `db:tables` |
| Queue & scheduler | `queue:push/work/failed/retry/forget/flush` with WAL, atomic reservation, exponential backoff and crashed-worker reclaim · `schedule:add/run/work` |
| Database | `migrate`, `migrate:status`, `migrate:rollback --yes`, `db:seed`, `db:check`, `schema:status` |
| Cache & build | `cache:status/warm/clear/prune`, `build:check`, `phjs:check`, `optimize` |
| Services | `websocket:start/status`, `mail:check`, `oauth:list`, `payment:list`, `courier:list`, `vapid:check`, `phfy:check` |
| Health & logs | `health:check`, `monitor:status`, `logs:tail/report` |
| Quality | `doctor [--fix]`, `audit`, `smoke`, `test:app` |
| Documentation | `docs:build`, `docs:check`, `extension:check` |
| Self-update | `update [path] [--check|--yes]` — byte-exact, allowlisted, rollback-protected |

`php mystack` always works; direct `mystack` runs via `mystack.cmd` (Windows) or the shebang/`mystack.sh` (Unix/macOS), and `cli:install` creates a user-level shim without touching system PATH. `--json` gives clean machine output; `NO_COLOR`/`--no-ansi` disable decoration.

## Testing culture

`php mystack smoke` runs **64 regression checks** covering: runtime and extensions, PHP syntax of every executable file, loader integrity, debug-UI gating, PHLS WAL concurrency and recovery, proxy validation, VAPID crypto capability, private-feed authorization, JWT round-trip, the OAuth provider matrix, TOTP replay/recovery, encryption round-trip, QR memory bounds, PHCD path safety and atomic install, PHDB streaming/schema-sync/multi-driver parity, payment and courier architecture, the mail queue bridge, PHUI registry integrity, fourteen PHJS runtime layers (including synchronized-build **and PHP↔JS injection equivalence**), Service Worker sync, cache directories, folder-map self-repair, the updater contract, documentation integrity, the BN↔EN manual structure contract, the console kernel registry, queue/scheduler/migration safety and cross-platform launchers.

`audit` re-runs the suite through a production lens; `doctor` is read-only with an explicit `--fix`; the updater refuses to finish until smoke passes — and rolls every changed file back if it fails.

## Documentation and AI layer

- **[docs portal](https://mystack-framework.github.io/docs/)** — searchable, self-contained, offline-capable.
- **31 per-library API pages** + `api.json` indexing all 918 public methods with parameters, return types and source hashes.
- **`llms.txt` / `llms-full.txt`** — byte-identical at repository root and on the Pages site, so AI assistants verify real signatures instead of inventing them.
- **`docs:check`** rejects stale catalogs by source hash; **`extension:check`** verifies the whole AI/editor artifact chain.
- Full manuals in **Bangla and English**, kept structurally identical by an automated smoke check.

## VS Code extension in detail

[MyStack Framework Helper](https://github.com/mystack-framework/mystack-extension) ships **4,722 snippets** and **103-class source-derived stubs**, regenerated straight from the framework checkout:

| Prefix | Covers |
| --- | --- |
| `mystack:` | canonical bootstrap patterns |
| `phro:` `phdb:` `phjs:` `phfy:` `phmo:` `phpa:` … | every public framework method, with parameter placeholders |
| `ui:` | all 3,523 PHUI components |
| `class:` `html:` | PHCS utilities and semantic HTML |

Eleven commands — Initialize workspace, Refresh stubs, Open documentation, Run doctor/audit/smoke, List routes, Serve dev server, Generate scaffold, Clear component cache, Show commands — all gated behind workspace trust, with traversal-safe path handling, zero telemetry and zero automatic execution.

## Requirements and hosting

| Need | For |
| --- | --- |
| PHP 8.1+ with `json`, `openssl`, `PDO`, `pdo_sqlite` | core framework |
| `mysqli` | MySQL/MariaDB via PHDB (default driver) |
| `curl` | OAuth, payments, couriers, AI, ntfy, remote APIs |
| `mbstring` | full Unicode/Bengali handling |
| `zip` | updater and PHCD/ZIP workflows |
| `sockets` | native WebSocket serving |
| HTTPS | secure cookies, OAuth, webhooks, Service Workers, Web Push |
| Apache/LiteSpeed rewrites | portable routing (PHP built-in server works for development) |
| Writable `.mystack/` + `src/cache/*` | state, logs and compiled assets |

Deploy by copying the project — the `.htaccess` guard denies runtime state, private PHP and CLI files from HTTP; compression (gzip/brotli) is a hosting-side setting worth enabling for `/app.js`.

## FAQ

**Do I need Composer or NPM?** No — zero runtime dependencies. PHCD can install browser assets later, atomically and optionally.
**Does it run on shared hosting?** Yes — that is the primary design target: cPanel/LiteSpeed, subfolder installs, portable paths, `.htaccess` protection.
**Which databases?** MySQL/MariaDB by default; SQLite and PostgreSQL are opt-in drivers with identical return shapes.
**Is there a template engine?** `PHJC` (Blade-style directives, auto-escaping) plus the `PHML` markup DSL.
**Do I need React/Vue/Alpine/HTMX?** No. PHJS is self-contained; its compatibility helpers recognize similar syntax but require nothing external.
**Realtime?** Native WebSocket server (CLI-supervised), SSE and StreamUI are built in.
**Mobile push?** VAPID Web Push works in browsers; native FCM/APNs needs your own transport adapter — the framework is honest about that boundary.
**Why no version numbers?** MyStack follows a rolling `main`; the updater compares exact bytes, so "latest" is always well-defined.
**Is it free for commercial use?** Yes — Apache License 2.0 (the VS Code extension is MIT).

## Guarantee boundary

Smoke tests prove code paths, synchronization and local capability. They do not prove live merchant approval, third-party uptime, production DNS/TLS, browser vendor policy, real traffic scale or backup-restore success — those need target-environment testing. Video processing needs host FFmpeg/`exec()`; mail needs a reachable SMTP server; queued mail keeps credentials inside the private `.mystack` store. The framework states these boundaries instead of hiding them.

## Who is MyStack for?

- **Solo developers and small teams** shipping complete products without maintaining a dependency graph.
- **Agencies on shared hosting** — portable paths and HTTP guards built for real cPanel/LiteSpeed environments.
- **Bangladeshi and South Asian commerce** — bKash, Nagad, SSLCommerz, Aamarpay, SurjoPay and ten local couriers are first-class citizens.
- **Bengali-first teams** — UTF-8/Bengali integrity is a tested guarantee and the full manual ships in Bangla.
- **AI-assisted workflows** — every public API is machine-indexed from source; agents verify signatures instead of inventing them.

## Community

- Start with the [documentation portal](https://mystack-framework.github.io/docs/) and the full manuals: [English](https://github.com/mystack-framework/mystack/blob/main/MANUAL_EN.md) · [বাংলা](https://github.com/mystack-framework/mystack/blob/main/MANUAL_BN.md).
- Ask questions in [discussions and issues](https://github.com/mystack-framework/mystack/issues); read [support guidance](../SUPPORT.md) first.
- Report vulnerabilities privately per the [security policy](../SECURITY.md) — never in public issues.
- Review [contribution](../CONTRIBUTING.md) and [governance](../GOVERNANCE.md) rules before proposing framework changes.

<div align="center">
  <sub>Built over 5+ years, tested every day since. · Created and maintained by <strong>Sakibur Rahman (sakibweb)</strong> · Apache License 2.0</sub>
</div>
