# UX copy

Every string in the interface is design material, judged by the same standard as the
layout: it must read as written by a professional, not generated.

**Scope:** text that ships inside the product. Code comments, commit messages, and
technical docs are not UI copy and are not governed by the punctuation rules here.

## Contents

- The hard rules
- Part 1: AI-writing tells — punctuation, vocabulary, syntax, structure, marketing-speak
- What are NOT tells
- Positive markers of human writing
- Part 2: craft — the five rules, then per element
- The action vocabulary
- Numbers, dates, i18n, accessibility
- Auditing copy in a codebase

## The hard rules

1. **No em dashes.** Rewrite with a period, a colon, or parentheses.
2. **Sentence case everywhere.** Buttons, headings, labels, tabs, table headers, menu
   items. No Title Case, no ALL CAPS.
3. **No terminal punctuation** in interface copy. Periods only when a string runs to two
   or more sentences. Question marks are the exception.
4. **One idea per sentence.** If it needs more than one comma to hold together, split it.
5. **No marketing voice inside product UI.** If a line could appear in a homepage hero,
   it does not belong on a settings screen.
6. **Real content only.** Never lorem ipsum, "Feature One", or invented testimonials.

---

# Part 1: AI-writing tells

## Punctuation

- **Em dash (—).** Used where a human would use a comma, parenthesis, or colon, in a
  formulaic way that mimics "punched up" sales writing.
- **Spaced em dash ( — ) is the stronger signal.** Generated em dashes are usually
  surrounded by spaces, against typographic convention; a human who uses them deliberately
  usually closes them up.
- _Honest caveat:_ as a detector the em dash has weakened. A July 2026 Economist study
  found only Claude uses them more than professional writers, and GPT-5.1 was explicitly
  tuned to suppress them. It remains the strongest **folk** signal, so readers still flag
  it. Ban it in UI copy regardless.
- **En dash (–)** for fixed numeric ranges, no spaces: `2006–2013`, `5–10 products`. In
  date and time ranges prefer the word "to".
- **Excessive commas** — usually a downstream symptom of the participial habit below.
- **Semicolons** are almost never correct in UI copy.
- **Colon-split headlines** ("Analytics: reimagined for teams").
- **Curly quotes** alone prove nothing, but corroborate when everything else is straight.
- **Exclamation marks:** at most one per screen, positive only.
- **Ellipsis in placeholders** ("Start typing to search…") is a tell. Don't.

## Vocabulary, and why the 2023 list is the wrong list

The overused set **rotates by model generation**. Screening 2026 output against a 2023
list both misses current output and produces false positives on human writing.

**Current consolidated watch list:** additionally (sentence-initial) · align with ·
boasts (meaning "has") · bolstered · crucial · deep dive · delve · emphasizing · enduring ·
enhance · fostering · garner · highlight (verb) · interplay · intricate · key (adj.) ·
landscape (abstract) · meticulous · pivotal · robust · showcase · tapestry · testament ·
underscore (verb) · valuable · vibrant

**Empirical anchor** (Kobak et al., _Science Advances_ 2025, 15M PubMed abstracts): 2024
showed 319 excess style words, 66% of them **verbs** — a stylistic fingerprint, not a
topical one. Highest ratios: _delves_ 28x, _underscores_ 10.9x, _showcasing_ 10.2x. A
separate PNAS study found ornate words (camaraderie, palpable, tapestry) at 100x human rates.

**Clusters that specifically poison UI copy:**

- _Puffery:_ boasts a · vibrant · rich · profound · enhancing · showcasing · exemplifies ·
  commitment to · nestled · in the heart of · groundbreaking · renowned · diverse array ·
  seamless(ly)
- _Superficial significance_ (words that attach meaning-free importance): highlighting ·
  underscoring · emphasizing · ensuring · reflecting · symbolizing · contributing to ·
  fostering · encompassing · valuable insights · align with · resonate with
- _Chat residue_ — fatal if it reaches a UI: I hope this helps · Certainly! · You're
  absolutely right! · Would you like… · let me know · unfilled `[Placeholder]` brackets

## Syntax — more durable than vocabulary, survives model updates

These are the tells worth screening for, because they don't rotate.

1. **Trailing present-participial clause.** "…, highlighting its importance." "…, ensuring
   a smooth experience." Measured at **5.3x** the human rate, the highest effect size of
   any single tell. Greppable: `, [a-z]+ing ` near a sentence end.
2. **Negative parallelism.** "Not just X, but Y" · "It's not X, it's Y" · "no X, no Y,
   just Z" · "X rather than Y".
3. **Rule of three.** "adjective, adjective, adjective" — used to make thin content look
   comprehensive.
4. **Copula avoidance.** Replacing _is/are_ with serves as, stands as, functions as,
   represents; replacing _has_ with boasts, features, offers.
