# judge

A Claude Code skill for the adversarial counter-check of finished AI work.

An agent reports back: "Done. Tested. All green." `judge` treats that as a *claim*, not a fact — and goes looking for the gap between the two.

## The problem

When an AI finishes a coding task, the same AI usually decides whether it's finished. That's grading your own homework. The blind spot that produced the bug is still there when the work gets checked, so the check inherits it. Tests get quietly weakened until they pass. "Done" gets reported for work that was never run. Code gets bent to satisfy a check that contradicts the spec. None of it shows up when the grader is the author.

## What it does

`judge` doesn't ask whether the code is *good* — that's a code review. It asks whether the *claim* is true: "I built X and verified it."

It works against evidence, not narrative:

- Every "done / tested / verified / green" is captured verbatim as a claim to check.
- The real diff (`git diff` + `git status`) is the ground truth — the prose report isn't.
- Every claimed verification gets re-run, not re-read. Tests run, builds build, scripts execute.
- It hunts the usual self-deception: weakened tests, fake "done", spec betrayal, scope creep, debris.

The result is a one-word verdict — **VERIFIED**, **VERIFIED WITH CAVEATS**, or **REFUTED** — with the evidence underneath. (No repo or build to run against? Then **UNVERIFIABLE**, and it says what's missing. It never guesses.)

judge changes nothing. It only reads and runs. Fixes are a separate step, on your say-so.

### The isolation fix

The whole point is that the check runs *blind*. `judge` delegates the actual judgment to a fresh, isolated subagent that sees only three things: the repo, the diff, and the verbatim claims. It never sees *how* or *why* the work was produced — no derivation, no chat history, nothing that would let it inherit the author's blind spots. Isolation instead of self-grading.

## Install

Copy `SKILL.md` into your Claude Code skills directory:

```
~/.claude/skills/judge/SKILL.md
```

Then invoke `/judge` when an agent or chat reports work as complete.

## Attribution

`judge` is a rebuild, not an original invention. The seed idea — treat "done" as a claim and check it against the diff — comes from the `fable-judge` part of [Sahir619/fable-method](https://github.com/Sahir619/fable-method) (MIT). Credit there.

What this version adds is the isolation fix: the judgment runs in a fresh subagent that sees only the repo, the diff, and the claims — never how the work was made. A grader that can't see the author's reasoning can't inherit the author's blind spots.

Why the rebuild, and what "marketing is not proof" has to do with it, is written up on the blog: <https://www.giftedprocrastinator.com/reviews/fable-method/>.

## License

MIT — see [LICENSE](LICENSE).
