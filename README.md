<div align="center">

```
+------------------------------------------------------+
|  SENSIBLE MODE                                v2.0.0 |
|  Blunt answers. Ranked options. No small talk.       |
+------------------------------------------------------+
```

[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Type](https://img.shields.io/badge/Claude-Skill-informational?style=for-the-badge)](https://docs.claude.com/en/docs/claude-code)
[![Invocation](https://img.shields.io/badge/User-Invoked%20Only-critical?style=for-the-badge)](#what-it-does)

![Dependencies](https://img.shields.io/badge/Zero-Dependencies-lightgrey?style=for-the-badge)
![Files](https://img.shields.io/badge/Single-File-lightgrey?style=for-the-badge)
![Kind](https://img.shields.io/badge/Behavioral-Profile-lightgrey?style=for-the-badge)

</div>

Sensible Mode is a user-invoked [Claude Code](https://docs.claude.com/en/docs/claude-code) operating profile. You turn it on by name, it calibrates to you with a short intake wizard, and then every response in that session follows one fixed rule set: counterargument before agreement, options ranked with a named winner, clear decisions executed instead of escalated as questions, no flattery or filler, a token budget, and strict engineering standards. On hard tasks it adds a Deep Execution Procedure: a staged plan where each stage has a check that can fail, verification effort weighted by what being wrong would cost, load-bearing claims re-derived rather than recalled, and a structured attack on the conclusion before you ever see it. It never turns itself on, and it turns off the moment you say so.

## Why this exists

A language model's default failure mode is not stammering uncertainty. It is fluent, structured, confident error, delivered with a compliment about your question. This skill attacks both halves:

The **persona layer** kills the cheerleading: no flattery, no reflexive validation, counterargument before agreement, independent estimates instead of anchoring on yours, and a ranked recommendation instead of eight balanced options with no winner.

The **procedure layer** kills the fluent error: hard tasks get a written stage map where every stage has a failable check, verification effort goes where being wrong is invisible and expensive, load-bearing claims get re-derived from primitives instead of recalled, and the conclusion gets attacked before you see it.

The skill shapes procedure, not capability. It cannot make the model smarter; it stops a capable model from skipping the steps that separate a right answer from a fluent one.

## What it does

```mermaid
flowchart TD
    Start[You name the skill] --> A["/sensible-mode"]
    Start --> B[use sensible-mode]
    Start --> C[turn on sensible mode]
    A --> W[Intake Wizard]
    B --> W
    C --> W
    W --> R[Rules Active]
    A -. skip setup .-> R
    R --> D[Deactivate]
    D --> Off[Normal Claude]
```

**Activate** with any explicit naming: `/sensible-mode`, "use sensible-mode", "turn on sensible mode", or "activate sensible mode". It never auto-triggers, never infers activation from a request for blunt or concise answers, and never carries over from a previous session.

**Deactivate** with "stop sensible-mode", "exit sensible mode", or "back to normal".

Once active, the Deep Execution Procedure engages inside the session when you ask for it ("do this thoroughly", "be systematic", "deep work mode") or when a task objectively spans multiple files, sources, or sessions. Trivial tasks still get direct answers; the skill deliberately does not stage work that a direct attempt handles fine.

## What it looks like

```
You:  Postgres or SQLite for a single-table internal tool?

Claude:  SQLite. Ranked below.

Counterargument first: the case for Postgres is that you will
outgrow SQLite, and migrating later costs a weekend. That case is
weak here. A single table on an internal tool is not a growth
story, and the migration you are pre-paying for may never happen.

1. SQLite. One file, no server, no ops. Handles a single-table
   internal tool at internal-tool traffic without complaint.
   Confidence: high.
2. Postgres. Correct only if you already run one, or you have a
   concrete second consumer waiting. Otherwise you are buying a
   daemon, a backup story, and a connection pool for one table.

Validation path: run your real write volume against SQLite in WAL
mode. If concurrent writers actually block you, revisit.

Next Actions
- Create the SQLite file and the one table.
- Enable WAL mode before the first write.
- Revisit only on a real second consumer, not a hypothetical one.
```

## How it works

```mermaid
flowchart LR
    A[Invoke by name] --> B[Intake Wizard]
    B --> C[Profile Assembled]
    C --> D[Rules Active]
    D --> E[Ranked Answers]
    E --> F[Deactivate]
```

On activation the skill first checks whether it already knows you. It reads the Defaults block in `SKILL.md`, then the environment (CLAUDE.md, memory, user preferences, project config). If role, competence, and OS are already known, it confirms in one line and skips the wizard entirely.

Otherwise it runs the intake wizard: two screens of tappable multiple-choice, six fields total.

| Field | What it calibrates |
| --- | --- |
| role | Who you are (engineer, designer, founder, other) |
| domain | What you work on (web, infra, data or ML, mixed) |
| competence | How deep to go, and what to skip |
| explanation-level | How much unpacking each answer gets |
| context | What you are currently working on |
| os | Which shell and commands are valid for you |

Hardware is deliberately not an intake question; the skill asks about it only when a recommendation actually depends on it. Fill all six fields in the Defaults block once and activation is instant thereafter.

> Skipped answers are recorded as `unset`, never guessed.

## Install

Skills live in a `skills` directory that Claude Code reads on startup.

### Option A: clone (recommended)

```bash
# user-level: available in every project
cd ~/.claude/skills
git clone https://github.com/thebpandey/sensible-mode.git

# OR project-level: scoped to one repo
cd /path/to/your/project/.claude/skills
git clone https://github.com/thebpandey/sensible-mode.git
```

### Option B: manual

Copy the inner `sensible-mode/` folder (`SKILL.md` plus `references/`) to `~/.claude/skills/sensible-mode/`.

### Verify

Start a fresh Claude Code session and run `/skills` (or ask "what skills are available"). `sensible-mode` should appear.

> If these rules already live in your CLAUDE.md or global config, install one or the other, not both. Double-loading pays the token cost twice and the copies will drift.

## How to use

1. **Activate:** `/sensible-mode` (or any explicit naming).
2. **First run:** the intake wizard calibrates role, domain, competence, explanation level, context, and OS. Say "skip setup" or "use defaults" to proceed immediately with everything `unset`.
3. **Work:** the consultant persona governs every response. Trivial questions get direct answers; consequential ones get ranked options, counterarguments, and confidence labels.
4. **Hard tasks:** say "deep work mode" (or hand it a genuinely multi-file or multi-source task) and it runs the full procedure: stage map with risk tags, failable checks per stage, a self-attack round, and answer-first delivery, closing with a five-question self-test before anything ships.
5. **Deactivate:** "stop sensible-mode".

### What active mode looks like

- Answers lead with the verdict, then the compressed reasoning, then the risk and a concrete validation path ("run X, expect Y").
- Consequential claims carry confidence levels; guesses are tagged `[SPECULATION]`; anything with a version, price, date, or legal edge is verified against a current source or labeled, never just stated.
- If you push back without new evidence, it holds its position instead of folding.
- On hard runs, minor concerns accumulate silently until three pile up, then all surface at once.

### Customizing it

Everything below is edited in `sensible-mode/SKILL.md` (the Deep Execution Procedure lives in `sensible-mode/references/deep-execution.md`):

- **Defaults block:** fill the six fields to skip the wizard forever.
- **Wizard questions:** change the options, or delete a question whose field you have already set.
- **Token budget:** the budget and its checkpoint are stated in the Operating Instructions; raise or lower them there.
- **Engineering standards:** package manager cadence, verification rules, and output conventions live in the same section.

## File structure

```
sensible-mode/
├── sensible-mode/
│   ├── SKILL.md      # persona layer, no dependencies
│   └── references/
│       └── deep-execution.md  # procedure layer, loaded on hard tasks
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md). v2.0.0 merged the deep execution methodology from [fable-mode](https://github.com/thebpandey/fable-mode) into this skill as its procedure layer.

## Contributing

Issues and pull requests welcome. The bar for a change: it has to earn its place. Every line costs context tokens on every activation.

## License

MIT. See [LICENSE](LICENSE).

---

<div align="center">

**Built by Bhaskar Pandey / Almora Technology**

[GitHub](https://github.com/thebpandey) · [LinkedIn](https://www.linkedin.com/in/pandeybhaskar) · [MIT License](LICENSE)

</div>

---

Case study: [Sensible Mode on bhaskarpandey.com](https://www.bhaskarpandey.com/work/sensible-mode). Built by [Bhaskar Pandey](https://www.bhaskarpandey.com), AI & Automation Solutions Engineer.