5. **Nominalization** at 1.5–2x human rate: noun-stacking where a verb would do.
6. **"That" clauses as sentence subjects** (2.6x) and **phrasal coordination** (1.9x).
7. **Under-use of the agentless passive** (~0.5x). This cuts _against_ the folk belief
   that AI writing is passive — instruction tuning produces a dense, noun-heavy register
   instead.
8. **Elegant variation:** never repeating a noun, cycling synonyms for one referent.
9. **Formulaic conclusion:** "Despite these challenges…" plus a vague upbeat close.
10. **Summary restating what was just said:** In summary · Overall.

## Structure and formatting

- **Inline-header vertical list** (`- **Term:** description.` repeated) — the most
  visually recognizable generated artifact.
- Boldfacing every instance of a chosen phrase.
- **Title Case headings** — doubly damning in UI, where sentence case is the standard.
- A heading that repeats the page title before any content.
- Thematic breaks between every section; emoji as bullets or heading prefixes.
- Markdown leaking into a non-Markdown surface (`**bold**` in a plain-text field).
- **Uniform sentence and paragraph length.** Every paragraph three sentences, every
  sentence eighteen words.
- Over-explaining and hedging everything.

## Marketing-speak to ban outright

"Experience the seamless…" · "Unlock your potential" · "Elevate your workflow" · "Take
your X to the next level" · "Supercharge" · "Effortlessly" · "Say goodbye to X" · "In
today's fast-paced world" · "Empower your team" · "Harness the power of" · "Revolutionize" ·
"Game-changing" · "Robust and scalable" · "Streamline your" · "Your one-stop shop" ·
"We're excited to announce" · "It's that simple" · "Oops! Something went wrong" ·
"Woohoo!" / "You're all set!" as a default success tone.

Replacements, from GOV.UK's jargon list: agenda→plan · collaborate→work with ·
deliver→make or provide · empower→allow · facilitate→name the action · impact→affect ·
leverage→use · liaise→work with · streamline→simplify · utilise→use · going forward→from
now on · hub/portal/one-stop shop→website or service.

## What are NOT tells

Do not flag these. Over-correcting here rejects good human writing and produces stilted
copy.

- **Perfect grammar.** Many writers are professionals.
- **Formal or academic register.** The correlation is with specific words, not formality.
- **"Bland" prose.** Generated output actually skews positive and verbose.
- **Transition words in isolation.** Only a handful are genuinely overused.
- **Mixed casual/formal register.** Signals a technical writer as often as a model.
- **Curly quotes alone** — Word and macOS produce them by default.
- **Markdown alone** — developers write Markdown all day.

## Positive markers of human writing

The cheapest way to de-generate a draft is to add these rather than only removing tells.

- Simple _is/has_ constructions: "there is a", "it has a".
- Short plain verbs over stiff synonyms: wrote not authored, used not utilized, tried not
  attempted, moved not relocated.
- Definite, unhedged statements: "is the only", "was the first".
- Ordinary hedges and intensifiers: very, perhaps, tends to.
- Genuinely variable sentence length, including one- and two-word sentences.

---

# Part 2: Craft

## The five rules that carry most of the weight

1. **Sentence case everywhere.** Title case "requires everyone to understand complex
   grammatical rules" and relies on a subjective view of what's important. All caps is
   measurably slower to read, since letters lose ascenders and descenders.
2. **No terminal punctuation** in interface copy; periods only from two sentences up.
3. **Start with a verb.** Copy should read as actionable instruction.
4. **Cut permissive framing.** "Add apps", not "You can add apps". Avoid "there is/are".
5. **Second person, active voice, simple present.** Contractions are good: don't, you'll,
   it's. Target a grade-7 reading level.

## Buttons and CTAs

**Formula: {verb} + {noun}. Drop articles. One to three words, two is the target.**

| Do                     | Don't           |
| ---------------------- | --------------- |
| Activate Apple Pay     | Try Apple Pay   |
| Explore free themes    | Free themes     |
| View shipping settings | Settings        |
| Add menu item          | Add a menu item |
| Buy new domain         | Buy New Domain  |
| Create order           | New order       |

Exception: bare common actions (Save, Done, Close, Cancel) when surrounding context
already supplies the noun. Never mislabel — the user must be able to anticipate exactly
what happens.

## The action vocabulary

Same action, same verb, everywhere in the flow. This is the table that prevents drift.

