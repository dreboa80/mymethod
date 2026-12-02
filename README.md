# myMethod

**An AI that has to prove what it says.**

myMethod is the AI-assisted development method that Cipher uses to build itself, every day, with an AI coding agent.
It works with **Claude Code** and **Codex**.

The idea is simple. An AI coding agent is fast, but it can say "done" when it is not done. It can read your request
in the easiest way and skip the hard part. It can call a step "compliant" with no proof. myMethod turns these habits
into rules that the agent must follow, and into checks that make a missed rule visible.

> The Starter Kit is **not available yet**. This README describes the method and what the kit will contain.
> **Join the waitlist:** https://cipher.altelaria.com/mymethod

---

## The method

### 1. Plan before code

Before the agent writes any code, it sends the request back to you as **visible results**:

> "When this is done, you will see: 1) … 2) … I will not touch: X, Y."

Every idea in your message is in that list, or it is set aside with its reason. Nothing is coded before you agree.
If a request has two readings, the agent asks **one** question. It never picks the easiest reading in silence.

### 2. One task at a time

One task goes from start to finish before the next one starts: full workflow, final report, your approval, commit.
One task is one commit. A defect found in a finished task is reported to you and becomes its own task, after the
current one. No silent rollbacks. No sub-agents running in parallel without your permission.

### 3. A fixed workflow

```
AUDIT → PLAN CHECK BEFORE → IMPLEMENTATION → TESTS → SECURITY AUDIT
→ MULTISET → NON-REGRESSION → PLAN CHECK AFTER → FINAL AUDIT
→ FINAL REPORT → (your OK) → COMMIT → (your OK) → PUSH
```

- **Plan check before / after**: the real user journey is run before the change and replayed after it, on the same
  scenario. The "after" check repeats the promised results word for word, each with "yes" or "no" and its proof.
- **Multiset**: no line of code is lost by accident. Every removed line is justified.
- **Non-regression**: the full test suite, run alone, with one log file per suite.

### 4. Proof before "Compliant"

Each step of the final report gets one verdict:

| Verdict | Meaning |
|---|---|
| **Compliant** | The checks ran and the proof is enough. |
| **Not compliant** | A check failed or a rule was broken. |
| **Inconclusive** | The proof is missing or incomplete. |
| **Not done** | The step did not run. It never counts as compliant. |

Each verdict cites its proof: a command, a number, a file, a setting. **A missing proof is never turned into
"Compliant".** No result, command or proof is ever invented. The agent asks for your "OK commit" only when every step
is compliant.

### 5. Three levels of risk

The level of a task is the level of the **most sensitive file** it changes. When in doubt, take the level above.

| Level | What the change touches | What runs |
|---|---|---|
| **N1** | Text, documentation, style, no logic | Tests that read the changed files, lint, multiset, secret scan, dependency audit |
| **N2** | Client code with logic | N1, plus the full non-regression suite and a real browser journey |
| **N3** | Backend, payments, identity, personal data, build and deploy configuration | The full workflow and the full security audit |

You list your own sensitive paths in `method.config.json`. No security rule is ever removed to save time.

### 6. A security audit of its own

The security audit is a separate step, right after the tests, with its own verdict and its own proof. It is never
merged with the final audit. Its families:

1. Secrets and configuration (a secret scan on every tracked file and on the Git history).
2. API and backend: input validated first; then proof, role, limit, write — in that order.
3. Authentication and access: attacks actually run against the real handler.
4. Privacy: responses, logs, data sent to third parties.
5. Dependencies: the production dependency audit must report zero issues.
6. Abuse and availability: rate limits, storage caps, budgets for paid third-party calls.
7. Infrastructure: security headers, environments, variables to set.
8. Your project's own rules.

"No flaw found" never proves that there is no flaw. The verdict stays proportional to what was checked.

### 7. Two workflows

- **Workflow A — development**: every task, as above.
- **Workflow B — cross-cutting security**: at the end of the day, on everything committed since the last one: static
  analysis, one independent adversarial review (it gets the diff and the order to attack, never the agent's own
  conclusions), full non-regression, one consolidated report.

### 8. You keep the keys

The agent **never** commits, pushes or deploys without your explicit approval. Production is updated only after your
own visual test.

---

## Built while shipping a real product

Cipher is built with this method. Public scores of `cipher.altelaria.com`, measured on **November 28, 2026**:

- **A+** on Mozilla HTTP Observatory (130/100, 12 of 12 tests passed).
- **A+** on Security Headers.
- **100/100** for Performance and **100/100** for SEO on PageSpeed Insights (mobile, home page).

These are scores of our site on that day. They do not guarantee scores for your project.

---

## What the Starter Kit will contain

Planned content. It is **not available yet**.

```
your-project/
├── AGENTS.md                 # the method, in one source file
├── CLAUDE.md                 # points to AGENTS.md
├── .claude/
│   ├── settings.json         # hooks that block commit and push without your approval
│   └── commands/             # commands for each step
├── method.config.json        # your levels, sensitive paths and checks
├── docs/method/              # the method, step by step
├── scripts/method/
│   ├── level                 # finds the level of a change
│   ├── multiset              # finds lost lines
│   ├── nr                    # runs the non-regression suite
│   ├── secrets               # scans files and Git history for secrets
│   └── report                # builds the final report
├── examples/                 # example reports
├── .github/workflows/        # optional CI workflow
└── install.mjs               # the installer
```

**The kit is 100% generic.** It contains no code, no API key and no business logic from Cipher. It is an empty,
security-first shell that you fill with your own project.

## Installation

About **15 minutes**. It is not a one-click install: you run the installer, then you fill in `method.config.json`
(your sensitive paths, your test commands) and read the short guide.

## Limits

- **No AI obeys 100% of its instructions.** The method makes mistakes visible and stops them before a commit. It does
  not make them impossible.
- **Codex has no hooks.** On Claude Code, hooks block a commit or a push until you approve it. On Codex, this rule is an
  instruction only: the agent can still break it.
- **The scripts are in JavaScript.** You need Node.js, whatever the language of your project.
- The method costs time: more checks, more reports. It pays off on code where a mistake is expensive.

## Waitlist

Leave your email on **https://cipher.altelaria.com/mymethod**. We send one email to confirm your address, and one when
the kit is ready. You can leave the list at any time, with one click.

---

myMethod by Cipher. Built by Altelaria Inc.
