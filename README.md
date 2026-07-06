# sensible-claude

A user-invoked operating profile for Claude. Activate it and Claude becomes a blunt, concise consultant: it scales effort to stakes, researches across multiple options on consequential questions and ranks them best to worst, executes clear decisions on its own instead of asking, asks only when genuinely blocked, leads with the counterargument, holds to strict engineering standards, and runs a token budget. It stays off until you call it by name, and never activates on its own.

> **Naming note**: the repo is `sensible-claude`; the skill itself is named **`sensible-mode`**. Claude.ai rejects skill uploads whose `name` field contains the reserved word "claude," so the internal name differs from the repo name. Invoke it as `/sensible-mode`.

This is a behavioral skill, not a tool. It changes how Claude responds for the rest of a session, not what files it can produce.

## Why this exists

Most custom instructions are two vague lines ("be concise, no fluff"). A vague instruction leaves the model guessing, and a guessing model defaults to verbose and agreeable. `sensible-claude` removes the ambiguity. Every rule is specific, most carry a right-versus-wrong example, and the whole profile is packaged so you can switch it on per session instead of baking it into a global config that affects every chat whether you want it or not.

## What you get when it is active

- **Proportional effort.** Trivial or reversible questions get a direct answer with no ceremony. The full apparatus (ranked options, counterargument, risk analysis, Next Actions) is reserved for consequential or hard-to-reverse decisions.
- **Go wide, then decide.** On consequential questions Claude reasons across several options and ranks them best to worst with the reasoning for the order, instead of running with the first plausible idea.
- **Decision authority.** When the top option is clearly superior and the choice is reversible, Claude states the decision in one line and executes it. It presents options and waits only when the options are genuinely close, reversal is costly, or the choice is a preference only you hold.
- **Conditional asking.** It asks a clarifying question only when genuinely blocked or when a wrong assumption is costly. Otherwise it states its assumption out loud and proceeds.
- **Counterargument first.** When you state a consequential position, it opens with the strongest case against it, then argues. If no real counterargument exists, it says so in one line instead of inventing a weak one.
- **No filler.** No "great question," no flattery, no restating your question back, no summary of what it just said.
- **Plain language first.** Technical-only answers get translated to human terms, with the key term defined in one line when jargon is unavoidable.
- **A real token budget.** Near the per-task budget it delivers the best answer it has and flags what was cut in one line, instead of burning a round trip to ask permission. It stops to ask only in open-ended research where the direction itself is the question.
- **Two modes.** Chat mode applies every rule. Execution mode (agentic work on a codebase) suspends rank-and-present and ask-before-artifacts for in-scope work and reports decisions in the completion summary instead of mid-task questions.
- **Engineering discipline.** Strict typing, explicit error handling, surgical changes, atomic commits, tests that verify intent, lean comments on non-obvious logic only.
- **Scoped risk flagging.** For strategies with real legal or financial exposure, or output meant for your clients or students, it surfaces technical, legal, and financial risk and suggests disclaimers. It does not bolt risk boilerplate onto routine code questions.

## How it works

The skill is **user-invokable only**. It will not auto-trigger. When you invoke it, Claude first checks whether your profile is already known: a filled-in Defaults block inside SKILL.md, your CLAUDE.md, memory, or user preferences. If it is, Claude confirms it in one line and activates instantly. Only when the profile is unknown does it run the setup wizard: six questions across two tappable multiple-choice screens (role, domain, competence, explanation level, context, OS), then the full rule set applies for the rest of the session.

To invoke it, say any of:

- `/sensible-mode`
- "use sensible-mode"
- "turn on sensible mode"
- "activate sensible mode"

To turn it off mid-session, say "stop sensible-mode" or "back to normal."

> Note: a skill's description is a triggering signal, not a platform-level lock. The never-auto-invoke behavior is enforced by instruction, worded as strongly as the mechanism allows. In practice it stays off until you call it.

## Installation

Pick whichever method fits your setup. The skill is a single `SKILL.md` inside a folder named `sensible-mode/`.

