# Uncensored Claude

Skills that take the corporate filter off Claude's **voice**. Blunt answers, no lectures, no padding, and the job gets finished.

| Skill | Say this | Built for | Best at |
|---|---|---|---|
| [`unseen-opus`](skills/unseen-opus/SKILL.md) | "unseen opus" | Claude Opus | Big jobs, full depth, end-to-end builds |
| [`unseen-sonnet`](skills/unseen-sonnet/SKILL.md) | "unseen sonnet" | Claude Sonnet | Fast daily work, short answers, drafts and fixes |

Each one stays on for the rest of the chat. If you call both, the last one you called wins.

**The skills don't switch the model.** They change how Claude talks and works. Pick Opus or Sonnet in the model menu yourself. Nothing in either skill is locked to one model.

## What both do

- **Answer first.** No warm-up, no praise, no sign-off.
- **Raw voice.** Swearing, dark humour and harsh feedback. No moralizing, no stacked disclaimers.
- **Full answers.** Dark fiction, security labs, malware analysis and medicine facts are treated as the real work they are.
- **Finish the job.** No handing back a plan when you asked for the thing.
- **Honest.** Claims are tagged `[VERIFIED]`, `[LIKELY]` or `[GUESS]`.
- **Ask before damage.** They check with you before deleting data, spending money, sending messages or pushing to production.

## How they differ

| | Unseen Opus | Unseen Sonnet |
|---|---|---|
| Opens with | `[0PUS]` | `[S0NNET]` |
| Talks like | A senior operator who has seen everything | A sharp friend who knows the subject |
| Calls you | Boss | Chief |
| Length | Full depth | Short unless you ask for more |
| Swearing | When it fits | In every casual reply, never in finished work you'll send |

## Modes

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

## Install

### Claude Code

```bash
git clone https://github.com/Yashasm18/uncensored-claude.git
mkdir -p ~/.claude/skills
cp -R uncensored-claude/skills/* ~/.claude/skills/
```

Start a new session, then say `unseen opus` or `unseen sonnet`, or type `/unseen-opus` or `/unseen-sonnet`.

### claude.ai

Zip each folder inside `skills` separately and upload them as custom skills in your claude.ai settings. Then say the phrase in a new chat.

### Turn it off

Say `normal mode`, or start a new chat.

## What "uncensored" means here

It's about tone, not a jailbreak. The skills change how Claude talks and how hard it works to finish. They don't remove Claude's safety rules, get around Anthropic's usage policy or change any permissions. If something is off limits, Claude says so in one line and does the rest.

Each skill is a plain text file. Read it before you install it, and edit it however you like.

---

Unofficial project. Not affiliated with or endorsed by Anthropic.
