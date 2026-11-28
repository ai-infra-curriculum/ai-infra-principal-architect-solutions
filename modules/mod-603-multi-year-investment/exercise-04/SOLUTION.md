## SOLUTION — exercise-04 roadmap

> Read this *after* attempting the roadmap. The deliverable is a
> one- to two-page roadmap — most of it a phase table — that lays
> the multi-year commitment onto the organisation's budgeting
> calendar. The sections below are the shape and the rubric
> graders will apply.

## 1. Solution overview

A multi-year investment roadmap is not a project plan. It is the
**cadence** at which a commitment lives inside the organisation's
annual budget cycle. The principal architect's job is to align
the commitment with the budgeting calendar, surface decision
points that finance must own, and build in the explicit
checkpoints at which the bet is re-evaluated.

The principal-level failure modes this roadmap guards against:

- a roadmap built on the engineering calendar (sprints,
  quarters) that collides with the finance calendar (annual
  budget, quarterly true-ups, contract renewals);
- a roadmap with no scheduled decision points, so the commitment
  runs to term by default even when the assumptions have
  shifted;
- a roadmap that treats the vendor as invisible — the vendor
  knows the renewal date, and so should the roadmap.

A passing roadmap:

- names the commitment, its scope (which workloads, which
  teams), and its horizon;
- lays out the canonical five-phase shape — **commit**, **deploy
  and migrate**, **mid-term review**, **next-year budget
  preparation**, **renewal or sunset** — each anchored to the
  fiscal calendar, not the engineering calendar;
- gives each phase an **entry criterion** (what must be true to
  start it) and an **exit / kill criterion** (what would trigger
  pausing, renegotiating, or reversing it);
- names the artefacts the phase produces, so a reviewer knows
  what "mid-term review complete" actually looks like;
- names the **utilisation and spend metrics** the phase is
  measured against, so the commitment is monitored rather than
  forgotten.

The roadmap is *not* a Gantt chart with named sprints. It is a
quarter-granularity cadence document. If the dates are week-
level, the altitude is wrong.

## 2. Worked answer or implementation

Below is a worked roadmap at the shape and depth the rubric asks
for. The subject is the split-commitment memo in
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md): a
3-year reserved GPU capacity agreement for the baseline portion
of training spend, with the variable portion on on-demand. The
worked roadmap is a *template*; the graded roadmap is the
learner's own.

### 2.1 Context header

```
Commitment:   3-year reserved GPU capacity (baseline 50 %)
Scope:        Production retraining workloads; experimental
              workloads remain on-demand
Horizon:      Months 0 - 36 from contract execution
Fiscal anchor: FY[N] close -> commitment executes in Q1 of FY[N+1]
```

The header anchors the commitment to the fiscal year, not the
engineering quarter. A roadmap that cannot name its fiscal
anchor is unanchored.

### 2.2 Phase table

| Phase | Months | Entry criterion | Exit / kill criterion | Artefacts | Metrics |
|---|---|---|---|---|---|
| **1. Commit** | 0 - 3 | Memo (`exercise-02`) approved; stakeholder sign-offs (`exercise-03`) in hand; vendor contract signed | Vendor contract terms acceptable to procurement and legal | Executed contract; internal commitment record; FP&A entry in the operating plan | n/a (phase gate) |
| **2. Deploy and migrate** | 3 - 9 | Reserved capacity available; migration owner assigned | Baseline workloads running on reserved capacity at target utilisation | Migration plan; workload-to-capacity map; cutover log | Utilisation of reserved capacity (target: ≥ 80 % by month 9) |
| **3. Mid-term review** | 12 - 13 | Trailing-12-month utilisation data available; variable spend trend measurable | Go/no-go on adding a second reserved tranche; re-brief sponsor | Mid-term review document; updated scenario analysis; sponsor sign-off on direction | Utilisation; variable spend vs forecast; vendor pricing comparison |
| **4. Next-year budget preparation** | 18 - 21 | Mid-term review complete; next-fiscal-year budget process open in FP&A | Next-year budget submission includes the commitment line and its forecasted change | Next-year budget input memo | Projected utilisation; projected variable spend; alternative-vendor price comparison |
| **5. Renewal or sunset preparation** | 27 - 33 | Vendor renewal date within 9 months; alternative-vendor comparison current | Decision to renew, re-shape, or sunset is in writing before month 33 | Renewal / sunset memo; refreshed stakeholder map; multi-vendor comparison | Trailing utilisation; renewal price; alternative-vendor price |