| Pair                        | Distinction                                                                                                                                                                                                             |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Add / Create / New / Insert | **Add** puts an existing object into a new context. **Create** makes a new object from scratch. **New** initiates creation (opens the form); **Create** commits it. **Insert** places at a position in an ordered view. |
| Remove / Delete / Clear     | **Remove** takes out of context, object survives. **Delete** destroys permanently. **Clear** empties fields and restores defaults.                                                                                      |
| Save / Apply / Done         | **Save** commits. **Apply** saves without closing. **Done** finishes and returns — also correct for deferred saves staged in a modal, and for date pickers.                                                             |
| Cancel / Close              | **Cancel** backs out and discards. **Close** dismisses a view-only surface. Never put Close alongside OK/Cancel.                                                                                                        |
| Select / Choose             | **Select** picks from a defined obvious list. **Choose** is subjective or open-ended (a theme, a plan).                                                                                                                 |
| Back / Next / Finish        | Wizard steps. "Back", never "Previous".                                                                                                                                                                                 |
| Log in / Log out            | Not Sign in — it must stay visually distinct from Sign up beside it.                                                                                                                                                    |
| Move to trash               | Use instead of Delete when recovery is possible.                                                                                                                                                                        |
| OK                          | Only when no specific label exists. Two letters, both capital. Better: use Close — "OK" is an exclamation, not an action.                                                                                               |
| Learn more                  | Contextual expansion only. Pair with meaningful text: "Learn more about regions".                                                                                                                                       |

## Headings and titles

One sentence, sentence case, no terminal punctuation.

**Articles depend on register.** Conversational surfaces (empty states, home cards,
marketing) keep the/a/an: "Secure your account with two-step authentication". Microcopy
surfaces (labels, titles, buttons) drop them: "Create collection".

> Do: "Online store dashboard" · "Sell your products in person"
> Don't: "This is your online store dashboard" · "Custom Reports" · "Sell your products in person!"

## Labels, placeholders, helper text

- **The label carries anything required to use the field.** Never the placeholder —
  placeholder text isn't reliably conveyed to assistive tech and vanishes on focus.
- Placeholder and help text carry additional, non-critical instruction only.
- Mark optional fields "Optional"; don't mark required fields with a bare asterisk.
- No ellipsis in placeholders: "Search files", not "Start typing to search for files…".
- Wire help text and inline errors with `aria-describedby` so they're announced.
- Validate when the user finishes a field, never before.

## Error messages

**Anatomy:** heading states the effect on the user · body explains how to fix it ·
optional CTA takes them one step to where the fix happens.

Say what happened and how to fix it, with the user's own specifics. Ban "invalid",
"incorrect", "illegal", "failed". Don't over-apologize, and don't say "we" unless you
actually caused it. Place it next to what needs fixing and **preserve the user's input** —
never make them retype.

| Do                                                                                                                                                       | Don't                                                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "To save this product, make 2 changes: Enter title · Add weight"                                                                                         | "There are 2 errors on this page. Invalid title · Weight must be a number value greater than 0.1 lb"                                                                                                                         |
| **Couldn't deposit payout** — "The bank account we have on file was closed. Update your details, and we'll retry automatically." → _Update bank account_ | **Invalid bank account** — "Your payout was not deposited because your bank account was closed. Go to your bank account details and update them to match a valid checking account. Then save so that we can retry." → _Next_ |
| "The page you're looking for isn't available. Check the web address or try again later."                                                                 | "That page doesn't exist. You must have the wrong address."                                                                                                                                                                  |
| "Something went wrong. Refresh your browser to try again."                                                                                               | "Sorry, something went wrong. Learn more."                                                                                                                                                                                   |
| "You need an ID that looks like this: someone@example.com"                                                                                               | "Invalid ID"                                                                                                                                                                                                                 |

## Toasts and success confirmations

**Hard limit: three words. Pattern: noun + verb.**

> Do: "Product updated" · "Collection added" · "Connection timed out"
> Don't: "Your product has been successfully updated" · "Discount: Saved successfully" · "We were unable to save the customer"

Action is one verb — Undo, Retry, View — never OK, Got it, Dismiss. Include an action only
if the same action exists elsewhere on the page. Persist at least 10s when it has an
action. Toasts use `aria-live="assertive"` and interrupt screen readers, so **never put
critical information in one**; use a banner for anything persistent.

## Banners

One theme, one required action, at most one primary action. Body is one to two sentences
and doesn't repeat the heading. Dismissible unless critical. Never for upsell.

## Destructive-action dialogs

**Title** is a {verb}+{noun} question, no articles. **Body** is one line and never opens
with "Are you sure?". **Buttons** are single words, since the title supplies the noun.

| Do                                                                              | Don't                                                                            |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| "Delete 2 collections?" / "This can't be undone."                               | "Are you sure you want to delete?"                                               |
| "Discard unsaved changes?" / "This will delete all edits since you last saved." | "If you discard changes, you'll delete any edits you made since you last saved." |
| "Leave page with unsaved changes?"                                              | "This page has unsaved changes are you sure you want to leave?"                  |

Fixed button pairs: deleting → **Delete** / Cancel. Discarding → **Discard** / Keep
editing. Leaving → **Leave page** / Stay. Cancel always sits to the left of Save.

