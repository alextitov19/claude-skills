# Whether to do it at all

The catalogs say what could be added. This says whether it should be, who pays, and what to refuse.

## Contents

- Scope seep
- The maintenance tax, honestly
- The vetoes
- The positive test
- Green list and red list
- Contract shape
- How to present it
- The upsell path
- What to refuse outright
- Liability

## Scope seep

There's a useful distinction from the consulting literature, and it isn't the one you'd expect:

- **Scope creep** is client-initiated — demands outside the objectives that you fulfil "out of fear
  or stupidity."
- ⚠️ **Scope _seep_ is consultant-initiated** — "forever throwing in everything but the kitchen sink
  to please clients without the client requesting any kind of extra appliance." It's diagnosed as
  the more damaging of the two, and the stated cause is the practitioner **not believing in their
  own value**: it happens "where we don't feel we are sufficiently valuable."

**Scope seep is the exact failure mode this skill could produce.** Worth naming, because the point of
having the term is recognising the pattern in yourself. (The source sells value-based-pricing
training, so treat the maximalist "never give anything away" position as a counterweight rather than
a rule.)

Note that project-management literature has **no category for "generous addition"** — it lists
"teams adding extras to impress clients" as a _cause of harm_. That's worth knowing before assuming
the practice is obviously good.

## The maintenance tax, honestly

⚠️ **Do not quote the "maintenance is 60–80% of lifetime cost" figure. It does not survive citation
chasing.** It traces to 1978–1981 surveys that measured how _data-processing departments allocated
staff_ between maintaining existing systems and building new ones — a snapshot of a department's
workload mix, not the lifetime economics of one product. A department maintaining thirty old systems
and building two new ones reports ~90% maintenance regardless of any individual system's cost.

A reanalysis of IBM lifetime cost data found a **maintenance-to-development ratio of ≈0.81 — less
than one** — explaining the folklore as survivorship bias: most applications die young.

**Use your own number instead**, in the currency that actually binds:

> 20 projects × 3 bonus features each = 60 features. At **one support contact per feature per year**,
> that's ~1.2 interruptions a week, each landing inside whatever _other_ project you were in. Plus 60
> things that break on the next dependency upgrade, and 60 things you must recall the existence of
> when a client asks in eight months.

**Ask for an expected-support-contacts-per-month number per suggestion. Above ~0.2/month, it's
chargeable scope, not a gift.**

**Price all four costs**, per Fowler's decomposition: **build** · **delay** (the revenue work you
didn't do instead) · **carry** ("complexity makes it harder to modify and debug that software, thus
increasing the cost of other features") · **repair** (when it turns out wrong for what you later
learn).

⚠️ **One important boundary:** YAGNI "does not apply to effort to make the software easier to
modify." Tests, refactoring, and deployability are **not** in this category — which means "I added
error reporting as a bonus" is a much safer class than "I added a dashboard."

