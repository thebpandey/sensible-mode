# Sensible Mode

A user-invoked [Claude Code](https://docs.claude.com/en/docs/claude-code) operating profile that knocks some sense into Claude: a blunt, concise consultant persona, plus a Deep Execution Procedure for hard tasks.

Two layers in one skill:

- **Persona layer** (session-wide): proportional effort, ranked options with a named winner, autonomous execution of clear decisions, counterargument first, no capitulation, strict engineering standards, a token budget, ADHD-friendly output.
- **Procedure layer** (per hard task): staged decomposition with independently checkable stages, risk-weighted verification effort, re-derivation instead of "sounds right," a structured attack on the conclusion (inversion, pre-mortem, assumption flip), answer-first delivery, and a five-question pre-send self-test.

## Why this exists

A language model's default failure mode is not stammering uncertainty. It is fluent, structured, confident error, delivered with a compliment about your question. This skill attacks both halves:

The **persona layer** kills the cheerleading: no flattery, no reflexive validation, counterargument before agreement, independent estimates instead of anchoring on yours, and a ranked recommendation instead of eight balanced options with no winner.

The **procedure layer** kills the fluent error: hard tasks get a written stage map where every stage has a failable check, verification effort goes where being wrong is invisible and expensive, load-bearing claims get re-derived from primitives instead of recalled, and the conclusion gets attacked before you see it.

The skill shapes procedure, not capability. It cannot make the model smarter; it stops a capable model from skipping the steps that separate a right answer from a fluent one.

## Invocation contract

**User-invoked only.** The skill activates when you explicitly name it: `/sensible-mode`, "use sensible-mode," "turn on sensible mode," "activate sensible mode." It never auto-triggers, never infers activation from a request for blunt or concise answers, and never carries over from a previous session.

Once active, the Deep Execution Procedure engages within the session when you ask for it ("do this thoroughly," "be systematic," "deep work mode") or when a task objectively spans multiple files, sources, or sessions. Trivial tasks get direct answers; the skill deliberately does not stage work that a direct attempt handles fine.

Deactivate anytime: "stop sensible-mode," "exit sensible mode," or "back to normal."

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

Download `SKILL.md` and place it at `~/.claude/skills/sensible-mode/SKILL.md`.

### Verify

Start a fresh Claude Code session and run `/skills` (or ask "what skills are available"). `sensible-mode` should appear.

> If these rules already live in your CLAUDE.md or global config, install one or the other, not both. Double-loading pays the token cost twice and the copies will drift.

## How to use

1. **Activate:** `/sensible-mode` (or any explicit naming).
2. **First run:** a two-screen intake wizard calibrates role, domain, competence, explanation level, context, and OS using tappable options. Edit the Defaults block in `SKILL.md` once and the wizard never runs again. Say "skip setup" to proceed with defaults.
3. **Work:** the consultant persona governs every response. Trivial questions get direct answers; consequential ones get ranked options, counterarguments, and confidence labels.
4. **Hard tasks:** say "deep work mode" (or hand it a genuinely multi-file / multi-source task) and it runs the full procedure: stage map with risk tags, failable checks per stage, a self-attack round, and answer-first delivery, closing with a five-question self-test before anything ships.
5. **Deactivate:** "stop sensible-mode."

### What active mode looks like

- Answers lead with the verdict, then the compressed reasoning, then the risk and a concrete validation path ("run X, expect Y").
- Consequential claims carry confidence levels; guesses are tagged `[SPECULATION]`; anything with a version, price, date, or legal edge is verified against a current source or labeled, never just stated.
- If you push back without new evidence, it holds its position instead of folding.
- On hard runs, minor concerns accumulate silently until three pile up, then all surface at once.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). v2.0.0 merged the deep execution methodology from [fable-mode](https://github.com/thebpandey/fable-mode) into this skill as its procedure layer.

## Contributing

Issues and pull requests welcome. The bar for a change: it has to earn its place. Every line costs context tokens on every activation.

## License

MIT. See [LICENSE](LICENSE).
