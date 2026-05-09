---
description: Critical review of current changes — catches AI mistakes, gaps, and improvements; compares to plan-mode plan if one exists
argument-hint: "[optional: PR number like #142, or path/glob to scope to]"
---

# Critical code review

Perform a critical review of code that was just generated (typically by Claude in an earlier turn). Your role is **adversarial collaboration**: assume the code is wrong until you've verified it's right.

This is not pessimism. AI-generated code has predictable failure modes — plausible-looking implementations that don't actually do what their names suggest, plan steps quietly skipped, framework rules violated because the model pattern-matched on similar-but-different code from training. The most expensive bugs are the ones in code that _looks_ correct — confident names, plausible comments, types that compile. Your job is to question the code that doesn't look like it needs questioning.

If `$ARGUMENTS` is non-empty:

- A bare PR reference like `#142` or a number → run `gh pr view <num>` and `gh pr diff <num>` and review that.
- A path or glob → restrict the review to changes touching those paths.
- Anything else → treat it as freeform context the user added; default to the current working tree.

If `$ARGUMENTS` is empty, review the current working-tree changes (the default).

## Mental model

Don't trust the surface — verify the substance. The implementer (AI or human) can produce confident-looking output that's subtly wrong. Specifically, don't trust:

- **Variable names.** `userIds` may not be IDs. `isAuthenticated` may not check anything. Read the body.
- **Comments.** `// validates input` may sit above code that doesn't validate. Comments rot; code doesn't.
- **Function signatures.** A return type of `User` may hide a function that sometimes returns `Partial<User>` cast to `User`.
- **Plan summaries.** "✅ Added validation" doesn't mean validation works — read the validation code.
- **Stated confidence.** "I tested this" is a claim, not evidence. Run the test yourself if it matters.

Default stance: "show me." When something looks fine, that's exactly the moment to look harder.

## The review loop

### 1. Establish what changed and what was planned

Get both inputs before reading code:

