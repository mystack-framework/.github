<div align="center">
  <a href="https://mystack-framework.github.io">
    <img src="https://mystack-framework.github.io/assets/og-mystack.png" alt="MyStack — One stack. Complete applications." width="900">
  </a>

  <br><br>

  [![Website](https://img.shields.io/badge/Website-Explore_MyStack-22d3ee?style=for-the-badge&logo=googlechrome&logoColor=07111f)](https://mystack-framework.github.io)
  [![Framework](https://img.shields.io/badge/Framework-Source-3b82f6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mystack-framework/mystack)
  [![Extension](https://img.shields.io/badge/VS_Code-Extension-a78bfa?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://github.com/mystack-framework/mystack-extension)

  **একটি সম্পূর্ণ PHP স্ট্যাক — রাউটিং, সিকিউরিটি, ডেটাবেস, UI, ব্রাউজার রানটাইম, অথ, পেমেন্ট, রিয়েলটাইম, AI, observability আর CLI — Composer বা NPM নির্ভরতা ছাড়াই।**

  [English introduction](README_EN.md)
</div>

## আসলে MyStack কী?

MyStack একটি সম্পূর্ণ অ্যাপ্লিকেশন ফ্রেমওয়ার্ক, যা একটি মাত্র `index.php` দিয়ে চলে। যেকোনো Apache/LiteSpeed হোস্টে দিন — ডোমেইন রুট, সাবডোমেইন বা সাবফোল্ডার — আর পুরো প্রোডাক্ট বানান: পেজ, API, ড্যাশবোর্ড, webhook, push notification, পেমেন্ট, কোরিয়ার ট্র্যাকিং, রিয়েলটাইম চ্যাট, AI টুল — বারবার ডজনখানেক থার্ড-পার্টি প্যাকেজ জোড়া লাগাতে হবে না।

```php
<?php
require_once 'library/library.php';

PHDE::debug(false);
PHRO::guard();
PHRO::key('replace-with-a-long-secret', false);

PHRO::get('/', fn () => PHUI::page('landing'));
PHRO::listen();
```

এখানে `composer install` নেই, Node বিল্ড স্টেপ নেই, ছড়িয়ে থাকা কনফিগ ফাইলের ঝামেলা নেই। একটি লোডার, একে অপরকে চেনা ত্রিশটি লাইব্রেরি, আর একটি CLI — যে নিজেই ডায়াগনোসিস, টেস্ট ও নিরাপদ আপডেট করতে পারে।

**যা আপনি আর নিজে জোড়া লাগানোর দরকার নেই:** রাউটার প্যাকেজ, ORM, auth লাইব্রেরি, queue worker, মেইল SDK, push সার্ভিস SDK, মনিটরিং প্যাকেজ, UI কম্পোনেন্ট কিট, Tailwind বিল্ড পাইপলাইন, SPA ফ্রেমওয়ার্ক, JWT লাইব্রেরি, TOTP লাইব্রেরি, OAuth ক্লায়েন্ট, পেমেন্ট গেটওয়ে SDK, কোরিয়ার SDK, AI প্রোভাইডার SDK, MCP সার্ভার, sitemap/robots জেনারেটর আর রিলিজ টুল — সব মিলিয়ে MyStack একটি সুসংগঠিত, অভ্যন্তরীণভাবে টেস্ট করা কোডবেস।

## সৎ গল্প

MyStack ৫+ বছর ধরে ডিজাইন, তৈরি ও টেস্ট করেছেন একজন ডেভেলপার — [Sakibur Rahman (`sakibweb`)](https://github.com/sakibweb)। কারণ বিকল্প পথে দুটোর একটা মানতে হতো: ৪০+ Composer প্যাকেজ আর তাদের transitive ঝামেলা বহন করা, কিংবা নিজে হাতে সব বানিয়ে কিছুই বিশ্বাস না করা।

ফ্রেমওয়ার্কের প্রতিটি লাইন একটাই নিয়মে লেখা: **যে কোড শিপ হয়, সেই কোডই টেস্ট হয়।** রেগ্রেশন সুইট, প্রোডাকশন অডিট, ডকুমেন্টেশন আর এডিটর ইন্টেলিজেন্স — সবকিছুই একই executable source থেকে জেনারেট হয়; তাই যা পড়েন, যা আপনার IDE সাজেস্ট করে আর যা আসলে চলে — তিনটি কখনো চুপচাপ আলাদা হতে পারে না।

| আজ যা যাচাই করা | |
| --- | --- |
| ফ্রেমওয়ার্ক সোর্স | ৩১টি লাইব্রেরি ফাইল · ~৫০,৫০০ লাইন PHP · ১০৩টি class · ৯১৮টি public method |
| UI সিস্টেম | ৩,৫২৩-এন্ট্রি থিম-অ্যাওয়্যার PHUI রেজিস্ট্রি · PHP-native Tailwind-স্টাইল CSS ইঞ্জিন · ~৫০০KB self-contained PHJS ব্রাউজার রানটাইম |
| ইন্টিগ্রেশন | ২৪টি OAuth/OIDC প্রোভাইডার মোড · ১৭+ সম্পূর্ণ কার্যকর পেমেন্ট গেটওয়ে · ২০টি কোরিয়ার প্রোফাইল (১০ বাংলাদেশি + ১০ আন্তর্জাতিক) · SMTP/IMAP/POP3 মেইল · WebSocket/SSE · ntfy + VAPID Web Push · AI প্রোভাইডার + MCP সার্ভার |
| ভ্যালিডেশন | ১২০+ ডিক্লেরেটিভ রুল — IBAN, BIC, ISBN, IMEI, JWT, বাংলা টেক্সট ও UTF-8 ইন্টিগ্রিটি সহ |
| কোয়ালিটি গেট | ৬৪-চেক smoke সুইট · read-only প্রোডাকশন audit · bounded self-repair সহ `doctor` · SHA-256 যাচাই ও rollback সহ transactional আপডেটার |
| এডিটর কম্প্যানিয়ন | ৪,৭২২টি snippet · source থেকে জেনারেট করা PHP stub · ১১টি VS Code কমান্ড · workspace-trust ও path-traversal গার্ড |
| প্রয়োজন | PHP 8.1+ · এছাড়া বাধ্যতামূলক কিছু নেই |

## ক্যাপাবিলিটি ট্যুর

### রাউটিং, সিকিউরিটি ও API

`PHRO` — middleware, route group, named route, cache header, sitemap/robots/manifest, channel আর লেয়ার্ড request guard সহ fluent রাউটার। `PHAP` এক কলেই validation, auth সহ REST endpoint।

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

### ডেটা, স্টেট ও সেশন

`PHDB` — prepared CRUD, aggregate, pagination, transaction, unbuffered streaming, JSON/array column আর **MySQL/MariaDB (ডিফল্ট), SQLite, PostgreSQL** জুড়ে অটোমেটিক schema synchronization। `PHLS` — cache-aside, TTL, counter, rate limit, tag ও lock-এর জন্য অ্যাটমিক WAL-mode SQLite স্টোর। `PHSE`-তে expiring session value, `PHCO`-তে secure, project-namespaced কুকি।

```php
foreach (PHDB::fast('SELECT id, email FROM users WHERE status = ?', ['active']) as $row) {
    PHLS::remember('digest:' . $row['id'], 300, fn() => buildDigest($row['id']));
}
```

### UI, CSS ও ব্রাউজার রানটাইম

`PHUI` — ৩,৫২৩টি থিম-অ্যাওয়্যার কম্পোনেন্ট তিনটি সমতুল্য পথে: `PHUI::ui()`, `@component`, `<x-ui-*>` — সবগুলো semantic theme token মানে, তাই light/dark/custom theme-এ রঙ স্বয়ংক্রিয়ভাবে বদলায়। `PHCS` — PHP-তেই Tailwind-স্টাইল utility class compile করে (arbitrary `[prop:value]` fallback সহ), Node ছাড়া। `PHJC` — Blade-স্টাইল view compiler, auto-escaping `{{ }}` সহ। `PHJS` — self-contained ব্রাউজার রানটাইম: declarative HTML action, state, components, SPA navigation, prefetch, offline queue, keymap, toast, accessibility আর Web Push — Alpine, HTMX, React বা Vue ছাড়াই।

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

### Identity, cryptography ও 2FA

`PHAU` — identity তৈরি/যাচাই এবং state, PKCE, DNS-pinned token exchange, normalized profile সহ ২৪-মোড OAuth/OIDC ম্যাট্রিক্স। `PHTP` — পূর্ণ Authenticator লাইফসাইকেল: enrollment, confirm, replay-safe TOTP, bcrypt-hashed single-use recovery code। `PHJT` — HMAC JWT; `PHED` — versioned AES-GCM authenticated encryption।

```php
$enrollment = PHTP::enroll($userId, ['issuer' => 'My App']);   // confirm না করা পর্যন্ত inactive
$qr = PHQR::make($enrollment['url']);                          // memory-safe PNG data URI
```

### পেমেন্ট, কোরিয়ার, মেইল ও নোটিফিকেশন

`PHPA` — capability-checked facade: গেটওয়ে কী সাপোর্ট করে যাচাই করে তবেই কল করুন, webhook signature verify করুন, fulfillment idempotent রাখুন। কোরিয়ারে ২০টি provider profile, OAuth token caching সহ। `PHEM` — native SMTP/IMAP/POP3, retry/backoff সহ local worker-এ queue করা যায়। `PHFY` — ntfy public/private নোটিফিকেশন আর self-contained VAPID Web Push, যা ট্যাব বন্ধ থাকলেও পৌঁছায়।

```php
$payment = PHPA::bkash()->setKeys(...)->sandbox(true)->charge(500.00, 'BDT', 'ORDER-1001');
$courier = PHPA::courier('pathao')->configure(['token' => $token])->track('CONS-1001');
PHEM::queue($from, $name, $to, '', '', 'Receipt', $html, $delay = 0, $tries = 3);
PHFY::private('Your export is ready', ['users' => ['me@example.com']]);
```

### রিয়েলটাইম, AI ও মিডিয়া

`PHEV` — native WebSocket সার্ভার, SSE stream ও StreamUI। `PHAI` — একাধিক AI প্রোভাইডার cluster/fallback এবং tools, prompts, resources সহ MCP সার্ভার। `PHOP` — image/ZIP/text প্রসেসিং (video host FFmpeg-এর উপর নির্ভরশীল), `PHQR` — bounded QR image, `PHTR` — একাধিক প্রোভাইডারে translation।

```php
PHAI::tool('get_user', 'Fetch one user', ['id' => ['type' => 'integer']],
    fn(int $id) => PHDB::find('users', $id));
PHAI::routes('/mcp');
```

### Observability ও অপারেশন

`PHMO` — request/trace ID, rotation ও ৯০-দিন retention সহ structured JSON log, `/health` ও `/ready` probe, latency/error metrics, bounded report আর debug-only dashboard। `PHCD` — authorization, path containment ও rollback সহ অ্যাটমিক browser-package install। প্রতিটি debug surface `PHDE`-এর একটি boolean-এর আড়ালে।

## সিকিউরিটি মডেল

- **দশটি request shield** `PHRO::guard()`-এর আড়ালে: content-type, SQL injection, XSS, rate limit, attempt lockout, file upload (finfo MIME), header inspection, honeypot, open redirect ও CSRF — recursive URL/unicode/entity normalization সহ।
- **হার্ডেনড সেশন**: strict mode, HttpOnly, SameSite=Lax, স্বয়ংক্রিয় Secure, fixation-প্রতিরোধে `regenerateId()`।
- **Proxy সত্যতা**: ডিফল্টে `REMOTE_ADDR`; `X-Forwarded-For`/Cloudflare header কেবল immediate peer-এর CIDR যাচাইের পর, ডান-থেকে-বামে walk করে।
- **সর্বত্র prepared**: প্রতিটি PHDB identifier allowlist regex পাস করে, প্রতিটি value bind হয়; destructive delete-এ স্পষ্ট অনুমতি লাগে।
- **ক্রিপ্টো শৃঙ্খলা**: AEAD (AES-GCM, PBKDF2-SHA512) versioned envelope; JWT, TOTP, CSRF, webhook পাথে constant-time comparison; প্রতিটি কাজের জন্য আলাদা key।
- **OAuth অখণ্ডতা**: single-use state, PKCE S256, DNS-resolved token exchange TLS-pinned, private-network rejection সহ।
- **SSRF সীমানা**: AI bridge ও remote fetch HTTPS-only, allowlist-যোগ্য, timeout ও size-bounded, redirect-বিহীন।
- **ডিফল্টে HTTP-অনুপস্থিতি**: `.htaccess` ডটফাইল, `index.php`-ব্যতীত সব PHP, runtime store, CLI ফাইল ও extension development ফাইল ব্লক করে।
- **আপডেটার trust chain**: `codeload.github.com`-এ pinned HTTPS, strict path allowlist, প্রতি-ফাইল SHA-256 + byte compare, staging validation (`php -l`, `node --check`, VSIX zip-slip scan), অ্যাটমিক activation, smoke gate — আর rollback, যেখানে restore ব্যর্থ হলে ব্যাকআপ রেখে দেওয়া হয়।

## CLI: ফ্রেমওয়ার্ক চেনা ৮৪টি কমান্ড

| ক্যাটাগরি | উদাহরণ |
| --- | --- |
| Scaffolding (২২টি `make:*`) | `make:crud Product`, `make:command Report`, `make:migration CreateProducts`, `make:module Shop` |
| Inspection | `route:list`, `library:check PHDB`, `ui:search commerce`, `config:show`, `db:tables` |
| Queue ও scheduler | WAL, অ্যাটমিক reservation, exponential backoff ও crashed-worker reclaim সহ `queue:push/work/failed/retry/forget/flush` · `schedule:add/run/work` |
| Database | `migrate`, `migrate:status`, `migrate:rollback --yes`, `db:seed`, `db:check`, `schema:status` |
| Cache ও build | `cache:status/warm/clear/prune`, `build:check`, `phjs:check`, `optimize` |
| Services | `websocket:start/status`, `mail:check`, `oauth:list`, `payment:list`, `courier:list`, `vapid:check`, `phfy:check` |
| Health ও logs | `health:check`, `monitor:status`, `logs:tail/report` |
| Quality | `doctor [--fix]`, `audit`, `smoke`, `test:app` |
| Documentation | `docs:build`, `docs:check`, `extension:check` |
| Self-update | `update [path] [--check|--yes]` — byte-exact, allowlisted, rollback-নিরাপদ |

`php mystack` সবসময় চলে; সরাসরি `mystack` চলে `mystack.cmd` (Windows) বা shebang/`mystack.sh` (Unix/macOS) দিয়ে, আর `cli:install` system PATH না ছুঁয়ে user-level shim বানায়। `--json` মেশিন-আউটপুট দেয়; `NO_COLOR`/`--no-ansi` সাজানো আউটপুট বন্ধ করে।

## টেস্টিং সংস্কৃতি

`php mystack smoke` **৬৪টি রেগ্রেশন চেক** চালায় — runtime ও extension, প্রতিটি executable ফাইলের PHP syntax, loader ইন্টিগ্রিটি, debug-UI gating, PHLS WAL concurrency ও recovery, proxy যাচাই, VAPID crypto capability, private-feed authorization, JWT round-trip, OAuth provider matrix, TOTP replay/recovery, encryption round-trip, QR memory bounds, PHCD path safety ও অ্যাটমিক install, PHDB streaming/schema-sync/multi-driver parity, পেমেন্ট-কোরিয়ার আর্কিটেকচার, mail queue bridge, PHUI রেজিস্ট্রি ইন্টিগ্রিটি, চোদ্দটি PHJS রানটাইম লেয়ার (synchronized build **এবং PHP↔JS injection equivalence** সহ), Service Worker sync, cache ডিরেক্টরি, folder-map self-repair, আপডেটার contract, ডকুমেন্টেশন ইন্টিগ্রিটি, BN↔EN ম্যানুয়াল structure contract, console kernel registry, queue/scheduler/migration safety আর cross-platform launcher।

`audit` সেই সুইট প্রোডাকশন-লেন্সে রান করে; `doctor` read-only, explicit `--fix` ছাড়া ছোঁয়াছুয়ি নেই; আপডেটার smoke পাস না হলে শেষই হয় না — ব্যর্থ হলে প্রতিটি বদলানো ফাইল rollback করে।

## ডকুমেন্টেশন ও AI স্তর

- **[ডকস পোর্টাল](https://mystack-framework.github.io/docs/)** — সার্চেবল, self-contained, অফলাইনেও চলে।
- **৩১টি per-library API পেজ** + parameters, return types ও source hash সহ ৯১৮টি public method-এর `api.json` ইনডেক্স।
- **`llms.txt` / `llms-full.txt`** — repo root ও Pages সাইটে byte-identical, তাই AI অ্যাসিস্ট্যান্ট কল্পনা না করে আসল signature দিয়ে উত্তর দেয়।
- **`docs:check`** source hash মিলিয়ে stale catalog বাতিল করে; **`extension:check`** পুরো AI/editor artifact chain যাচাই করে।
- পূর্ণ ম্যানুয়াল **বাংলা ও ইংরেজিতে**, automated smoke check দিয়ে গাঠনিকভাবে অভিন্ন রাখা।

## VS Code extension বিস্তারিত

[MyStack Framework Helper](https://github.com/mystack-framework/mystack-extension) ফ্রেমওয়ার্ক checkout থেকে সরাসরি জেনারেট করা **৪,৭২২টি snippet** আর **১০৩-class source-derived stub** নিয়ে আসে:

| Prefix | কভারেজ |
| --- | --- |
| `mystack:` | canonical bootstrap প্যাটার্ন |
| `phro:` `phdb:` `phjs:` `phfy:` `phmo:` `phpa:` … | parameter placeholder সহ প্রতিটি public framework method |
| `ui:` | ৩,৫২৩টি PHUI কম্পোনেন্টের সবগুলো |
| `class:` `html:` | PHCS utility ও semantic HTML |

এগারোটি কমান্ড — Initialize workspace, Refresh stubs, Open documentation, Run doctor/audit/smoke, List routes, Serve dev server, Generate scaffold, Clear component cache, Show commands — সব workspace-trust-এর আড়ালে, traversal-নিরাপদ path handling, শূন্য telemetry, শূন্য অটোমেটিক execution।

## প্রয়োজন ও হোস্টিং

| দরকার | কীসের জন্য |
| --- | --- |
| PHP 8.1+ সহ `json`, `openssl`, `PDO`, `pdo_sqlite` | কোর ফ্রেমওয়ার্ক |
| `mysqli` | PHDB-তে MySQL/MariaDB (ডিফল্ট driver) |
| `curl` | OAuth, পেমেন্ট, কোরিয়ার, AI, ntfy, remote API |
| `mbstring` | সম্পূর্ণ Unicode/বাংলা হ্যান্ডলিং |
| `zip` | আপডেটার ও PHCD/ZIP ওয়ার্কফ্লো |
| `sockets` | native WebSocket serving |
| HTTPS | secure কুকি, OAuth, webhook, Service Worker, Web Push |
| Apache/LiteSpeed rewrite | পোর্টেবল রাউটিং (ডেভে PHP built-in serverও চলে) |
| লেখা-যায় এমন `.mystack/` + `src/cache/*` | state, log ও compiled asset |

প্রজেক্ট কপি করলেই ডিপ্লয় হয় — `.htaccess` guard runtime state, private PHP ও CLI ফাইল HTTP থেকে ব্লক করে; `/app.js`-এর জন্য gzip/brotli hosting-side সেটিং, চালু করা উচিত।

## FAQ

**Composer বা NPM লাগবে?** না — শূন্য runtime dependency। চাইলে PHCD পরে browser asset অ্যাটমিকভাবে ইনস্টল করতে পারে, এটা optional।
**Shared hosting-এ চলবে?** হ্যাঁ — এটাই মূল ডিজাইন টার্গেট: cPanel/LiteSpeed, সাবফোল্ডার ইনস্টল, portable path, `.htaccess` প্রোটেকশন।
**কোন ডেটাবেস?** ডিফল্টে MySQL/MariaDB; SQLite ও PostgreSQL opt-in driver, একই return shape সহ।
**টেমপ্লেট ইঞ্জিন আছে?** `PHJC` (Blade-স্টাইল directive, auto-escaping) এবং `PHML` markup DSL।
**React/Vue/Alpine/HTMX লাগবে?** না। PHJS self-contained; এর compatibility helper-রা মিল সিনট্যাক্স চেনে কিন্তু বাইরের কিছু দাবি করে না।
**Realtime?** Native WebSocket সার্ভার (CLI-supervised), SSE ও StreamUI সাবিতই আছে।
**মোবাইল push?** ব্রাউজারে VAPID Web Push চলে; native FCM/APNs-এর জন্য নিজের transport adapter লাগবে — ফ্রেমওয়ারক এই সীমানা লুকায় না, বলে দেয়।
**ভার্সন নম্বর কেন নেই?** MyStack rolling `main` অনুসরণ করে; আপডেটার exact byte তুলনা করে, তাই "latest" সবসময় সুসংজ্ঞায়িত।
**কমার্শিয়াল ব্যবহার ফ্রি?** হ্যাঁ — Apache License 2.0 (VS Code extension টা MIT)।

## Guarantee boundary

Smoke টেস্ট code path, synchronization ও লোকাল ক্যাপাবিলিটি প্রমাণ করে। live merchant approval, third-party uptime, production DNS/TLS, browser vendor policy, আসল traffic scale বা backup-restore সফলতা প্রমাণ করে না — সেগুলোর জন্য target-environment টেস্টিং লাগবে। Video প্রসেসিং-এ host FFmpeg/`exec()` লাগে; মেইলের জন্য reachable SMTP server লাগে; queued mail এর credential private `.mystack` store-এ থাকে। ফ্রেমওয়ার্ক এই সীমানাগুলো লোকে না, প্রকাশ্যে বলে।

## কার জন্য MyStack?

- **সোলো ডেভেলপার ও ছোট টিম** — dependency graph মেইনটেইন না করে সম্পূর্ণ প্রোডাক্ট শিপ করতে চান।
- **Shared hosting-এ কাজ করা এজেন্সি** — portable path আর HTTP guard আসল cPanel/LiteSpeed এনভায়রনমেন্টের জন্য বানানো।
- **বাংলাদেশি ও দক্ষিণ এশীয় কমার্স** — bKash, Nagad, SSLCommerz, Aamarpay, SurjoPay আর দশটি লোকাল কোরিয়ার প্রথম-শ্রেণীর নাগরিক।
- **বাংলা-প্রধান টিম** — UTF-8/বাংলা ইন্টিগ্রিটি টেস্ট-করা গ্যারান্টি, পূর্ণ ম্যানুয়ালই বাংলায়।
- **AI-সহায়তাকৃত কাজ** — প্রতিটি public API সোর্স থেকে মেশিন-ইনডেক্সড; agent কল্পনা না করে signature যাচাই করে।

## কমিউনিটি

- শুরু করুন [ডকুমেন্টেশন পোর্টাল](https://mystack-framework.github.io/docs/) ও পূর্ণাঙ্গ ম্যানুয়াল দিয়ে: [ইংরেজি](https://github.com/mystack-framework/mystack/blob/main/MANUAL_EN.md) · [বাংলা](https://github.com/mystack-framework/mystack/blob/main/MANUAL_BN.md)।
- প্রশ্ন করুন [discussion ও issue-এ](https://github.com/mystack-framework/mystack/issues); আগে [সাপোর্ট গাইড](../SUPPORT.md) পড়ে নিন।
- দুর্বলতা রিপোর্ট করুন ব্যক্তিগতভাবে [সিকিউরিটি পলিসি](../SECURITY.md) অনুযায়ী — পাবলিক issue-এ কখনো নয়।
- ফ্রেমওয়ার্ক পরিবর্তন প্রস্তাবের আগে [কন্ট্রিবিউশন](../CONTRIBUTING.md) ও [গভর্নেন্স](../GOVERNANCE.md) নিয়ম দেখে নিন।

<div align="center">
  <sub>৫+ বছরে তৈরি, প্রতিদিন টেস্ট করা। · তৈরি ও রক্ষণাবেক্ষণ: <strong>Sakibur Rahman (sakibweb)</strong> · Apache License 2.0</sub>
</div>
