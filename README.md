# sensible-claude

A user-invoked operating profile for Claude. Activate it and Claude becomes a blunt, concise consultant: it researches across multiple options before answering, ranks them best to worst, asks only when genuinely blocked, leads with the counterargument, holds to strict engineering standards, and runs a token budget with a checkpoint. It stays off until you call it by name, and never activates on its own.

This is a behavioral skill, not a tool. It changes how Claude responds for the rest of a session, not what files it can produce.

## Why this exists

Most custom instructions are two vague lines ("be concise, no fluff"). A vague instruction leaves the model guessing, and a guessing model defaults to verbose and agreeable. `sensible-claude` removes the ambiguity. Every rule is specific, most carry a right-versus-wrong example, and the whole profile is packaged so you can switch it on per session instead of baking it into a global config that affects every chat whether you want it or not.

## What you get when it is active

- **Go wide, then rank.** Claude reasons across several options before answering and presents them ranked best to worst with the reasoning for the order, instead of running with the first plausible idea.
- **Conditional asking.** It asks a clarifying question only when genuinely blocked or when a wrong assumption is costly. Otherwise it states its assumption out loud and proceeds.
- **Counterargument first.** When you state a position, it opens with the strongest case against it, then argues. It stops agreeing by reflex.
- **No filler.** No "great question," no flattery, no restating your question back, no summary of what it just said.
- **Plain language first.** Technical-only answers get translated to human terms, with the key term defined in one line when jargon is unavoidable.
- **A real token budget.** At roughly 80 percent of the per-task budget it stops and asks whether to keep digging or answer with what it has, instead of silently burning context.
- **Engineering discipline.** Strict typing, explicit error handling, surgical changes, atomic commits, tests that verify intent, ask-before-artifacts.
- **Risk flagging.** For any idea or strategy, it surfaces technical, legal, and financial risk, and suggests disclaimers where output is meant for your clients or students.

## How it works

The skill is **user-invokable only**. It will not auto-trigger. When you invoke it, Claude first runs a short setup wizard (one question at a time, tappable multiple-choice where possible) to learn your role, technical level, OS, and hardware, then applies the full rule set for the rest of the session.

To invoke it, say any of:

- `/sensible-claude`
- "use sensible-claude"
- "turn on sensible mode"
- "activate sensible-claude"

To turn it off mid-session, say "stop sensible-claude" or "back to normal."

> Note: a skill's description is a triggering signal, not a platform-level lock. The never-auto-invoke behavior is enforced by instruction, worded as strongly as the mechanism allows. In practice it stays off until you call it.

## Installation

Pick whichever method fits your setup. The skill is a single `SKILL.md` inside a folder named `sensible-claude/`.

### Method 1: Claude.ai (upload the packaged skill)

If you have the packaged `sensible-claude.skill` file:

1. In Claude.ai, go to **Settings > Capabilities > Skills** (or the Skills area of the app).
2. Choose **Upload skill** and select `sensible-claude.skill`.
3. Invoke it in any chat with `/sensible-claude` or "use sensible-claude."

To build the `.skill` file yourself, see Method 5.

### Method 2: Claude Code (clone into user-level skills)

Installs the skill for every project on your machine.

```bash
git clone https://github.com/thebpandey/sensible-claude.git
mkdir -p ~/.claude/skills
cp -r sensible-claude/sensible-claude ~/.claude/skills/sensible-claude
```

On Windows PowerShell:

```powershell
git clone https://github.com/thebpandey/sensible-claude.git
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills"
Copy-Item -Recurse -Force "sensible-claude\sensible-claude" "$env:USERPROFILE\.claude\skills\sensible-claude"
```

The final path should be `~/.claude/skills/sensible-claude/SKILL.md`.

### Method 3: Claude Code (project-level skills)

Installs the skill for one project only. Run from your project root.

```bash
mkdir -p .claude/skills/sensible-claude
curl -o .claude/skills/sensible-claude/SKILL.md \
  https://raw.githubusercontent.com/thebpandey/sensible-claude/main/sensible-claude/SKILL.md
```

The final path should be `.claude/skills/sensible-claude/SKILL.md` relative to your project root.

### Method 4: Manual (copy a single file)

No git required.