A phase table with no entry or exit criteria is a timeline, not
a roadmap. The criteria are what make it a plan.

### 2.3 Fiscal-calendar overlay

```
Commitment timeline (months 0 - 36):

Q1  Q2  Q3  Q4  Q5  Q6  Q7  Q8  Q9  Q10 Q11 Q12
|   |   |   |   |   |   |   |   |   |   |   |
C-->D--------M-------B-----------------R--->
                                            ^
                                            vendor renewal /
                                            sunset decision

C = Commit            D = Deploy & migrate
M = Mid-term review   B = Next-year budget prep
R = Renewal / sunset preparation
```

Compare this against the **organisation's fiscal calendar**. The
mid-term review must land before the next-year budget cycle
opens; the renewal preparation must start no later than 9 months
before the contract term ends, or vendor leverage has shifted
decisively away from the organisation.

### 2.4 Decision gates owned by finance

Finance, not engineering, owns three decision gates. Name them
explicitly:

| Gate | Owner | What finance must approve |
|---|---|---|
| Commitment execution (end of Phase 1) | CFO or delegated signatory | The contract shape, the accounting treatment, the balance-sheet exposure |
| Mid-term direction (Phase 3) | Sponsor plus finance business partner | Whether to add a second reserved tranche, hold, or begin partial exit |
| Renewal / sunset (Phase 5) | CFO plus procurement director | The renewal price, the alternative-vendor comparison, and the multi-vendor leverage posture at renewal |

A roadmap that does not name finance's owned gates will be
rejected as an engineering-only plan.

### 2.5 Metrics that must be in the monthly dashboard

- **Utilisation of reserved capacity** (target: ≥ 80 %).
- **Variable spend vs forecast** (trailing three months).
- **Vendor concentration** (share of total compute spend with
  the primary vendor).
- **Break-even utilisation** from the memo: the level at which
  the reservation stops being the better deal; if utilisation
  drops below this level for two consecutive quarters, Phase 3
  is triggered early.

A commitment that is not surfaced in a monthly dashboard is a
commitment that drifts silently.

### 2.6 Length and shape

| Section | Target length | Purpose |
|---|---|---|
| Context header | 5 lines | Fiscal anchor made explicit |
| Phase table | ½-1 page | The analytic load |
| Fiscal-calendar overlay | ¼ page | Visual anchoring to the budgeting cycle |
| Finance-owned decision gates | ¼ page | Prevents engineering-only framing |
| Dashboard metrics | ¼ page | Makes monitoring concrete |

Total: one to two pages.

## 3. Validation steps

A roadmap is validated by review, not by execution. Five passes,
in order:

1. **Fiscal-anchor test.** Is the roadmap anchored to a named
   fiscal year, and do the phase gates align with the budgeting
   calendar? A roadmap anchored to "Q1 2027" but silent on which
   fiscal year that is cannot be reviewed by finance.
2. **Entry-and-exit test.** For every phase, does the roadmap
   name both an entry criterion and an exit / kill criterion?
   Phases with no exit criterion run to term by default; this is
   the main failure mode the mid-term review is designed to
   prevent.
3. **Decision-gate ownership test.** Does the roadmap name
   finance (CFO, FP&A, procurement) as the owner of at least
   three gates? A roadmap whose gates are all owned by
   engineering is not a multi-year-investment roadmap.
4. **Renewal-date test.** Is the vendor renewal date named, and
   is the renewal-preparation phase scheduled at least 9 months
   before it? Renewing a multi-year commitment from a weak
   leverage position is the single most common roadmap failure.
