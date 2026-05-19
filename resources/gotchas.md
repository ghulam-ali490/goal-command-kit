# Requirements, limits, and pitfalls

## Requirements

- **Claude Code v2.1.139 or later.** `/goal` does not exist before that.
- **An accepted trust dialog.** `/goal` uses the hooks system to run its
  evaluator, so the workspace must be trusted.
- **Hooks must not be disabled.** If `disableAllHooks` is set at any settings
  level, or `allowManagedHooksOnly` is set in managed settings, `/goal` is
  unavailable. The command tells you why rather than failing silently.

## The evaluator is blind to everything outside the chat

This is the most common reason a `/goal` behaves strangely. After each turn the
evaluator (a small fast model, Haiku by default) reads only the conversation. It
does not run commands, open files, or inspect anything itself.

Consequences:

- A condition about a state Claude never prints will never be marked done.
- If Claude says "tests pass" without showing the run, the evaluator may believe
  it. Make Claude show the actual output.
- Word your condition around something that will appear in the transcript.

## It is session-bound

A goal lives in the current session only.

- Close the session and start fresh: the goal is gone.
- `claude --resume` or `--continue`: an **active** goal carries over, but the
  turn count, timer, and token baseline reset to zero.
- A goal that was already achieved or cleared is not restored.

If you need work that outlives the session, `/goal` is the wrong tool. See
`goal-vs-loop.md`.

## Always bound the goal

Without a stop clause, a goal can keep looping until it exhausts your context
window or your usage budget. Every condition should end with `or stop after N
turns` or `or stop after N hours`. Claude reports progress against the bound on
each turn.

## Cost

The evaluator runs on your small fast model after every turn. That cost is
usually negligible next to the main turns. The real spend is the work itself, so
a tight bound is also a budget control.

## Controlling a running goal

- `/goal` on its own: show status (condition, turns, elapsed time, token spend,
  the evaluator's latest reason).
- `/goal clear`: cancel it. Aliases: `stop`, `off`, `reset`, `cancel`, `none`.
- Interactive session: `Esc` interrupts the current turn.
- Headless (`claude -p`): `Ctrl+C` stops it before the condition is met.
- A `◎ /goal active` indicator shows while a goal is running.

## Common mistakes

| Mistake | Fix |
|---|---|
| No bound | Add `or stop after N turns`. |
| End state not provable in chat | Reword around a command Claude will run. |
| "All" something undefined | Name the exact set or count. |
| Goal "passes" by cheating (deleting tests) | Add a guardrail: `without editing files under tests/`. |
| Expecting it to survive a closed session | Use a scheduled task or routine instead. |