On interruption cost: the research finds interrupted work is completed **faster**, not slower —
people compensate by working faster, but at the price of significantly higher stress, frustration,
and effort. (⚠️ The widely-quoted "23 minutes to resume a task" figure is from a different paper and
is unverified — don't cite it.)

## The vetoes

**Any one of these and the answer is no, regardless of how good the idea is.**

1. **New durable surface** — table, column, endpoint, permission, dependency, cron job, outbound
   message. → chargeable scope, or nothing.
2. **Privileged or irreversible capability** — delete, bulk anything, export, impersonation, money,
   auth. See the refuse list.
3. ⚠️ **The agreed scope isn't finished or accepted.** A bonus delivered while contracted work is
   outstanding reads as distraction, and hands the client a reason to question where the hours went.
4. **The client can't operate it without you** — needs a key, a config, a dashboard only you can see.
5. **It changes something already signed off or demoed.** You're re-opening a closed decision for
   free.
6. **You can't remove it in one commit.** If it entangles, it's scope.

## The positive test

Needs **all** of:

- **Under an hour, and under ~2% of project value** — whichever is smaller. One per delivery.
- **Visible in the demo path the client already walks.**
- **Fails closed.** If it breaks, the app degrades to exactly today's behaviour. No new failure mode.
- ⚠️ **It's a reputation-floor item.** The honest strongest case for free work: **the thing looks
  unfinished without it and _you_ wear that, not the client.** Missing empty states, an unhandled
  error, a default browser-tab title. You're not being generous — you're protecting your own work
  product. **Be most permissive about this category.**
- **You'd defend it to a peer as "obviously should have been there."**

## Green list and red list

**Typically passes:** empty / loading / error states · copy and microcopy · sensible defaults ·
confirm dialogs on _existing_ destructive actions · a keyboard shortcut on an _existing_ action ·
client-side sort and filter on an existing table · favicon, page titles, OG tags · responsive fixes
on an existing screen · an index that makes an existing slow page fast · error reporting wired to an
existing Sentry · a runbook line.

⚠️ **Looks like a bonus, is actually scope:** dashboards · exports · notifications of any kind · bulk
operations · search · roles and permissions · third-party integrations · audit logs · impersonation ·
offline mode · i18n · file upload · public share links · **anything with a settings screen.**

Every item on the red list adds durable surface, and most add support surface too. **They're still
worth proposing — as priced work.**

## Contract shape

⚠️ **Ask for it, and change the answer materially.**

**Fixed price** — the extra is pure margin loss, on the one contract type where you already absorbed
the estimation risk. Use the **appetite** frame: "Estimates start with a design and end with a
number. Appetites start with a number and end with a design." **A bonus comes _out of_ the appetite,
never on top of it.** If the project is running behind, the bonus budget is zero — **propose
nothing.**

**Hourly** — the worst shape for this. Either you bill it (unrequested billing, the worst option) or
you donate the scarcest resource. The client can see the line items, and an absent line invites "so
how long did that take?" **Keep bonuses small enough to be invisible in the timesheet, or
explicitly zero-rate them. Never silently absorbed and never quietly billed.**

**Retainer** — ⚠️ **the only shape where the extra works for you, and where this skill should be most
permissive by a wide margin.** The client's recurring question is "what am I paying for this month,"
and a small unprompted improvement is the cheapest answer to it. The carry cost is structurally
covered — you're in the codebase monthly anyway.

**Post-handover, no ongoing relationship** — the most dangerous. A bonus shipped into a codebase you
will never open again is a support liability with no revenue attached, and the person confused by it
is a developer you'll never meet. **Reputation-floor items only.**

## How to present it

Two findings that point in opposite directions and resolve into one rule.

**Signal the labour.** People preferred websites with _longer_ waits to instantaneous ones returning
identical results, when the wait displayed the work being done — "perceptions of service provider
effort induce feelings of reciprocity that together mediate the link between operational
transparency and increased valuation." **Silent excellence is invisible excellence.**

⚠️ **But never price it.** Exchanges run on either social-market or money-market norms, and **"the
mere mention of monetary payment was sufficient to switch the perceived relationship"** from one to
the other. In the experiment, a candy bar given as a gift produced high effort; **the same candy bar
described as "a 50¢ candy bar" produced the money-market pattern.**

> **Say what you did and why. Do not say what it would have cost.**
>
> "This would normally be £800, but it's on me" monetises the gift — and a discount is a number the
> client anchors to, expects again, and deducts from your rate.

Two supporting findings worth knowing: **free is perceived as disproportionately valuable** relative
to actual worth, so **one well-presented thing captures most of the available goodwill** — you need
fewer of them. And in the reciprocity research, **liking drove compliance while obligation did
not** — which argues against any framing that makes the client feel indebted.

**Channel and timing:** put it in the handover or demo narrative, **not a changelog bullet** —
unread generosity has cost and no benefit. Mark it as outside scope in words, without a number.
⚠️ **Never in the same message as an invoice**, which collapses the frame.

**One more, from the IKEA effect:** the client values what they had a hand in choosing more than what
arrived finished. "We had room for one of these three, we picked this — want a different one?" costs
nothing and is worth more.

## The upsell path

Three things make it sleazy, each with a fix:

| Sleazy                                                               | Fix                                                                                               |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Attached to the delivery, so it reads as an upsell disguised as care | **Separate them.** Deliver, get acceptance, raise it days later.                                  |
| Phrased as a problem you're uniquely positioned to solve             | Frame as an observation with **their** cost attached, and be explicit that doing nothing is fine. |
| Vague, so they must trust rather than evaluate                       | Concrete, scoped, priced. **Vagueness is what makes people feel sold to.**                        |

The shape that works: **observation** (specific, in their language) → **cost of the status quo, in
their units** → **a named, time-boxed, priced next step** → **explicit permission to decline.**

⚠️ **The bonus and the upsell must never be the same feature.** "Here's a free taste, now buy the
rest" is the pattern that reads as manipulation. The free thing is complete in itself; the paid thing
is a _different_ thing you noticed.

**One observation per project per delivery.** Five reads as a menu; one reads as attention — and five
accepted small jobs across a portfolio of projects is an unmanageable calendar.

## What to refuse outright

⚠️ **These are never bonuses. Scoped, contracted, tested work — or they don't happen.**

**Outbound webhooks / any user-supplied URL.** OWASP is explicit that when a user controls the URL,
allowlists aren't viable: validate the format with a real library, **verify the target is publicly
routable**, resolve the domain and re-check the resulting IPs aren't internal, allowlist HTTP/HTTPS
only, require a shared secret from the receiver, and ⚠️ **disable redirects — they're the standard
bypass.** Plus egress restrictions. That's a day with a test suite. **A "quick webhook" is an SSRF
into the client's private network.**

**User impersonation.** Needs a named role, a persistent banner, hard session expiry, a full audit of
who impersonated whom, blocks on destructive and payment actions, and a documented lawful basis.
Without all of them it's an **unlogged privilege-escalation path an insider can use invisibly** — and
the audit trail is the part everyone skips because it's boring.

**Data export.** ⚠️ GDPR Art. 20(4): the portability right "shall not adversely affect the rights and
freedoms of others." **A hand-rolled "export everything" almost always over-joins and pulls in other
people's personal data** — the commenter, the assignee, the other party to a message. It also creates
an unencrypted copy outside the client's controls and is a favourite account-takeover target.

**Bulk delete.** Without soft-delete, a restore path, typed confirmation, and an audit record, it's
**one misclick from an unrecoverable client incident that you built, for free, unasked.** The one
most likely to end a relationship.

**Also refuse:** payments and money movement · authentication or session handling · file upload ·
public or unauthenticated share links · a "quick" public API endpoint · role and permission changes ·
anything that sends email or SMS to the client's end users.

## Liability

⚠️ **Two points worth stating plainly, and worth confirming with your own counsel** — I could not
source either to a primary authority:

1. **Not charging does not disclaim liability.** Common-law jurisdictions generally hold that someone
   who voluntarily undertakes to render a service owes a duty of reasonable care in performing it,
   paid or not. **"I did it for free" is not a defence if it deletes the client's data.**
2. **Unbilled work may sit outside the contract's protections.** The limitation-of-liability cap, the
   warranty disclaimer, and the acceptance procedure attach to the _contracted deliverables_. Work
   delivered outside the SOW arguably attracts **none of that shelter while carrying all of the
   exposure** — the worst possible combination.

Both arguments land on the same rule the maintenance analysis reached independently: **confine
bonuses to things that cannot break anything.**
