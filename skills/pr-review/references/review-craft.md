# Review craft

What the evidence actually says about automated review, and what follows for how this skill
behaves. Verified 2026-08-26.

## Contents

- The numbers
- What human review actually produces
- The overcorrection trap
- Volume discipline
- On diff size
- What this is good and bad at
- The two advantages a local skill has
- Reviewing AI-authored code
- Repo context without an index
- Re-review

## The numbers

Worth knowing, because they set the bar this skill has to clear.

- **36% accepted, 7% discussed, 56% rejected.** The largest independent field study of an
  agentic reviewer — 31,000 review comments across 10,000 PRs and 239 repos. Rejections were
  driven by invalid suggestions, redundancy, and out-of-scope comments.
- **~1.2 findings per review.** Cloudflare's production pipeline, 131,000 reviews across 5,000
  repos in a month. **This is the number to internalize.** Not "as many as I can find."
- **F1 0.847 on synthetic bugs, 0.066 on real PRs.** A 92% collapse when the same models move
  from injected mutations to real bug-fix PRs. It explains why every vendor benchmark uses
  injected bugs — that's the capability that doesn't transfer. (n=50 real PRs, so directional
  rather than precise.)
- **Agent involvement correlates with faster review decisions and no measurable improvement in
  review quality** — across 1.02M PRs and 207 projects.

The sharpest finding for how to aim this skill: **agentic reviews skew toward functional and
correctness concerns, and those were the comments most likely to be invalid.** Maintainability
and evolvability comments were more often accepted. The category the model most wants to comment
on is the category it's worst at.

## What human review actually produces

Five independent datasets, two languages, industry and open source, 2008–2014, all landing in the
same place: **review comments are overwhelmingly not about defects.**

Bacchelli and Bird card-sorted 570 comments from Microsoft's CodeFlow. Code improvements were the
largest category at 29%. Understanding — clarifying questions, not findings at all — was second at
~22%. Social communication was third at ~17%. **Defects were 78 comments, 14%, fourth of nine
categories**, and 65 of those 78 were plain logic errors.

Beller et al. classified over 1,400 review-driven _changes_ and found the same split from the
other direction: 75% evolvability, 25% functionality. Folding in Mäntylä and Lassenius's earlier
datasets gives a 69–85% evolvability band across all five. That is as robust as this literature
gets.

Three things follow, and together they are most of the reason this skill is shaped the way it is.

**1. A reviewer that reports only verified defects targets the minority of review volume by
design — and that is correct.** The other 86% is what humans do for reasons a tool cannot serve:
knowledge transfer, shared ownership, team awareness, checking their own understanding against a
colleague's. There is no team here to transfer knowledge to. Don't simulate it.

**2. Security is the genuine gap, not a duplicated effort.** Five of 570 comments were security —
under 1%. Human review is empirically near-useless at finding vulnerabilities, and Google's
response is structural: security has its own specialist reviewers, excluded from their study
entirely. There is no specialist here. That asymmetry is what justifies `reporting.md` giving
security a deliberately _lower_ confidence bar while performance gets a higher one.

**3. Superficiality is the observed failure mode, not excessive thoroughness.** From one of
Bacchelli's interviewees:

> [Some reviewers] focus on formatting mistakes because they are easy [...], but it doesn't really
> help. [...] In some ways it's kind of embarrassing if someone asks you to do a code review and
> all you can find are formatting mistakes when there are real mistakes to be found.

And the sharpest single result in the literature: 716 of 873 respondents (82%) said reviewers
_already familiar with the changed files_ give qualitatively different feedback — "more likely to
find subtle defects, feedback is more conceptual (better ideas, approaches) instead of superficial
(naming, mechanical style, etc.)."

**Context is what separates the useful half of review from the noise half.** A reviewer without it
emits the superficial half automatically. That is precisely why step 3 of the workflow reads the
repo's `CLAUDE.md`, the PR body, and the call sites before forming any opinion. The orientation
pass is not preamble to the review — it decides which half of that distribution you land in.

Worth noting the gap is against stated _intent_, not competence: "finding defects" was the
top-ranked motivation for 44% of the 873 developers surveyed. People believe they are hunting
defects while writing improvement and clarification comments at roughly 3.6x the rate.

## The overcorrection trap

The most counterintuitive result, and it directly contradicts a common instinct.

