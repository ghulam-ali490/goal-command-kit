# Writing a `/goal` condition

A `/goal` condition is the finish line you hand to Claude. If it is vague, the
goal either never ends or ends early on a false positive. A good condition has
four parts.

## The four-part recipe

1. **End state.** One measurable result. Not "improve the tests" but "every test
   in tests/ passes".
2. **Proof.** How Claude shows the end state inside the conversation. "verified
   by `npm test` exiting 0".
3. **Guardrails.** What must not change. "without editing any file outside
   src/auth".
4. **Bound.** A stop clause so the goal cannot run forever. "or stop after 20
   turns" or "or stop after 2 hours".

Put together:

```
/goal every test in tests/ passes, verified by npm test exiting 0, without
editing any file outside src/, or stop after 20 turns
```

## The one rule that matters most

**The evaluator only sees what is in the conversation.** After each turn, a small
fast model reads the transcript and decides yes or no. It does not run commands.
It does not open files. It does not check your database.

So the condition must describe something Claude's own output can prove:

- "all tests pass" works, because Claude runs the tests and the result is in the
  transcript.
- "the database is in sync" does not work, unless Claude runs a query and the
  output shows it.
- "the code is clean" does not work; "clean" is not visible. "`npm run lint`
  exits 0" is.

If you cannot point to something Claude will print that proves the end state,
the condition is not ready.

## Good vs weak conditions

| Weak | Why it fails | Stronger |
|---|---|---|
| make the tests better | no measurable end state | every test in tests/ passes, verified by npm test exiting 0 |
| fix all the bugs | "all" is not checkable | the 6 issues labelled bug-batch-may are closed |
| keep working until it is done | no end state, no bound | the build succeeds, verified by npm run build, or stop after 15 turns |
| refactor the module | open-ended | each file in src/auth is under 200 lines, verified by wc -l, without changing exported function names |

## Always add a bound

A goal with no stop clause can loop until it burns your context or your budget.
Always include one of:

- a turn cap: `or stop after 25 turns`
- a time cap: `or stop after 3 hours`

Claude reports progress against the bound each turn, so you can see it coming.

## Templates

Copy one and fill the blanks:

```
/goal <end state>, verified by <command or check>, or stop after <N> turns
```

```
/goal <end state>, verified by <check>, without changing <protected area>,
or stop after <N> hours
```

```
/goal <list of items> are all <done state>, verified by <check>,
or stop after <N> turns
```

For worked examples, see `examples.md`.
