# Reporting findings

How to decide what to report, and how to write it so someone acts on it.

## Contents

- The suppression list
- Severity
- Confidence
- Anatomy of a finding
- Terminal output
- Posting to GitHub

## The suppression list

**Report none of these.** They are the difference between a reviewer that gets read and one
that gets ignored.

- **Anything a linter, type checker, compiler, or formatter catches.** Missing imports, type
  errors, formatting, unused variables, style nits. Assume CI ran. Do not run the build to check.
- **Pre-existing issues** in code the diff didn't touch and doesn't interact with. If the diff
  makes an existing problem _newly relevant_ — a new caller hits an existing buggy function —
  that's in scope, but say so.
- **Something that looks like a bug but isn't.** Check whether it's handled by the caller, a
  guard, or middleware before reporting.
- **Pedantic nitpicks a senior engineer wouldn't raise.**
- **Changes that are likely intentional** or follow from the broader change. Read the PR
  description and commit messages before deciding something is wrong.
- **Issues explicitly silenced in the code** — a lint-ignore comment, a documented exception.
- **Suggestions that restate what the code already does** in different words.
- **Generic "consider adding" advice with no concrete failure mode.** "Consider adding rate
  limiting" is an architecture recommendation, not a review finding.
- **Belt-and-suspenders on something already handled.** If input is already parameterized, don't
  ask for a second layer of escaping.
- **Aggregate metrics.** "Coverage is below 80%" is not a finding; a specific untested branch
  that matters is.

Two calibrations that pull in opposite directions and are both correct:

- **Security gets a lower bar.** The cost of missing a real vulnerability is high, so a security
  finding at moderate confidence is still worth reporting.
- **Performance gets a higher bar.** The cost of a miss is low — performance problems are easy
  to measure and fix later — and false positives waste time on premature optimization. And never
  flag theoretical scale in early-stage code; flag what breaks at the _expected near-term_ scale.

## Severity

| Level  | Meaning                                                                                                                    |
| ------ | -------------------------------------------------------------------------------------------------------------------------- |
| **P0** | Critical breakage, exploitable vulnerability, data loss or corruption. Must fix before merge.                              |
| **P1** | High-impact defect likely hit in normal usage, or a broken contract. Should fix.                                           |
| **P2** | Moderate issue with meaningful downside — an edge case, a perf regression, a maintainability trap. Fix if straightforward. |
| **P3** | Low impact, narrow scope, minor improvement. Author's discretion.                                                          |

**A style nit is never P0. A tenant leak is never P3.** If severity and confidence disagree,
report the severity honestly and let confidence carry the uncertainty.

**One category can fail the verdict on its own: cross-tenant data exposure.** A missing tenant
filter, a new table without RLS, or a worker with no tenant context is P0 regardless of how
small the diff is, because the failure mode is a breach rather than a bug.

## Confidence

Score every finding 0.0–1.0 **before** deciding to report it.

| Band       | Meaning                                                                 |
| ---------- | ----------------------------------------------------------------------- |
| below 0.60 | Speculative. **Suppress** — except a P0, which is reportable from 0.50. |
| 0.60–0.69  | Include only when clearly actionable with concrete evidence.            |
| 0.70–0.84  | Real and important. Report with full evidence.                          |
| 0.85–1.00  | Verifiable from the code alone. Report.                                 |

Calibrate by asking what the finding depends on: **high** when it's provable from the diff
alone; **moderate** when the pattern is visible but one link depends on code outside the diff;
**low** when it needs runtime conditions you have no evidence for.

**Score the finding separately from finding it.** Self-assessed confidence runs high. Re-read
the surrounding code with the specific question "what would make this not a bug?" and score
after that pass, not during discovery.

⚠️ **Critical-but-uncertain must not be silently dropped.** That's why P0 has a lower floor.
When suppressing, keep a count and report it — a review that says "3 findings, 6 suppressed
below threshold" is verifiable; one that says "3 findings" could mean the filter never ran.

**When two independent lenses land on the same issue, that agreement is itself evidence.**
Merge them into one finding, raise confidence, and attribute both.

## Anatomy of a finding

Every finding carries five things. Missing any one means it isn't ready to report.

1. **`file:line`** — accurate. _A finding pointing at the wrong line is worse than no finding._
2. **A title under ten words** naming the specific issue, not the category. "Cross-tenant read:
   invoice lookup missing org filter" beats "Authorization issue."
3. **What breaks, not what's wrong.** The failure mode, with concrete input or state. "When a
   user from org B requests this ID, they receive org A's invoice" — not "this query lacks a
   tenant filter."
4. **Code-grounded evidence.** A snippet or a specific line reference. A finding with no
   evidence you can point at is a finding you imagined.
5. **A concrete fix, or nothing.** **A bad suggestion is worse than none.** If the right fix
   requires a design decision, say that instead of guessing.

Then mark **one of three dispositions**, which is all a solo operator needs:

- **Fix now** — local, deterministic, safe to apply.
- **Your call** — a concrete fix exists but it changes behavior, contracts, or permissions.
- **FYI** — informational; no code change proposed.

