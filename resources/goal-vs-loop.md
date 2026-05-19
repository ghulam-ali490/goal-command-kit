# Is `/goal` the right tool?

Before writing a condition, make sure `/goal` is the tool you want. It is one of
several ways to run Claude without babysitting it, and they are not
interchangeable.

## The first question: condition or schedule?

- **Condition-driven** means "stop when this result is reached". The number of
  turns and the wall-clock time do not matter. This is `/goal`.
- **Time-driven** means "run again every interval". The work repeats on a clock.
  This is `/loop` or a scheduled task.

If you can finish the sentence "I want Claude to keep going until ___", you want
`/goal`. If you finish it with "I want Claude to run every ___", you do not.

## `/goal` vs `/loop`

| | `/goal` | `/loop` |
|---|---|---|
| Next turn starts | when the previous turn finishes | when a time interval elapses |
| Stops when | a model confirms the condition is met | you stop it, or Claude decides the work is done |
| Driven by | a result | a clock |
| Good for | finishing a defined job | recurring polls and maintenance |
| Lifetime | the current session | the current session (7-day expiry) |

Examples that fit `/goal`: migrate a module until every call site compiles;
clear an issue backlog until it is empty; split a file until each piece is under
a size budget.

Examples that fit `/loop`: check a deployment every 5 minutes; review open PRs
every 15 minutes; run a daily summary.

## The wider picture

`/goal` and `/loop` both run inside a live Claude Code session on your machine.
They stop existing when that session ends (with a limited `--resume` carryover).
If you need work that survives the session closing, look further down this list:

| Method | Runs on | Survives session close | Use when |
|---|---|---|---|
| `/goal` | your machine, in-session | only via `--resume` | finishing a job in this session |
| `/loop` | your machine, in-session | only via `--resume` | recurring work in this session |
| Desktop scheduled task | your machine | yes | scheduled work that needs local files |
| Routine | Anthropic cloud | yes | scheduled work, no local file access |
| Managed agent | Anthropic console | yes | higher-volume automation on an API key |
| Agent SDK / headless | a server you host | yes | a custom always-on agent with its own logic |

## Quick decision

1. Need it to survive closing the session? If yes, skip `/goal`; use a scheduled
   task, a routine, or the Agent SDK.
2. Recurring on a clock? If yes, use `/loop` or a scheduled task.
3. Otherwise, a one-time push to a checkable result in this session: use `/goal`.

If `/goal` is the answer, move on to `writing-conditions.md`.
