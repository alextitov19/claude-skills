# Prose that doesn't read as generated

Rules with their evidence, graded. ⚠️ **Where something is taste rather than measurement, it says
so** — this area is full of confident folklore.

## Contents

- Structure matters more than vocabulary
- The single highest-value rule
- The register problem, and its real fix
- The em-dash
- Vocabulary, with provenance
- What each document type must contain
- Rhythm
- The lint pass
- Over-correction
- Don't use a detector

## Structure matters more than vocabulary

The best study here is Reinhart et al. (PNAS 2025), and **it isn't about vocabulary at all.** They
compared LLM continuations against the real human text they were continuing, across 66,320 matched
chunks, scored on Biber's 66-feature tagset.

| Feature                         | Rate vs human         | Effect size  |
| ------------------------------- | --------------------- | ------------ |
| **Present participial clauses** | **5.3×**              | **d = 1.38** |
| Nominalizations                 | 2.1×                  | d = 1.23     |
| "That" clauses as subject       | 2.6×                  | d = 0.77     |
| Phrasal coordination            | 1.9×                  | d = 0.81     |
| Agentless passive               | ~0.5× — **under**used | —            |

The signature is **"informationally dense, noun-heavy."** Not fancy words — verbs turned into nouns,
with participial tails hung off sentences.

⚠️ **And it does not go away with a better model. Instruction tuning makes output _less_ human, not
more.** Base Llama models use these features at close to human rates; the instruct variants and
GPT-4o diverge sharply. It's a product of RLHF, so **it will keep needing to be edited out by hand.**

**This is why vocabulary is the weakest lever despite having the best evidence** — everyone already
knows the word list, and model providers are actively tuning against it. Structure is durable.

## The single highest-value rule

⚠️ **Delete the trailing participial summary clause.**

A comma followed by a present participle in the final clause, asserting significance rather than
adding fact:

> …which reduced deployment time by half, **further enhancing the team's ability to ship
> confidently.**

**Two independent lines of evidence converge on this one construction** — Reinhart's largest measured
effect (5.3×, d = 1.38), and Wikipedia's AI-cleanup editors independently flagging "superficial
analysis via present participles" from reviewing flagged articles at volume.

The closed set to watch: _highlighting, underscoring, emphasizing, ensuring, reflecting,
demonstrating, showcasing, enhancing, contributing to, fostering, cultivating, allowing for,
providing, making it_.

**The fix is almost always deletion.** The clause adds no fact.

**Second-highest: undo nominalizations.** This is Joseph Williams' central move in _Style: Lessons in
Clarity and Grace_ — **put the characters in the subject and the actions in the verbs.** It targets
the second-largest measured effect, and it improves the prose independently of any AI concern.

> The implementation of the migration resulted in an improvement in performance.
> → **We migrated the database and it got faster.**

**Third: restore the copula.** Models systematically replace _is_ and _are_ with **serves as, stands
as, functions as, operates as, represents**, and _has_ with **features, offers, boasts**. Editors
observing 2023 text measured an **over 10% decrease in "is" and "are."**

> The dashboard serves as the primary interface for account managers.
> → **Account managers work in the dashboard.**

Cheap to spot, and the replacement is always shorter and more concrete.

## The register problem, and its real fix

The default register is not merely promotional. It is ⚠️ **promotional in the specific way of someone
who does not know the specifics.**

That's the mechanism, and it explains everything else: **enthusiasm is what you produce when you have
no particular facts.** "This robust solution delivers significant value" is what remains when you
subtract knowledge.

⚠️ **So the fix for register is not tone adjustment. It is fact density.**

> **Every paragraph must contain a checkable particular** — a number, a date, a proper noun, a
> filename, a version, a named constraint.

A sentence containing a real number cannot easily be promotional. **This is the highest-leverage rule
in this file**, and it's more useful than any word ban.

## The em-dash

**No em-dashes.** But the honest reasoning is not what people assume.

The corpus evidence is **real at population level and weak per document.** Across ~70,000 medRxiv
preprints, the share of discussion sections containing an em-dash rose from 4.23% before ChatGPT to
11.58% after (odds ratio 2.96), reaching 20.3% in 2025. Congressional press releases went from ~13%
to 24.8%. **Both papers say the same thing explicitly: a population-level indicator, not a per-paper
detector.**

