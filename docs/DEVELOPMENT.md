# Development — notulen-hybrid-ai

Notulen — offline-first meeting minutes: Gemini Nano on-device first, cloud Gemini fallback, one Firebase AI Logic SDK. #BuildHybridAI 2026 (Web/Chrome).

## Repository layout

Top-level entries in this repository:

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

## Stack

- Node.js (`package.json` present)
- Static HTML entry point present

## Checks

CI runs the following commands (taken from the workflow files in this repo):

No workflow run commands were found; follow the README and run the project checks manually before opening a pull request.

Run the same checks locally before pushing. A pull request should only be merged when CI is green.

## Documentation

- [README](../README.md)
- [Architecture](ARCHITECTURE.md)
- [FAQ](../FAQ.md)
- [Agent guide](../AGENTS.md)
- [Changelog](../CHANGELOG.md)

## Safety

- Never commit secrets, tokens, private keys, or `.env` files.
- Keep changes small and describe how they were verified in the pull request.