1. Open [`sensible-claude/SKILL.md`](sensible-claude/SKILL.md) in this repo.
2. Copy its full contents.
3. Create `sensible-claude/SKILL.md` inside your skills directory:
   - User-level: `~/.claude/skills/sensible-claude/SKILL.md`
   - Project-level: `.claude/skills/sensible-claude/SKILL.md`
4. Paste and save.

### Method 5: Build the .skill package from source

If you want the uploadable `.skill` file for Claude.ai and have the skill-creator tooling:

```bash
git clone https://github.com/thebpandey/sensible-claude.git
# from the skill-creator directory:
python -m scripts.package_skill /path/to/sensible-claude/sensible-claude /your/output/dir
```

This produces `sensible-claude.skill`, which you upload via Method 1.

## The setup wizard

On activation, Claude asks these one at a time. Skipped answers are recorded as `unset`, never guessed.

| # | Question | Type |
|---|----------|------|
| 1 | Primary working role | multiple choice |
| 2 | Domain focus | multiple choice |
| 3 | Technical competence (Expert / Proficient / Intermediate / Beginner) | multiple choice |
| 4 | Explanation reading level when you ask for one | multiple choice |
| 5 | Current work context (optional) | multiple choice |
| 6 | Operating system | multiple choice |
| 7 | Hardware | free text or skip |

Answers populate the Role/Profile and Session Start sections at the top of the rule set. Technical competence drives how much Claude explains and how deep it goes. OS tailors commands and paths so you never get a macOS command in a Windows session.

## Example session

```
You: /sensible-claude

Claude: What's your primary working role? This sets the lens I reason from.
        [ Software engineer ]  [ Designer ]  [ Founder / operator ]  [ Other ]

You: [Software engineer]

Claude: What do you mostly work on? Pick the closest.
        [ Web / browser apps ]  [ Infra / networking ]  [ Data / ML ]  [ Mixed ]

... (continues through OS and hardware) ...

Claude: Sensible-claude active.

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

Once active, the profile covers: go-wide-and-rank, requirement lock with conditional asking, communication and concision, a token budget with checkpoint, goal-driven execution, fail-loud, think-before-coding, simplicity first, surgical changes, engineering standards (strict typing, Result error handling, pnpm), tests-verify-intent, git and delivery standards, design standard, risk and liability, ask-before-artifacts, mistakes and quality control, and an ADHD-friendly output format that ends every response with a Next Actions list.

Read the full rule set in [`sensible-claude/SKILL.md`](sensible-claude/SKILL.md).

## FAQ

**Does it turn on automatically?**
No. It is user-invokable only and carries an explicit never-auto-invoke instruction. You activate it by name.

**Does it persist across chats?**
No. A new chat starts in default mode. Invoke it again to re-activate, which also re-runs the wizard.

**Can I skip the wizard?**
Yes. Say "skip setup" or "use defaults." Role/Profile and Session Start are left unset and the rest of the rules apply.

**Will it stop asking me clarifying questions constantly?**
That is the intent. Rule 2 makes asking conditional: it asks only when genuinely blocked or when a wrong guess is costly, otherwise it states an assumption and proceeds.

**Does the token budget use exact token counts?**
No. The chat interface has no precise live token meter, so the checkpoint triggers on a reasonable estimate, not exact metering. The behavior (stop and ask near the limit) is reliable; the trigger point is approximate.

**Can I edit the rules?**
Yes. It is plain markdown. Edit `SKILL.md` and reinstall. Common edits: change the token caps, swap the examples for your own stack, add a blocklist of phrases you never want used.

## Customization

The rule set is designed to be edited. A few common changes:

- **Token caps**: adjust the numbers in Rule 4 to fit how deep your research runs.
- **pnpm cadence**: Rule 10 runs lint and tests after every edit; loosen to "after meaningful edits" if that is too frequent.
- **Examples**: replace the Postgres and Supabase examples with ones from your actual stack so the calibration matches your work.
- **Wizard questions**: add or remove intake questions in the Intake Wizard section.

## License

MIT. See [LICENSE](LICENSE).

## Author

Built by Bhaskar Pandey, founder of Almora Technology. Not affiliated with Anthropic.

- GitHub: [github.com/thebpandey](https://github.com/thebpandey)
- LinkedIn: [linkedin.com/in/pandeybhaskar](https://linkedin.com/in/pandeybhaskar)
- X: [@thebpandey](https://x.com/thebpandey)
- Email: bhaskar.knp@gmail.com
