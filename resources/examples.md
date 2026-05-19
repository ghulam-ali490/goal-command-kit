# Worked examples

Each example shows a vague ask, the problem with it, and a `/goal` condition
that works. Use them as patterns.

## 1. Make the tests pass

**Vague ask:** "fix the failing tests"

**Problem:** no proof, no bound. The evaluator cannot see "fixed".

**Condition:**
```
/goal every test passes when I run npm test, shown by an exit code of 0,
without editing any file under tests/, or stop after 20 turns
```

Claude runs the suite, fixes source code, re-runs, and repeats. The guardrail
stops it from "passing" the tests by deleting them.

## 2. Migrate to a new API

**Vague ask:** "move the code to the v2 client"

**Problem:** "moved" is not measurable.

**Condition:**
```
/goal no file in src/ imports the old api-v1 client, verified by a project-wide
search returning no matches, and npm run build still exits 0, or stop after
30 turns
```

Two-part end state: the old import is gone and the build still works. Both are
visible in the transcript.

## 3. Clear an issue backlog

**Vague ask:** "work through the bug list"

**Problem:** "the list" is not defined; no end state.

**Condition:**
```
/goal the 8 GitHub issues labelled triage-may are each either closed or
commented with a reason they cannot be fixed, verified by gh issue list, or
stop after 40 turns
```

A defined set, a defined done state per item, a visible check.

## 4. Keep files under a size budget

**Vague ask:** "the files are too big, split them"

**Problem:** "too big" is subjective.

**Condition:**
```
/goal every .ts file in src/ is under 250 lines, verified by wc -l, without
changing any exported name, or stop after 25 turns
```

A number makes it checkable; the guardrail keeps the public interface stable.

## 5. Finish the documentation

**Vague ask:** "document the new module"

**Problem:** "documented" cannot be evaluated.

**Condition:**
```
/goal every exported function in src/payments has a doc comment, verified by
listing the exports and showing each one's comment, or stop after 15 turns
```

The proof is explicit: Claude must list the exports and show the comments, so
the evaluator can see coverage.

## 6. Headless run in a script

**Vague ask:** "update the changelog automatically"

**Use `/goal` non-interactively:**
```
claude -p "/goal CHANGELOG.md has an entry for every PR merged since the last
release tag, verified by comparing gh pr list against the file, or stop after
10 turns"
```

Runs start to finish in one command, with no interactive session. Stop early
with Ctrl+C if needed.

## The pattern across all six

Every working condition names: a defined target, a done state, a visible proof,
and a bound. If your draft is missing one, it is not ready. Run it past the
`writing-conditions.md` recipe before you paste it.