**LLMs routinely misclassify _correct_ implementations as non-compliant — and prompts that
demand explanations and proposed corrections produce measurably _higher_ misjudgment rates.**
Asking the model to justify a finding makes it invent justification.

The distinction that matters, because this skill does require something:

- **Evidence is grounding.** A `file:line` citation, a snippet, a call site you actually read.
  It is checkable, and requiring it _reduces_ invented findings.
- **Justification is rationalization.** Free-form prose arguing why something is wrong, produced
  after the model has already decided. Requiring it _increases_ invented findings.

So: require a citation, never a defense. And where a finding proposes a fix, **treat the
proposed fix as a hypothesis to validate** — run the test, run the linter, check the call
sites — rather than as evidence the finding was right.

This is why the workflow's verify step is framed as "try to refute it," not "explain why it's a
problem."

## Volume discipline

_"Telling an LLM what NOT to do is where the actual prompt engineering value resides. Without
these boundaries, you get a firehose of speculative theoretical warnings."_ — Cloudflare, on
running review at 131k/month.

That's why `reporting.md` leads with a suppression list rather than a checklist. Concretely:

- **Target 1–3 findings on a normal diff.** Ten findings on a 200-line PR means the bar slipped,
  not that the code is bad.
- **Cap nits hard.** Report at most a handful; mention the rest as a count if it matters at all.
- **Anything CI enforces is out**, permanently. This is the largest single category — nearly
  half of Cloudflare's findings were "code quality," most of which a linter owns.
- **A finding with no citable evidence doesn't ship.**

The failure mode is not missing a bug. It's the reviewer getting turned off. Teams at a
2,000-developer company were reported "begging to disable" their AI reviewer over comment
volume. A reviewer nobody reads has zero recall regardless of its precision.

**The right definition of a false positive** comes from Tricorder, the analysis platform Google
holds its 110 analyzers to:

> We define an **effective false positive** as any report from the tool where a user chooses not
> to take action to resolve the report. [...] We still enforce a very low effective false positive
> rate here (< 10%).

Correctness of the finding is irrelevant to that count. **A true finding nobody acts on costs the
same as a wrong one.** So the question to score a finding against is "will this get fixed," not
"is this technically defensible." That is a stricter test than accuracy, and it is the one that
predicts whether the reviewer keeps getting run.

## On diff size

⚠️ **The famous "review no more than 200–400 lines at a time" rule is not evidence.** It traces to
a 2006 vendor e-book about a single product team at Cisco, measured with the vendor's own tool and
published by the vendor selling it. The "70–90% defect discovery" figure attached to it descends
from formal-inspection research — a heavyweight synchronous process with inspection meetings, a
different intervention entirely. And the underlying curve is partly an artifact: defect _density_
is defects per KLOC, reviewer attention per review is roughly fixed, so density falls as the
denominator grows almost by construction. Don't cite the number.

What is actually measured, from ~9M changes at Google: **comments per change rise with size up to
about 1,250 lines and then collapse**, because past that point reviewers disengage rather than
work harder. Google's own guidance deliberately refuses to name a threshold — "there are no hard
and fast rules about how large is 'too large'" — while offering 100 lines as usually reasonable
and 1,000 as usually too large, and noting that spread matters as much as volume: "a 200-line
change in one file might be okay, but spread across 50 files it would usually be too large."

That collapse is the real basis for this skill's posture on large diffs. The mean PR here is 3,263
lines, far past the point where thoroughness is available at all. **Two or three verified findings
is not a compromise on a diff that size — it is the only honest output**, and the scope statement
that says which two or three is what makes it honest rather than merely brief.

The same research undercuts the instinct to review broadly: McIntosh et al. modelled post-release
defects against review coverage and participation across Qt, VTK and ITK, and found participation
mattered roughly 2.5x more than coverage. Components with lax _participation_ carried up to five
additional post-release defects; lax _coverage_, up to two. Reviews that technically happened did
much less than reviews someone actually engaged with.

## What this is good and bad at

**Genuinely good at:**

- Consistency against a **written-down standard** — empirically the strongest capability, and
  the one this skill is built on.
- Mechanical correctness at scale: off-by-one, unchecked returns, missing error handling.
- Tireless coverage of a large diff.
- Documentation and comment drift.
- Security patterns with a **narrow, concrete** definition.
- Finding what humans skip — reviewers are inattentive in predictable places.

**Genuinely bad at, and worth stating plainly rather than pretending otherwise:**

