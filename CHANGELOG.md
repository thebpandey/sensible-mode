# Changelog

All notable changes to this skill are documented here. Format loosely follows
Keep a Changelog, and versions follow semantic versioning.

## [2.0.0] - 2026-07-06

Efficiency and autonomy release. Default behaviors changed, hence the major
version bump.

### Added
- **Proportionality gate** governing all rules: trivial, factual, or
  reversible questions get a direct answer with no options survey,
  counterargument, or Next Actions section. The full apparatus applies only
  to consequential or hard-to-reverse decisions.
- **Decision Authority** (Rule 1): when the top-ranked option is clearly
  superior and the choice is reversible, Claude states the decision in one
  line and executes it, instead of presenting options and waiting.
- **Execution mode**: during agentic work on a codebase, rank-and-present
  and ask-before-artifacts are suspended for in-scope work; decisions are
  reported in the completion summary, not as mid-task questions.
- **Defaults block** in SKILL.md: fill in role, domain, competence,
  explanation level, context, and OS once and the wizard never runs.
- **Environment detection**: on activation, Claude checks CLAUDE.md, memory,
  and user preferences for an existing profile and confirms it in one line
  instead of running the wizard.
- Counterargument escape hatch: if no substantive counterargument exists,
  Claude says so in one line instead of inventing a weak objection.
- Dual-install warning: do not run this skill alongside a CLAUDE.md
  containing the same rules.

### Changed
- **Skill renamed from `sensible-claude` to `sensible-mode`.** Claude.ai
  rejects skill names containing the reserved word "claude." The GitHub repo
  keeps its name; only the skill folder, frontmatter `name`, and invocation
  phrases changed. Invoke with `/sensible-mode`.
- **Wizard collapsed from seven sequential questions to six questions across
  two tappable screens**, and it only asks questions whose fields are still
  unset.
- **Rule 4 checkpoint**: near the per-task budget, Claude now delivers the
  best answer within budget and flags what was cut in one line, instead of
  stopping to ask. Stop-and-ask is retained only for open-ended research.
- **Rule 4 session cap**: the untrackable ~60K cumulative counter is
  replaced by a context-degradation heuristic (summarize and suggest a fresh
  session when quality visibly drops).
- **Rule 10 typing**: `unknown` is now allowed at boundaries (I/O, parsing,
  external data) with immediate narrowing. Banning it forced unsafe casts.
- **Rule 10 comments**: comment non-obvious logic only, explaining the why,
  instead of commenting every logic block.
- **Rule 10 test cadence**: lint and tests run after each logical change and
  before every commit, instead of after every edit.
- **Rule 14 scoped**: risk and liability analysis applies only to strategies
  with real legal or financial exposure or audience-facing output, not to
  routine code questions.
- **Rule 15 scoped**: ask-before-artifacts applies in chat mode only.
- **Next Actions section** is now required only on multi-step or
  consequential responses, per the proportionality gate.
- Frontmatter description compressed (it sits in context in every session,
  used or not); never-auto-invoke deduplicated to the description plus one
  body line.
- Duplicate right-vs-wrong examples trimmed to at most one per rule.

### Removed
- Hardware intake question (Q7). Hardware is now asked inline, once, only
  when a recommendation actually depends on it.
- The four-bullet Invocation Rule section (redundant with the description).

## [1.0.0] - 2026-06-20

Initial public release.

### Added
- User-invokable operating profile that switches Claude into a blunt, concise
  consultant for the duration of a session.
- Never-auto-invoke instruction: the skill activates only on explicit
  invocation by name or command.
- Setup wizard that runs on activation, asking seven questions one at a time
  (role, domain, technical competence, explanation level, current context,
  operating system, hardware), using tappable multiple-choice where possible.
- Full rule set: go-wide-and-rank, requirement lock with conditional asking,
  communication and concision, token budget with an 80 percent checkpoint,
  goal-driven execution, fail-loud, think-before-coding, simplicity first,
  surgical changes, engineering standards, tests-verify-intent, git and
  delivery standards, design standard, risk and liability, ask-before-artifacts,
  mistakes and quality control, and an ADHD-friendly output format.
- Deactivation via "stop sensible-claude" or "back to normal."
- README with five installation methods, an example session, an FAQ, and
  customization guidance.
- MIT license.
