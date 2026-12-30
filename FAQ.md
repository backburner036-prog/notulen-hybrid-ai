# Notulen — FAQ

## What is this?

Offline-first meeting minutes: Gemini Nano on-device first, cloud Gemini fallback, through one Firebase AI Logic SDK. Built for #BuildHybridAI 2026.

## Who made it?

AKAS (Aksara Labs). See the README for the full story and credits.

## How do I check it works?

Run the project check from the repository root:

```bash
npm run check
```

CI runs the same path on every pull request.

## Is it safe to use with real money / real data?

Meeting notes can be sensitive. Prefer the on-device path for private meetings and never commit real meeting content, API keys, or Firebase service-account credentials.

## Can I copy or modify it?

Check the `LICENSE` file in this repository; it states the terms. Keep the
copyright and licence notices when you reuse the code.

## Where do I report a bug or ask for a feature?

Open a GitHub issue using the templates in `.github/ISSUE_TEMPLATE/`.
Never paste secrets or personal data into an issue.
