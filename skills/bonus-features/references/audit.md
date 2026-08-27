# The audit pass

A structured sweep for candidates. Use it when you want coverage rather than a hunch.

## Contents

- What this skill owns, and what it delegates
- The twelve dimensions
- Running the pass
- Output format

## What this skill owns, and what it delegates

⚠️ **Half the obvious "audit dimensions" belong to skills that already exist.** Running them here
duplicates work and produces findings this skill can't act on, because they fail the
client-visible test.

| Dimension                                            | Owner                                                       |
| ---------------------------------------------------- | ----------------------------------------------------------- |
| UI design quality, visual polish, copy               | **`frontend`** — quality bar and anti-slop rules live there |
| Speed, bundle size, query cost, Core Web Vitals      | **`optimization`**                                          |
| Correctness, structure, SOLID, coupling, duplication | **`pr-review`** and `backend`                               |
| API design, error shapes, auth, tenant isolation     | **`backend`**                                               |
| Accessibility conformance                            | **`frontend`** — though see the note below                  |

**When the audit turns up one of those, hand it over with a pointer rather than writing it up
here.** A finding you can't present to a client as an addition isn't this skill's output.

**On accessibility specifically:** it's a quality bar, not a bonus — nobody is delighted by a focus
ring. But it becomes a genuine client-visible item when the client is public-sector, healthcare,
education, or enterprise-procured, where **a VPAT or a WCAG statement is a sales asset**. That's the
only framing under which it belongs here.

## The twelve dimensions

These are the ones where a finding can honestly be offered as an addition.

**1. First run and onboarding.** What does a brand-new user see? Is there seeded demo data, or an
empty grey screen? Does the first session teach anything? ⚠️ **The client will judge the product on
this more than on any other screen, because it's the one they show people.**

**2. Empty, loading, and error states.** Sweep every list, table, and detail view. Distinguish
**"no results for this filter"** from **"nothing here yet"** — different states, different copy, and
conflating them is the most common single bug in this category. _These are gaps, not bonuses._ Fix
them; don't bill them.

**3. Data out.** Can the client get their data into a spreadsheet or a PDF? Exports are the single
most-requested addition of all, and one of the cheapest. Scheduled reports — a weekly email
of the numbers they care about — are very high perceived value for very little code.

**4. Data in.** Bulk import, bulk edit, bulk delete. ⚠️ **CSV import is the most underestimated item
in the entire catalog** — see `backend.md` before quoting a number.

**5. Search and findability.** Can they find a record by typing part of it? Filters that persist?
Recently viewed? A command palette? Findability is invisible until the data grows, then it's the
only thing they talk about.

**6. Notifications and email.** ⚠️ **Nobody else owns this and every client project has holes in
it.** A default-styled system email is a visible quality tell and it's an hour to fix. Sweep for:

