# MyStack ফ্রেমওয়ার্ক — অর্গানাইজেশন ম্যানুয়াল (বাংলা)

মানুষ ও AI অ্যাসিস্ট্যান্টদের জন্য একটি সংক্ষিপ্ত, যাচাই-করা পরিচিতি। অথোরিটেটিভ পূর্ণাঙ্গ রেফারেন্স হলো ফ্রেমওয়ার্ক রিপোর ফুল ম্যানুয়াল: **[MANUAL_EN.md](https://github.com/mystack-framework/mystack/blob/main/MANUAL_EN.md)** ও **[MANUAL_BN.md](https://github.com/mystack-framework/mystack/blob/main/MANUAL_BN.md)**, আর প্রতিটি public signature মেশিন-ইনডেক্সড আছে **[mystack-framework.github.io](https://mystack-framework.github.io)**-তে।

---

## সূচিপত্র
1. [পরিচিতি ও আর্কিটেকচার](#1-পরিচিতি-ও-আর্কিটেকচার)
2. [CLI টুল (`mystack`)](#2-cli-টুল-mystack)
3. [রাউটিং ও সিকিউরিটি (`PHRO`)](#3-রাউটিং-ও-সিকিউরিটি-phro)
4. [ডেটাবেস ও স্টেট (`PHDB`, `PHLS`)](#4-ডেটাবেস-ও-স্টেট-phdb-phls)
5. [ইউজার ইন্টারফেস (`PHUI`, `PHML`, `PHJC`)](#5-ইউজার-ইন্টারফেস-phui-phml-phjc)
6. [CSS ইঞ্জিন (`PHCS`)](#6-css-ইঞ্জিন-phcs)
7. [ব্রাউজার রানটাইম (`PHJS`)](#7-ব্রাউজার-রানটাইম-phjs)
8. [পেমেন্ট ও কোরিয়ার (`PHPA`)](#8-পেমেন্ট-ও-কোরিয়ার-phpa)
9. [অন্যান্য কোর লাইব্রেরি](#9-অন্যান্য-কোর-লাইব্রেরি)

---

## 1. পরিচিতি ও আর্কিটেকচার

MyStack একটি zero-Composer, zero-NPM PHP অ্যাপ্লিকেশন ফ্রেমওয়ার্ক: ত্রিশটি লাইব্রেরি প্লাস একটি লোডার, Apache/LiteSpeed হোস্টিংয়ে ডোমেইন রুট বা যেকোনো সাবফোল্ডারে চলে। এটি versionless rolling `main` ব্রাঞ্চ অনুসরণ করে।

### ডিরেক্টরি স্ট্রাকচার
- **`/library/`** — ফ্রেমওয়ার্ক নিজে (framework-level কাজ ছাড়া পরিবর্তন নয়)।
- **`/app/`** — ব্যাকএন্ড লজিক: controller, model, middleware। শুধু flat ফাইল, সাবডিরেক্টরি নয়।
- **`/component/`** — ভিউ ও UI কম্পোনেন্ট। শুধু flat ফাইল, সাবডিরেক্টরি নয়।
- **`/src/`** — PHJS/SW সোর্স ও `src/cache/{css,js,php}`-এ নামকরণ করা compiled cache।
- **`.mystack/`** — প্রাইভেট runtime state ও log; কখনো public বা commit নয়।

### ডাইনামিক ইমপোর্টার
ছড়িয়ে থাকা `require`/`include`-এর বদলে typed key দিয়ে global `import()` ব্যবহার করুন:
```php
import('app:UserController');
import('component:HomeView', 'js:custom.js');
```
Path resolve হয় `DIR::path()` / `DIR::link()` দিয়ে, project namespace `PHCO::path()` / `PHCO::pre()` দিয়ে — hosting path হারকোড করা যাবে না। ফ্রেমওয়ারক `.env` parse করে না এবং `APP_ENV`/`APP_DEBUG`-এ নির্ভরশীল নয়; runtime আচরণ `PHDE::debug(true|false)`-এর মতো API দিয়ে নিয়ন্ত্রিত।

---

## 2. CLI টুল (`mystack`)

৮৪-কমান্ডের console kernel: scaffolding, inspection, queue, scheduler, migration, health, quality gate আর self-updater।

```text
php mystack serve 8000              # ডেভ সার্ভার (validated port)
php mystack make:crud Product       # controller + model + view + routes
php mystack doctor                  # read-only structure/syntax/permission স্ক্যান
php mystack smoke                   # ৬৪টি ফ্রেমওয়ার্ক রেগ্রেশন চেক
php mystack audit                   # প্রোডাকশন-মুখী রিভিউ
php mystack route:list              # app execute না করে route ইন্সপেকশন
php mystack update --check          # অফিসিয়াল main-এর সাথে byte-exact diff
```

`php mystack` সবসময় চলে; সরাসরি `mystack` চলে `mystack.cmd` (Windows) বা shebang/`mystack.sh` (Unix/macOS) দিয়ে। Application command আবিষ্কার হয় flat `app/*Command.php` ফাইলের source token পড়ে — discovery-তে কোনো application code execute হয় না।

---

## 3. রাউটিং ও সিকিউরিটি (`PHRO`)

Fluent router — middleware, group, named route, cache header, sitemap/robots/manifest আর লেয়ার্ড request guard সহ।

```php
PHRO::guard();
PHRO::key('replace-with-a-long-secret', false);

PHRO::post('/orders', [OrderController::class, 'store'])
    ->name('orders.store')
    ->middleware(AuthMiddleware::requireRole(['admin']))
    ->header('Cache-Control', 'no-store, private')
    ->disallow();
```

Guard-এর আড়ালে দশটি shield চলে (content-type, SQLi, XSS, rate limit, attempt lockout, upload (finfo MIME), header inspection, honeypot, open redirect, CSRF)। Session হার্ডেনড; forwarded header কেবল `trustProxies()` CIDR যাচাইের পর trust পায়। State-changing ফর্মে `PHRO::csrfField()`, ইনপুটে `PHRO::gatherRequestData()`।

---

## 4. ডেটাবেস ও স্টেট (`PHDB`, `PHLS`)

`PHDB` prepared-statement-প্রথম নীতিতে: প্রতিটি identifier allowlist পাস করে, প্রতিটি value bind হয়।

```php
PHDB::$host = 'localhost';
PHDB::$username = 'app';
PHDB::$password = 'secret';
PHDB::$dbname = 'mystack_db';

$id   = PHDB::insert('users', ['name' => 'John', 'email' => 'john@example.com']);
$row  = PHDB::find('users', $id);
$rows = PHDB::select('users', '*', ['status' => 'active'], 50);
PHDB::update('users', ['status' => 'inactive'], ['id' => $id]);
```

Raw SQL যায় `PHDB::query()`/`fast()`-এ `?` placeholder আলাদা parameter array সহ; `fast()` unbuffered stream করে। `PHDB::$driver` দিয়ে `sqlite`/`pgsql` opt-in করা যায় (mysqli ডিফল্ট, অক্ষত)। `PHLS` — TTL cache, counter, rate limit, tag ও lock-এর জন্য অ্যাটমিক WAL-mode SQLite লোকাল স্টোর।

---

## 5. ইউজার ইন্টারফেস (`PHUI`, `PHML`, `PHJC`)

Blade নেই, Twig নেই, বাইরের কম্পোনেন্ট লাইব্রেরি নেই। `PHUI` — ৩,৫০০+ এন্ট্রির থিম-অ্যাওয়্যার রেজিস্ট্রি, তিনটি সমতুল্য render পাথ:

```php
echo PHUI::ui('ui:button-primary', ['slot' => 'Click Me', 'class' => 'bg-blue-500 text-white p-2 rounded']);
```
```blade
@component('ui:button-primary')Click Me@endcomponent
<x-ui-button-primary>Click Me</x-ui-button-primary>
```

`PHML` — markup DSL (`phml()`), `PHJC` — Blade-স্টাইল view compiler, auto-escaping `{{ }}` সহ। Untrusted text অবশ্যই escape করুন; raw পাথ explicit ও guarded।

---

## 6. CSS ইঞ্জিন (`PHCS`)

PHP-native Tailwind-স্টাইল utility প্রসেসিং — Node নেই, build step নেই। utility class লিখলেই `PHML::init()` per-route CSS cache বানায়; responsive/state/dark variant আর arbitrary `[prop:value]` fallback সাপোর্টেড।

```html
<div class="bg-red-500 hover:bg-red-700 text-white font-bold py-2 px-4 rounded">
    Dynamic CSS Button
</div>
```

---

## 7. ব্রাউজার রানটাইম (`PHJS`)

PHJS self-contained: declarative HTML action, state, components, SPA navigation, prefetch, offline queue, keymap, toast, accessibility আর Web Push — Alpine, HTMX, React বা Vue লাগে না। Compatibility helper মিল সিনট্যাক্স চেনে, কিন্তু PHJS-native আচরণই emit করে।

```html
<button x-on:click="toast 'Saved successfully!'">Save</button>
<button x-on:click="hide #modal; show #successMessage">Confirm</button>
```

PHP থেকে: `PHJS::gen()`, typed builder (`expr`, `object`, `module`) আর `app*()` emitter। Canonical source `src/js/PHJS-min.php`; smoke টেস্ট সব বিল্ডের sync যাচাই করে — PHP↔JS injection equivalence সহ।

---

## 8. পেমেন্ট ও কোরিয়ার (`PHPA`)

Capability-checked facade — ২৩টি gateway adapter (১৭টি সম্পূর্ণ কার্যকর: Stripe, PayPal, Razorpay, Square, Adyen, Mollie, crypto rails, bKash, Nagad, SSLCommerz, Aamarpay, SurjoPay…) আর ২০টি courier profile (১০ বাংলাদেশি + ১০ আন্তর্জাতিক)।

```php
$capability = PHPA::gatewayCapabilities('bkash');   // কল করার আগে যাচাই
$payment = PHPA::bkash()->setKeys(...)->sandbox(true)->charge(500.00, 'BDT', 'ORDER_001');
if (!empty($payment['success'])) {
    $verified = PHPA::bkash()->verify($payment['transaction_id']);
}
```

Webhook signature যাচাই করুন, fulfillment idempotent রাখুন, আর configured adapter-কে "integration-ready" বলুন — live merchant approval-এর প্রমাণ নয়।

---

## 9. অন্যান্য কোর লাইব্রেরি

- **`PHAU`** — identity, verification flow আর state/PKCE, DNS-pinned token exchange সহ ২৪-মোড OAuth/OIDC ম্যাট্রিক্স।
- **`PHTP`** — enrollment confirmation, replay প্রতিরোধ, bcrypt single-use recovery code সহ পূর্ণ TOTP/HOTP লাইফসাইকেল।
- **`PHJT` / `PHED`** — HMAC JWT; versioned AES-GCM authenticated encryption।
- **`PHEM`** — native SMTP/IMAP/POP3, retry/backoff সহ queue bridge।
- **`PHEV`** — WebSocket সার্ভার (CLI-supervised), SSE, StreamUI।
- **`PHFY`** — ntfy public/private নোটিফিকেশন আর self-contained VAPID Web Push।
- **`PHAI`** — multi-provider AI cluster এবং MCP সার্ভার (tools, prompts, resources)।
- **`PHMO` / `PHDE`** — trace ID, structured log, health/ready, metrics; debug gating।
- **`PHAP`, `PHRQ`, `PHVD`, `PHSE`, `PHCO`, `PHQR`, `PHOP`, `PHCD`, `PHTM`, `PHOB`** — compact REST API, HTTP client/CORS/CSP, ১২০+ validation rule, সেশন, secure কুকি, QR, মিডিয়া, প্যাকেজ ইনস্টল, সময়, কোড-প্রোটেকশন ব্রিজ।

---

**অর্গানাইজেশন ম্যানুয়াল সমাপ্ত।** পূর্ণাঙ্গ ২০-অধ্যায়ের ম্যানুয়াল: [ইংরেজি](https://github.com/mystack-framework/mystack/blob/main/MANUAL_EN.md) · [বাংলা](https://github.com/mystack-framework/mystack/blob/main/MANUAL_BN.md)। API-র সত্য executable source-তে; এই ম্যানুয়াল কখনো সেটাকে override করে না।
