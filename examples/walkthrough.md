# Walkthrough — what you type vs. what happens

`/uprompt` is built for **doing work in a codebase** (fix / change / add), with
verification and a commit at the end. For pure questions ("what does this do?"),
plain text is better — you don't need the command's full flow.

Below: real-shaped inputs, what the command does step by step, and the kind of
report you get back. (Outputs are illustrative — your actual logs come from your
project's own test/build commands.)

---

## 1. Fix a bug in existing code  ·  the core use case

**You type:**
```
/uprompt the checkout button overlaps the total on small screens, fix it
```

**What the command does:**
1. Reads the checkout component + its styles (doesn't guess).
2. Root cause: fixed-width button + no wrap at the `sm` breakpoint.
3. Applies a responsive fix (stack below `sm`, full-width button).
4. Runs your verify commands (`npm test && npm run lint && npm run build`).
5. Commits: `fix(checkout): stack action button below sm to stop total overlap`.

**What you get back:**
```
Root cause: .checkout-actions used a fixed 240px button with no wrap; below
640px it overlapped .order-total.
Fix: flex-col below sm, button w-full.
PASS: build ok, lint 0, 38/38 tests green.
For visual confirmation, open /checkout at 360px width and confirm no overlap.
No push (your call).
```

---

## 2. Add a feature

**You type:**
```
/uprompt add a loading skeleton to the dashboard cards while data fetches
```

**What it does:** reads the dashboard + data hook → adds a `Skeleton` shown while
`isLoading` → wires it into each card → runs tests/build → commits
`feat(dashboard): skeleton placeholders during card data fetch`.

**Report:** which files changed, tests/build PASS, and "look at the dashboard on a
slow network (throttle) to confirm the skeleton timing."

---

## 3. Greenfield: "what's needed to launch a website"

This one is half-question, half-task. The command turns it into a concrete
scaffold rather than just advice.

**You type:**
```
/uprompt what's needed to launch a simple landing page website? set it up
```

**What it does:**
1. Notes the repo is empty → picks a sensible, minimal default stack (states the
   assumption, e.g. "static HTML + Vite, no backend — say if you wanted Next.js").
2. Scaffolds: `index.html`, a stylesheet, a hero section, `package.json` with
   `dev`/`build` scripts, a `.gitignore`.
3. Sets up a verify command (`npm run build`) and runs it.
4. Commits: `feat: scaffold static landing page (Vite)`.

**What you get back:**
```
Assumption: static landing page, Vite, no backend (say the word for Next.js/API).
Created: index.html, src/styles.css, src/main.js, package.json, .gitignore.
PASS: `npm run build` produced dist/ with no errors.
Run locally: `npm install && npm run dev` → http://localhost:5173
To go live (your call): push to GitHub + connect to Netlify/Vercel/GitHub Pages.
No push, no deploy (releases are yours).
```

Notice it **scaffolds + verifies + commits**, but stops at the deploy — going
live is intentionally the human's action, not the agent's.

> Tip: if you only wanted *advice* ("what are my options to host a site?"),
> skip `/uprompt` and just ask in plain text — you'll get a comparison, not files.

---

## 4. Performance / refactor

**You type:**
```
/uprompt the user list re-renders the whole table on every keystroke in the search box
```

**What it does:** reads the list + search → root cause (no debounce, no memo) →
adds a debounced filter + memoized rows → runs tests → commits
`perf(users): debounce search + memoize rows to cut re-renders`.

**Report:** before/after render reasoning, tests PASS, "type in the search box and
confirm it stays smooth with 1k+ rows."

---

## 5. When NOT to use it

| You want… | Use |
|---|---|
| Fix / change / add code, with verification + commit | `/uprompt <task>` |
| An explanation or comparison ("what does X do?", "which library?") | plain text |
| A deploy / release / production push | do it yourself — the command won't |

---

## The shape that makes it work

Every example follows the same spine: **read the real code → find the root cause →
change only what's needed → verify with automated checks (never screenshots) →
commit, don't push → tell you what to eyeball.** That discipline is the whole
point — it's what turns a casual sentence into a trustworthy change.