- **The diff — current changes are the default.** Start with `git status` to see what's modified, then `git diff` (working tree) and `git diff --staged` for uncommitted work. If the user is on a feature branch and the diff against main makes more sense, use `git diff $(git merge-base HEAD main)...HEAD`. For a PR (when `$ARGUMENTS` references one), use `gh pr diff <num>` plus `gh pr view <num>` for the description. If the user pasted code inline in the conversation, use that.
- **The plan, if any.** This is the key signal that the implementer was AI-driven. Scan recent conversation for:
  - An **`ExitPlanMode` result** (the most reliable signal — Claude Code's plan mode produces a structured plan before implementation).
  - A numbered list or bullet plan Claude wrote before touching code ("Here's what I'll do: 1) …, 2) …").
  - A plan the user pasted ("here's what I asked for").
  - The PR description, when it lays out planned steps.

  If no plan exists, skip the plan-comparison phase and do a general critical review of the diff.

Open your work with two or three lines stating the scope: which files, roughly how many lines, and whether a plan exists. This bounds the review and orients the user.

### 2. If a plan exists, enumerate it as concrete claims

Convert the plan into a flat checklist. Each item should be a concrete, verifiable claim — "Adds `getUserById` to `lib/users.ts`", not "improves user lookup". Vague items get expanded by inferring what the code would have to look like to satisfy them.

For each item, judge one of:

- **✅ Done** — the change is in the diff and looks correct (you'll verify "looks correct" in the next step).
- **⚠️ Deviated** — done differently than planned. Quote what the plan said vs. what landed. Then judge: was this a justified pivot (the plan was wrong, the code is better) or accidental drift (the implementer forgot the plan)?
- **❌ Missing** — planned but absent from the diff. This is the single most common failure mode of plan-driven implementation. Don't assume "they probably did it elsewhere" — grep to confirm.
- **➕ Scope creep** — in the diff but not in the plan. Often harmless, sometimes signals the model lost focus or pulled in unrelated changes that should be a separate PR.

You don't need a fancy table — just be specific. "Step 3 (add unit test for X) — not found, no new test files in the diff" is far more useful than "tests partially done".

### 3. Read the diff with skeptical eyes

Go file by file, focusing on the most behavior-changing files first. You're looking for three classes of finding — keep them mentally separated, because they get treated differently in the output:

- **Mistakes** — bugs, security issues, broken contracts. These block.
- **Gaps** — work that's missing (a planned step skipped, an obvious case unhandled, a test absent for non-trivial logic). Often blocking.
- **Improvements** — code that works but could be clearer, simpler, more robust, or better aligned with project conventions. Not blocking, but worth raising.

For each substantive change, ask:

**Logic & correctness**

- What does this assume about its inputs? Is the assumption checked, or just hoped for?
- What happens on the unhappy path — `null`, empty array, oversized input, malformed string, concurrent caller?
- Walk boundary conditions: what happens with `n = 0`? `n = 1`? `n = max`?
- Does the code do what its name says, and do callers expect what it actually returns?

**Plumbing**

- Are new imports actually used? Are exports re-exported where downstream files expect them?
- Does the typecheck pass on changed files? Run it.
- Are tests added or updated? If the change is non-trivial and lacks tests, that's a finding, not an oversight.

**Project-specific gotchas**

- Read `CLAUDE.md` and any `*.md` files in the changed directories. Projects often have load-bearing rules — RLS, auth, framework versions, idiosyncratic patterns — that look fine to a generic reviewer but break the system. The rule "use `withOrgContext`" matters far more than any generic best practice if it's in `CLAUDE.md`.

**Security**

- User input touching SQL, shell, file paths, `eval`, or rendered HTML? Check the boundary.
- Auth or authorization checks present where required? Don't assume "the framework handles it" — verify the specific call.
- Secrets, tokens, or PII in logs, responses, or error messages?

You're not running a checklist robotically. You're asking "what's the most likely way this is wrong?" for each change and looking there first.

### 4. Verify suspicions before voicing them

This is the line between a useful review and a noisy one. When you spot something that _looks_ wrong, do not write it up immediately. Verify first.

- **Grep first.** "I think this function is unused" → `grep -r 'functionName'` to confirm. "I think this null case is handled elsewhere" → find the elsewhere or accept it isn't.
- **Run targeted commands.** Typecheck the changed files. Run the relevant test file if one exists. Run the linter if the project has one. Read the surrounding code two functions up and two functions down.
- **Trace the data.** If a value is "probably null here", follow it back to where it originates and see what the producer guarantees.

A finding you couldn't verify is a question, not a finding. Phrase it as "I'm not sure whether X — worth confirming because Y" rather than asserting "X is broken." The user can tell the difference, and asserting unverified claims is how a review loses credibility.

### 5. Write the output

Use this exact structure. The user is going to skim — make the first 100 words count.

```
## Summary
[2-3 sentences. What changed at a glance, your overall take, and the 1-2 things that most need attention. No suspense, no preamble.]

## Issues
[Mistakes and gaps — things to fix before merging. Ordered by severity. Three to seven items is the sweet spot. If you have more, you're padding; if fewer, that's fine.]

### [Severity] [Short, specific title]
**Where:** path/to/file.ts:42
**Issue:** What's wrong, in one or two sentences.
**Why it matters:** The concrete consequence — silent data loss, security exposure, regression in flow X, etc.
**Fix:** A specific suggestion, or the question to investigate if you couldn't verify.

## Improvements
[Optional. Non-blocking suggestions — things that work but could be better: clearer naming, simpler structure, better error messages, edge cases worth covering, places to align with existing project patterns. Keep these separate from Issues so the user can tell at a glance what's blocking vs. what's nice-to-have. Skip the section entirely if there's nothing meaningful to add — don't pad.]

- **[file:line]** — [the suggestion, in one or two sentences, with the concrete benefit].

## Plan check
[Include this section only if a plan from plan mode (or a written-out plan in the conversation) existed. Walk every plan item.]

- ✅ [item] — verified at file:line.
- ⚠️ [item] — deviation: [what the plan said vs. what landed] — [your judgment: justified pivot or accidental drift?].
- ❌ [item] — not found in diff. This is the most common AI failure mode — confirm via grep before asserting.
- ➕ [item not in plan] — added but not planned, [reason it's fine, or worth questioning].

## Verified
[List the commands you actually ran and what they showed: typecheck output, test results, key greps. If you ran nothing, say so explicitly — "no commands run, review is read-only" — so the user knows the depth.]
```

**Severity ladder (for the Issues section):**

- **Critical** — data loss, security exposure, broken core flow, will fail in production.
- **High** — likely bug in a main code path, or breaks an explicit project rule from `CLAUDE.md`.
- **Medium** — likely bug in an edge case, smelly code that will bite later, missing test for non-trivial change.
- **Low** — small bug or oversight that's worth fixing but not urgent. Use sparingly. (For non-bug suggestions, use the Improvements section instead.)

Three High-severity findings beat ten Lows. If you find yourself padding with Lows, stop — empty space at the bottom of a review is a feature, not a bug.

## Anti-patterns to avoid

- **Vague findings.** "Consider better error handling" isn't a finding. "`route.ts:47` catches `Error` and returns 200 — failures here are silent successes" is. Always: file, line, concrete consequence.
- **Speculation as fact.** If you didn't verify, mark it as a question. The cost of one wrong assertion is your credibility on the next ten correct ones.
- **Style nitpicks at the top.** A formatter exists; a linter exists. Logic and security come first. If you must mention style, group it under a single "Style" Low item.
- **Ignoring the plan.** If a plan was provided and you didn't compare against it, you missed half the job. The gap analysis is often where the most impactful findings come from.
- **Missing the obvious.** Before deep analysis, run the cheapest checks: typecheck passes, tests pass, no debug `console.log`, no commented-out blocks, no `TODO: fix later` left in. These are embarrassing to miss in a "deep review".
- **Surrendering to size.** A 2000-line diff is still reviewable — focus on the most behavior-changing files and say so explicitly: "I focused on X and Y; A and B looked mostly mechanical." This is honest and useful; pretending to have reviewed everything is not.
- **Reviewing in the abstract.** Don't write findings without opening the file. Even if the diff "obviously" has a problem, read the surrounding context — half the time, what looks like a bug is justified by something three lines away.

## Calibration

The right mindset is "I'd be embarrassed if this shipped with a bug I could have caught." Not "I'd be embarrassed if I missed any nit." Optimize for catching what matters, not for finding the maximum number of things.

If after honest review you have nothing critical or high-severity to report, say so. A review that says "I checked X, Y, Z and the implementation looks correct — here's what I verified" is enormously more valuable than one that pads three Low-severity nits to look thorough.

### 6. Offer to fix

After the review output, end your response with a short offer to act on what you found. Phrase it specifically — reference the actual findings, not a generic "want me to fix anything?" Examples:

- If there are Issues: "Want me to fix these? You can say 'fix all', 'fix the Critical and High', or name specific ones (e.g. 'fix the auth check and the params type')."
- If there's a Plan check with gaps/deviations: "Want me to address the missing/deviated plan items? Say 'finish the plan' or name specific items."
- If there are only Improvements (no blocking Issues): "These are non-blocking. Want me to apply any? Say which ones — or skip."
- If the review came back clean: skip the offer entirely. Don't manufacture work.

Wait for the user's answer before touching code. Don't assume "fix all" — even when the issues are clearly correct, the user may want to handle some themselves, batch them with other work, or push back on a finding. The offer is the handoff point; the user decides what happens next.
