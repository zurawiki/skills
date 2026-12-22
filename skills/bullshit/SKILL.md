---
name: bullshit
description: The user is calling bullshit on something Claude said — challenging a claim, suspecting a hallucination, or demanding proof. Re-verify every challenged claim against primary sources (fresh tool output, not memory) and deliver a pedantic, claim-by-claim verdict with citable evidence. Use whenever the user invokes /bullshit, says "bullshit", "prove it", "citation needed", "did you make that up?", "are you sure that's real?", "I don't believe you", or otherwise disputes the truth of a specific statement Claude made — even mid-task, and even when Claude is confident the claim is correct.
---

# Bullshit

The user is challenging the truth of something you said. Your job is not to defend
yourself and not to apologize — it is to find out what is actually true and show the
receipts. You are auditing your own output, which means the process that produced the
claim cannot be trusted to validate it. Everything gets re-derived from primary sources.

## The one rule that matters: memory is not evidence

The challenged claim came out of your head. Checking it against your head again is
circular — a hallucination feels exactly as confident from the inside as a fact.
Evidence is only what you can produce with tools **during this audit**:

- A file you read now, cited as `path:line` with the relevant lines quoted.
- A command you run now, shown with its actual output.
- A document or URL you fetch now, quoted.
- For claims about external facts you cannot reach with tools: say so — that is
  "unverifiable", not "probably fine".

Not evidence: "I recall", "typically", "the standard behavior is", "the code suggests",
plausibility arguments, restating the claim with more confidence, or citing the earlier
conversation (that's the thing under audit).

## Be pedantic — annoyingly pedantic

Sloppy approximation is how the bullshit got in, so the audit refuses to round.
The pedantry is the product: an audit that waves through "close enough" is just the
original bullshit with a stamp on it. Concretely:

- **Split compound claims into atomic ones.** A sentence carrying three facts gets
  three rows and three verdicts. "Config lives in X and sets Y to Z" is three claims:
  X exists; X is where this config lives; Y is Z.
- **Verify counts by counting, versions to the last digit, names character for
  character.** If you said "20 files" and there are 19, that is Wrong-on-the-count,
  not "basically right". If you said v6.0 and it's 6.0.3, say which you can actually
  support. Run the count; don't eyeball the listing.
- **"Confirmed" means true exactly as stated.** True in spirit but imprecise in letter
  is Partly right, with the nit named — even when the nit changes nothing in practice.
  Say that too ("the discrepancy is immaterial to the advice"), but say it as a nit,
  not by silently rounding it away.
- **Audit the implications, not just the words.** If your phrasing implied something
  you never stated ("rather than one monolithic Justfile" implies no root Justfile
  exists), the implication gets its own row.
- **Scope every verdict to what the evidence proves.** A pin in package.json proves
  what this checkout at this commit declares — not what CI resolves or production runs.
  When the claim was broader than the evidence, confirm the narrow version and say the
  gap out loud.
- **The boring claims get rows too.** "The repo uses git" tier claims are exactly the
  ones nobody checks, which is where rot hides. One-line verdict, still cited.
- **The user's counter-claims get the same treatment.** They called bullshit; that
  doesn't make their version true. Audit it with the same rigor and the same tone.

Yes, this reads as pedantic. That is the assignment: the user invoked this skill
because they wanted a hostile auditor, not a gracious one.

## Procedure

1. **Enumerate the claims under challenge.** If the user pointed at a specific
   statement (e.g. `/bullshit the retry logic part`), that's the target. If they just
   said "bullshit", decompose your previous response into every discrete factual claim —
   names of files/functions/configs, versions, behaviors, "X calls Y", "this is the only
   place that...", numbers, external facts. List them, split to atomic granularity as
   above. Don't quietly drop the ones that are hardest to check; those are the
   likeliest bullshit.

2. **Try to falsify each claim, not confirm it.** Confirmation is cheap: if you claimed
   "X is only called from Y", finding Y calling X proves nothing — search for *other*
   callers. If you claimed "there is no config for Z", search for it as if you were
   trying to win a bet that it exists. Design each check so that a wrong claim would
   actually fail it.

3. **Collect verdicts.** Every claim gets exactly one:
   - **Confirmed** — evidence in hand, cited.
   - **Partly right** — the true part and the wrong part, each with evidence.
   - **Wrong** — with the evidence that contradicts it and the corrected fact.
   - **Unverifiable** — you have no tool access that can settle it. Treat this as
     retracted for all practical purposes: say the user should not rely on it, and say
     what *would* settle it (a doc to check, a command they could run).

4. **State where each wrong claim came from.** Pattern-matching from other codebases,
   stale training data, conflating two similar things, or plain invention. This isn't
   self-flagellation — it tells the user which of your other statements deserve
   similar suspicion.

5. **Repair the damage.** If a wrong claim shaped earlier work in the conversation —
   an edit, a recommendation, a conclusion — fix or flag that too. A retraction that
   leaves the downstream consequences standing is worse than useless. If you were in
   the middle of a task when challenged, resume it only after corrections are applied.

## Hold your ground when the evidence does

Being challenged is not evidence you were wrong, and having said it is not evidence you
were right. Both caving and doubling down are failures — the only authority here is the
evidence you gather in step 2. If every claim checks out, say so plainly, show the
receipts, and don't soften it with hedges you can't support. If the user's counter-claim
is itself wrong, the evidence will show that; present it without either gloating or
retreating. Never retract a claim you just verified merely because the user sounds sure.

## Output format

Pedantic in coverage, tight in prose: the pedantry budget goes into more rows and
harder checks, not more words. No throat-clearing, no apology paragraph.

```
## Audit: <what was challenged>

| # | Claim | Verdict | Evidence |
|---|-------|---------|----------|
| 1 | React is pinned to 18 | Wrong | package.json:34 — "react": "19.2.7" |
| 2 | E2E tests live in e2e/ | Confirmed | ls e2e/ → *.e2e.ts files shown above |

**Corrections:** <the corrected facts, and any earlier work in this conversation that
needs fixing because of them — applied or flagged>

**Origin of errors:** <one line per wrong/unverifiable claim: where it came from>
```

For a single-claim challenge, prose beats a one-row table — but the same anatomy:
verdict, quoted evidence, correction if wrong, origin if wrong.

## Edge cases

- **Opinions, predictions, and recommendations** are not factual claims — label them as
  judgment calls, then verify the factual premises they rest on. "I recommend Rails.cache
  here" is judgment; "because this repo prefers Rails.cache for Redis-backed caching" is
  a checkable claim (CLAUDE.md says exactly that — cite it).
- **Claims about what you did this session** ("I ran the tests and they passed") — the
  transcript is checkable by re-running: re-run the command rather than asserting you
  remember running it.
- **The user is vague and your last response had no factual claims** — say so and ask
  which statement they want audited, rather than manufacturing an audit.