If a finding says "consider", "might want to", or "could be improved" without a specific
action, rewrite it or drop it.

**Label every one of them.** These are the same three levels Google standardized as `Nit:`,
`Optional:`/`Consider:`, and `FYI:`, and the reason is worth keeping in mind: "without comment
labels, authors may interpret all comments as mandatory, even if some comments are merely intended
to be informational or optional." An unlabeled finding reads as blocking whether you meant it to
or not.

## The house voice

Findings should read like a human PR body, not like a linter:

- **Narrative prose, mechanism first.** Explain how the failure happens, then name the fix.
- **Measured numbers over adjectives.** "146,345 rows across 61 states" beats "a lot."
- **Explicit confidence hedges** where honest — "medium confidence; I couldn't verify the caller."
- **A clear split between a real finding and a minor note.** Never equal weight.
- **A table only when the data is genuinely tabular.**
- **No emoji.**
- **Comment on the code, not the author.** Google's worked pair: bad is _"Why did **you** use
  threads here when there's obviously no benefit to be gained from concurrency?"_; good is _"The
  concurrency model here is adding complexity to the system without any actual performance benefit
  that I can see."_ Identical finding — only the second one stays about the code.
- **An explanation belongs in the code, not in the report.** _"Explanations written only in the
  code review tool are not helpful to future code readers."_ If you had to work to understand
  something, the finding is that the code needs a comment or a clearer shape, not that you would
  like it explained to you. Same rule applies to your own findings: the fix is a code change, not
  a paragraph.
- **State what you checked and found clean.** Since completeness isn't available on a large diff,
  the scope statement is part of the report, not a disclaimer around it.

## The verdict line

⚠️ **Don't frame the verdict around merging.** Code here is often already in production by the
time it's reviewed, so "ready to merge" answers a question nobody asked. Frame it around whether
something is broken:

- **Something is broken** — a concrete live failure, named in the first line.
- **Nothing broken, N notes** — worth reading, nothing urgent.
- **Clean** — checked, nothing above the bar.

## Terminal output

Default format. Lead with the verdict — in a terminal you scroll _up_ to re-read, so the
conclusion goes first.

```
One real finding: cross-tenant read in the invoice handler.

Checked: tenant scoping on all 6 new queries, the migration's lock behaviour, and the
generated TS client against the changed handler. 14 files, ~600 lines. 6 notes suppressed.

P0  internal/orders/handler.go:42                              confidence 0.92
    A user from another org can read this invoice: the lookup takes the path ID
    directly and never scopes by org.
    Fix: take an authz.Scope and pass s.TenantID() into the query. Needs a
    cross-tenant test.                                                [fix now]

P1  internal/orders/service.go:88                              confidence 0.78
    The Stripe charge runs inside InTx. On a 40001 serialization retry the
    callback re-runs and the customer is charged twice.
    Fix: move the charge after commit, enqueued via InsertTx.        [your call]

P2  web/src/features/orders/OrderList.tsx:31                   confidence 0.71
    The create mutation doesn't invalidate ['orders'], so the list shows stale
    data after a successful create. Reads to the user as "it didn't save."
                                                                     [fix now]

Pre-existing (not counted against this change):
    internal/orders/store.go:12  SELECT * widens the response when a column is added
```

Rules for that format:

- **No tables.** A six-column pipe table wraps at terminal width and squeezes the one column
  carrying information.
- **`file:line` on its own, unwrapped** — the terminal makes it clickable.
- **Verdict is framed around breakage, not merging** — see above.
- **Pre-existing goes in its own section** and explicitly does not count toward the verdict.
- **Report the suppressed count.**
- **No time estimates.** Ever.
- **Say when you found nothing.** "Reviewed 14 files, no findings above the confidence bar; 6
  suppressed" is a real result, and reporting clean reviews honestly is what makes the
  non-clean ones credible.

## Posting to GitHub

Only when asked. **Default to a plain issue comment** (`gh pr comment`) carrying the whole
report — that's what works in practice, and inline review comments are
absent from every repo you author.

⚠️ **Never `--approve` or `--request-changes`.**

If inline comments are genuinely wanted, batch them into **one review** rather than a stream of
individual comments — a single notification, and one API request instead of twelve. Note the
batch is atomic: one bad line number discards every finding in it, so pre-validate. See
`mechanics.md`.

Inline comments carry the finding body; the review summary carries the verdict and counts.

**Permalinks must use the full commit SHA** — a branch-relative blob URL renders as a broken
link in a comment. Include at least one line of context either side of the line you're
discussing, centred on it.

**Use a suggestion block whenever the fix is mechanical.** It's the highest-value output format
available, because the author applies it with one click:

````
```suggestion
    invoice, err := s.store.Get(ctx, scope, id)
```
````

The suggestion must align exactly to the commented line range, so comment on precisely the lines
being replaced.

See `mechanics.md` for the exact API shapes, positioning fields, and failure modes.
