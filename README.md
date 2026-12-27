# Phase-Stepped Twin Cards and Daylight Comb Board for Catching Medical Translation Errors

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Ethical AI](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=ethical-ai)

---

### Why We Invented This Technology
The people who suffer are patients and parents sent home with medication and return-to-hospital instructions in a language that AI translates badly. About 25 million US residents have limited English proficiency (a background figure my searches did not confirm). Speakers of poorly served languages such as Amharic, Tigrinya and Somali are a smaller, uncounted share of them, and many more people worldwide face the same gap. The cost can be a wrong dose or a missed warning sign: in an older six-hospital pilot study, 49.1% of reported adverse events involving limited-English patients caused physical harm, versus 29.5% for English speakers ([Divi et al., 2007](https://pubmed.ncbi.nlm.nih.gov/17277013/); these are shares of reported events, not of patients). The key recent finding is Kong et al. in BMJ Quality & Safety (February 2026): sentence-level accuracy for ChatGPT-4 reached 97% in Spanish and 95% in Chinese but 89% in Russian, so AI translation is now good enough to be tempting while its remaining errors are uneven and hard to see ([study](https://pubmed.ncbi.nlm.nih.gov/40633961/)). Results are worse for less common languages, with invented words and gibberish reported in Amharic, Tigrinya and Somali ([EthnoMed, February 2026](https://ethnomed.org/resource/are-machine-translations-safe-to-use-for-patient-discharge-instructions/)), and life-threatening errors have been documented in English-Amharic medical dialogue ([Nigatu et al., EMNLP 2025](https://aclanthology.org/2025.emnlp-main.535/)). Good automated scores can also miss problems that clinicians see ([CU Anschutz, AMIA Amplify 2026](https://news.cuanschutz.edu/dbmi/ai-generated-discharge-instructions)). The best options today are professional interpreters, pretranslated leaflets, and Google Translate or ChatGPT. Interpreters work but are underused (39.9% of office-based physicians never used them in a [2016 survey](https://accessmultilingual.com/resources/professional-vs-ad-hoc-interpreters-research)), leaflets do not carry patient-specific doses, and the apps do not reliably show which line is wrong. The problem looks newly approachable, though not yet solved, because fluent drafts are now cheap and researchers have begun mapping where dangerous errors occur, so the missing piece has narrowed to catching the few that matter before the patient leaves.

### The Innovation
## Abstract
A patient and clinician who share no language can test a machine translation by checking whether the patient's understanding moves when the original instruction moves. The true instruction is shuffled among altered "twin" cards in which dose, timing, negation and warning thresholds change in a planned pattern. The patient reads each translated card and sets picture sliders. The clinician, unable to see them, sets matching sliders from the original text. Slit combs behind the sliders pass daylight only where the two agree. Mode-locked pulses inspire the rule that every field must stay in step across the whole burst. A dark window names the failed field, and only the exact card that passed goes home.

## Background & Prior Work
Today's common practice is a translation app, sometimes with back-translation. [Mehandru et al.](https://aclanthology.org/2023.emnlp-main.712/) found that back-translation helped physicians catch critical errors, but it adds a second machine step and never tests the patient's reading. [PictureRx](https://pmc.ncbi.nlm.nih.gov/articles/PMC3603360/) combines illustrated cards with spoken teach-back, which needs a shared language. [DEMETR](https://arxiv.org/pdf/2210.13746) perturbs translations to test automatic metrics. MonoTrans (recalled) lets monolingual people repair translations together.

This design instead alters the source, has the intended patient act out each result, and requires the two to move together. Versus the incumbent, it does something the app cannot: it shows both people which field failed, using the patient's own reading. Versus one-shot picture teach-back, it cuts the modelled pass rate for a guessed negation from 50% to about 12%.

## Competitive Landscape & Strategic Edge
General translation apps optimise fluency, which hides errors from both users. Phrase libraries such as Canopy Speak and MediBabble (recalled) are safer but limited to prepared languages and sentences. Remote interpreters remain preferable, but the problem here begins when none is available. Quality-estimation software gives a score that may be weakest in poorly resourced languages. The blind spot is treating verification as a bilingual task. Each person can read one side reliably, so the missing component is a neutral surface on which their readings can collide. The method works with any translation engine, needs no labelled language data, and gives a field-level result rather than a confidence percentage.

## Core Concept
**Principle.** A mode-locked laser produces a sharp pulse only when many modes hold a fixed phase relationship. Here, each safety-critical field is a "mode", its value is a discrete phase, and each card is one round trip from order to translation to patient to board. Deliberately stepping the fields acts like active modulation. A correct answer on one card may be luck or common sense, whereas a locked field follows every step. This is a functional analogue; no laser is used. For field *k* on card *j*, with patient setting *p* and clinician setting *c*, the release condition is:

L = ∏ⱼ∏ₖ δ(pₖⱼ, cₖⱼ) = 1

**Twin deck.** Rule-based software fills one short sentence template from the structured order, then makes three twins by changing its slots. Each card is translated in a separate call with identical settings. The true translation is frozen, printed once, and never regenerated. An example for one medicine:

| Card | Tablets | Times | With milk | Days |
|---|---|---|---|---|
| True | 1 | dawn, dusk | do not | 7 |
| Twin B | 2 | dawn | may | 3 |
| Twin C | 3 | night | do not | 10 |
| Twin D | ½ | noon, dusk, night | may | 5 |

The deck must satisfy four rules:
1. Every field takes at least two values.
2. Each negation appears in both polarities, twice each.
3. Tablets per dose differ from doses per day on at least three cards, exposing swapped numbers.
4. Card order is random, and neither position nor design reveals the true card to the patient.

A second four-card deck covers warnings: sign (fever, bleeding, breathlessness, vomiting), temperature (37.5, 38, 38.5, 39 °C), duration (any, 6, 24, 48 hours) and action (stay home, call, return now). True cards for additional medicines may replace twins if the rules still hold.

**Preventing twin harm.** All cards refer to "this medicine" beside the same grey practice symbol, or to a drawn person. No real drug is named. Only after release does a coloured sticker cover the symbol on the true card, with a matching sticker on the bottle. Twins are punched, counted and retained: four cards in, one out.

**Board.** An upright A4 panel separates the two people. The patient's sliders carry pictures and numerals, and the clinician's carry the same values in the clinician's language. Times appear as sun positions on an arc (dawn, noon, dusk, night), using solar geometry instead of clock-reading. Dosing needs seven settings: tablets, four sun toggles, do/do not, and days. Other dose forms use interchangeable plates, such as a drawn oral syringe with half, double and tenfold alternatives.

Each window is 72 mm long and contains two facing strips of opaque black plastic, 0.5 mm apart, with 2.5 mm slits:

- **Value strips:** 18 mm pitch and six detents at 3 mm steps. These represent four values, "–" (not mentioned), and "?" (unclear or unset).
- **Toggle strips:** 9 mm pitch and three detents, representing yes, no and "?".

The clinician's strip has no "?" detent, so an unset or incomprehensible field always stays dark. Matching settings align the slits, while any mismatch leaves a nominal 0.5 mm opaque overlap. From the patient's side, the layers are a white diffuser, patient strip, clinician strip, and a clinician-side shutter. A hood limits viewing to ±30°. Daylight, room light or a solar-charged lantern illuminates the diffuser.

**Procedure.**
1. The clinician demonstrates with two wordless practice cards. If the patient cannot copy these settings, stop and seek an interpreter.
2. Cards carry paired numbers. The patient sets each translated card while the clinician sets the original, with the shutter closed. No pointing or coaching is allowed.
3. The clinician opens the shutter once per card and records any dark window, then resets every slider to "?".
4. If all windows light on all cards, the true card is released.
5. If exactly one setting is dark across a deck, run a fresh pair with that field at two values (both polarities for a negation). If the miss was on the true card, repeat that card too. Every retested setting must light.
6. Two or more dark settings, or a failed retest, means **hold**. Simplify the failed sentence, retranslate it, and run a new deck. After a second hold, do not release the text; escalate to a human interpreter.
7. After release, the patient sets the true card once more while handling the actual medicine. A photograph of the correct board goes home beside the text.

**What the pattern reveals.** If "do not" vanished and the patient reads faithfully, the true card goes dark. If the patient silently repairs the error through common sense, one-shot teach-back passes. Here the repaired answer stays fixed while the source changes, so both "may" cards go dark. A constant answer therefore cannot pass a balanced negation. Random negation guesses pass four cards at (½)⁴ = 6.25%, or about 12% including the permitted retest. Six cards reduce this to about 4%.

**Variant.** A phone may replace the optics by comparing both settings digitally, provided it keeps the twins, blinding, "?" state and release rule.

## Physics & Logical Feasibility
At 300 lux, an ideal 50%-transmitting diffuser has luminance of about 300 × 0.5/π ≈ 48 cd/m². Aligned slits expose 14% of a value window and 28% of a toggle window, which should be visible beneath a hood. At 30°, parallax across a 0.5 mm gap is 0.29 mm. Combined slit and detent error must therefore stay below about 0.2 mm to preserve the 0.5 mm overlap. Loss of light produces a hold, never a pass.

The logic assumes the source order is correct, the patient reads the target language, and the fields fit the board. It verifies only fielded content. Untested free text must be removed or visibly marked unverified. If independent slips occur on 1% of settings, about 4% of sound seven-setting decks would be wrongly held; at 3%, about 23%. These are calculations, not trial results.

## Implementation Readiness & Key Constraints
The board needs laser-cut plastic, printed plates and simple detents; the software needs templates, a twin generator and a printer. An estimated 9–12 month programme could cover:

- **Months 1–3:** board, wordless demonstration and deck-rule software.
- **Months 3–6:** laboratory tests with seeded translation errors in at least three languages, scored by bilingual reviewers.
- **Months 6–12:** supervised clinic study with interpreters present as the reference standard.

Estimated cost is $250,000–$400,000, mostly for bilingual reviewers, participants and safety oversight. The main challenges are slider usability, slip rate and explaining practice cards without words. At an estimated 25 seconds per card, eight cards take about 3.5 minutes. With practice and one retest, the target is 5–7 minutes for one medicine plus warnings.

## Utility & Purpose
The system addresses the moment when a fluent but wrong instruction is about to leave the building. It serves patients speaking poorly supported languages, and the emergency clinicians, pharmacists, maternity staff and refugee-health teams treating them. It provides an actionable result: release this exact card, repair this field, or hold for an interpreter. Immediate uses include short antibiotic courses, post-procedure pain medicines, fever warnings and postpartum bleeding instructions. The "?" setting also lets a patient say, without a shared word, that the text makes no sense. That gives the person carrying the risk a direct role in checking it.

## Potential Applications & Impact
The same decks could verify pesticide labels, infant-formula preparation, disaster notices, workplace lockout instructions and equipment manuals. Researchers could use held cards, with consent and identifiers removed, to locate brittle translation templates in languages lacking bilingual evaluators. Developers would gain field-specific failures grounded in reader behaviour.

More broadly, the method reframes ethical AI oversight. People need not understand a model, or even its output, to test it. They need a controlled input change, an independent human response and a neutral comparison surface. That pattern could support oversight of AI-generated sign-language, simplified-text or audio instructions. The long-term benefit would be a practical release gate that extends beyond well-resourced languages, while exposing where human interpreters are most urgently needed.

## Market/Adoption Feasibility (If Applicable)
Estimated board cost is $20–$50 at small scale, plus a few cents per printed card. No per-language model or licence is required, although the translation engine may have its own privacy and usage terms. Clinics can begin with a few high-frequency templates and expand. The chief barrier is time: several extra minutes must be reserved for medicines or warnings where an error matters. Pharmacies and discharge desks may be better locations than physicians' rooms. Adoption should follow evidence on missed errors, false holds and completion time. Openly published drawings and deck rules would allow local fabrication and prevent dependence on one vendor.

## Risk & Counterarguments
Twins contain false instructions, so leakage is the most serious hazard; neutral symbols, punching and card counts reduce it but need testing. A patient may repair only the true card while reading all twins correctly, causing a missed error. Audio is needed for patients who cannot read, and may be unavailable in their language. Dialect mismatch, low vision, distress or cognitive impairment can invalidate the test. Hospitals might misuse a pass to avoid interpreters. United States rules require qualified human review of machine translation for critical text, so this must remain an additional safeguard, not a legal substitute. Medical-device status and patient-data handling require local review.

## Open Questions & Future Research Directions
The first question is empirical: how many seeded dose, timing, negation and warning errors does the board miss compared with back-translation and one-shot picture teach-back? Studies should measure slip rates by literacy and age, twin recall after 24 hours, and whether four or six cards best balance safety and time. Researchers should test whether the sun arc works for night-shift workers, high-latitude residents and people fasting. Other questions include tactile sliders for low vision, spoken cards for unwritten languages, conditional instructions such as "stop if", and whether a caregiver should independently complete a second deck.

## Novelty Threshold Justification
**Medium Novelty: a cross-domain synthesis with a specific new release mechanism.** Teach-back, pictograms, metamorphic testing and perturbation sets already exist and are not claimed individually. The closest art found was [Mehandru et al.](https://arxiv.org/html/2310.16924) for clinician-side detection, [PictureRx](https://pmc.ncbi.nlm.nih.gov/articles/PMC3603360/) for pictures with teach-back, and [DEMETR](https://arxiv.org/pdf/2210.13746) for controlled perturbation. None of the retrieved excerpts described blinded patient enactment of source-stepped twin instructions, with release of the exact true translation only after every field tracks. The comb board adds a fail-dark, field-localising comparison. Three searches cannot establish worldwide novelty; a professional patent search is still advisable.

## References & Prior Art Checks
**Found by search (excerpts reviewed, not full texts):**
- [Mehandru et al., EMNLP 2023](https://aclanthology.org/2023.emnlp-main.712/)
- [PictureRx](https://pmc.ncbi.nlm.nih.gov/articles/PMC3603360/)
- [DEMETR](https://arxiv.org/pdf/2210.13746)
- [Negation errors in translation](https://arxiv.org/pdf/2010.05432)
- [US 10,937,532](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10937532)

**From recall:** MonoTrans (Hu, Bederson, Resnik); Structure-Invariant Testing for Machine Translation (He, Meister, Su); 45 CFR 92.201; Canopy Speak; MediBabble.

**Prior art searched:** three queries submitted; the tool reported shortening the first and third.
1. "detect machine translation errors in discharge instructions without bilingual interpreter, patient demonstrates understanding, clinician verifies, back-translation critical errors". Used: Mehandru et al.
2. "perturbed or minimal-pair source sentences to test machine translation with monolingual target reader comprehension, numbers and negation errors, human verification". Used: DEMETR; negation study.
3. "patent device language-independent verification patient understanding medication instructions pictogram board sliders compare patient response to prescription limited English proficiency teach-back". Used: PictureRx; US 10,937,532. No matching board was returned.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/phase-stepped-twin-cards-and-daylight-comb-board-for-catching-medical-translation-errors)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-phase-stepped-twin-cards-and-daylight-comb-board-for-catching-medical-translation-errors)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-phase-stepped-twin-cards-and-daylight-comb-board-for-catching-medical-translation-errors)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Phase-Stepped-Twin-Cards-and-Daylight-Comb-Board-for-Catching-Medical-Translation-Errors.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Phase-Stepped-Twin-Cards-and-Daylight-Comb-Board-for-Catching-Medical-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Phase-Stepped-Twin-Cards-and-Daylight-Comb-Board-for-Catching-Medica.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/VVWbZ_9N4jyC0JsiNR8WSmhTfULI1rxpfhfKi_NRf0c)
- [View Implementation Guide on Arweave](https://arweave.net/xJIr-jtVeY6Ydh1UPrVHQ7NaiI42659codqA6NPBR_w)

**Suggested Citation:**
> Unpatentable.org (2026). *Phase-Stepped Twin Cards and Daylight Comb Board for Catching Medical Translation Errors.* Defensive Publication Series.
> https://unpatentable.org/innovation/phase-stepped-twin-cards-and-daylight-comb-board-for-catching-medical-translation-errors

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Ethical AI",
  "published": "2026-12-27",
  "arweave_main_tx": "VVWbZ_9N4jyC0JsiNR8WSmhTfULI1rxpfhfKi_NRf0c",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "xJIr-jtVeY6Ydh1UPrVHQ7NaiI42659codqA6NPBR_w",
  "value_unlocked": "$1.7B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
