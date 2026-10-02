# Contributing

Thanks for your interest in improving `sensible-claude`.

This is a behavioral skill: a `SKILL.md` plus one reference file, written in plain markdown, that
changes how Claude responds when a user invokes it. There is no build step and
no runtime code, so contributions are usually edits to the rules, the wizard,
or the documentation.

## Ways to contribute

- **Sharpen a rule.** If a rule is ambiguous enough that Claude could interpret
  it two ways, propose wording that removes the ambiguity. Add a
  right-versus-wrong example where it helps.
- **Improve the wizard.** Better question wording, clearer options, or a new
  intake question that meaningfully changes how Claude calibrates.
- **Fix the docs.** Installation steps that did not work on your setup,
  unclear FAQ answers, or a missing platform.

## Ground rules

- **Keep it standalone.** No references to other skills, internal tools, or
  external dependencies. This skill must work on its own.
- **No em dashes in the frontmatter description.** Use commas, periods, or
  parentheses.
- **Examples must be concrete.** If you add a rule, illustrate it with a real
  example, not a vague one.
- **Do not weaken the never-auto-invoke guarantee.** The skill is
  user-invokable only by design. Changes that make it easier to auto-trigger
  will not be accepted.
- **Preserve install paths.** Documentation uses user-facing paths
  (`~/.claude/skills/...` and `.claude/skills/...`), not internal container
  paths.

## Submitting

1. Fork the repo.
2. Make your change on a branch.
3. Open a pull request describing what changed and why.
4. If your change alters behavior, update `CHANGELOG.md` under an Unreleased
   heading.

## Reporting issues

Open a GitHub issue describing the problem, what you expected, and your
environment (Claude.ai, Claude Code, OS). For behavioral issues, include the
prompt you used and what Claude did versus what you expected.