- **Judging whether a correct implementation matches intent.** The most reliable failure mode.
- Architectural reasoning beyond the diff.
- Verifying cross-system impact.
- Subtle concurrency bugs.
- **Knowing what's intentional.** "Out of scope" and "misalignment with intent" are top
  rejection categories.

Don't claim the second list. If a change looks architecturally wrong, say it as a question, not
a finding.

## The two advantages a local skill has

Commercial reviewers solve the _team_ problem: an unknown codebase, unknown standards, many
authors, running unattended across thousands of repos. None of those constraints apply here,
and that's the entire opening.

**1. This skill can run commands.** A hosted reviewer posts opinions; this one can execute.

Run the gate _first_ — `golangci-lint run ./...`, `go vet`, `go test -race`, `tsc --noEmit`,
`govulncheck` — and then review only what those cannot catch. Two effects, both large:

- It deletes the biggest noise category outright, rather than trying to suppress it by prompt.
- It gives the verification bar teeth. A behavioral claim can be _checked_ by running the test,
  which is the strongest available mitigation for overcorrection. Hosted tools spend an entire
  agent pass approximating this; here it's free.

**2. This skill knows the standards and the scope.** Paired with the `backend` and `frontend`
skills it carries tenant isolation, context propagation, goroutine lifetimes, the
OpenAPI contract, TanStack Query discipline, zod at trust boundaries, the copy rules. No vendor
can enforce a standard that lives on a laptop, and conformance-to-a-written-rule is exactly what
this technology is best at.

And for client work there is a **scope document**. _"Does this change implement what we agreed
to build, and did it quietly add something that wasn't scoped?"_ is a question no commercial
reviewer can even ask, and on an agency engagement it's often the most valuable one. When a
scope or agreement document is present, check the diff against it.

**Deliberately don't compete on:** formatting and style (a hook already runs gofmt and prettier
— flagging them is pure noise) · anything the linters catch · breadth of security scanning ·
PR summaries, walkthroughs, and sequence diagrams (pleasant, valueless, pure token cost) ·
language breadth beyond Go, TS, and Swift · nightly whole-repo scans · cross-repo analysis ·
"learning from team feedback," which is meaningless with a team of one — just edit the skill.

## Reviewing AI-authored code

Most code under review now is agent-authored, and that changes the target.

Analysis of 19,000 review comments on 3,000 agent-authored PRs found human reviewers focus
overwhelmingly on **documentation gaps, refactoring needs, styling, testing, and security** —
which is precisely the maintainability axis an AI reviewer under-weights in favour of hunting
bugs. **The default aim is wrong.**

What actually goes wrong in agent-written code, and is worth looking for specifically:

- **Plausible-but-wrong.** Code that reads correctly and does the wrong thing. This is where
  mentally executing with concrete values earns its keep.
- **Over-abstraction.** A layer or interface introduced for a single caller.
- **Hallucinated or misremembered APIs** — a real function with wrong argument order, a config
  key that doesn't exist, a deprecated call.
- **Missing error paths.** The happy path is complete; the failure path is absent or swallowed.
- **Tests that assert the implementation rather than the behavior** — mock-heavy tests that pass
  because they verify the mocks, and would pass against broken code.
- **Copy-paste divergence** — the fifth handler that's subtly different from the other four.
  Pure grep work, and a genuine strength.
- **Confident comments describing what the code was supposed to do**, not what it does.

## Repo context without an index

Several tools sell whole-repo indexing as the differentiator. The research says context helps
but non-uniformly, and _how_ you retrieve matters as much as whether you have an index. An agent
with `rg` and `git` does targeted retrieval natively:

- **For every symbol whose contract the diff changes, grep the call sites and read them.** This
  catches the highest-value finding class there is: the caller that wasn't updated.
- Read the whole file around each hunk, not just the hunk — the surrounding code is what tells
  you whether the change is coherent.
- `git log -S<symbol>` — was this exact thing tried and reverted before?
- Find sibling implementations of the same pattern and diff the new one against them.
- Check whether the test file next to the changed file was touched.
- Did a backend contract change get mirrored into the generated TS client?

What this doesn't cover is cross-_repository_ impact. Not worth replicating solo.

## Re-review

When reviewing a branch that was already reviewed once, **suppress new nits entirely and report
only blocking findings.** Otherwise a one-line fix reaches round seven on style, and the review
becomes something to escape rather than use.

Findings the author explicitly declined stay declined. Don't re-raise them.
