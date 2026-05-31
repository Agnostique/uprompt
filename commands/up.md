---
description: Turn a plain-language note into a disciplined task — read, diagnose, apply, verify (no screenshots), commit
argument-hint: <what to do, in plain language>
---

Translate the plain-language request below into a RIGOROUS engineering task and execute it. Think first, then act.

REQUEST:
$ARGUMENTS

## FLOW (in order)
1. **Read & diagnose:** READ the relevant files — don't guess. Find the root cause IN THE CODE. If resuming, check `git log` and any progress/report notes first.
2. **Plan:** state in 1–3 sentences what you'll do. If something is ambiguous, pick a sensible default, state the assumption, and continue — don't block the user.
3. **Apply:** make the change. Respect the PROTECTED zones below.
4. **Verify (AUTOMATED — NO screenshots):** assertions + logs + test runner + build/typecheck/lint. Visual confirmation is the user's job, not yours.
5. **Commit:** one conventional commit (`feat/fix(scope): ...`). DO NOT push.
6. **Report:** "These checks PASS: <log>. For visual confirmation, please look at <where>." Be honest — never claim PASS for anything you cannot actually verify.

## ⛔ STANDING RULES (always)
- **NO SCREENSHOTS as proof.** Render/screen captures can be unreliable and burn large amounts of context. Verify *only* with automated assertions + logs + test runner + build. Visual sign-off belongs to the user. **Never fabricate a PASS.**
- **PROTECTED — do not touch:** <list your untouchable files/modules — e.g. core domain logic, DB schema/migrations, auth/payment, generated code, vendored libs>.
- **VERIFY WITH:** <your project's automated checks — e.g. `npm test && npm run lint && npm run build`>.
- **LEGAL / COMPLIANCE:** <e.g. never remove consent/GDPR flows; keep license headers; don't log PII>.
- **SECURITY:** never push, never merge to the default branch, never force-push, never deploy to production / live infrastructure. Releases & deploys are the user's job — you only verify *readiness*.
- **QUALITY BAR:** <e.g. all tests green, typecheck clean, lint clean, no new warnings, i18n complete>.
- **RESUME:** if context runs low, continue from progress notes + `git log`; never redo finished work.

## SOLVED — DON'T REDO (hard-won lessons)
<Append durable lessons here as you solve tricky bugs, so future runs never repeat the dead-ends. One line each. Examples:>
- <"Feature X uses approach A, not B — B looked correct but broke under condition C. Keep A.">
- <"Component Y is regenerated at runtime, so editing it by hand never persists — change the generator/config instead.">
