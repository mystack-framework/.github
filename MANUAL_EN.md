# MyStack Framework — Organization Manual (English)

A compact, verified introduction for humans and AI assistants. The authoritative, exhaustive reference is the full framework manual: **[MANUAL_EN.md in `mystack`](https://github.com/mystack-framework/mystack/blob/main/MANUAL_EN.md)** (with a complete Bangla edition in `MANUAL_BN.md`), and every public signature is machine-indexed at **[mystack-framework.github.io](https://mystack-framework.github.io)**.

---

## Table of Contents
1. [Introduction & Architecture](#1-introduction--architecture)
2. [CLI Tool (`mystack`)](#2-cli-tool-mystack)
3. [Routing & Security (`PHRO`)](#3-routing--security-phro)
4. [Database & State (`PHDB`, `PHLS`)](#4-database--state-phdb-phls)
5. [User Interface (`PHUI`, `PHML`, `PHJC`)](#5-user-interface-phui-phml-phjc)
6. [CSS Engine (`PHCS`)](#6-css-engine-phcs)
7. [Browser Runtime (`PHJS`)](#7-browser-runtime-phjs)
8. [Payments & Couriers (`PHPA`)](#8-payments--couriers-phpa)
9. [Other Core Libraries](#9-other-core-libraries)

---

## 1. Introduction & Architecture

MyStack is a zero-Composer, zero-NPM PHP application framework: thirty libraries plus one loader, designed to run at a domain root or any subfolder on Apache/LiteSpeed hosting. It follows a rolling, versionless `main` branch.

### Directory Structure
- **`/library/`** — the framework itself (modify only for framework-level work).
- **`/app/`** — backend logic: controllers, models, middleware. Flat files only, no subdirectories.
- **`/component/`** — views and UI components. Flat files only, no subdirectories.
- **`/src/`** — PHJS/SW sources and named compiled caches under `src/cache/{css,js,php}`.
- **`.mystack/`** — private runtime state and logs; never expose or commit it.

### Dynamic Importer
Instead of scattered `require`/`include`, use the global `import()` with typed keys:
```php
import('app:UserController');
import('component:HomeView', 'js:custom.js');
```
Paths resolve through `DIR::path()` / `DIR::link()` and the project namespace through `PHCO::path()` / `PHCO::pre()` — never hardcode hosting paths. The framework does not parse `.env` or depend on `APP_ENV`/`APP_DEBUG`; runtime behavior is controlled by APIs like `PHDE::debug(true|false)`.

---

## 2. CLI Tool (`mystack`)

An 84-command console kernel: scaffolding, inspection, queue, scheduler, migrations, health, quality gates and a self-updater.

```text
php mystack serve 8000              # dev server (validated port)
php mystack make:crud Product       # controller + model + view + routes
php mystack doctor                  # read-only structure/syntax/permission scan
php mystack smoke                   # 64 framework regression checks
php mystack audit                   # production-oriented review
php mystack route:list              # inspect routes without executing the app
php mystack update --check           # byte-exact diff against official main
```

`php mystack` always works; direct `mystack` runs through `mystack.cmd` (Windows) or the shebang/`mystack.sh` (Unix/macOS). Application commands are discovered from flat `app/*Command.php` files by parsing source tokens — discovery never executes application code.

---

## 3. Routing & Security (`PHRO`)

Fluent router with middleware, groups, named routes, cache headers, sitemap/robots/manifest and a layered request guard.

```php
PHRO::guard();
PHRO::key('replace-with-a-long-secret', false);

PHRO::post('/orders', [OrderController::class, 'store'])
    ->name('orders.store')
    ->middleware(AuthMiddleware::requireRole(['admin']))
    ->header('Cache-Control', 'no-store, private')
    ->disallow();
```

The guard runs ten shields (content-type, SQLi, XSS, rate limit, attempt lockout, upload, header inspection, honeypot, open redirect, CSRF). Sessions are hardened; forwarded headers are trusted only after `trustProxies()` CIDR validation. Use `PHRO::csrfField()` in state-changing forms and `PHRO::gatherRequestData()` for input.

---

## 4. Database & State (`PHDB`, `PHLS`)

`PHDB` is prepared-statement-first: every identifier passes an allowlist, every value is bound.

```php
PHDB::$host = 'localhost';
PHDB::$username = 'app';
PHDB::$password = 'secret';
PHDB::$dbname = 'mystack_db';

$id  = PHDB::insert('users', ['name' => 'John', 'email' => 'john@example.com']);
$row = PHDB::find('users', $id);
$rows = PHDB::select('users', '*', ['status' => 'active'], 50);
PHDB::update('users', ['status' => 'inactive'], ['id' => $id]);
```

Raw SQL goes through `PHDB::query()`/`fast()` with `?` placeholders and a separate parameter array; `fast()` streams unbuffered. `PHDB::$driver` opts into `sqlite` or `pgsql` (mysqli stays the untouched default). `PHLS` provides atomic WAL-mode SQLite local state: TTL cache, counters, rate limits, tags and locks.

---

## 5. User Interface (`PHUI`, `PHML`, `PHJC`)

No Blade, no Twig, no external component libraries. `PHUI` is a 3,500+ entry theme-aware registry rendered three equivalent ways:

```php
echo PHUI::ui('ui:button-primary', ['slot' => 'Click Me', 'class' => 'bg-blue-500 text-white p-2 rounded']);
```
```blade
@component('ui:button-primary')Click Me@endcomponent
<x-ui-button-primary>Click Me</x-ui-button-primary>
```

`PHML` is a markup DSL (`phml()`), `PHJC` a Blade-style view compiler with auto-escaping `{{ }}`. Escape untrusted text; raw paths are explicit and guarded.

---

## 6. CSS Engine (`PHCS`)

PHP-native Tailwind-style utility processing — no Node, no build step. Write utility classes; `PHML::init()` builds per-route CSS caches automatically, including responsive/state/dark variants and an arbitrary `[prop:value]` fallback.

```html
<div class="bg-red-500 hover:bg-red-700 text-white font-bold py-2 px-4 rounded">
    Dynamic CSS Button
</div>
```

---

## 7. Browser Runtime (`PHJS`)

PHJS is self-contained: declarative HTML actions, state, components, SPA navigation, prefetch, offline queue, keymaps, toasts, accessibility and Web Push — Alpine, HTMX, React and Vue are not required. Compatibility helpers recognize similar syntax but emit PHJS-native behavior.

```html
<button x-on:click="toast 'Saved successfully!'">Save</button>
<button x-on:click="hide #modal; show #successMessage">Confirm</button>
```

From PHP: `PHJS::gen()`, typed builders (`expr`, `object`, `module`) and `app*()` emitters. The canonical source is `src/js/PHJS-min.php`; smoke tests verify all builds stay synchronized, including PHP↔JS injection equivalence.

---

## 8. Payments & Couriers (`PHPA`)

A capability-checked facade over 23 gateway adapters (17 fully wired: Stripe, PayPal, Razorpay, Square, Adyen, Mollie, crypto rails, bKash, Nagad, SSLCommerz, Aamarpay, SurjoPay…) and 20 courier profiles (10 Bangladesh + 10 international).

```php
$capability = PHPA::gatewayCapabilities('bkash');   // check before calling
$payment = PHPA::bkash()->setKeys(...)->sandbox(true)->charge(500.00, 'BDT', 'ORDER_001');
if (!empty($payment['success'])) {
    $verified = PHPA::bkash()->verify($payment['transaction_id']);
}
```

Verify webhook signatures, keep fulfillment idempotent, and treat a configured adapter as integration-ready — not proof of live merchant approval.

---

## 9. Other Core Libraries

- **`PHAU`** — identity, verification flows, 24-mode OAuth/OIDC matrix with state/PKCE and DNS-pinned token exchange.
- **`PHTP`** — TOTP/HOTP with enrollment confirmation, replay prevention, bcrypt recovery codes.
- **`PHJT` / `PHED`** — HMAC JWTs; versioned AES-GCM authenticated encryption.
- **`PHEM`** — native SMTP/IMAP/POP3 plus a queue bridge with retry/backoff.
- **`PHEV`** — WebSocket server (CLI-supervised), SSE, StreamUI.
- **`PHFY`** — ntfy public/private notifications and self-contained VAPID Web Push.
- **`PHAI`** — multi-provider AI cluster and MCP server (tools, prompts, resources).
- **`PHMO` / `PHDE`** — trace IDs, structured logs, health/ready, metrics; debug gating.
- **`PHAP`, `PHRQ`, `PHVD`, `PHSE`, `PHCO`, `PHQR`, `PHOP`, `PHCD`, `PHTM`, `PHOB`** — compact REST APIs, HTTP client/CORS/CSP, 120+ validation rules, sessions, secure cookies, QR, media, package installs, time, code-protection bridge.

---

**End of organization manual.** Full 20-chapter manuals: [English](https://github.com/mystack-framework/mystack/blob/main/MANUAL_EN.md) · [বাংলা](https://github.com/mystack-framework/mystack/blob/main/MANUAL_BN.md). API truth lives in executable source; this manual never overrides it.
