## SOLUTION — exercise-01 case study

> Read this *after* attempting the case study. The deliverable is a
> short strategic artefact — three to six pages, not an essay —
> that a peer principal architect could grade in one sitting. The
> sections below are the shape the artefact should take and the
> rubric graders will apply.

## 1. Solution overview

The case study asks the learner to pick **one multi-year
infrastructure bet** — one that paid off, one that did not, or one
still in flight — and argue the **causal story** of the outcome in
financial as well as technical terms. The grading question is not
"do you know this history" — it is "can you read a capital-
allocation decision clearly enough that your next recommendation
will be defensible to a CFO."

A passing case study:

- names the organisation, the bet (what was built or bought), and
  the alternative that was *not* taken;
- states the **horizon** of the bet — 1-year payback, 3-year
  reserved commitment, indefinite — because the horizon is what
  makes the bet a *multi-year* investment;
- lists the decision criteria that would have mattered **at the
  time**, not the ones that are obvious in hindsight;
- identifies the **reversibility** of the commitment — what portion
  could be undone, at what cost, and by when;
- supports claims with public sources (the company's own
  engineering blog, SEC filings, published post-mortems) and
  marks any figure without a public source with
  `<!-- research-pending: ... -->`;
- ends with the **transfer**: what would the learner do
  differently in their own organisation given this evidence.

A case study that only retells the public history is not yet a
case study for *this* module. The analytic load — the causal story
and the transfer — must be visible.

### Suitable subjects

Subjects where the record is public enough to reason about without
inventing facts. Illustrative, not exhaustive:

- **Paid off**: Netflix migrating from on-prem to AWS
  (well-documented on the Netflix Tech Blog and in AWS case studies);
  <!-- research-pending: specific dates, cost deltas, and
  utilisation-at-steady-state figures from Netflix public sources
  rather than from memory -->
  Stripe's choice to standardise on PostgreSQL at scale; an
  organisation's commitment to a major managed-Kubernetes platform
  after an internal proof of concept.
- **Did not pay off (or paid off later than expected)**: private-
  cloud projects that failed to reach utilisation; big-bang data-
  centre consolidations whose migration budgets slipped by large
  multiples; multi-year hardware commitments made just before a
  pricing shift. The learner must cite a *public* source for any
  specific claim about a specific company; otherwise the subject
  is miscategorised as a case study.
