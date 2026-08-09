<div align="center">
  <a href="https://mystack-framework.github.io">
    <img src="https://mystack-framework.github.io/assets/og-mystack.png" alt="MyStack — One stack. Complete applications." width="900">
  </a>

  <br><br>

  [![Website](https://img.shields.io/badge/Website-Explore_MyStack-22d3ee?style=for-the-badge&logo=googlechrome&logoColor=07111f)](https://mystack-framework.github.io)
  [![Framework](https://img.shields.io/badge/Framework-Source-3b82f6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mystack-framework/mystack)
  [![Extension](https://img.shields.io/badge/VS_Code-Extension-a78bfa?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://github.com/mystack-framework/mystack-extension)

  **A cohesive, zero-Composer PHP application framework with its own browser runtime, UI system, security layer, developer CLI and source-aware editor companion.**

  [বাংলা পরিচিতি](README_BN.md)
</div>

## One ecosystem, three official surfaces

### MyStack Framework

[MyStack](https://github.com/mystack-framework/mystack) combines routing, guards, APIs, prepared database access, atomic local state, sessions, UI composition, utility CSS, a self-contained PHJS browser runtime, identity, encryption, payments, couriers, notifications, AI bridges and observability.

- **Portable:** designed for a domain root, subdomain or nested hosting folder.
- **Self-contained:** no required Composer, React, Vue, Alpine or HTMX runtime.
- **Source verified:** public API documentation is derived from current `library/*.php` files.
- **Operationally aware:** health/readiness probes, structured logs, trace IDs, metrics, alerts, audit and smoke testing.
- **Versionless:** follows the rolling official `main` branch; no fixed framework version is published.

```php
<?php
require_once 'library/library.php';

PHDE::debug(false);
PHRO::guard();
PHRO::key('replace-with-a-long-secret', false);

PHRO::get('/', fn () => PHUI::page('landing'));
PHRO::listen();
```

### MyStack Framework Helper

The official [MyStack VS Code extension](https://github.com/mystack-framework/mystack-extension) provides source-derived PHP stubs, thousands of framework snippets, command discovery, diagnostics and explicit MyStack CLI actions.

- Works on Windows, macOS and Linux through the project CLI.
- Respects VS Code workspace trust.
- Guards generated paths against traversal.
- Performs no automatic framework command, telemetry or hidden network activity.
- Keeps editor intelligence aligned with current framework source.

### Official website and documentation

The complete public portal is now available at **[mystack-framework.github.io](https://mystack-framework.github.io)**.

It includes the premium framework overview, searchable library catalog, source-generated API documentation, machine-readable API JSON, `llms.txt` and `llms-full.txt` for AI systems.

> [Reveal the full MyStack experience →](https://mystack-framework.github.io)

## Framework map

| Area | Libraries and tools |
| --- | --- |
| Routing, security and APIs | `PHRO`, `PHAP`, `PHRQ`, `PHVD` |
| Data, state and sessions | `PHDB`, `PHLS`, `PHSE`, `PHCO` |
| UI and browser runtime | `PHUI`, `PHML`, `PHCS`, `PHJS`, `PHJC` |
| Identity and cryptography | `PHAU`, `PHTP`, `PHED`, `PHJT` |
| Integrations and realtime | `PHEM`, `PHEV`, `PHPA`, `PHFY`, `PHTR` |
| Media, AI and utilities | `PHOP`, `PHQR`, `PHAI`, `PHTM`, `PHOB` |
| Operations | `PHDE`, `PHMO`, `PHCD`, `mystack` CLI |

## Developer workflow

```text
php mystack doctor
php mystack audit
php mystack smoke
php mystack docs:check
php mystack update --check
```

`php mystack` is the universal fallback. Direct `mystack` execution is also supported through the provided cross-platform launchers or the opt-in user shim.

## Community

- Read the [documentation](https://mystack-framework.github.io/docs/).
- Ask for help through the repository's issues or discussions after checking [support guidance](../SUPPORT.md).
- Report security concerns according to the [security policy](../SECURITY.md); never publish secrets or exploit details in a public issue.
- Review [contribution](../CONTRIBUTING.md) and [governance](../GOVERNANCE.md) before proposing framework changes.

<div align="center">
  <sub>Created and maintained by <strong>Sakibur Rahman (sakibweb)</strong> · Apache License 2.0</sub>
</div>
