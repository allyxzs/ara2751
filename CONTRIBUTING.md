# Contributing to ARA 2751 — Field Biologist · Wolves

Thank you for helping improve this local-first, trilingual wolf field-biology agent.

## Principles
- **Local-first:** the page must work offline from `index.html`, with no account, tracking, analytics or network calls. Survey data stays on the user's device.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español. Update all three languages in the same commit and keep the READMEs in sync.
- **Scientific honesty:** methods guidance must record effort and uncertainty, distinguish minimum counts from estimates, and never encourage unpermitted capture, collaring or disturbance of wolves.

## Before you commit
1. Open `index.html` locally and check the field workflow in EN, PT and ES.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and focused, with a clear imperative message.

## Português
Mantenha o funcionamento local e offline, a paridade EN/PT/ES e o rigor científico com esforço e incerteza. Rode `node tests/run.mjs` antes de enviar.

## Español
Mantén el funcionamiento local y sin conexión, la paridad EN/PT/ES y el rigor científico con esfuerzo e incertidumbre. Ejecuta `node tests/run.mjs` antes de enviar.
