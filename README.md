# MyStack organization profile repository

This repository powers the public GitHub organization profile and shared community-health files for the [MyStack Framework organization](https://github.com/mystack-framework).

## Official ecosystem

| Project | Purpose | Official link |
| --- | --- | --- |
| MyStack Framework | Versionless, zero-Composer PHP application framework | [mystack-framework/mystack](https://github.com/mystack-framework/mystack) |
| MyStack Framework Helper | Official VS Code extension with source-derived stubs, snippets and CLI integration | [mystack-framework/mystack-extension](https://github.com/mystack-framework/mystack-extension) |
| MyStack website | Framework overview, source-generated API catalog and AI discovery | [mystack-framework.github.io](https://mystack-framework.github.io) |

MyStack follows the rolling official `main` branch and has no fixed framework version. Extension package versions are independent and exist only because editor marketplaces require package versioning.

## Repository contents

- `profile/README.md` — public organization profile shown on GitHub (English default)
- `profile/README_EN.md`, `profile/README_BN.md` — explicitly named English and Bangla profile editions
- `AGENTS.md` — AI/agent ecosystem contract
- `ECOSYSTEM.md` — authoritative framework, extension and website map
- `MANUAL_EN.md`, `MANUAL_BN.md` — organization manuals (English and Bangla); `MANUAL.md` redirects to `MANUAL_EN.md`
- `CONTRIBUTING.md`, `SUPPORT.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `GOVERNANCE.md` — organization-wide collaboration policy
- `.github/` — default issue forms, pull-request template and ownership rules
- `llms.txt`, `llms-full.txt` — compact and extended AI discovery references

Framework API signatures and runtime behavior are authoritative only in the current [`mystack`](https://github.com/mystack-framework/mystack) source. This profile repository must never invent APIs, provider guarantees or framework version numbers.

## Ownership and license

Copyright © Sakibur Rahman (`sakibweb`). Organization documentation is distributed under the Apache License 2.0. Public issues and pull requests are welcome, but official write, merge and publication authority remains with the owner or explicitly authorized maintainers.
