## SOLUTION — exercise-05 presentation

> Read this *after* attempting the executive presentation. The
> deliverable is a short slide deck (5-8 slides) plus a
> one-page speaker-notes document. The sections below describe
> the shape and the rubric graders will apply.

## 1. Solution overview

The presentation translates the memo (`exercise-02`), the
stakeholder map (`exercise-03`), and the roadmap
(`exercise-04`) into an artefact an executive audience can
decide on in **15 to 25 minutes**. The audience is typically a
mix: CEO or COO, CFO, VP Engineering, and the sponsor
executive. They do not want depth of technical merit; they want
**the capability being bought, the cost, the cost of inaction,
and the exit**.

Framing rules for a multi-year-investment presentation:

- **Frame the bet in terms of capability or revenue, not GPU
  counts.** "We can serve our top-tier AI features at the
  stated SLO if we commit X now" is intelligible. "We are
  buying 256 GPUs" is not.
- **Quantify the cost of inaction with a date.** Executives
  respond to ticking clocks. "If we do not commit by [date],
  the vendor's next-quarter pricing is likely to rise and the
  current discount is no longer available" is the shape.
- **Show three options, not one.** Aggressive, baseline,
  conservative. Executives like choosing; they resist being
  told.
- **Be ready for "can we delay six months?"** This is the most
  common executive reaction and should be answered on a slide,
  not improvised.

A passing presentation:

- opens with the decision being asked for, stated as an
  imperative;
- shows the current spend profile, the proposed commitment, and
  the alternatives on a single slide each;
- quantifies the cost of inaction with a date;
- is 5-8 slides, each with one claim per slide, the claim in
  the slide title (not buried in a bullet);
- is accompanied by a one-page speaker-notes document a stand-
  in executive could re-brief from if the principal were
  unavailable.

The presentation is *not* a condensed version of the memo. It
is a **decision instrument** for a room where some of the
audience will not have read the memo. The visual budget is
tight and every slide must earn its space.

## 2. Worked answer or implementation

Below is a worked deck outline at the shape and depth the
rubric asks for. The subject is the split-commitment memo from
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md): a
3-year reserved GPU capacity agreement for the baseline portion
of training spend. The worked deck is a *template*; the graded
deck is the learner's own, with the learner's organisation's
numbers in the cells.

### 2.1 Slide 1 — "The decision we need from you today"

**Title (as shown on the slide):** *Approve a 3-year reserved
compute commitment for the baseline portion of training spend.
Decision needed by [date] to lock the current discount.*

**Body:** one sentence — the amount committed, the horizon, the
reversibility clause.

**Speaker notes:** compressed context, 30 seconds. "Our
baseline training spend is stable; our variable training spend
is growing with uncertainty. The proposal splits the two:
commit the baseline, keep the variable on-demand. The decision
matters today because the current discount expires on [date]."

Rule: the decision is in the title, not in the body.

### 2.2 Slide 2 — "What we are spending today"

**Title:** *Today: [N] % of training compute spend is on
near-certain baseline workloads.*

**Body:** a single chart showing the current spend split
between baseline and variable workloads over the trailing
twelve months. The visual conclusion is the answer to "is this
spend profile stable enough to be worth committing?"

**Speaker notes:** <!-- research-pending: insert the
organisation's actual trailing-twelve-month figures from the
spend profile in `../exercise-02/SOLUTION.md` §2.2 --> The
baseline has run within ±X % of today's level for twelve
months, which is why it is a candidate for commitment.

### 2.3 Slide 3 — "The commitment and the alternative"

**Title:** *We propose: commit the baseline, stay on-demand on
the variable. The alternative is on-demand on both.*

**Body:** a two-column visual.

- **Proposed:** 3-year reserved on 50 % of today's spend;
  on-demand on the rest; discount captured on the committed
  portion.
- **Alternative:** full on-demand; no discount; full
  flexibility.

**Speaker notes:** the proposal captures most of the discount
without carrying the full commitment risk. The pure-alternative
preserves flexibility we do not need on the baseline portion.

### 2.4 Slide 4 — "The three options"

**Title:** *Three options for the sponsor to choose from.*

**Body:** a three-column visual.

