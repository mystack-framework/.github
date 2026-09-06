# MyStack ecosystem reference

## Official projects

### 1. MyStack Framework

- Repository: <https://github.com/mystack-framework/mystack>
- Documentation: <https://mystack-framework.github.io/docs/>
- Machine API catalog: <https://mystack-framework.github.io/docs/api.json>
- AI references: <https://mystack-framework.github.io/llms.txt> and <https://mystack-framework.github.io/llms-full.txt>
- Release model: rolling official `main`; no fixed framework version
- Runtime model: zero-Composer PHP framework with a self-contained PHJS browser layer
- Full manuals: `MANUAL_EN.md` and `MANUAL_BN.md` in the framework repository; compact organization editions in this repository

The current framework contains thirty focused libraries plus the loader/path layer:

| Library | Responsibility |
| --- | --- |
| `DIR` / `Importer` | Portable filesystem/URL resolution and dynamic imports |
| `PHDE` | Debug state, error handling and debug API Bar |
| `PHRO` | Routing, middleware, guard, WAF, proxies, tracking and metadata routes |
| `PHOB` | Bridge to the optional `phob` code-protection extension |
| `PHEV` | WebSocket, SSE, StreamUI and events |
| `PHEM` | Native SMTP, IMAP and POP3 mail |
| `PHML` | Markup, layouts, partials and composition |
| `PHCS` | PHP-native utility CSS processing |
| `PHJS` | PHP-to-JavaScript DSL and self-contained browser runtime |
| `PHJC` | Page/view composition and compiled component cache |
| `PHCO` | Secure project-scoped cookies and namespaces |
| `PHSE` | Secure session lifecycle and expiration |
| `PHLS` | SQLite-backed local state, TTL, counters and rate limits |
| `PHDB` | Prepared database access, CRUD, streaming and schema sync |
| `PHRQ` | HTTP requests, CORS/CSP, streaming and Live Map |
| `PHQR` | Memory-safe QR generation |
| `PHED` | Authenticated application encryption |
| `PHTP` | OTP/TOTP, enrollment, replay protection and recovery |
| `PHTM` | Timezone, parsing, calculation and formatting |
| `PHVD` | Input and database-aware validation |
| `PHCD` | Authorized atomic client-package management |
| `PHJT` | HMAC JWT and key rotation |
| `PHTR` | Translation provider requests |
| `PHAU` | Identity, OAuth and OIDC flows |
| `PHOP` | Image, video, ZIP and text processing |
| `PHAI` | AI providers, clustering, MCP and guarded bridges |
| `PHAP` | Compact REST API resources and responses |
| `PHUI` | Registered reusable UI catalog |
| `PHPA` | Payments, webhooks, refunds and couriers |
| `PHFY` | ntfy, private subscriptions and Web Push |
| `PHMO` | Logs, trace IDs, health/readiness, metrics and alerts |

Exact signatures belong to the current machine-generated API catalog, not this overview.

### 2. MyStack Framework Helper

- Repository: <https://github.com/mystack-framework/mystack-extension>
- Type: official VS Code extension
- Purpose: source-derived PHP stubs, framework snippets, CLI command access and diagnostics
- Safety: workspace trust, validated relative paths, no hidden command execution, no automatic telemetry
- Platforms: Windows, macOS and Linux where VS Code and PHP are available

The extension package uses marketplace-required semantic versioning. That version must never be presented as a framework version.

### 3. MyStack website

- Website: <https://mystack-framework.github.io>
- Documentation portal: <https://mystack-framework.github.io/docs/>
- Purpose: public product surface, source-derived API search, SEO and AI discovery

## Compact bootstrap

```php
<?php
require_once 'library/library.php';

PHDE::debug(false);
PHDE::memory('512M');
PHTM::setZone('Asia/Dhaka');

PHRO::guard();
PHRO::key('replace-with-a-long-secret', false);
PHRO::track(false);

PHJT::key('replace-with-a-separate-jwt-secret');
PHJT::algorithm('HS512');

PHRO::get('/', fn () => 'MyStack');
PHRO::listen();
```

## Verification boundary

Framework code can verify syntax, deterministic regression behavior and local capability. Hosting modules, reverse-proxy configuration, live OAuth/payment credentials, provider approval, mobile push platforms and production scale require environment-specific testing.
