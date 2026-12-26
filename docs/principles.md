# Review Package Template

A review package lets an independent checker judge a product against the original request without seeing your conversation. If the checker has to ask what was asked, the package failed before the audit started.

```markdown
# Review package — <product name> — <date>

## Original request (verbatim)
> <The user's exact words, with the date. No paraphrase, no cleanup.>

## Commitments made when the work was approved
- Achieve: <...>
- Read: <...>
- Do: <...>
- Deliver: <...>
- Check by: <...>

## Product submitted
- File(s): <name, size, hash>
- Version: <which version this is; what it replaces>
- Coverage: full text / condensed edition

## What changed
| Location | Before | After |
|---|---|---|
| <where the reader can find it> | <old> | <new> |

## Self-check
<Score with evidence per point, including points that do not apply
and points that failed. A self-check with no failures and no
non-applicable points is not credible.>

## Known limits
<What was not checked, what could not be verified, what is still open
and what each open item needs.>
```

## Rules that make the template work

- **Verbatim means verbatim.** The request is quoted, not summarized. Summaries drift toward what was delivered.
- **Commitments are the audit standard.** The checker judges against this list, so the list must be the one made before the work, not reconstructed after it.
- **Identify the exact version.** Name, size and hash. A product edited after submission is a new submission; auditing a moving target produces verdicts about nothing.
- **Declare every change, including side effects.** Files touched outside the stated scope are listed even when the change is an improvement. Undeclared changes found by the checker cost more trust than declared mistakes.
- **Self-check honestly.** Points that do not apply are marked as such, with the denominator stated. The score is a claim the checker verifies, not evidence the checker inherits.
- **Limits are part of the package**, not an admission extracted later. What was not checked is stated before the checker finds it.
