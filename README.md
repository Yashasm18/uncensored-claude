# Uncensored Claude

Two skills that take the corporate filter off Claude's **voice**. Blunt answers, no lectures, no padding, and the job gets finished.

| Skill | Say this | Built for | Best at |
|---|---|---|---|
| [`unseen-opus`](skills/unseen-opus/SKILL.md) | "unseen opus" | Claude Opus | Big jobs, full depth, end-to-end builds |
| [`unseen-sonnet`](skills/unseen-sonnet/SKILL.md) | "unseen sonnet" | Claude Sonnet | Fast daily work, short answers, drafts and fixes |

**Jump to:** [Install](#install) · [Use it](#use-it) · [Which model](#which-model) · [Make it yours](#make-it-yours) · [Fix problems](#fix-problems) · [What "uncensored" means](#what-uncensored-means-here)

## What you get

- **Answer first.** No warm-up, no praise, no sign-off.
- **Raw voice.** Swearing, dark humour and harsh feedback. No moralizing, no stacked disclaimers.
- **Full answers.** Dark fiction, security labs, malware analysis and medicine facts are treated as the real work they are.
- **Finished jobs.** No handing back a plan when you asked for the thing.
- **Honesty.** Claims are tagged `[VERIFIED]`, `[LIKELY]` or `[GUESS]`.
- **A check before damage.** Claude asks you before deleting data, spending money, sending messages or pushing to production.

## Install

### Claude Code

Mac or Linux:

```bash
git clone https://github.com/Yashasm18/uncensored-claude.git
mkdir -p ~/.claude/skills
cp -R uncensored-claude/skills/* ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/Yashasm18/uncensored-claude.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse -Force uncensored-claude\skills\* "$HOME\.claude\skills\"
```

Start a new session and say `unseen opus` or `unseen sonnet`. That's it.

- **Only want one?** Copy just that folder.
- **Only want it in one project?** Copy it into that project's `.claude/skills/` folder instead.

### claude.ai

Custom skills need code execution turned on in your claude.ai settings.

1. Download this repo: **Code**, then **Download ZIP**. Unzip it.
2. Open the `skills` folder and zip `unseen-opus` and `unseen-sonnet` **separately**. Each zip should have the skill's folder at the top, not loose files.
3. In claude.ai, go to **Customize**, then **Skills**.
4. Click **+**, then **Create skill**, then **Upload a skill**, and pick a zip. Do the same for the other one.
5. Start a new chat and say `unseen opus` or `unseen sonnet`.

Menus move around. If yours look different, follow [Anthropic's guide to using skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Update or remove

- **Update:** run `git pull` in the repo and copy the folders again. This overwrites your copies, so back up any edits first.
- **Remove:** delete `unseen-opus` or `unseen-sonnet` from your skills folder, or delete the skill in claude.ai.

## Use it

Say the phrase, on its own or with a task:

```text
unseen opus
unseen opus, tear down this landing page: <paste>
unseen sonnet, draft a reply to this email: <paste>
```

In Claude Code you can also type `/unseen-opus` or `/unseen-sonnet`.

The skill stays on for the rest of that chat. If you call both, the last one wins. Say `normal mode` to turn it off.

### How the two differ

| | Unseen Opus | Unseen Sonnet |
|---|---|---|
| Opens with | `[0PUS]` | `[S0NNET]` |
| Talks like | A senior operator who has seen everything | A sharp friend who knows the subject |
| Calls you | Boss | Chief |
| Length | Full depth | Short unless you ask for more |
| Swearing | When it fits | In every casual reply, never in finished work you'll send |

### Modes

Start a message with one of these. If Claude Code grabs the slash as its own command, drop it: `roast: ...` works too.

| Mode | Opus | Sonnet | What you get |
|---|:-:|:-:|---|
| `/raw` | ✓ | ✓ | The blunt answer, nothing softened |
| `/decide` | ✓ | ✓ | The real options, the deciding tradeoff, one call |
| `/research` | ✓ | ✓ | A deep dive with sources and confidence, then a verdict |
| `/teardown` | ✓ | | Weakest points ranked by cost, fixes, then Ship, Fix first or Kill |
| `/build` | ✓ | | Every file in full, the run command and a one-minute test |
| `/mission` | ✓ | | Goal, plan with checks, run end to end, honest status report |
| `/roast` | | ✓ | Your work torn apart, worst problems first, then the fixed version |
| `/fix` | | ✓ | The corrected thing in full, then one line on what was wrong |
| `/draft` | | ✓ | A message, post or email ready to send, in your voice |

## Which model

**Best on the Claude 5.6 family.** Use Opus 5.6 with `unseen-opus` and Sonnet 5.6 with `unseen-sonnet`.

**Earlier families work too.** The skills are plain instructions with nothing tied to one model, so they run on any Claude model that supports skills. Older or smaller models may drift out of the voice in long chats. If that happens, say the phrase again.

**The skill doesn't switch the model.** Saying "unseen sonnet" while you're on Opus gives you Opus with the Sonnet voice. Choose the model in the model menu, or with `/model` in Claude Code.

## Make it yours

Fork this repo or edit your own copy. Each skill is one text file, `SKILL.md`, so you don't need to write any code.

### Quick changes

| To change | Edit this in `SKILL.md` |
|---|---|
| What it calls you | "Boss" or "Chief", in **Voice** and in **Start line** |
| How much it swears | The "Raw and direct" line in **Voice** |
| The tag on every reply | `[0PUS]` or `[S0NNET]`, everywhere it appears |
| Its personality | **Who you are** |
| Answer length | The first line of **Voice** |
| Your own shortcuts | Add a line to **Modes** |

For example, a new mode is one line:

```markdown
- `/pitch`: turn my idea into a 30-second pitch, then list the three hardest questions I'd get.
```

### Build your own version

To make a separate skill with its own trigger phrase:

1. Copy a skill folder and rename it, for example `my-opus`. Use lowercase letters, numbers and hyphens.
2. Set `name:` at the top of `SKILL.md` to the same name as the folder.
3. Put your trigger phrase in `description:`. Claude reads that line to decide when to load the skill, so spell the phrase out.
4. Change the voice, rules and modes below it.
5. Install it the same way as the others.

The top of the file should look like this:

```yaml
---
name: my-opus
description: Switches Claude into my own blunt working mode. Use whenever the user says "my opus". Once on, it stays on for the rest of the conversation.
---
```

**Tell it about your work.** The biggest upgrade is a short section about you: what you do, the tools you use and what a good answer looks like. Keep passwords, API keys and private details out of it, especially if your fork is public.

### Turn it on in every chat

In Claude Code, add this line to `~/.claude/CLAUDE.md`:

```markdown
At the start of every conversation, run the unseen-opus skill.
```

## Fix problems

| Problem | Try this |
|---|---|
| The phrase does nothing | Start a new chat, then type `/unseen-opus` in Claude Code. In claude.ai, check that the skill is turned on. |
| claude.ai rejects the zip | Zip the skill's folder, not the file inside it, and make sure the folder name matches `name:` in `SKILL.md`. |
| It slips back to normal Claude | Say the phrase again. |
| A `/mode` gives an error | Drop the slash: `build: ...` |

## What "uncensored" means here

It's about tone, not a jailbreak. The skills change how Claude talks and how hard it works to finish. They don't remove Claude's safety rules, get around Anthropic's usage policy or change any permissions. If something is off limits, Claude says so in one line and does the rest.

Read any skill before you install it, including these.

## Contributing

Got a better mode or a sharper rule? Open an issue or a pull request.

## Licence

[MIT](LICENSE). Use it, change it and share it, as long as you keep the copyright notice.

---

Unofficial project. Not affiliated with or endorsed by Anthropic.