## Empty states

Title is action-oriented ("Create orders and send invoices", not "Orders and invoices").
Subtitle is conversational and keeps articles. Exactly one primary CTA in {verb}+{noun}
form. Encouraging, never guilt-inducing. Explain the steps to activate the feature.

## Tooltips

Required for icon-only buttons and for buttons with a keyboard shortcut. Never for errors,
critical information, or account state. No links or buttons inside. If a design needs many
tooltips, the design and the language are the problem.

## Links

Never "click here", "here", "read more", or "Learn more." with a period. **Link only the
descriptive words**, not the whole sentence — word order changes in translation will split
the link.

> Do: "Avoid chargeback costs with [Shopify Protect]." · "Manage the [channels] you use to sell."
> Don't: "[Learn more about Shopify Protect]." · "[Manage the channels] you use to sell."

Punctuation stays outside the link, except a question mark that belongs to it. Max one
"Learn more" per screen. Front-load the terms the user is scanning for.

## Numbers, dates, units

Prefer `Intl.DateTimeFormat` and `Intl.NumberFormat`. These are the manual-English fallback:

- Dates: "December 11, 2024" or "Dec 11, 2024". Never "12/11/24". No ordinals.
- Times: 12-hour with a space, "12:35 pm". Ranges "3:00 pm–4:00 pm", am/pm on both. Join
  date and time with "at", not a comma.
- Ranges: en dash, no spaces. Prefer "to" for dates and times.
- Open-ended up: "$50.00 and up", "100 or more". Never "$50.00+" or ">100".
- Open-ended down: be specific — "$0.00–$49.99", not "$50.00 or less".
- Numerals from 2 up; commas above 999; leading zero on decimals.

## Internationalization-safe phrasing

- **Never concatenate a sentence from multiple strings** — translators can't reorder them.
- Never build a sentence out of UI components (a dropdown mid-sentence).
- **Plan for 50% text expansion**, and up to **300%** on short labels and buttons, since
  English omits articles other languages require. Don't rely on responsive stacking to
  absorb it; that reorders your hierarchy.
- Pluralization through ICU plural rules, never `n + " item" + (n===1?"":"s")`.
- **No directional language** — "above", "below", "on the right". Breaks with screen
  readers, RTL locales, and reflow, and usually means the copy sits too far from its control.

## Accessibility of copy

- Icon buttons describe the **action**, not the picture: "search", not "magnifying glass".
- When space forces vague link text, **extend** rather than replace it: visible "Learn
  more", `aria-label="Learn more about Fraud Protect"`. The accessible name must contain
  the visible text (WCAG 2.5.3 Label in Name).
- Every `<img>` needs `alt`; decorative images get `alt=""`.
- Alt text: brief, plain, no "image of", drop articles, active voice. Screen reader
  listening is roughly 3x slower than visual reading.
- Set `lang` on the document and on any foreign-language span.

## When personality is appropriate

Conversational tone belongs in discover, try, and buy moments. **Error messages are the
least conversational surface** — an economy of words is the goal. It is always more
important to be clear than entertaining; if you're unsure about humor, keep a straight face.

Skip "please" and "thank you" except when you are genuinely inconveniencing the user.
"Indexing might take a few minutes. Please wait." is fine. "Please create an account to
get full access" is not.

Two tests worth keeping:

- **Read it out loud.** Does it sound like something a person would say?
- **Jenga.** What's the most you can take away before it falls apart? And: could this word
  be an icon? Could this header, subcopy, and button just be a button?

## Auditing copy in a codebase

```bash
# Em dashes in shipped strings (spaced ones are the stronger tell)
rg -n '—' --glob '!*.md' --glob '!*.mdx' src/

# The highest-effect-size syntax tell: trailing participial clause
rg -n ', [a-z]+ing [^.!?]*[.!?]' src/

# Negative parallelism
rg -ni "not just .*,? but|it'?s not .*,? it'?s" src/

# Rotating vocabulary (current generation)
rg -ni 'seamless|elevate|unlock|robust|leverage|streamline|empower|effortless|supercharge|showcase|underscore|delve|vibrant|boasts|crucial|pivotal|tapestry|testament' src/

# Weak or generic control labels
rg -n '>(Submit|Click here|Learn more|Got it|OK|Yes|No)<' src/

# Title Case headings and stray terminal punctuation on buttons
rg -n '>[A-Z][a-z]+ [A-Z][a-z]+<' src/

# Placeholder content that escaped
rg -ni 'lorem ipsum|placeholder text|feature one|your text here|TODO copy' src/

# Chat residue — fatal if it reaches the UI
rg -ni "I hope this helps|Certainly!|as an AI|let me know if|\[Placeholder\]" src/
```

Then read the screen. Anything that sounds like it is selling the product to someone who
already bought it gets cut.
