# Contributing to MyStack

Thank you for helping improve the MyStack ecosystem.

## Choose the correct repository

- Framework/runtime, libraries, PHJS, CLI or generated API docs: [`mystack`](https://github.com/mystack-framework/mystack)
- VS Code extension, stubs, snippets, VSIX or editor integration: [`mystack-extension`](https://github.com/mystack-framework/mystack-extension)
- Organization profile and shared community files: this `.github` repository
- Public website presentation: report through the organization profile repository unless a dedicated website issue tracker is available

## Before opening an issue

1. Search existing issues and documentation.
2. Reproduce the behavior with current official `main` source.
3. Remove credentials, personal data, access tokens and private logs.
4. For security vulnerabilities, follow `SECURITY.md` instead of creating a public issue.

## Pull requests

- Keep one focused change per pull request.
- Explain the problem, solution, compatibility impact and verification evidence.
- Preserve existing public APIs unless a breaking change was explicitly approved.
- Update documentation and generated metadata when public behavior changes.
- Add or update deterministic smoke coverage for framework behavior.
- Do not introduce required Composer/NPM dependencies or silently call external services.
- Keep MyStack versionless; never add a fixed framework version.
- Identify modified files and retain license/NOTICE attribution.

Framework changes should pass relevant PHP syntax checks, targeted tests and `php mystack smoke`. Extension changes should validate JavaScript/package metadata, regenerate source-derived stubs/snippets when required and validate the packaged VSIX.

Submitting a pull request does not grant merge, release or official-maintainer authority. Sakibur Rahman (`sakibweb`) or an explicitly authorized maintainer makes final decisions for official repositories.
