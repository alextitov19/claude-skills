# Marker words — dated list

**Compiled 2026-08-27.** ⚠️ **This list ages fast.** Model providers actively tune against published
lists, so treat anything here as a lagging indicator and re-derive it if it's more than a year old.
**The structural rules in `../references/prose.md` age far better** — use those as the primary
check and this as a secondary one.

⚠️ **Score on density and co-occurrence, not on single words.** One is coincidence. Six in a page is
a tell. Suggested threshold: more than three distinct entries per 500 words.

## Hard ban — no legitimate use in an agency document

delve · delves · delving · tapestry · testament (as "a testament to") · realm · showcase ·
showcasing · meticulous · meticulously · intricate · pivotal · underscore · underscores · seamless ·
holistic · unlock (figurative) · elevate (figurative) · empower · embark · myriad · plethora ·
harness (figurative) · camaraderie · palpable · solace · amidst · cacophony

## Flag on density — ordinary English, but clustered they're a tell

comprehensive · crucial · potential · findings · insights · notably · additionally · particularly ·
within · across · enhancing · utilizing · emphasizing · offering · exhibited · surpassing · excels ·
vibrant · landscape · navigate · leverage · robust

⚠️ **`robust` is often the correct word in a technical report.** So is `findings` in a report and
`potential` in a proposal. These are warnings, never blocks.

## Provenance

| Source                                                                                                   | What it measured                                                                                                                                                                | Entries it supports                                                                                                                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Kobak et al., _Science Advances_ 11(27), 2025** ([arXiv:2406.07016](https://arxiv.org/abs/2406.07016)) | Excess vocabulary across 15M+ PubMed abstracts, using the excess-mortality technique — each word's 2024 frequency against a counterfactual from prior years. Needs no detector. | **delves (r = 28.0)**, **underscores (r = 10.9)**, **showcasing (r = 10.2)**, potential, findings, crucial, comprehensive, insights, notably, additionally, particularly, within, across, enhancing, utilizing, emphasizing, offering, exhibited, surpassing, excels, intricate, pivotal |
| **Reinhart et al., _PNAS_ 122, 2025** ([arXiv:2410.16107](https://arxiv.org/abs/2410.16107))             | 66,320 matched human/LLM chunks on Biber's 66-feature tagset.                                                                                                                   | **camaraderie, palpable, tapestry, intricate — all at >100× the human rate.** Also solace, amidst, cacophony, vibrant                                                                                                                                                                    |
| **Gray, 2024** (cited in Kobak)                                                                          | ~2× increase in 2023                                                                                                                                                            | intricate, meticulously                                                                                                                                                                                                                                                                  |
| **Liang et al., 2024b** (cited in Kobak)                                                                 | Top LLM-preferred words from a corpus of generated text                                                                                                                         | pivotal, intricate, showcasing, realm                                                                                                                                                                                                                                                    |
| ⚠️ **No corpus source found**                                                                            | Widely repeated, untraceable to a measurement                                                                                                                                   | **testament, landscape, navigate, leverage, robust.** Ban them if you like — `leverage` for being consultant-speak, which predates LLMs by decades — **but don't claim evidence for it**                                                                                                 |

## The structural finding that matters more than any of this

Kobak's most useful result isn't the word list. It's that **before 2023, excess words were almost
entirely _content_ words tracking real events** — omicron, lockdown, convolutional. **In 2024 they
were almost entirely _style_ words, of which 66% were verbs.**

That's the shape of the problem: not unusual nouns, but a drift toward verbs that assert significance
without adding fact.

## Not on the list, deliberately

**Emoji.** Banned outright elsewhere in the skill, not tracked here.

**"Utilize."** It's on the density list because Kobak measured it, but it was bad writing long before
LLMs existed. Use "use."