⚠️ **Even at the 2025 peak, only about one in five documents contained a single em-dash.** So an
em-dash is weak evidence of anything. **The real argument for the ban is reception:** enough readers
now treat it as a tell that the perception cost is real regardless of the base rate. For a
client-facing proposal, perception is the whole game.

⚠️ **And it must be a post-hoc check, not a prompt instruction.** One study found that when models are
told to avoid markdown, headers and bullets are eliminated but **em-dashes persist** — the instruction
is unreliable.

**The three legitimate uses, and what to use instead:**

| Use                                        | Substitute                                                                                        |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| A parenthetical too important for brackets | **A colon** if the second half explains the first, or **a full stop** and a short sentence        |
| Introducing a summary or amplification     | **A colon.** This is what the colon is for: "The problem was simple: nobody owned the migration." |
| An abrupt break mid-sentence               | **A full stop.** The abruptness survives; you spend a capital letter on it                        |

⚠️ **Never substitute a double hyphen** (a 1995 typing convention) **or a comma** — that produces the
floating-parenthetical problem and the excessive-comma problem at once.

⚠️ **Exempt number and date ranges** or you'll flag every "40–60 hours." The en-dash is correct there
and nobody reads it as generated.

## Vocabulary, with provenance

Kobak et al. (Science Advances 2025) used the excess-mortality technique on 15M+ PubMed abstracts:
compare each word's 2024 frequency against a counterfactual extrapolated from prior years. That's
what makes the list defensible — it needs no detector.

**The structural finding is the interesting part.** Before 2023 the excess words were **content**
words tracking real events (omicron, lockdown, convolutional). In 2024 they were almost entirely
**style** words, of which **66% were verbs.**

| Measured        | Ratio    |
| --------------- | -------- |
| **delves**      | r = 28.0 |
| **underscores** | r = 10.9 |
| **showcasing**  | r = 10.2 |

Reinhart separately found **camaraderie, palpable, tapestry, intricate** at **more than 100× the human
rate** — words that "connote some form of complex relation," producing "grandiose, if hollow,
summative sentences."

⚠️ **Several widely-repeated items have no corpus source I could trace: _testament, landscape,
navigate, leverage, robust_.** Ban them if you like — _leverage_ for being consultant-speak, which
predates LLMs by decades — but don't claim evidence for it. And **be careful with _robust_**: in a
technical report it is often the correct word.

**Words with real provenance that are usually missing from these lists** (and therefore hide better):
comprehensive, crucial, potential, findings, insights, notably, additionally, particularly, within,
across, enhancing, utilizing, emphasizing, offering, exhibited, surpassing, excels, solace, amidst.

⚠️ **Score on density, not on single words.** _Crucial_, _comprehensive_, _potential_, _within_,
_across_ are ordinary English that anyone writing a scope document will legitimately reach for. **A
hard ban mangles real prose.** The signal is co-occurrence — one is coincidence, six in a page is a
tell.

**Hard-ban only what has no legitimate use in an agency document:** delve, tapestry, testament (as
"a testament to"), realm, showcase, meticulous, intricate, pivotal, underscore, seamless, holistic,
unlock, elevate, empower, embark, myriad, plethora, harness (figurative).

⚠️ **The list lives in `../assets/marker-words-2026-08.md`, dated, with provenance per entry.** It
will shift within a year; the structural rules above won't. Re-derive it if it's more than a year
old, and treat the structural rules as primary.

## What each document type must contain

These are positive requirements, and they matter more than anything you remove.

⚠️ **A scope section that only says what will be built is incomplete.** Real scope documents lower
expectations somewhere; generated ones never do, because the training signal rewards helpfulness.

> Reporting is limited to the four views listed above. Custom report building is not included.

**Every scope section needs at least one exclusion** — what's out, what the client must supply, what
must be true. This is both an anti-slop rule and correct commercial hygiene.

**Every report needs at least one thing that did not go as expected.** Real investigations have
surprises; generated ones don't.

⚠️ **Every handover guide needs a failure mode per component** — what breaks, what it looks like when
it breaks, what to do. **Generated handover guides describe architecture. Real ones tell you what
breaks.** It's written for someone alone at 2am:

> This is a cron job, not a queue. If it fails, nothing retries it and nothing alerts you. Check
> `/var/log/x` before anything else.

## Rhythm

⚠️ **No published sentence-variance target exists.** I looked. Any number here is a heuristic, and
the skill should say so rather than dressing it as research.

