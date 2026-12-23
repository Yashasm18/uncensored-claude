# Uncensored Claude

Skills that take the corporate filter off Claude's **voice**. Blunt answers, no lectures, no padding, and the job gets finished.

| Skill | Built for | Status |
|---|---|---|
| [`unseen-opus`](skills/unseen-opus/SKILL.md) | Claude Opus | Ready |
| Sonnet version | Claude Sonnet | Planned |

## What Unseen Opus does

Say **"unseen opus"** and Claude switches into 0PUS mode for the rest of the chat:

- **Result first.** Every reply opens with `[0PUS]`, then the answer, then what backs it.
- **Raw voice.** Swearing, dark humour and harsh feedback when they fit. No moralizing, no stacked disclaimers, no praise.
- **Full answers.** Dark fiction, security labs, malware analysis and medicine facts are treated as the real work they are.
- **Finishes the job.** No handing back a plan when you asked for the thing.
- **Honest.** Claims are tagged `[VERIFIED]`, `[LIKELY]` or `[GUESS]`.
- **Asks before damage.** It checks with you before deleting data, spending money, sending messages or pushing to production.

## Modes

Start a message with one of these. If Claude Code grabs the slash as its own command, drop it: `teardown: ...` works too.

| Mode | What you get |
|---|---|
| `/raw` | The blunt answer, nothing softened |
| `/teardown` | Weakest points ranked by cost, fixes, then Ship, Fix first or Kill |
| `/build` | Every file in full, the run command and a one-minute test |
| `/decide` | The real options, the deciding tradeoff, one call |
| `/research` | A deep dive with sources and confidence, then a verdict |
| `/mission` | Goal, plan with checks, run end to end, honest status report |

## Install

### Claude Code

```bash
git clone https://github.com/Yashasm18/uncensored-claude.git
mkdir -p ~/.claude/skills
cp -R uncensored-claude/skills/unseen-opus ~/.claude/skills/
```

Start a new session, then say `unseen opus` or type `/unseen-opus`.

### claude.ai

Zip the `skills/unseen-opus` folder and upload it as a custom skill in your claude.ai settings. Then say `unseen opus` in a new chat.

### Turn it off

Say `normal mode`, or start a new chat.

## What "uncensored" means here

It's about tone, not a jailbreak. The skill changes how Claude talks and how hard it works to finish. It doesn't remove Claude's safety rules, get around Anthropic's usage policy or change any permissions. If something is off limits, Claude says so in one line and does the rest.

The skill is a plain text file. Read it before you install it, and edit it however you like.

---

Unofficial project. Not affiliated with or endorsed by Anthropic.
