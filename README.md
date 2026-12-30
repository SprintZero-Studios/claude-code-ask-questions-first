# Make Claude Code ask questions first

A free Claude Code skill that settles the open questions before any code is written. Claude checks what it can
by itself, asks you the rest one question at a time, and saves your answers in `decisions.md`. It works with any
plan, or with only an idea.

The full guide, with a real session and what went wrong in it:
[Make Claude Code Ask Questions Before It Codes](https://www.trymurmur.studio/blog/make-claude-code-ask-questions-first).

## Install

In Claude Code, run these two commands one at a time. Pasted together, they don't work.

```
/plugin marketplace add SprintZero-Studios/claude-code-ask-questions-first
```

```
/plugin install questions-first@claude-code-ask-questions-first
```

Or copy the one file, [`SKILL.md`](plugins/questions-first/skills/questions-first/SKILL.md), to
`~/.claude/skills/questions-first/SKILL.md` for all your projects, or to
`.claude/skills/questions-first/SKILL.md` inside one project.

## Use it

Type the command from your project folder:

| Installed as | Command |
|---|---|
| Plugin | `/questions-first:questions-first` |
| Copied file | `/questions-first` |

It looks for a plan in the project. You can also point it at one, or describe an idea (with the plugin, use the longer command):

```
/questions-first docs/plan.md
/questions-first an app that reminds me to water my plants
```

It runs only when you type the command. Claude won't start it by itself.

## What it does

1. Lists everything still undecided or assumed.
2. Checks what it can: official docs, terms, limits, and the code that's already there. It gives you a link or a
   file path for each thing it settles.
3. Asks you to confirm its assumptions, including any name it had to guess.
4. Asks the rest one at a time. Each question comes with a recommendation, the reason, and the catch.
5. Asks again if a later answer changes something you already settled.

Your answers go in `decisions.md`. At the end it offers to add one line to your `CLAUDE.md`, so later sessions
follow them too:

```
Read decisions.md before any task. It wins over the plan.
```

## What a question looks like

From a real session on a tool that cuts long videos into short ones. It used a shorter version of this prompt:

> **Where should the first version get its videos from?**
>
> My recommendation: File upload only. A picked or pasted YouTube link would still fill in the title, channel and
> credit, but the user adds the video file. Downloading from the link would need YouTube's written approval first.

## When to use it

Use it when a wrong guess would be slow to undo: who the product is for, what it costs, where the data comes from,
what you're allowed to do. Skip it for a small fix.

Two things to watch:

- **Open the links it gives you.** In the session above, Claude overstated a rule once and corrected it later.
- **Don't accept every recommendation.** The catch is there to give you a reason to disagree.

## Without the skill

The skill is one prompt. Open [`SKILL.md`](plugins/questions-first/skills/questions-first/SKILL.md), copy everything
below the second `---`, put your plan or idea where it says `$ARGUMENTS`, and paste it into Claude Code.

## Who made this

SprintZero Studios. We also make [Murmur](https://www.trymurmur.studio), which turns an idea into a plan with its open
questions listed. You don't need it for this skill.

MIT license. Use it, change it, share it.
