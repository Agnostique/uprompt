# /uprompt

**Turn a plain-language note into a disciplined engineering task** — for
[Claude Code](https://claude.com/claude-code) and any Claude-based coding agent.

You write casually:

```
/uprompt the checkout button overlaps the total on small screens, fix it
```

…and the command runs a rigorous flow: **read the code → find the root cause →
apply the fix → verify with tests/logs (not screenshots) → commit (no push) →
tell you exactly what to eyeball.**

🇹🇷 [Türkçe README](README.tr.md)

---

## Why this exists

Casual instructions get casual results. The same agent that flails on
"make it better" does great work when the request carries standing rules and
hard-won context. `/uprompt` bakes that discipline into a single reusable command:

- **No screenshots as proof.** Verify with assertions, logs, test runner, and
  build — let the *human* confirm the pixels. (This was born on a project where a
  render-capture tool burned ~700k tokens per call returning gray frames and
  faking visual "PASS" verdicts. Numbers don't lie; screenshots did.)
- **Protected zones.** Declare the files the agent must never touch (schema,
  auth, payments, generated code) once — they're respected on every run.
- **Accumulated lessons.** A "solved — don't redo" section that you grow over
  time, so the agent never walks back into the same dead-end.
- **Safe by default.** Never pushes, never deploys, never force-pushes. It
  prepares and verifies; *you* release.

The pattern is **domain-agnostic** — Unity, web, mobile, backend, data, anything.
Only the verify commands and protected zones change.

## Install

1. Copy the command into your project:
   ```
   your-project/.claude/commands/uprompt.md
   ```
   (Copy this repo's `.claude/commands/uprompt.md`.) For all your projects
   instead, drop it in `~/.claude/commands/uprompt.md`.

2. Open `.claude/commands/uprompt.md` and fill the `<placeholders>`:
   - **VERIFY WITH** — your automated checks (e.g. `npm test && npm run lint`)
   - **PROTECTED** — files/modules the agent must not touch
   - **QUALITY BAR**, **LEGAL/COMPLIANCE** — as needed

3. *(Optional)* Paste [`templates/CLAUDE-rules-snippet.md`](templates/CLAUDE-rules-snippet.md)
   into your project's `CLAUDE.md` so the standing rules apply to **every**
   message, not only `/uprompt` ones.

That's it — `/uprompt` is available immediately (no restart).

## Usage

```
/uprompt the date picker is off by one in the Sydney timezone
/uprompt add a loading skeleton to the dashboard cards
/uprompt the /api/orders endpoint 500s when the cart is empty — fix and add a test
```

Use `/uprompt` for **work** (fix/change/add). For **questions** ("what does this
do?"), plain text is enough.

## The flow

1. **Read & diagnose** — reads the real files, finds the root cause in code.
2. **Plan** — 1–3 sentences; picks a sensible default when ambiguous.
3. **Apply** — changes only what's needed; respects protected zones.
4. **Verify** — automated checks; *no screenshots*; never fakes a PASS.
5. **Commit** — one conventional commit; **no push**.
6. **Report** — what passed, and what you should visually confirm.

## Adapt it

See [`examples/`](examples/):
- [Unity (with Unity-MCP)](examples/unity-mcp.md) — where it started
- [Node / web](examples/web-node.md)
- [Python](examples/python.md)

## License

**PolyForm Noncommercial License 1.0.0** — free to use, modify, and share for
**noncommercial** purposes; **selling or commercial use requires a separate
license** from the author. See [LICENSE.md](LICENSE.md).

This is a *source-available* license, not an OSI-approved "open source" one,
because it intentionally restricts commercial resale.
