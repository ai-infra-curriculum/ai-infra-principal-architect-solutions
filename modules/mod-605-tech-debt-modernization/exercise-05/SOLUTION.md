# SOLUTION — exercise-05 Modernization Presentation

> Read this *after* drafting your own presentation. The paired
> learner prompt lives in the sibling learning repo at
> `lessons/mod-605-tech-debt-modernization/exercises/exercise-05-presentation.md`.

Module context: see [`../SOLUTION.md`](../SOLUTION.md) §"Presentation
(exercise 05)" for the framing contract: lead with *current pain*,
not with *new-system properties*. This exercise is the mouthpiece
for the memo ([`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)),
the stakeholder map ([`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)),
and the roadmap ([`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)).

## 1. Solution overview

The deliverable is an **executive-audience slide deck or structured
narrative** that gets a modernization program funded. It is the
load-bearing artifact of the exercise sequence: the memo is where
the thinking happens; the presentation is where the decision
happens.

The passing shape is **four acts**, in this fixed order:

1. **Current cost** — quantify what the status quo is costing
   leadership in terms *they* already care about (velocity,
   incidents, hiring, regulatory exposure).
2. **Proposed investment** — the ask: dollars, headcount, horizon.
3. **Milestones with business value** — when carrying cost first
   drops, and when it reaches zero, aligned to the roadmap phases.
4. **What can go wrong** — the named reversals from
   [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) §2.5,
   plus the pre-committed response to each.

A passing presentation survives the module's single most-named
failure mode by name: it does **not** open with "we're building a
new platform." It opens with "the current platform is costing us
$X/year and blocking Y." (See [`../SOLUTION.md`](../SOLUTION.md)
§"Presentation.")

For AI-infrastructure programs, the "current cost" act must carry at
least one **governance cost** — audit-readiness gaps against NIST AI
RMF, uncovered OWASP ML Top 10 exposures, or unmodeled ATLAS
threats (see `nist-ai-rmf`, `owasp-ml-top-10`, `mitre-atlas`). The
most credible AI-modernization presentations lead with the
governance gap, not with model-serving cost.

## 2. Worked answer or implementation

### 2.1 Four-act structure, slide-by-slide

Use a ~10-slide deck. More than ~15 slides is almost always a
sign that the author is still thinking, not presenting.

| # | Slide | Content | One-sentence version |
|---|---|---|---|
| 1 | **Title / position** | Program name, author, sponsor, date. Position statement in the subtitle. | "Reducing $7.5M/yr platform carry over 24 months." |
| 2 | **The ask** | Dollars, headcount, horizon. One line. | "$X one-time, Y engineer-years, 7 quarters, return to flat carry by Q7." |
| 3 | **Current cost** | Carrying-cost table (from the memo). | "Here is what the status quo costs; here is what it blocks." |
| 4 | **Current cost, continued** | Trend line: carry is growing \[Z%\]/yr (see memo §2.4 do-nothing baseline). | "Carry compounds; cost of inaction rises." |
| 5 | **Governance cost** (AI programs) | NIST AI RMF function gaps + open ATLAS / OWASP exposures. | "Here is the regulatory and risk picture, in regulator-ready language." |
| 6 | **Proposed strategy** | One slide: strangler fig / parallel build / other, defended. | "Why this shape, and what we rejected." |
| 7 | **Roadmap** | Phase table from [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) §2.1, abbreviated. | "Five phases. First carrying-cost drop by Q3. Decommission by Q7." |
| 8 | **Milestones with business value** | For each phase, the one business-value claim an exec would read as a win. | "Q1: baseline. Q3: 30% carry drop. Q7: carry zero." |
| 9 | **What can go wrong** | Reversals table from [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) §2.5, abbreviated. | "Here is what would change the plan, and what we will do." |
| 10 | **Decision requested** | One slide: the explicit ask of the audience. | "Approve the ask on slide 2; name a sponsor; set the next checkpoint." |

### 2.2 Worked narrative (speaker notes for slides 1–3)

> **Slide 1.** "We're here to ask for funding and sponsorship for
> a 7-quarter modernization program that eliminates \[$X\]M/year
> of recurring platform carrying cost and unblocks \[named
> initiative\]. I'm the program lead. The sponsor we're
> proposing is \[name\]."
>
> **Slide 2.** "The ask is \[$Y\]M one-time, \[N\] engineer-years,
> over 7 quarters. We return to flat carry — i.e. the program
> pays for its own future ops cost — by Q7. The alternative,
> which is the status quo, grows carry by ~15–20% per year
> (slide 4)."
>
> **Slide 3.** "The current carrying cost is \[$X\]M/year,
> concentrated in four items — deploy orchestration, the legacy
> ORM in checkout, dual auth, and the hand-maintained model
> registry. Each has an interest rate above 30%. For context,
> interest rate is carrying cost divided by retirement cost;
> above 30% is where the industry treats debt as urgent (see
> memo §2.2). The individual line items are familiar to your
> teams — we are not surfacing new problems here; we are putting
> a number on problems you have been hearing about."

That is roughly the speaking density that earns the next slide.
Longer speaker notes almost always signal the slide is doing work
the speaker should be doing.

### 2.3 The forbidden openings

The module names one failure mode by name (see
[`../SOLUTION.md`](../SOLUTION.md) §"Presentation"). Three openings
are all variants of it; a passing deck avoids all three:

- ❌ "We are building a new platform."
- ❌ "The current system is bad / legacy / outdated."
- ❌ "Here is the architecture of the new system."

The common property: the subject is the *new system*, not the
*current pain*. The audience does not care about the new system
yet; they care about the current pain. Earn their interest first,
*then* show the new system. The correct pattern:

- ✅ "The current platform is costing us $X/year and blocking Y;
  here is a 24-month plan to eliminate that cost and unblock Y."

### 2.4 Audience-specific adjustments

A passing deck gets re-cut per audience without changing the
underlying structure. The four acts are constant; the emphasis
shifts:

- **CFO / finance audience.** Slide 3 (current cost) and slide 4
  (trend) become the center. Slides 6–7 (strategy, roadmap)
  compress. Finance is grading the carrying-cost method and the
  payback curve.
- **CTO / technical audience.** Slide 6 (strategy) expands;
  depending-team sign-off evidence is added. Slide 9 (reversals)
  becomes the center — technical audiences grade the plan on how
  honestly it names its failure modes.
- **CEO / board audience.** Slide 1 and slide 10 (decision
  requested) become the center. Compress everything in between
  to ~5 slides. Boards grade on whether the decision is clean.
- **Risk / compliance audience.** Slide 5 (governance cost) and
  slide 9 (reversals) become the center. Lead with NIST AI RMF
  function coverage. Compress investment detail.

### 2.5 What the Q&A will be

Three predictable questions. A passing deck pre-empts the first
two in the deck and pre-commits to the third:

1. **"How confident are the numbers?"** Answer on slide 3 by
   naming the carrying-cost method (from
   [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) §2.2),
   not just the result. Methods survive scrutiny; results don't.
2. **"What happens if we pause?"** Answer on slide 4: carry grows,
   compounding dynamics named. The do-nothing baseline is the
   answer to this question in slide form.
3. **"How will we know the program is off-track?"** Answer by
   pointing at the end-of-phase-2 checkpoint (see
   [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) §2.3).
   "We will know by Q3 whether this is working. If it isn't, we
   will pause and re-measure before funding further waves."

## 3. Validation steps

Self-check a draft against seven criteria:

1. **Opening check.** First slide / first line names current cost
   or current pain, not the new system.
2. **Ask clarity.** By slide 2, an exec could repeat the ask back
   without opening the deck again.
3. **Method named on cost slide.** The carrying-cost number has a
   named method, not just a number.
4. **Trend line present.** The audience sees that carry compounds
   (not merely that carry exists).
5. **Checkpoint pre-committed.** Slide 8 or 9 names a date
   (end-of-phase-2) at which the program will pause if the data
   doesn't support continuing.
6. **Decision ask explicit.** A final slide names a specific
   decision (approve / reject / pause), a sponsor, and a next
   checkpoint date.
7. **Length discipline.** ≤15 slides. A deck longer than that
   almost always reads as unfinished thinking.

AI-specific additions:

8. **Governance slide present.** At least one slide names NIST AI
   RMF function coverage, OWASP ML Top 10 exposure, or ATLAS
   threat posture. Omitting this is the easiest way to lose
   risk/compliance audiences.

Dry-run tests:

- **The two-minute test.** A colleague reads the deck for two
  minutes; can they state (a) the ask, (b) the current carry,
  (c) when carry first drops, and (d) what would cause a pause?
  If no, revise.
- **The hostile-exec test.** A colleague plays a skeptical exec
  and tries to poke holes. If every hole points at a slide not
  in the deck, add that slide. If every hole points at an
  invented number, flag it as source-pending and fix.

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **Opening framing** | Leads with new-system properties. | Leads with current pain qualitatively. | Leads with current pain quantitatively. | As above, plus the pain is tied to a named strategic objective ("blocks initiative X"). |
| 2 | **Ask clarity** | Ask implied. | Ask stated by end of deck. | Ask stated on slide 2. | As above, plus the ask is restated on the final slide as the decision requested. |
| 3 | **Business-value milestones** | Only end-of-program value. | Mid-program value. | Value at every phase, matching the roadmap. | As above, plus each milestone is testable (numeric or audit-outcome). |
| 4 | **Honesty (reversals)** | No reversals. | Reversals in speaker notes only. | Reversals on a slide. | As above, plus a pre-committed response to each reversal. |
| 5 | **Audience legibility** | Reads as engineer-to-engineer. | Numbers present but in engineer units. | Numbers in finance-compatible units. | As above, plus the deck is visibly re-cuttable per audience without restructuring. |

Automatic cap: inventing a headline number with no stated method
caps the deck at 8. Grader experience: the questions that sink
modernization asks in real life are never about the number — they
are about the method.

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) and grader
experience:

1. **Leading with the new system.** Named failure mode. The
   audience does not yet care about the new system; they care
   about the current pain. Fix: swap slides 3 and 6.
2. **Method-less numbers.** A $7.5M carrying-cost claim without a
   method is unactionable. Name the method on the slide even if
   the detail lives in an appendix.
3. **Missing trend line.** The audience needs to see that carry
   compounds. A single point isn't persuasive; a rising line is.
4. **No decision requested.** The last slide is "thank you" or
   "questions" instead of "here is what we need from you by when."
5. **Reversals buried in notes.** The reversals are the most
   credibility-earning content in the deck. Make them a slide, not
   a speaker-note footnote.
6. **Decommission absent from milestones.** Business value
   milestones end at "launch" without naming "carry reaches zero."
   The audience needs to see that the program has an off-ramp.
7. **No governance slide (AI programs).** Risk/compliance
   audiences grade on this. Even non-AI audiences increasingly
   expect the governance surface to be named.
8. **Too many slides.** The module is explicit that
   modernization presentations fail when they drown the audience
   in detail. Default to 10 slides; be prepared to defend any
   addition past 15.

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) —
  authoritative rubric; the opening-framing contract ("lead with
  current pain") is the module's single most load-bearing claim
  for this exercise.
- Related exercises (upstream artifacts):
  - [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md)
    — case study that may be cited in slides 6 / 9.
  - [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
    — the memo whose §2.2 inventory populates slide 3.
  - [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
    — the stakeholder map that determines which audience version
    of this deck to cut.
  - [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
    — the roadmap that populates slides 7–9.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. Primary
  framework for the governance-cost slide.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>.
  Threat-model coverage for the governance-cost slide.
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Security-exposure coverage for the governance-cost slide.
- Related modules:
  - [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
    — the coalition discipline that determines which audience the
    deck is being cut for.
  - [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
    — the investment framing that the ask (slide 2) draws on.
