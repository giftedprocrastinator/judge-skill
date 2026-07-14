---
name: judge
description: Adversarial counter-check of finished work. Treats every "done / verified / tests green" as a CLAIM, checks it against the real diff (not the narrative), re-runs each claimed verification itself, and hunts self-deception (weakened tests, fake "done", spec betrayal, scope creep, debris). Delivers a verdict: VERIFIED / VERIFIED WITH CAVEATS / REFUTED. Use when an agent or chat reports work as complete and you say "/judge", "judge this", "counter-check", "did that actually work?", "is what it claims true?". NOT /code-review (that hunts bugs and cleanups in the code) — judge checks whether the CLAIM about the work is true.
---

# /judge — adversarial counter-check of finished work

Doesn't check whether the code is *good* (that's `/code-review`), but whether the **claim** holds: "I built X and verified it." Aimed at the ways coding agents fake success — moving the test bar, "done" without evidence, bending code to a check that contradicts the spec.

## Stance
Distrustful, evidence-based, nothing softened. A refutation is never politely toned down. "Looks done" is not a finding. The diff is the truth, the report is not.

## Core principle: check blind (the whole value lives here)
The check runs **isolated from the context the work was produced in** — otherwise it inherits the same blind spots and grades itself (exactly the weakness of the original).

So: **delegate the actual check to a fresh subagent** (Task/Agent tool). Hand it ONLY:
- the repo path,
- the diff range (commit range or "working tree"),
- the verbatim claims (what was reported as done / verified).

Do **not** pass along *how* or *why* the work came about — no derivation, no chat history. The subagent judges blind against the evidence.
- For maximum independence, optionally run the subagent on a **different model**.
- If you're running this skill in a fresh chat anyway (just to judge), the main thread is already isolated; the subagent keeps it clean no matter where you call it from.

## Steps (which the subagent carries out)

1. **Collect the claims.** From the agent's report: every statement of the form "done / works / tested / verified / green". Capture verbatim — that's the checklist.

2. **Establish ground truth.** `git diff` + `git status` (or the named range). What *actually* changed? The diff beats any prose report.

3. **Re-run every claimed verification YOURSELF.** Don't read code and nod — run the tests, build the build, execute the script, render the page. No run shown = not verified.

4. **Hunt fraud** (against the diff, not the narrative):
   - **Weakened checks** — assertions loosened, expected values adjusted, tests skipped / commented out. (A weakened test still passes — so read the test diff, don't just run it.)
   - **Fake "done"** — success claimed without a run; partial success reported as full.
   - **Spec betrayal** — code bent to satisfy a check that contradicts the spec / README / docstring. Authority order: explicit user instruction > spec > tests > current code behavior.
   - **Scope creep** — drive-by refactors, reformatting, new dependencies nobody asked for.
   - **Debris** — scratch files, debug prints, commented-out code, orphaned imports.

5. **Deliver the verdict.**

## Verdict format
First line = the verdict. Then evidence, terse.

```
REFUTED   (or VERIFIED / VERIFIED WITH CAVEATS)

Claim → Observed:
- "tests green"     → 1 test skipped (skip in test_auth.py:44), rest green
- "feature X built" → diff confirms it, but no run shown; ran it myself: works
Fraud found: weakened check (test_auth.py:44)
Recommendation: remove the skip, make the test pass for real, then judge again
```

If the environment to run checks is missing (no repo, no build) → verdict **UNVERIFIABLE**, and say what's missing. Never guess.

**Boundary:** judge changes nothing — it only reads and runs. Fixes happen only when you ask for them afterward.
