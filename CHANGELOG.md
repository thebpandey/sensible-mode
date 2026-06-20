# Changelog

All notable changes to this skill are documented here. Format loosely follows
Keep a Changelog, and versions follow semantic versioning.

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
