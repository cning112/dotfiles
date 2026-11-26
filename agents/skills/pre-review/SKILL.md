---
name: pre-review
description: Cheap same-context pre-flight before an independent review — run the correctness and evidence checks yourself, and report suspects a fresh reviewer must settle, never a verdict.
disable-model-invocation: true
---

# Pre-review

A pre-review is **not a review**. It answers one question — *what here is likely wrong, and what is
unproven* — in the context you already hold, so the independent review that follows costs fewer rounds.
It costs one careful re-read, not a fresh context's bootstrap. Nothing it finds is acceptance.

## 1. The boundary

- **Not `code-review`** — no documented-standards check, no smell baseline, no spec conformance. Style,
  naming, conventions and duplication are that skill's; reporting them here duplicates it and buries the
  correctness findings.
- **Not `hostile-review`** — no ACCEPT, ACCEPT WITH RISK, or REJECT. You are the author; the
  independence a verdict rests on is exactly what you cannot supply, and a self-issued ACCEPT is a false
  safety signal — worse than no review.
- **Not a `harden` round** — harden's invariant is that the fixer is never the reviewer. This pass is
  both. Harden runs it as its §0 pre-flight, but never count it as a round, and never use it to close a
  blocker.

## 2. The artifact is the working tree

Pin it as `hostile-review` §2 pins it: merge-base → working tree, untracked files read in full, commit
messages treated as claims. Not `git diff <base>...HEAD` — a commit range hides the uncommitted edits you
are about to ship.

## 3. Run the checks that need discipline, not distance

Read `~/.agents/skills/hostile-review/SKILL.md` and run its §§3–5 here; skip §1 (dispatch — you are not
fresh) and §6 (re-review — that follows a verdict). Three rules keep it honest:

- **Re-open primary evidence.** No "I remember": re-read the files, re-grep the names, re-run the gate and
  quote the command and result. An earlier green is not evidence for the current tree.
- **Run the shared-seam grep mechanically.** For anything with more than one consumer, grep the
  definition's name across the repo and list every consumer with what it relies on. Do not recall why the
  rest are safe — that memory is the author's blind spot.
- **Mark what this context cannot judge.** Intent, design rationale, "we already checked that" — list as
  unverified, never certify.

Mutation testing (§5's load-bearing-tests check) is the one expensive step: run it only where a test looks
marginal, and list the ones you skipped under Evidence gaps.

## 4. Output — suspects, not findings

```
## Suspects
- path:line — what, the trigger, what would prove it

## Evidence gaps
- what you could not check here, and why

## Needs fresh eyes
- shared seam: definition + consumers — hand to hostile-review
- design call or unsubstantiated claim — hand to hostile-review
```

A suspect with no trigger is a nitpick: label it, never promote it. Empty sections are fine. Never write
accept, reject or pass about the artifact.

## 5. Escalate, don't conclude

- A shared seam is touched → `hostile-review` is not optional; the pre-review only shortens its list.
- Security, irreversible, or large blast radius → skip the cheap pass, go straight to `hostile-review`.
- Fixes made after this pass earn their own review like any other code.

It needs no sub-agent, which is why it exists: on an agent that cannot dispatch, it is the only review you
can run. If you reached it without the user asking, stop and confirm — OpenCode ignores
`disable-model-invocation`.