**The checkable thing is a floor on short sentences, not a target for variance.** Variance can be
high in prose alternating between 25 and 40 words, and that still reads as machine-written. What
human prose has that LLM prose lacks is **the occasional sentence under eight words doing structural
work**: _That did not work. We disagree. Here is why._ Those carry no information, which is why RLHF
suppresses them, and they carry the rhythm that makes a document feel written.

**Heuristic, tune it on real documents:** at least 15% of sentences under ten words, and no run of
four or more consecutive sentences within ±20% of the same length.

**Read it aloud before delivering.** It catches the place you run out of breath and the place two
sentences share a melody. No metric catches either.

## The lint pass

**Hard rules — high confidence, low false-positive risk:**

1. **No em-dashes** (ranges exempt).
2. **No trailing participial summary clause.**
3. **No "not just X, but Y"** and variants. It implies the reader held a misconception you invented
   for them.
4. ⚠️ **No vague attribution** — "industry reports," "experts agree," "studies show," "some critics
   argue." Unfalsifiable, and in a client document that's a liability, not a style problem. Name the
   source or delete the claim.
5. **No copula replacements** where a plain verb works.
6. **Flag curly quotes and non-ASCII apostrophes** — not prose evidence, but the giveaway that text
   was pasted from a chat window.
7. **No section ends by restating itself.** Flag a final sentence opening _Overall, In summary,
   Ultimately, In essence, This underscores, This highlights_.
8. **A conclusion must contain a claim not in the body**, or it isn't a conclusion. Delete it.

**Threshold rules — warnings, not gates:** no more than seven items in a list, and no more than two
lists per page without intervening prose · bold lead-ins in at most one list · marker-word density
above three distinct terms per 500 words · one three-item coordinated phrase per 500 words ·
nominalization density above 20% of content words ending in _-tion, -ment, -ance, -ity, -ness_.

**Positive requirements — the ones that actually change how it reads:** a checkable particular in
every paragraph · an exclusion in every scope section · a surprise in every report · a failure mode
per component in every handover.

## Over-correction

⚠️ **The over-correction risk is larger than the risk it guards against.** A document stripped of
every device reads as though it's afraid of itself.

⚠️ **Hedge-stripping is the dangerous one, and it's a commercial risk rather than a style one.** In a
scope agreement hedges are frequently **load-bearing**: "we expect the migration to take two days" is
a very different commitment from "the migration will take two days." **A blanket anti-hedging rule
converts estimates into promises.**

> **Exempt every commitment, estimate, and forward-looking statement from hedge rules.** Attack
> hedging only where it modifies a claim about the present, which is where it's genuinely evasive.
> "This is generally considered a fairly standard approach" deserves the axe. "We estimate 40–60
> hours" does not.

**Short sentences are a floor, never a target.** Some thoughts require a long sentence, because the
length carries the relationship between the parts.

**Tricolons: test whether it's enumerative or decorative.** ⚠️ **If the three items could be a
numbered list without loss, it's enumerative and it's fine** — three deliverables, three phases,
three environments. Forcing variation onto genuinely parallel content produces a false asymmetry that
makes the reader hunt for a distinction that isn't there. Only "faster, cleaner, and more
maintainable" is decorative, and there one adjective would do.

## Don't use a detector

⚠️ **Don't put an AI-text detector in the loop. Not as a gate, not as a check.**

Seven widely-used detectors tested against 91 human-written TOEFL essays produced an **average
false-positive rate of 61.22%**. All seven unanimously misclassified 18 of them, and **97.8% were
flagged by at least one detector.** The same detectors handled US 8th-grade essays fine, so the
failure is specifically about non-native writing.

The mechanism is what makes it damning: detectors key on perplexity, and non-native writers produce
lower-perplexity text. Asking a model to _enrich_ the vocabulary of those essays dropped the
false-positive rate from 61.22% to 11.77%. **The thing being detected is limited vocabulary, not
machine authorship.** A 2026 result argues this is a floor rather than an engineering problem.

Three more practical reasons: **a score isn't actionable** — it says 78% and gives you nothing to
change, where every rule above points at a specific sentence · **optimising against a
perplexity-based detector means deliberately raising perplexity**, which produces weird prose that
scores well · and running client deliverables through one **creates a record you have to explain**,
from a tool with a 61% false-positive rate.

**What to use instead:** the rule-based lint above, and a **second-model critique pass** that answers
targeted questions rather than producing a score — _which paragraph contains no checkable fact? which
sentence could be deleted with no loss? where does this sound like a press release?_ That works
because it's a reading task, and its output is a list of edits.