| Option | Commitment | Expected saving | Expected risk |
|---|---|---|---|
| Aggressive | 3-year reserved on 70 % of today's spend | Larger discount captured | Reservation under-utilised if baseline drops by >20 % |
| **Baseline (recommended)** | 3-year reserved on 50 % of today's spend | Core discount captured | Reservation under-utilised only if baseline drops by >40 % |
| Conservative | 1-year reserved on 50 % of today's spend | Smaller per-year discount | Short enough to reverse within a single budget cycle |

**Speaker notes:** the recommendation is the middle option
because it captures the bulk of the saving and remains
reversible under reasonable adverse scenarios. The aggressive
option is on the table for an audience that prefers to
over-commit; the conservative option is on the table for an
audience that prefers to under-commit.

Executives like choosing. Giving them one option and insisting
produces resistance; giving them three options and naming the
recommendation produces decisions.

### 2.5 Slide 5 — "The cost of waiting"

**Title:** *Waiting six months costs the organisation [range]
in forgone discount, on current vendor pricing.*

**Body:** a small table showing the expected cost of delay under
two cases.

| If we commit today | If we commit in 6 months |
|---|---|
| Discount captured from month 0 | Discount captured from month 6 |
| 6 months × baseline spend × discount rate = forgone saving | <!-- research-pending: insert the specific vendor's current discount percentage and the baseline monthly spend --> |

**Speaker notes:** the cost of waiting is not zero. Executives
sometimes assume "wait and see" is free; name the cost
explicitly. If the vendor revises pricing before the next
decision window, the forgone discount is permanent.

Rule: never hand the executive a reason to delay without a
numeric counter-weight.

### 2.6 Slide 6 — "How this is reversible"

**Title:** *If we are wrong, we can redirect the reservation or
exit within [N] days.*

**Body:** three lines summarising the reversibility clause from
the memo (§2.6 of `../exercise-02/SOLUTION.md`).

- The reserved capacity can be redirected to other workloads
  within the same vendor.
- The mid-term review at month 12 is a formal re-brief with a
  go/no-go decision.
- The maximum sunk cost in the worst case is the pre-paid
  portion through the exit date.

**Speaker notes:** finance will ask "what is the worst case?"
The answer is on this slide — the sunk cost under the worst
credible scenario — not improvised in the room.

### 2.7 Slide 7 — "How we monitor this"

**Title:** *Four monthly metrics on a shared dashboard; the
sponsor sees them every month.*

**Body:** a short list of the dashboard metrics from the
roadmap (§2.5 of `../exercise-04/SOLUTION.md`): utilisation,
variable spend vs forecast, vendor concentration, break-even
utilisation.

**Speaker notes:** a multi-year commitment with no monitoring
is a slow budget bleed. The monthly dashboard is the control.

### 2.8 Slide 8 — "What we need from you today"

**Title:** *Approve the recommended option. First checkpoint
at month 12.*

**Body:** restate the ask; list the signatures needed; name the
month-12 re-brief.

**Speaker notes:** close by restating the ask. This slide is
the one that is on screen while the sponsor decides; keep it
clean.

### 2.9 Speaker-notes document (one page)

The deck is accompanied by a one-page speaker-notes document
with the following structure. This is the artefact a stand-in
executive uses to re-brief if the principal is unavailable.

1. **The decision.** One sentence, matching slide 1.
2. **Why now.** The cost of waiting, matching slide 5.
3. **What we are committing to.** The commitment shape,
   matching slide 3.
4. **What we are not committing to.** The variable upside stays
   on-demand.
5. **What happens if we are wrong.** The reversibility clause,
   matching slide 6.
6. **Two questions you will be asked.**
   - "Can we delay six months?" — answer: slide 5 quantifies
     the cost of delay; the current discount is not
     guaranteed to be available later.
   - "What if the baseline drops?" — answer: slide 6; the
     reservation can be redirected; mid-term review at month
     12 is the formal re-brief point.
7. **Who signs the memo.** Named signatories from
   [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md).

### 2.10 Length and shape

| Artefact | Target length | Purpose |
|---|---|---|
| Deck | 5-8 slides | One claim per slide, claim in the title |
| Speaker-notes document | 1 page | Stand-in brief-ability |

If the deck needs more than 8 slides, the author has not yet
compressed the argument.

## 3. Validation steps

A presentation is validated by rehearsal, not by execution.
Five passes, in order:

1. **Title-only test.** Read only the slide titles in order. Do
   the titles alone tell the story — decision, spend profile,
   commitment and alternative, three options, cost of waiting,
   reversibility, monitoring, ask? If any title is "Overview"
   or "Context," the title is doing no work.
