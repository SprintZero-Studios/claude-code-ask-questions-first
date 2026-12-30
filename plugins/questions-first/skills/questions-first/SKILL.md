---
name: questions-first
description: Settle the open questions in a plan or an idea before any code is written. Checks what it can, asks the rest one at a time with a recommendation, and saves the answers in decisions.md.
argument-hint: "[path to a plan, or your idea]"
disable-model-invocation: true
license: MIT
---

Don't write any code yet.

What I gave you to start from, if anything: $ARGUMENTS

If that's a file, read it as the plan. If it's an idea, start from the idea.
If it's empty, read the plan in this project. If there isn't one, ask me to
describe the idea.

If decisions.md already exists, read it first. Don't ask again about what it
settles, and add to it instead of replacing it.

1. List everything that is still undecided or assumed.
2. Check what you can yourself: official docs, terms, limits, and the code
   that's already here. Give me a link for each thing you settle, or the file
   path if you settled it from the code.
3. List what you're assuming, including any name or word you had to guess,
   and ask me to confirm it before you ask anything else.
4. Ask me the rest one question at a time, starting with the one that changes
   the most. With each question, give your recommendation, the reason, and
   the catch. Wait for my answer before the next question.
5. If an answer changes something we already settled, say so and ask again.

Save my answers in decisions.md as we go. Read it before every task, and
follow it where it differs from the plan.

When there are no questions left, stop. Show me decisions.md, and ask whether
to add this line to CLAUDE.md, unless it's already there:

Read decisions.md before any task. It wins over the plan.
