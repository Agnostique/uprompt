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

## Why would you use this?

Plain Claude Code already reads code and makes changes. `/uprompt` is worth it
when you keep hitting the same friction:

- **You repeat the same rules every time.** "Don't touch the schema, run the
  tests, don't push." `/uprompt` says it once, every run, automatically — so a
  one-line request still lands inside your guardrails.
- **You got burned by a confident-but-wrong "done."** The command verifies with
  tests/logs/build and is told never to fake a PASS — it reports what actually
  passed and hands the visual check to you. Fewer "it said it worked" surprises.
- **The agent rediscovers solved problems.** The "solved — don't redo" section is
  memory you grow: each tricky bug's root cause is written down so the next run
  doesn't walk back into the same dead-end.
- **You want a consistent, reviewable trail.** Every task ends in one conventional
  commit — never a push, never a surprise deploy. You stay the release gate.
- **Screenshots are unreliable or expensive in your setup.** (Headless CI, an MCP
  that returns gray frames, image-token cost.) Numeric verification sidesteps all
  of it.

### Who it's for
Solo devs and small teams who drive a codebase through Claude Code and want
casual requests to behave like disciplined tasks — without writing a paragraph of
instructions each time.

### When *not* to reach for it
For an explanation or a "which library should I use?" question, plain text is
better — you don't need the read→fix→verify→commit machinery. See the
[walkthrough](examples/walkthrough.md) for the task-vs-question line.

## Install

> Note: there is **no** "paste a GitHub URL and it auto-installs" feature in
> Claude Code. Use one of the two methods below.

### Option A — as a plugin (auto-updates)

```
/plugin marketplace add Agnostique/uprompt
/plugin install uprompt@uprompt
/reload-plugins
```

The command is then available as **`/uprompt:uprompt`** — Claude Code namespaces
every plugin command as `plugin:command`. Tab-complete it with `/up` + Tab.
Update later with `/plugin marketplace update uprompt`.

Want a bare `/uprompt` instead of the namespaced form? Use Option B.

### Option B — manual copy (bare `/uprompt`)

Copy [`commands/uprompt.md`](commands/uprompt.md) into your project:

```
your-project/.claude/commands/uprompt.md
```

For **all** your projects instead, drop it in `~/.claude/commands/uprompt.md`.
Project- and user-level commands are **not** namespaced, so it's just
**`/uprompt`**. Available immediately (no restart).

> **The command name is just the filename.** Rename it to whatever you like for a
> shorter trigger — `up.md` → `/up`, `fix.md` → `/fix`, etc.

### Then: adapt it

Open the installed `uprompt.md` and fill the `<placeholders>`:
- **VERIFY WITH** — your automated checks (e.g. `npm test && npm run lint`)
- **PROTECTED** — files/modules the agent must not touch
- **QUALITY BAR**, **LEGAL/COMPLIANCE** — as needed

*(Optional)* Paste [`templates/CLAUDE-rules-snippet.md`](templates/CLAUDE-rules-snippet.md)
into your project's `CLAUDE.md` so the standing rules apply to **every** message,
not only `/uprompt` ones.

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
- [**Walkthrough — what you type vs. what happens**](examples/walkthrough.md) — annotated, start here
- [Unity (with Unity-MCP)](examples/unity-mcp.md) — where it started
- [Node / web](examples/web-node.md)
- [Python](examples/python.md)

## License

**PolyForm Noncommercial License 1.0.0** — free to use, modify, and share for
**noncommercial** purposes; **selling or commercial use requires a separate
license** from the author. See [LICENSE.md](LICENSE.md).

This is a *source-available* license, not an OSI-approved "open source" one,
because it intentionally restricts commercial resale.
