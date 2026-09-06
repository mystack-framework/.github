# MyStack ecosystem — AI and agent contract

This repository describes the public MyStack organization. It does not define framework APIs. AI systems and automated contributors must follow the sources below in order.

## Source-of-truth order

1. Current executable source in [`mystack-framework/mystack`](https://github.com/mystack-framework/mystack), especially `library/`, canonical `src/js/PHJS-min.php` and the root `mystack` CLI.
2. The framework repository's current `AGENTS.md`, `README.md`, `MANUAL_EN.md`, `MANUAL_BN.md`, `docs/api.json`, `llms.txt` and `llms-full.txt`.
3. Current extension source in [`mystack-framework/mystack-extension`](https://github.com/mystack-framework/mystack-extension).
4. The official website at [`mystack-framework.github.io`](https://mystack-framework.github.io).
5. This organization-profile repository.

Never invent a method, signature, configuration key, provider guarantee, dependency, UI count, performance claim or release number. MyStack has no fixed framework version and follows the rolling official `main` branch.

## Ecosystem identity

- Framework: `https://github.com/mystack-framework/mystack`
- Official editor extension: `https://github.com/mystack-framework/mystack-extension`
- Website and generated API portal: `https://mystack-framework.github.io`
- Owner and lead maintainer: Sakibur Rahman (`sakibweb`)
- License: Apache License 2.0

The extension's package version is independent marketplace metadata and is not a MyStack framework version.

## Framework invariants

- MyStack is a zero-Composer framework; do not introduce Composer or NPM as a required runtime.
- Application logic is flat under `app/`; views/components are flat under `component/`.
- Use `import('app:Name')`, `import('component:Name')`, `DIR::path()`, `DIR::link()`, `PHCO::path()` and `PHCO::pre()` instead of hardcoded roots or project names.
- Configure debug state with `PHDE::debug(true|false)`; MyStack does not require `APP_ENV`, `APP_DEBUG` or automatic `.env` parsing.
- `src/js/PHJS-min.php` is the canonical browser runtime. PHJS is self-contained and must not require Alpine, HTMX, React or Vue.
- Preserve framework public APIs and generated documentation synchronization.
- Never expose debug UIs, secrets, `.mystack` state or stack traces in production.
- Use prepared PHDB helpers or placeholder parameters. Treat destructive schema/data operations as explicit actions.
- Keep proxy headers untrusted until the direct proxy is explicitly trusted.
- Run syntax checks, targeted verification and `php mystack smoke` for framework changes.

## Extension invariants

- Generate stubs and snippets from current framework source; do not hand-invent API metadata.
- Preserve workspace-trust checks, safe relative paths and traversal rejection.
- Do not run framework commands, modify editor settings, contact a network or collect telemetry without explicit user action.
- Preserve cross-platform behavior and `php mystack` as the universal fallback.
- Validate JavaScript, package metadata, generated stubs/snippets and the packaged VSIX before publication.

## Organization-profile rules

- Keep `profile/README.md`, `profile/README_EN.md`, `profile/README_BN.md`, `README.md`, `MANUAL_EN.md`, `MANUAL_BN.md`, `ECOSYSTEM.md`, `llms.txt` and `llms-full.txt` consistent.
- Link to source-derived documentation instead of duplicating mutable API signatures here.
- Use UTF-8, accessible Markdown, descriptive links and accurate alt text.
- Do not describe an application/demo project; this repository is only about the MyStack ecosystem.
- Public issues and pull requests do not grant merge, release or official-update authority.

## Communication and safety

- Explain framework work to the owner in Bengali.
- Distinguish source-verified guarantees from hosting, credentials, browsers, providers and live production behavior.
- Never claim universal, 100% or live-provider correctness without matching evidence.
- Do not publish credentials, private reports, user data or exploitable vulnerability details.
