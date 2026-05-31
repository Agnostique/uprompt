# Example adaptation — Node / web project

Fill the placeholders in `.claude/commands/uprompt.md` like this:

```
- **VERIFY WITH:** `npm test && npm run typecheck && npm run lint && npm run build`
- **PROTECTED — do not touch:** `prisma/schema.prisma`, `migrations/**`, `src/auth/**`, `src/billing/**`, anything generated under `dist/` or `*.gen.ts`.
- **LEGAL / COMPLIANCE:** never remove the cookie-consent / GDPR banner logic; keep SPDX license headers.
- **QUALITY BAR:** Jest green, `tsc --noEmit` clean, ESLint 0 errors, no new console warnings, all i18n keys present.
```

Usage:

```
/uprompt the date picker shows yesterday in the Sydney timezone, off by one
/uprompt add a loading skeleton to the dashboard cards
/uprompt the /api/orders endpoint 500s when the cart is empty — fix and add a test
```

The command reads the relevant files, finds the root cause, applies the fix,
runs the verify commands, commits (no push), and tells you what to eyeball.
