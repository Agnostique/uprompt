# CLAUDE.md rules snippet (optional but recommended)

The `/uprompt` command only triggers when you type `/uprompt ...`.
To make the **standing rules apply to *every* message** (even plain-language ones,
without the command), paste the block below at the end of your project's
`CLAUDE.md`. Fill in the `<placeholders>` for your project.

---

## Working rules & solved lessons

### ⛔ Standing rules (always)
- **NO SCREENSHOTS as proof.** Verify only with automated assertions + logs + test runner + build. Visual sign-off is the user's. Never fabricate a PASS.
- **PROTECTED — do not touch:** <core logic / schema / migrations / auth / payment / generated code>.
- **Verify with:** <e.g. `npm test && npm run lint && npm run build`>.
- **Legal / compliance:** <e.g. keep consent/GDPR flows; license headers; no PII in logs>.
- **Security:** never push, never merge to the default branch, never force-push, never deploy to production. Releases are the user's job; you only verify readiness.
- **Quality bar:** <tests green, typecheck clean, lint clean, no new warnings>.
- **Resume:** if context runs low, continue from progress notes + `git log`; don't redo finished work.

### Solved — don't redo (hard-won lessons)
- <One line per durable lesson. Append as you go so future runs skip the dead-ends.>
