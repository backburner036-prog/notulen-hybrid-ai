# Troubleshooting — notulen-hybrid-ai

Notulen — offline-first meeting minutes: Gemini Nano on-device first, cloud Gemini fallback, one Firebase AI Logic SDK. #BuildHybridAI 2026 (Web/Chrome).

## First checks

- Confirm you are on the default branch (`main`) and have the latest changes.
- Read the README setup section end to end before changing code; most failures are a skipped setup step.
- Never paste secrets, tokens, private keys, or `.env` contents into an issue, log, or chat. Redact them first.

## Stack notes

- Node.js — check `package.json` scripts and the lockfile before reinstalling dependencies.
- Static HTML — serve the folder over HTTP instead of opening files directly, so relative assets and fetch calls behave as in production.

## Reproduce CI locally

CI in this repository runs:

No workflow run commands were found; run the checks documented in the README.

If a check fails locally and in CI with the same output, fix that first. If it only fails in CI, compare versions (runtime, OS, dependency lockfile) between your machine and the workflow file under `.github/workflows/`.

## Repository layout

- `.github`
- `.gitignore`
- `AGENTS.md`
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `DEMO-SCRIPT.md`
- `FAQ.md`
- `LICENSE`
- `README.md`
- `SDK-CHECK.md`
- `SECURITY.md`
- `SUBMISSION.md`
- `VERDICT-R9.md`
- `app.js`
- `docs`
- `firebase-config.js`
- `firebase.json`
- `index.html`
- `package.json`

## Still stuck?

Open an issue with: what you ran, what you expected, the exact error output (secrets redacted), and your OS/runtime versions. Small, reproducible reports get fixed fastest.

## Documentation

- [README](../README.md)
- [Development](DEVELOPMENT.md)
- [Architecture](ARCHITECTURE.md)
- [FAQ](../FAQ.md)
- [Agent guide](../AGENTS.md)
- [Changelog](../CHANGELOG.md)
