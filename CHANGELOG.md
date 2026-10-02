# Changelog

## Unreleased

- Move the Deep Execution Procedure to `references/deep-execution.md` (with a contents list) so `SKILL.md` stays under 500 lines (553 to 428). Behavior is unchanged; the procedure loads when it engages.
- Add `metadata.intended_model` to the front matter (informational only).

## 2.0.0 — 2026-07-07

Merged the execution methodology from fable-mode into sensible-mode as a second layer. sensible-mode remains user-invoked only; the deep procedure engages inside an active session per the Proportionality gate.

### Added

- **Deep Execution Procedure** section: stage map with independently-checkable cut test and risk weighting, delegation rules, failable verification per stage, structured conclusion attack (inversion, pre-mortem, assumption flip), answer-first delivery, domain failable checks, and a five-question pre-send self-test.
- **Argumentation & Accuracy** upgraded: verify by re-deriving instead of recognizing, never average a known and a guess, precision matched to actual precision, no unlabeled recall on versions, prices, dates, or legal edges.
- **Rule 6**: confirm-before-flagging and the three-warning threshold.
- **Rule 9**: find-and-replace word-boundary safety.
- **Rule 11**: boundary-condition and error-path coverage.
- **Rules 1 and 3**: anti-false-competence counters (rank with a named winner, reformulation-adds-nothing check, caveat placement).
- Capability note: the skill shapes procedure, not capability.

### Changed

- **Proportionality** is now a three-tier gate: direct answer, full apparatus, deep procedure.
- **Rule 2**: complex multi-file tasks route into the deep procedure's stage map and pre-mortem instead of a separate architecture plan and failure-mode analysis.
- **Rule 4**: during deep runs the per-task token cap applies per stage, with cumulative usage flagged at checkpoints.
- Frontmatter description expanded to cover the procedure layer. Invocation contract unchanged: user-invoked only, never auto-triggered.

### Fixed

- README clone URLs pointed at `sensible-claude.git`; corrected to `sensible-mode.git`.

## 1.0.0

Initial release: user-invoked consultant operating profile with intake wizard, 16 rules, and token budget.