- **AI/ML-specific and still in flight** (highest-signal subject
  because the outcome is not yet obvious): the organisation-level
  decision to adopt the **NIST AI Risk Management Framework**
  (<https://www.nist.gov/itl/ai-risk-management-framework>) as the
  vocabulary for AI investment governance; the decision to invest
  in internal threat-modelling capacity organised around the
  **MITRE ATLAS** matrix (<https://atlas.mitre.org/>) and the
  **OWASP Machine Learning Security Top 10**
  (<https://owasp.org/www-project-machine-learning-security-top-10/>);
  the decision to invest in multi-year GPU reserved capacity for a
  training workload whose scale is not yet proven.

Still-in-flight subjects are the strongest choice because the
author's judgement — not hindsight — is what gets graded.

## 2. Worked answer or implementation

Below is a worked case study at the shape and depth the rubric
asks for. The subject is **a mid-sized organisation's decision to
commit to a 3-year reserved GPU capacity agreement for a training
workload whose scale forecast has two very different scenarios.**
The worked answer is a *template*; the graded answer is the
learner's own, with the learner's organisation's numbers in the
cells.

### 2.1 Subject and thesis (~1 paragraph)

> Over a 36-month horizon, the organisation faces a choice between
> (a) committing to a 3-year reserved GPU capacity agreement at a
> fixed discount against list price for the baseline portion of
> training spend, or (b) staying on on-demand pricing with no
> commitment. The thesis is that **a split commitment — reserved
> capacity for the baseline that is near-certain, on-demand for the
> variable portion that is not — captures most of the discount
> without carrying the full risk**, and that the commitment is
> defensible to the CFO because the reversibility clause caps the
> downside. The counterfactual is that the organisation pays the
> opportunity cost of an on-demand-only strategy, which compounds
> over the 3-year window.

The thesis is one sentence. Everything else exists to support it
or to name the conditions under which it would be withdrawn.

### 2.2 The decision criteria *at the time* (~1-2 pages)

Grade each criterion on whether the author is reasoning from
information that was available at the decision point, not
information that only became clear later.

| Criterion | What to look for | Evidence in this worked example |
|---|---|---|
| Baseline workload certainty | How much of current spend is on workloads that have been running continuously for >6 months and are unlikely to be cancelled? | <!-- research-pending: insert the organisation's actual baseline utilisation data for the trailing six months --> |
| Variable workload volatility | What is the standard deviation of monthly spend on the non-baseline workloads? | <!-- research-pending: insert the trailing twelve-month variance band --> |
| Vendor concentration risk | What fraction of training spend is with a single vendor? What is the cost of migrating off that vendor within the commitment window? | Worked example assumption: single cloud vendor; migration cost estimated at six person-months. |
| Reversibility | Does the contract allow early termination? At what penalty? Can the reserved capacity be re-sold or redirected? | Worked example assumption: contract permits unused reservations to be redirected to other workloads within the same vendor; no cash refund. |
| Price trend | Is the per-unit price of the committed resource moving up, down, or flat? Over the commitment window, does the fixed price look like a floor or a ceiling? | Public GPU pricing has trended down over the last three years; the commitment locks in today's price, which may become above-market by year three. |
| Depreciation and accounting treatment | Is this capex, opex, or pre-paid opex? What is the finance team's preference? | Reserved capacity is generally pre-paid opex; the CFO should sign off that the accounting treatment matches the budget line. |
| Alignment with the organisation's *business* trajectory | Is the ML strategy growing, flat, or being de-prioritised? | <!-- research-pending: cite the organisation's own public or internal multi-year strategy document --> |

Grading guidance: a case study that lists fewer than four
criteria, or that cites hindsight for any criterion, has missed
the shape of the exercise.

### 2.3 Counter-explanations the author considered

The strongest case studies name counter-explanations and dismiss
them with evidence, not with rhetoric. Illustrative:

- **"The discount is always worth taking."** The discount is only
  worth taking on the portion of the workload where utilisation is
  near-certain. A reservation on a workload at 40 % utilisation is
  a worse deal than on-demand.
- **"We can always re-negotiate."** The vendor's leverage is at
  its weakest when you have a credible alternative and at its
  strongest at renewal. A committed customer with no alternative
  has no leverage.
- **"We should wait for prices to fall further."** Every delay has
  an explicit opportunity cost — the discount not captured. State
  the cost of waiting; sometimes the right answer is to commit
  despite expected price falls, because the near-term saving is
  larger than the expected further fall.
- **"The CFO will reject any commitment."** CFOs do not reject
  committed capital; they reject *un-reasoned* committed capital.
  A memo with the reversibility clause, the two scenarios, and the
  break-even point is a memo a CFO can approve.

### 2.4 Transferable lesson (~1 paragraph)

The lesson for the learner's organisation: a multi-year commitment
is not a single number; it is a **portfolio** of commitments at
different reversibility levels. Separate the **near-certain
baseline** (commit long, capture the discount) from the
**variable upside** (stay on-demand, pay the premium for
optionality). The grading question in six months is not "did the
bet pay off" — it is "given what was knowable at the time, was
the reasoning sound?" Principal architects defend reasoning, not
outcomes.

### 2.5 Length and shape

| Section | Target length | Purpose |
|---|---|---|
| Subject and thesis | 1 paragraph | Force the author to compress the argument |
| Decision criteria at the time | 1-2 pages | The analytic load |
| Counter-explanations | ½ page | Prevents the case study from being self-serving |
| Transferable lesson | 1 paragraph | The reason this is a principal-level exercise, not a history essay |

Total: three to six pages. Longer submissions almost always
buried the trade-off.

## 3. Validation steps

A case study is validated by review, not by execution. Five
passes, in order:

1. **Hindsight test.** For each claim, ask "would the author have
   known this at the time?" Claims that only work with hindsight
   are rhetorical, not analytic. Rewrite or remove.
2. **Thesis test.** Cover the body and read only the thesis. Does
   it make a falsifiable claim? "Reserved capacity saves money"
   is not falsifiable in isolation. "Reserved capacity for the
   baseline portion saves the organisation more than the
   opportunity cost of reduced flexibility, under the assumption
   that the baseline stays within 20 % of today's level" is
   falsifiable — and gradable.
3. **Reversibility test.** For every commitment proposed, can the
   author name the *exit* — the clause, the penalty, the date?
   A case study of a commitment with no stated exit is a case
   study of a one-way door; the author should either accept that
   explicitly or redesign the commitment.
4. **Source test.** For every figure (price, utilisation, spend
   level), is there a public source (company blog, SEC filing,
   published tech report) or an explicit `<!-- research-pending: ... -->`
   marker? Un-sourced figures are not evidence; they read as
   invented, which the source policy forbids.
5. **Transfer test.** Can the learner apply the decision criteria
   to a *different* commitment the organisation is currently
   evaluating, and get a defensible recommendation out? If not,
   the criteria are too narrow to be a case study — they are a
   restatement of one specific deal.

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds for
revision, not partial credit.

- [ ] Subject, bet, and alternative-not-taken all named.
- [ ] Horizon stated as a concrete number of months or years.
- [ ] One-sentence thesis; it is falsifiable.
- [ ] At least four decision criteria that were *available at the
      time*, each with a public source or an explicit
      `<!-- research-pending: ... -->` marker.
- [ ] Reversibility analysis: the clause, the penalty, the date.
- [ ] At least two counter-explanations, each dismissed with
      evidence rather than rhetoric.
- [ ] Transferable lesson stated in terms the learner's own
      organisation can apply.
- [ ] Case study fits the three-to-six page budget.

A distinction-level submission additionally does one or more of
the following, though none are required to pass:

- [ ] Picks a still-in-flight subject (a commitment under active
      consideration in the learner's organisation, or a public
      bet whose outcome is not yet known), so the author's
      judgement is exposed rather than protected by hindsight.
- [ ] Includes a **break-even calculation** — the utilisation
      level or workload scale at which the commitment stops being
      the better deal — so the organisation can monitor it.
- [ ] Includes a dated **signal to withdraw** — "if monthly
      utilisation of the reserved capacity drops below N % for
      three consecutive months, we re-brief the sponsor" — so the
      bet is not a fire-and-forget commitment.
- [ ] Cross-references the memo shape in
      [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
      and the stakeholder map in
      [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
      so the case study is connected to a live decision apparatus,
      not freestanding.

## 5. Common mistakes

1. **Hindsight framing.** "They should have waited two more years
   for cloud GPU prices to fall." Prices fell; the decision in
   2022 had to be made on 2022 information. A case study that
   only works with hindsight will not transfer.
2. **Comparing today's conditions to yesterday's decision.** Cloud
   GPU pricing, model training costs, and reserved-capacity
   discounts move quickly. A good bet in 2020 can look bad in
   2026 because the inputs changed; the reasoning still has to be
   judged against the inputs at the time.
3. **Vendor-page numbers as evidence.** Vendors over-claim savings
   in their own case studies. Prefer the company's own engineering
   blog, SEC filings, or independent post-mortems; mark anything
   less with `<!-- research-pending: ... -->`.
4. **Counterfactual cherry-picking.** "If they had done X instead,
   they would have won." Most counterfactuals are post-hoc. State
   the counterfactual only if there is public evidence that the
   alternative was seriously considered at the time.
5. **No reversibility analysis.** A multi-year commitment with no
   exit is a strategy only if the organisation is sure; most
   organisations are not sure, and the case study should surface
   that.
6. **No transfer.** The learner can describe the decision in
   detail but cannot say what they would do with the same
   information. The transfer section is what separates a case
   study from a history essay.
7. **TCO ignores engineering time.** An "in-house" or "on-prem"
   option that requires N engineers to maintain is more expensive
   than the sticker price. If the case study compares managed vs
   self-hosted, engineering headcount belongs in the TCO.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "Case study" section there is the source of the rubric shape
  used here.
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) — the
  strategy memo that typically follows a case study when the bet
  is still live.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md)
  — principal-track design philosophy, including "strategy
  survives stakeholder rotation" and "capital allocation under
  deep uncertainty," both of which the case study must honour.
- [`../../mod-601-org-wide-architecture/SOLUTION.md`](../../mod-601-org-wide-architecture/SOLUTION.md)
  — the architectural shape that these multi-year investments
  fund.
- [`../../mod-602-industry-standards/SOLUTION.md`](../../mod-602-industry-standards/SOLUTION.md)
  — the standards-adoption cost component that frequently
  appears in a multi-year infrastructure case study.

### Official standards referenced in the worked answer

- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  "Govern" function covers the organisation's processes for
  deciding when and how to invest in AI capability, which is the
  altitude of this exercise.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Relevant when the bet is on an ML platform whose scope includes
  security controls.
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) —
  <https://atlas.mitre.org/>. Relevant when the bet includes
  internal threat-modelling capacity for ML workloads.