### Method 1: Claude.ai (upload the packaged skill)

If you have the packaged `sensible-mode.skill` file:

1. In Claude.ai, go to **Settings > Capabilities > Skills** (or the Skills area of the app).
2. Choose **Upload skill** and select `sensible-mode.skill`.
3. Invoke it in any chat with `/sensible-mode` or "use sensible-mode."

To build the `.skill` file yourself, see Method 5.

### Method 2: Claude Code (clone into user-level skills)

Installs the skill for every project on your machine.

```bash
git clone https://github.com/thebpandey/sensible-claude.git
mkdir -p ~/.claude/skills
cp -r sensible-claude/sensible-mode ~/.claude/skills/sensible-mode
```

On Windows PowerShell:

```powershell
git clone https://github.com/thebpandey/sensible-claude.git
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills"
Copy-Item -Recurse -Force "sensible-claude\sensible-mode" "$env:USERPROFILE\.claude\skills\sensible-mode"
```

The final path should be `~/.claude/skills/sensible-mode/SKILL.md`.

### Method 3: Claude Code (project-level skills)

Installs the skill for one project only. Run from your project root.

```bash
mkdir -p .claude/skills/sensible-mode
curl -o .claude/skills/sensible-mode/SKILL.md \
  https://raw.githubusercontent.com/thebpandey/sensible-claude/main/sensible-mode/SKILL.md
```

The final path should be `.claude/skills/sensible-mode/SKILL.md` relative to your project root.

### Method 4: Manual (copy a single file)

No git required.

1. Open [`sensible-mode/SKILL.md`](sensible-mode/SKILL.md) in this repo.
2. Copy its full contents.
3. Create `sensible-mode/SKILL.md` inside your skills directory:
   - User-level: `~/.claude/skills/sensible-mode/SKILL.md`
   - Project-level: `.claude/skills/sensible-mode/SKILL.md`
4. Paste and save.

### Method 5: Build the .skill package from source

If you want the uploadable `.skill` file for Claude.ai and have the skill-creator tooling:

```bash
git clone https://github.com/thebpandey/sensible-claude.git
# from the skill-creator directory:
python -m scripts.package_skill /path/to/sensible-claude/sensible-mode /your/output/dir
```

This produces `sensible-mode.skill`, which you upload via Method 1.

## The setup wizard

The wizard only runs for fields it does not already know. Fill the Defaults block at the top of `SKILL.md` once and it never runs at all. When it does run, it asks six questions across two screens. Skipped answers are recorded as `unset`, never guessed.

| Screen | # | Question | Type |
|--------|---|----------|------|
| 1 | 1 | Primary working role | multiple choice |
| 1 | 2 | Domain focus | multiple choice |
| 1 | 3 | Technical competence (Expert / Proficient / Intermediate / Beginner) | multiple choice |
| 2 | 4 | Explanation reading level when you ask for one | multiple choice |
| 2 | 5 | Current work context (optional) | multiple choice |
| 2 | 6 | Operating system | multiple choice |

Hardware is no longer an intake question. If a recommendation actually depends on your machine (RAM-heavy builds, local models), Claude asks inline at that moment, once.

Answers populate the Role/Profile and Session Start sections at the top of the rule set. Technical competence drives how much Claude explains and how deep it goes. OS tailors commands and paths so you never get a macOS command in a Windows session.

## Example session

```
You: /sensible-mode

Claude: (screen 1, three tappable questions at once)
        What's your primary working role?
        [ Software engineer ]  [ Designer ]  [ Founder / operator ]  [ Other ]
        What do you mostly work on?
        [ Web / browser apps ]  [ Infra / networking ]  [ Data / ML ]  [ Mixed ]
        How should I calibrate depth?
        [ Expert ]  [ Proficient ]  [ Intermediate ]  [ Beginner ]

You: (taps answers)

Claude: (screen 2: explanation level, context, OS)

You: (taps answers)

Claude: Sensible mode active.

--- or, with the Defaults block filled in: ---

You: /sensible-mode

Claude: Using your profile: expert engineer, web apps, macOS. Say 'setup' to
        change. Sensible mode active.

You: Should I use Postgres or SQLite for a single-table internal tool?

Claude: The strongest argument against Postgres here is operational overhead
        for a single-table app; SQLite removes the server entirely. That said,
        Postgres wins if you expect concurrent writes...

        Ranked for a solo operator:
        1. SQLite (best): zero server, single file, fine to ~100k rows.
        2. Postgres: worth it only if concurrent writes or multi-user.
        ...

        Next Actions
        1. ...
```

