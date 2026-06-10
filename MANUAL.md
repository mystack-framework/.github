# MyStack Framework - Comprehensive User Manual

Welcome to the official documentation for **MyStack**, the ultimate zero-dependency, single-class oriented PHP framework. This manual is designed as a complete "book" for both human developers and AI assistants to fully understand and utilize the ecosystem.

---

## Table of Contents
1. [Introduction & Architecture](#1-introduction--architecture)
2. [CLI Tool (`mystack`)](#2-cli-tool-mystack)
3. [Routing & Security (`PHRO`)](#3-routing--security-phro)
4. [Database & ORM (`PHDB`)](#4-database--orm-phdb)
5. [User Interface (`PHUI` & `PHML`)](#5-user-interface-phui--phml)
6. [CSS Generator (`PHCS`)](#6-css-generator-phcs)
7. [JavaScript Bridge (`PHJS`)](#7-javascript-bridge-phjs)
8. [Payment Architecture (`PHPA`)](#8-payment-architecture-phpa)
9. [Other Core Libraries (`PHEM`, `PHAU`, `PHEV`)](#9-other-core-libraries)

---

## 1. Introduction & Architecture
MyStack does not rely on third-party packages (e.g., Composer or NPM). It uses a powerful dynamic importer.

### Directory Structure
- **`/library/`**: The core framework components (Do not edit).
- **`/app/`**: Contains Backend logic (Controllers, Models, Middleware). No subdirectories allowed.
- **`/component/`**: Contains Frontend UI elements and Views. No subdirectories allowed.
- **`/src/`**: Contains static assets like JS, CSS, and Cache.

### Dynamic Importer
Instead of standard `require` or `include`, use the global `import()` function.
```php
// Import a backend controller
import('app:UserController');

// Import a frontend view
import('component:dashboard');
```

---

## 2. CLI Tool (`mystack`)
The `mystack` CLI tool handles code generation, starting the server, and fixing code structure.

### Usage Examples:
- **Start the server**: `php mystack serve 8000`
- **Generate Starter Demo**: `php mystack get:started`
- **Generate Controller**: `php mystack make:controller User`
- **Generate Model**: `php mystack make:model Product`
- **Generate Component**: `php mystack make:component Alert`
- **Fix Code Issues**: `php mystack doctor` (Scans and fixes syntax, BOM, spaces, and permissions).

---

## 3. Routing & Security (`PHRO`)
`PHRO` is a robust router with built-in WAF (Web Application Firewall) shields.

### Basic Routing
```php
PHRO::get('/', [HomeController::class, 'index']);
PHRO::post('/submit', [FormController::class, 'save']);
```

### Middleware & Protection
```php
// Apply middleware
PHRO::add('GET', '/dashboard', [DashboardController::class, 'view'], ['AuthMiddleware']);

// Enable built-in Firewall
PHRO::guard();
```

---

## 4. Database & ORM (`PHDB`)
`PHDB` uses prepared statements to ensure absolute security against SQL injection.

### Configuration (in `index.php` or `.env`)
```php
PHDB::$host = 'localhost';
PHDB::$username = 'root';
PHDB::$password = 'secret';
PHDB::$dbname = 'mystack_db';
```

### Usage Examples
```php
// Select Data
$users = PHDB::query("SELECT * FROM users WHERE status = ?", ['active']);

// Insert Data
$userId = PHDB::query("INSERT INTO users (name, email) VALUES (?, ?)", ['John', 'john@example.com']);

// Update Data
PHDB::query("UPDATE users SET status = ? WHERE id = ?", ['inactive', 1]);
```

---

## 5. User Interface (`PHUI` & `PHML`)
MyStack strictly forbids Blade or Twig. Use `PHUI` to build reusable components.

### Using `PHUI`
You can define UI components in the `/component/` folder and render them easily:
```php
// Render a button component and pass data
echo PHUI::ui('html:button', [
    'text' => 'Click Me',
    'class' => 'bg-blue-500 text-white p-2 rounded'
]);
```

### Using `PHML` (PHP Markup Language)
Use `phml()` for a clean DSL syntax instead of messy HTML concatenation.
```php
echo phml(<<<DSL
div {
    class: "container mx-auto";
    h1 {
        class: "text-2xl font-bold";
        "Welcome to MyStack";
    }
}
DSL);
```

---

## 6. CSS Generator (`PHCS`)
MyStack uses `PHCS` to scan HTML/PHML classes and generate Tailwind-like utility CSS on the fly.

### Usage
Simply write standard Tailwind utility classes in your components.
```html
<div class="bg-red-500 hover:bg-red-700 text-white font-bold py-2 px-4 rounded">
    Dynamic CSS Button
</div>
```
`PHCS` will parse the `bg-red-500` and automatically append the valid CSS to the page header without needing Node.js or a build step.

---

## 7. JavaScript Bridge (`PHJS`)
`PHJS` brings Natural Language Processing to Javascript generation and natively supports Alpine.js and HTMX.

### Usage
```html
<!-- Native NLP Mapping -->
<button @click="<?= phjs('toast "Saved successfully!"') ?>">Save</button>

<!-- Complex DOM interaction -->
<button @click="<?= phjs('hide #modal then show #successMessage') ?>">Confirm</button>
```

---

## 8. Payment Architecture (`PHPA`)
`PHPA` is a massive payment gateway library supporting over 30 gateways (International, BD, and Crypto).

### Basic Configuration
```php
// Initialize Stripe
PHPA::stripe()->setKeys('pk_test_123', 'sk_test_123');

// Charge a user
$response = PHPA::stripe()->charge(50.00, 'USD', 'ORDER_001');

if ($response['success']) {
    echo "Payment successful! Transaction ID: " . $response['transaction_id'];
}
```

### Supported Gateways (Partial List)
- **International**: Stripe, Paypal, Razorpay, Braintree
- **Bangladesh (BD)**: Bkash, Nagad, SSLCommerz, Aamarpay
- **Crypto**: Binance, Coinbase, Coinpayments

---

## 9. Other Core Libraries
- **`PHAU` (Authentication)**: Manages secure login, sessions, and registration.
- **`PHEM` (Email)**: Robust email handler (SMTP/IMAP/POP3).
    ```php
    PHEM::smtp('smtp.example.com', 465, 'ssl');
    PHEM::smtpLogin('user@example.com', 'password');
    ```
- **`PHEV` (Events/WebSockets)**: Manages real-time data streaming and socket connections.

---
**End of Manual** - *Keep building robust, secure, and blazing-fast applications with MyStack!*
