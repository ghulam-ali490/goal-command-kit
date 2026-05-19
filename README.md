# Goal Command Kit

**Get Claude Code to finish the job, not just answer once.** This kit teaches a
user the `/goal` command and helps them write completion conditions that work.

## Who this is for

Anyone using Claude Code who has a task with a clear finish line and wants
Claude to keep working until it is reached, instead of stopping after one reply
and waiting to be told "continue". No coding background needed to use the kit.

## Why it matters

`/goal` shipped in Claude Code v2.1.139. It is a native feature, so this kit
does not rebuild it. Instead it does the two things people actually get stuck
on: knowing **when** `/goal` is the right tool, and **writing a condition** that
Claude can actually satisfy. A badly written condition either never finishes or
finishes early on a false positive. This kit removes that failure mode.

## The 60-second version

A normal prompt: Claude does one turn of work, then hands control back to you.

`/goal`: you give Claude a finish line. After every turn, a small fast model
reads the conversation and decides whether the finish line is reached. If not,
Claude keeps going on its own. If yes, the goal ends and is logged as achieved.

```
/goal every test in tests/ passes when I run npm test, or stop after 20 turns
```

Claude will run the tests, fix what fails, run them again, and repeat, with no
"continue" from you, until they pass or it hits 20 turns.

## When to use it, and when not

| Situation | Tool |
|---|---|
| A checkable end state, turn count does not matter | **`/goal`** |
| Recurring work on a time interval (poll, babysit, daily check) | `/loop` |
| Runs after you close the session, needs local files | Desktop scheduled task |
| Runs in the cloud on a schedule, no local files | Routine |
| A long-lived custom agent with its own logic | Agent SDK |

`/goal` is **condition-driven** (stop when done). `/loop` is **time-driven**
(run again every interval). See `resources/goal-vs-loop.md` for the full guide.

## How this kit helps

1. **The skill.** Installed as a Claude Code skill, it interviews you about your
   task and hands back a finished, bounded `/goal` line ready to paste.
2. **The resource docs.** A short library on writing conditions, worked
   examples, and the gotchas that trip people up.

## Quick start

1. Install the kit as a skill (it has a root-level `SKILL.md`, so Claude Code
   surfaces it as a skill automatically).
2. Tell Claude: "help me write a `/goal` for ..." and answer the four questions.
3. Paste the line it gives you into Claude Code.

Prefer to learn it yourself first? Read `resources/writing-conditions.md`, then
`resources/examples.md`.

## What is in the kit

```
goal-command-kit/
  SKILL.md                       the condition-builder skill
  README.md                      this file
  resources/
    goal-vs-loop.md              is /goal the right tool at all
    writing-conditions.md        the condition recipe and patterns
    examples.md                  worked examples
    gotchas.md                   requirements, limits, pitfalls
```

## Requirements

- Claude Code v2.1.139 or later.
- A workspace where you accepted the trust dialog.
- Hooks must not be disabled (`/goal` uses the hooks system to evaluate). The
  command tells you if it is unavailable and why.

## Source

Compiled from the official Claude Code documentation (`code.claude.com/docs`),
19 May 2026. `/goal` behavior may change in later releases; check the changelog.