2. **Decision-on-the-first-slide test.** Is the decision stated
   as an imperative on slide 1? A deck whose decision is on
   slide 6 lost the audience's attention three slides earlier.
3. **Three-options test.** Are three options presented and the
   recommendation marked, or is only one option shown? A
   one-option deck will be refused on general principles by
   many executive audiences.
4. **Cost-of-waiting test.** Is the cost of waiting quantified
   on its own slide, with a date attached? A deck that leaves
   "can we delay six months?" unanswered will provoke exactly
   that question.
5. **Stand-in test.** Would a peer executive, given only the
   speaker-notes document, be able to re-brief this deck in a
   room where the principal is absent? If not, the speaker
   notes are incomplete.

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds
for revision, not partial credit.

- [ ] Slide 1 states the decision as an imperative, with a
      date.
- [ ] Deck is between 5 and 8 slides.
- [ ] Each slide has one claim, in the title.
- [ ] Current spend profile is shown.
- [ ] Three options are presented; the recommendation is
      marked.
- [ ] Cost of waiting is quantified on its own slide.
- [ ] Reversibility clause is shown on its own slide.
- [ ] Monitoring dashboard is shown on its own slide.
- [ ] One-page speaker-notes document is attached.
- [ ] Two anticipated executive questions are pre-answered in
      the speaker notes.

A distinction-level presentation additionally does one or more
of the following, though none are required to pass:

- [ ] Includes a **sponsor-rotation slide** — explicitly names
      what the plan is if the current sponsor or CFO leaves,
      and what written artefacts preserve the commitment
      through the transition (strategy survives stakeholder
      rotation; see
      [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md)).
- [ ] Cross-references the stakeholder map in
      [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
      and the roadmap in
      [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
      so the deck is not freestanding.
- [ ] Includes a **withdrawal signal** — the metric level at
      which the principal would voluntarily re-brief the
      sponsor and recommend pausing or exiting, rather than
      continuing on autopilot.

## 5. Common mistakes

1. **GPU-count framing.** The deck is titled with hardware
   quantities. Executives translate that to "engineering
   wish-list"; the ask fails on the first impression. Translate
   to capability or revenue.
2. **Burying the decision.** The decision is not stated until
   slide 5 or 6; the audience has disengaged. The decision is
   on slide 1, in the title, every time.
3. **One option, insisted.** The deck presents only the
   recommended option. Executives perceive this as being told,
   not asked; resistance rises. Show three options.
4. **No cost of waiting.** The deck quantifies the upside but
   not the cost of delay; the "can we delay six months?"
   question dominates the discussion. Pre-empt it on a slide.
5. **No reversibility.** The deck sells the upside but does not
   address the worst case; the CFO's "what if we are wrong?"
   question dominates the discussion. Pre-empt it on a slide.
6. **Dense slides.** Each slide is a wall of text; the
   audience reads instead of listening to the principal. One
   claim per slide, in the title; the body supports, it does
   not duplicate.
7. **No speaker-notes document.** The deck cannot be re-briefed
   by anyone other than the principal; if the principal is
   unavailable, the decision is postponed. A one-page
   speaker-notes document is not optional.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "Presentation" section there is the source of the framing
  rules used here (capability not GPUs; cost of inaction with a
  date; three options; be ready for the six-month-delay
  question).
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) — the
  memo the deck summarises; §2.6 is the source of the
  reversibility slide.
- [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md) — the
  stakeholder map; its sequence of asks determines the signing
  order after the deck is approved.
- [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) — the
  roadmap; §2.5 is the source of the monitoring-dashboard
  slide.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md)
  — principal-track design philosophy; "strategy survives
  stakeholder rotation" is the source of the distinction-level
  sponsor-rotation slide.
- [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
  — adjacent discipline on building the coalition the
  presentation is delivered into.

### Official standards referenced in the worked answer

- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  "Govern" function is the executive-level touchpoint for AI
  investment decisions; referenced in the speaker notes when
  framing the commitment as part of the organisation's AI
  governance posture.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Referenced when the deck includes security-control
  deliverables funded by the commitment.
- MITRE ATLAS — <https://atlas.mitre.org/>. Referenced when the
  commitment funds internal adversarial-ML threat-modelling
  capacity.