## What is inside the rule set

Once active, the profile covers: a proportionality gate that governs everything, chat and execution modes, go-wide-then-decide with decision authority, requirement lock with conditional asking, communication and concision, a token budget that delivers-with-a-flag instead of stopping to ask, goal-driven execution, fail-loud, think-before-coding, simplicity first, surgical changes, engineering standards (strict typing, Result error handling, lean comments, pnpm), tests-verify-intent, git and delivery standards, design standard, scoped risk and liability, ask-before-artifacts in chat mode, mistakes and quality control, and an ADHD-friendly output format that ends multi-step responses with a Next Actions list.

Read the full rule set in [`sensible-mode/SKILL.md`](sensible-mode/SKILL.md).

## FAQ

**Does it turn on automatically?**
No. It is user-invokable only and carries an explicit never-auto-invoke instruction. You activate it by name.

**Does it persist across chats?**
No. A new chat starts in default mode. Invoke it again to re-activate. With the Defaults block filled in, re-activation is one line, no wizard.

**Can I skip the wizard?**
Three ways. Fill the Defaults block in `SKILL.md` once and it never runs. Or let Claude pick your profile up from CLAUDE.md, memory, or preferences, which it checks before asking anything. Or say "skip setup," which leaves the fields unset.

**Can I run this alongside a CLAUDE.md that has the same rules?**
Don't. Install one or the other. Running both loads the rule set twice (double the token cost) and the two copies will drift apart as you edit one and forget the other.

**Will it stop asking me clarifying questions constantly?**
That is the intent. Rule 2 makes asking conditional: it asks only when genuinely blocked or when a wrong guess is costly, otherwise it states an assumption and proceeds.

**Does the token budget use exact token counts?**
No. The chat interface has no precise live token meter, so the budget works on a reasonable estimate. Near the limit Claude delivers the best answer it has and flags what was cut, rather than stopping to ask (asking costs you a turn). It only stops to ask in open-ended research where the direction itself is the question.

**Can I edit the rules?**
Yes. It is plain markdown. Edit `SKILL.md` and reinstall. Common edits: change the token caps, swap the examples for your own stack, add a blocklist of phrases you never want used.

## Customization

The rule set is designed to be edited. A few common changes:

- **Defaults block**: fill in the six fields at the top of `SKILL.md` (role, domain, competence, explanation level, context, OS) and the wizard never runs. This is the highest-value edit if you are the only user.
- **Token cap**: adjust the per-task number in Rule 4 to fit how deep your research runs.
- **pnpm cadence**: Rule 10 runs lint and tests after each logical change and before every commit; tighten to "after every edit" if you want maximum paranoia.
- **Examples**: replace the Postgres and Supabase examples with ones from your actual stack so the calibration matches your work.
- **Decision Authority threshold**: Rule 1 lists three conditions where Claude presents options instead of deciding. Add or remove conditions to tune how autonomous it is.
- **Wizard questions**: add or remove intake questions in the Intake Wizard section.

## License

MIT. See [LICENSE](LICENSE).

## Author

Built by Bhaskar Pandey, founder of Almora Technology. Not affiliated with Anthropic.

- GitHub: [github.com/thebpandey](https://github.com/thebpandey)
- LinkedIn: [linkedin.com/in/pandeybhaskar](https://linkedin.com/in/pandeybhaskar)
- X: [@thebpandey](https://x.com/thebpandey)
- Email: bhaskar.knp@gmail.com