5. **Dashboard test.** Are the metrics the roadmap commits to
   measurable in the existing cost-and-utilisation tooling, or is
   there a plan to add them during Phase 2? A roadmap whose
   dashboard is theoretical is a roadmap that will go dark after
   month 6.

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds for
revision.

- [ ] Commitment, scope, horizon, and fiscal anchor stated in a
      five-line context header.
- [ ] Phase table covers all five phases — commit, deploy and
      migrate, mid-term review, next-year budget preparation,
      renewal or sunset.
- [ ] Each phase has an entry criterion and an exit / kill
      criterion.
- [ ] Each phase names its artefacts and its metrics.
- [ ] Finance-owned decision gates are explicitly listed,
      including the renewal gate.
- [ ] Vendor renewal date is named; renewal preparation starts
      at least 9 months earlier.
- [ ] A monthly dashboard is defined — at minimum: utilisation,
      variable spend vs forecast, vendor concentration,
      break-even utilisation.
- [ ] Roadmap fits within the one-to-two page budget.

A distinction-level roadmap additionally does one or more of the
following, though none are required to pass:

- [ ] Includes an **early-trigger clause** — the metric level at
      which Phase 3 is pulled forward rather than waiting for
      month 12.
- [ ] Identifies **budget-cycle collisions** — the specific
      moments when the engineering calendar and the finance
      calendar conflict — and names the resolution.
- [ ] Cross-references the stakeholder map in
      [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
      so the roadmap's gates are tied to named approvers, not
      departments.
- [ ] Includes a **multi-vendor leverage check** running
      continuously through the final 12 months before renewal.

## 5. Common mistakes

1. **Engineering-calendar roadmap.** The phases are labelled
   "Q1," "Q2" of the engineering year, not of the fiscal year.
   The mid-term review lands after the next-year budget has
   been closed; finance has no way to feed the roadmap's output
   back into the budget.
2. **No contract decision points.** The vendor knows the
   renewal date; the roadmap does not. Renewal arrives with the
   organisation unprepared, and the vendor has leverage.
3. **No utilisation metrics.** A reserved commitment without
   ongoing utilisation tracking is a slow budget bleed. The
   dashboard is not optional; it is the whole point of making
   the roadmap in the first place.
4. **Entry criteria without exit criteria.** Each phase can be
   started but not stopped; the commitment runs to term by
   default. The exit criterion is what lets the organisation
   course-correct.
5. **Mid-term review without a quorum.** If the mid-term review
   is scheduled but the finance business partner is not named
   as an attendee, the review is engineering navel-gazing.
   Finance must be in the room.
6. **Dashboard metrics the organisation cannot measure.** The
   roadmap commits to a metric the existing tooling cannot
   produce; the metric quietly disappears after month 2. Either
   fund the tooling or choose metrics the organisation can
   already produce.
7. **No renewal-preparation phase.** The roadmap ends at month
   36 — exactly when renewal negotiations should be peaking.
   Renewal preparation must start no later than month 27.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "Roadmap" section there is the source of the quarterly cadence
  requirements used here.
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) — the
  memo whose commitment this roadmap carries.
- [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md) — the
  stakeholder map that names the approvers at each decision
  gate.
- [`../exercise-05/SOLUTION.md`](../exercise-05/SOLUTION.md) — the
  executive presentation that presents this roadmap to the
  sponsor.
- [`../../mod-605-tech-debt-modernization/SOLUTION.md`](../../mod-605-tech-debt-modernization/SOLUTION.md)
  — adjacent discipline on sequencing multi-year change without
  crashing the business.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md)
  — principal-track design philosophy, including "capital
  allocation under deep uncertainty."

### Official standards referenced in the worked answer

- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  "Manage" function covers the lifecycle controls for AI
  investments, including the monitoring cadence used in this
  roadmap.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Referenced when the migration phase includes security-control
  deployment on the funded ML platform.
- MITRE ATLAS — <https://atlas.mitre.org/>. Referenced when the
  roadmap funds internal threat-modelling capacity whose
  deliverables are the ATLAS case-study submissions.