- Missing confirmation emails for critical actions — purchase, cancellation, invite, password change
- Email templates with hardcoded values instead of dynamic fields
- Missing notification triggers for key user events
- Missing unsubscribe or opt-out mechanism _(this is a legal requirement, not a nicety — it's a gap)_
- Missing notification preferences UI
- Error notifications that expose internal details
- **SMS exceeding segment limits — 160 characters on GSM-7.** Specific, still true, and universally
  forgotten; going one character over silently doubles the cost per message.

**7. Admin and support tooling.** When something goes wrong, can anyone fix it without SQL? A
read-only internal view, a way to correct data, a support view of a user's state. This one is
mostly for _your_ benefit — it reduces the support burden that makes the other features expensive
— but a client feels it as responsiveness.

**8. Metadata, SEO, and polish signals.** ⚠️ **Fully orphaned — no other skill touches it, clients
never scope it, and they always notice it.** Individually trivial, collectively the difference
between "finished" and "someone's project."

- Pages missing `<title>`, or with generic or duplicated titles
- Missing or incomplete Open Graph tags (`og:title`, `og:description`, `og:image`)
- Missing structured data (JSON-LD) on key pages
- No `sitemap.xml`, or an incomplete one
- Heading hierarchy violations — skipped levels, multiple `h1`s
- Missing canonical URLs on duplicate content
- Missing meta description on landing pages
- Favicon, a real 404 page, a print stylesheet

⚠️ **OG tags matter more than they look.** The client will paste that link into their own team chat
or a board deck, and the preview card is the first impression — a bare URL with no image reads as
unfinished to people who never open the app.

**9. Safety nets.** Undo instead of a confirm dialog, soft delete with restore, an audit trail of
who changed what. These make an app feel trustworthy and enterprise-grade, and they turn a
support incident into a self-service fix.

**10. Conversion and growth surfaces.** The most bonus-shaped dimension there is — definitionally
"things the client didn't ask for that make them money." Only relevant on a public-facing product;
**skip entirely for an internal tool.**

- Primary CTAs that are unclear, hidden, or weakly worded
- Checkout or signup flows with unnecessary steps
- Missing trust signals — testimonials, security badges, guarantees
- Price presentation with no anchoring or comparison
- Missing or broken referral and sharing mechanisms
- Onboarding flows without progress indicators
- Abandon points with no recovery — exit intent, save draft

⚠️ **Do not propose manufactured urgency or scarcity.** Fake countdowns and "3 people are viewing
this" are dark patterns, they have drawn regulator action in the EU, and proposing one to a client
as a favour puts your name on it.

**11. Payment failure UX**, where the app takes money. `stripe-best-practices` owns the integration
— **this is only what the user sees when it goes wrong**, which nothing else covers:

- Card declines with **specific, actionable** messages, never a generic "payment failed"
- Trust signals at checkout — card logos, secured-by text
- A clear pricing breakdown before confirmation
- Loading, success, and error states on every payment action
- Card numbers masked in UI **and logs**
- **A tested failed-webhook recovery path**, and idempotency keys verified on charge retries — the
  last two are what a junior misses and a client eventually feels

Test cards are still `4242424242424242` (success) and `4000000000000002` (generic decline).

**12. Internationalization**, where the client has any non-English users or ambitions. Hardcoded
strings, date and currency formatting, RTL support. A real orphan, and cheap to scaffold early
versus expensive to retrofit — which makes it a legitimate thing to raise even when it isn't
needed yet.

## Running the pass

**Sweep dimension by dimension, and record findings only — implement nothing during the pass.**
Mixing discovery and implementation means you build the first idea rather than the best one.

⚠️ **Don't fan out one agent per dimension by reflex.** Twelve agents against a small client
codebase produces roughly a hundred findings nobody will read, and it's genuinely expensive on a
24 GB machine. **Pick the four or five dimensions that fit this product** — an internal tool has no
conversion surface, a B2B dashboard has no payment UX — and sweep those yourself. Parallelise only
on a genuinely large app where you already know several dimensions are in play.

**A hundred findings is not a better audit than eight.** The client's attention is the scarce
resource at the far end of this, and a long list reads as a criticism of the work you just
delivered.

Two rules that keep the output usable:

- ⚠️ **Only report what has evidence in the codebase, the scope document, or something the client
  actually said.** Never invent a requirement. An audit that speculates about features the product
  doesn't need is worse than no audit, because it costs the client's attention to read.
- **Verify every file reference.** A finding pointing at the wrong line is a finding nobody trusts.

## Output format

Per finding, five fields — this format is inherited from the donor skill and it works:

```
FILE:     <path:line>
ISSUE:    <one line — what's missing or weak>
CLASS:    gap | bonus
EFFORT:   trivial (<30min) | small (1-2h) | medium (half day) | large (1+ day)
FIX:      <concrete, specific action>
```

Then roll it up into the two piles from `SKILL.md`:

- **Gaps** — a plain list. These get fixed, not proposed. ⚠️ If the gap list is long, that is the
  finding: the work isn't finished, and no bonus should be discussed until it is.
- **Bonuses** — ranked by value-to-effort, each with its **maintenance cost named**, ready to hand
  to the client as a menu.

Report the counts of both. A pass that found 14 gaps and 3 bonuses is telling you something
different from one that found 1 gap and 12 bonuses, and the difference should be visible without
reading the detail.
