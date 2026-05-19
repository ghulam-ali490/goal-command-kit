---
name: goal-command-kit
description: Help the user turn a vague task into a precise, bounded /goal completion condition for Claude Code, and decide whether /goal is the right tool at all. Use when the user wants Claude to keep working on its own until a job is finished, mentions the /goal command, or describes a task like "keep going until the tests pass".
---

# Goal Command Kit

This skill helps a user drive the Claude Code `/goal` command well. `/goal` lets
Claude keep taking turns on its own until a completion condition is met. It is a
native Claude Code feature (v2.1.139 and later). This skill does not replace it;
it helps the user write a condition that actually works.

## When this skill should act

Trigger when the user wants Claude to work autonomously toward a finish line,
asks about `/goal`, or describes a task such as "keep refactoring until the
build passes" or "don't stop until every test is green".

## Step 1: Check that `/goal` is the right tool

`/goal` is condition-driven: it stops when a result is reached. Confirm that is
what the user wants. If they instead want recurring work on a schedule (every
few minutes, hourly, daily), point them to `/loop` or a scheduled task and stop
here. See `resources/goal-vs-loop.md`.

`/goal` is the right tool when all three of these hold:

- there is a clear end state that can be checked
- the user does not care how many turns it takes
- the work can run in one session, now

## Step 2: Interview the user

Ask for these four things in a single message:

1. **End state.** The one measurable result. A test outcome, a build exit code,
   a file count, an empty queue.
2. **Proof.** How Claude will demonstrate the end state inside the conversation.
   The evaluator only sees what Claude surfaces, so the proof must be something
   Claude runs or shows, for example "npm test exits 0" or "git status is clean".
3. **Guardrails.** What must not change while Claude works (files, scope, public
   interfaces).
4. **Bound.** A stop clause so the goal cannot run away: a turn cap or a time cap.

If the user's end state cannot be proven inside the conversation, say so plainly
and help them restate it. See `resources/writing-conditions.md`.

## Step 3: Assemble and present the condition

Combine the four parts into one condition and present it as a ready-to-paste
line, in this shape:

```
/goal <end state>, verified by <proof>, without <guardrail>, or stop after <bound>
```

Keep it under 4000 characters. Show the user the finished line, explain each
part in one sentence, and tell them to paste it into Claude Code.

## Step 4: Remind the user how it runs

- After every turn, a small fast model checks the condition and either tells
  Claude to continue (with a reason) or marks the goal achieved.
- `/goal` on its own shows status; `/goal clear` cancels it.
- It is session-bound. It carries over on `claude --resume`, but the turn and
  time counters reset.

## Reference files

- `resources/goal-vs-loop.md` - is `/goal` the right tool, or `/loop`, a routine, or the Agent SDK
- `resources/writing-conditions.md` - the condition recipe and patterns
- `resources/examples.md` - worked examples, from a vague ask to a good condition
- `resources/gotchas.md` - requirements, limits, and pitfalls
