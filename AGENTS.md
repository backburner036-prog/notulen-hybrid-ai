# AGENTS.md — instructions for AI agents and bots

You are working in **Notulen** (`notulen-hybrid-ai`), an open project by AKAS
(Aksara Labs).

## What this is

Offline-first meeting minutes: Gemini Nano on-device first, cloud Gemini fallback, through one Firebase AI Logic SDK. Built for #BuildHybridAI 2026.

## Hard rules

- Meeting notes can be sensitive. Prefer the on-device path for private meetings and never commit real meeting content, API keys, or Firebase service-account credentials.
- Never ask the user to paste passwords, private keys, API keys, or tokens
  into chat. Secrets go in a local `.env` or the platform secret store only.
- Never commit secrets or personal data. Check `git status` before pushing.
- Do not invent features, demos, users, or metrics. If the README does not
  say it, do not claim it.
- Keep the licence, sponsor/credit lines, and safety warnings intact.

## Verify before you claim done

```bash
npm run check
```

CI (`.github/workflows/ci.yml`) must be green on the pull request. Report
what you actually ran and what it printed; do not claim tests passed if you
did not run them.
