## SOLUTION — exercise-02 strategy memo

> Read this *after* attempting the strategy memo. The memo is a
> single document — typically one to two pages — that a sponsor
> executive, including the CFO, could read, decide on, and sign
> in one sitting. The sections below are the memo's shape and the
> rubric graders will apply.

## 1. Solution overview

The strategy memo answers one question: **over a defined horizon,
what is the bet, and what does it cost us if we are wrong?** The
memo makes the recommendation, quantifies the cost of the
opposite recommendation, and lists the conditions under which it
would be revisited.

The memo is distinct from the case study in exercise 01. The case
study is retrospective; the memo is a live decision. A learner
should be able to hand the memo to a sponsor and the sponsor
should be able to approve, reject, or counter-propose without a
meeting.

A passing memo:

- states the bet in one sentence, with the horizon;
- shows the **current spend profile** so the reader can judge the
  proposal against where the money is going today;
- separates **near-certain baseline** spend from **variable
  upside** spend and makes a different commitment for each;
- includes a **two-scenario analysis** — what happens if the
  assumptions are right, what happens if they are wrong, and at
  what point the organisation learns which scenario it is in;
- includes a **reversibility clause** — what portion can be
  undone, by when, at what cost;
- attaches numbers wherever a claim implies them, each with a
  stated assumption; marks un-sourceable figures with
  `<!-- research-pending: ... -->` so the memo is not auto-mergeable
  until the author has done the work;
- is **signable**: the decision line is at the top, not buried.

## 2. Worked answer or implementation

Below is a worked memo at the shape and depth the rubric asks
for. The subject is **a split commitment for training compute
over the next 24 months**: a 3-year reserved-capacity agreement
for the baseline, on-demand for the variable upside. The worked
memo is a *template*; the graded memo is the learner's own, with
the learner's organisation's numbers in the cells.

### 2.1 Memo header

```
To:       [Sponsor executive, with CFO on the cc line]
From:     [Principal architect]
Date:     [YYYY-MM-DD]
Subject:  Multi-year training compute strategy — split commitment
Decision: Approve a 3-year reserved commitment for the baseline
          50 % of today's training spend; keep the variable
          portion on-demand.
```

The decision line is required. A memo without a decision line is
not a decision memo; it is a status update.

### 2.2 Context — current spend profile (≤ ½ page)

| Workload class | Trailing-12-month monthly average | Volatility (stdev / mean) | Commitment profile today |
|---|---|---|---|
| Training — baseline (production retraining) | <!-- research-pending: insert actual figure --> | <!-- research-pending: insert actual figure --> | On-demand |
| Training — variable (research, experimentation) | <!-- research-pending: insert actual figure --> | <!-- research-pending: insert actual figure --> | On-demand |
| Inference — production | <!-- research-pending: insert actual figure --> | <!-- research-pending: insert actual figure --> | Mixed |
| Inference — non-production | <!-- research-pending: insert actual figure --> | <!-- research-pending: insert actual figure --> | On-demand |

The table above is the conversation-opener. Without it, the memo
is making claims against a spend profile the reader cannot see.

### 2.3 The bet (~½ page)

> Over the next 24 months, we expect **baseline** training spend
> to stay within ±20 % of today's level. We expect **variable**
> training spend to grow but with high uncertainty. We propose a
> **3-year reserved commitment for the baseline portion** (50 %
> of today's training spend) and to keep the variable portion on
> on-demand pricing. The reserved commitment captures the vendor
> discount on the near-certain spend; the on-demand variable
> captures optionality on the uncertain spend.

The bet names the horizon, the quantity, the commitment shape,
and the division between near-certain and variable. A bet that
commits all of today's spend, or none, is not yet a principal-
architect bet.

### 2.4 Two-scenario analysis (~½ page)

| Scenario | Trigger | Effect on commitment | Effect on P&L |
|---|---|---|---|
| **Baseline holds, variable grows** | Steady-state production retraining; experimental work scales up | Reserved commitment runs at high utilisation; on-demand cost grows but is offset by capability growth | Discount captured on baseline; on-demand premium acceptable because it funds growth that was the reason for the ML programme |
| **Baseline drops** | Product shifts away from the current ML surface; retraining cadence falls | Reserved commitment stranded at low utilisation | Early-termination clause (§2.6) is exercised; sunk cost equals the pre-paid portion through the exit date |
| **Both grow sharply** | New product line adopts ML; variable workloads promoted to baseline | Reserved commitment fully utilised; on-demand spend grows faster than forecast | Memo is re-briefed at the mid-term review; additional reserved tranche is proposed if the growth is durable |

A memo with one scenario is advocacy. A memo with three
scenarios — including the one in which the author is wrong — is a
decision document.

### 2.5 Mid-term review (~¼ page)

> At month 12 — the mid-point of the first commitment year — the
> principal re-briefs the sponsor with trailing-12-month
> utilisation of the reserved capacity, trailing-12-month
> variable spend, and a go/no-go on whether to add a second
> reserved tranche.

A multi-year memo without a mid-term review is a fire-and-forget
commitment. Executives notice this and reject such memos.

### 2.6 Reversibility (~¼ page)

- **Early-termination clause.** The contract permits unused
  reservations to be redirected to other workloads within the
  same vendor at 60 days' notice; no cash refund.
  <!-- research-pending: confirm the specific vendor's current
  reservation flexibility; terms vary quarterly -->
- **Partial exit.** If baseline drops by more than 30 % for two
  consecutive quarters, the principal will re-brief the sponsor
  and propose either (a) redirecting the reservation to inference
  workloads, (b) absorbing the sunk cost and exiting, or (c)
  renegotiating the contract at the vendor's willingness.
- **Full exit.** Full exit requires the mid-term review to
  trigger the no-go clause and carries a sunk cost equal to the
  pre-paid portion through the exit date.

A memo without a reversibility clause is the one the CFO will
reject. Reversibility is not a weakness; it is what makes the
commitment defensible.

### 2.7 Vendor-concentration note (~¼ page)

The 3-year commitment increases our single-vendor concentration.
To preserve negotiation leverage at renewal (month 30), the memo
commits to:

- running at least one production workload on a second vendor
  during the final 12 months of the reservation window;
- maintaining a current price comparison against two named
  alternatives and reviewing it quarterly;
- requiring any extension of this commitment past month 36 to be
  a separate memo, not an auto-renewal.

A commitment that silently becomes an auto-renewal has lost the
discount that justified the original commitment.

### 2.8 Length and shape

| Section | Target length | Purpose |
|---|---|---|
| Decision line | 1 line | The sponsor can approve from this line alone |
| Context / spend profile | ½ page | Forces grounding in the current state |
| The bet | ½ page | The one-sentence thesis plus the quantity |
| Two-scenario analysis | ½ page | The analytic load |
| Mid-term review | ¼ page | Prevents fire-and-forget |
| Reversibility | ¼ page | The CFO's section |
| Vendor-concentration note | ¼ page | The leverage section |

Total: one to two pages. A longer memo lost the argument.

## 3. Validation steps

A strategy memo is validated by review, not by execution. Five
passes, in order:

1. **Decision-line test.** Cover the body of the memo and read
   only the decision line. Does it make a concrete recommendation
   that a sponsor can approve or reject? "Explore options" is not
   a decision; "approve a 3-year reservation for 50 % of today's
   spend" is.
2. **Numbers-with-assumptions test.** For each number in the
   memo, is the assumption explicit, and is the source either
   public or flagged `<!-- research-pending: ... -->`? Un-sourced
   numbers read as invented; the source policy forbids
   invention.
3. **Two-scenario test.** Does the memo describe what happens if
   the bet is wrong? A memo that only describes the upside is
   advocacy and will be — correctly — rejected by a competent
   CFO.
4. **Reversibility test.** Can the author state the clause, the
   penalty, and the date at which the commitment can be revisited?
   A commitment with no stated exit is a one-way door and must be
   labelled as such.
5. **Signability test.** Would a sponsor who has not been in any
   prior meeting be able to sign the memo? If the memo depends on
   prior conversations the sponsor was not in, the memo is
   incomplete.

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds for
revision, not partial credit.

- [ ] Decision line at the top.
- [ ] Current spend profile shown as a table, with trailing-12-
      month figures sourced or flagged.
- [ ] The bet stated in one sentence with a concrete horizon.
- [ ] The commitment separates near-certain baseline from
      variable upside.
- [ ] Two-scenario analysis covers *both* "we are right" and "we
      are wrong," with the trigger for each.
- [ ] Mid-term review is scheduled with a specific month.
- [ ] Reversibility clause names the exit terms and the
      penalties.
- [ ] Vendor-concentration note is present whenever the
      commitment increases concentration.
- [ ] Memo fits the one-to-two page budget.

A distinction-level memo additionally does one or more of the
following, though none are required to pass:

- [ ] Includes a **break-even utilisation level** — the
      percentage of reserved capacity at which the reservation
      stops being the better deal — so the organisation can
      monitor it monthly.
- [ ] Includes a **capex-vs-opex note** explicitly addressing the
      CFO's balance-sheet preferences, with the accounting
      treatment stated.
- [ ] Cross-references the stakeholder map in
      [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
      so the memo names who must sign off before the commitment
      can be executed.
- [ ] Explicitly addresses an executive "can we delay six
      months?" question with the quantified opportunity cost of
      delay.

## 5. Common mistakes

1. **"Everything will grow" assumption.** Leadership decisions to
   slow ML investment do happen; the memo should name the
   trigger under which the commitment would be scaled back. A
   memo that cannot survive a slowdown is a memo written for a
   bull market only.
2. **Single-vendor lock-in with no multi-vendor backup plan.**
   The discount you get from concentration becomes the leverage
   the vendor uses against you at renewal. The vendor-
   concentration note (§2.7) is not optional.
3. **No depreciation or accounting treatment.** Reserved capacity
   is effectively pre-paid; the accounting treatment matters to
   the CFO's balance sheet and to the organisation's headroom.
   A memo that omits this will be returned by finance.
4. **Reserved capacity for workloads with high uncertainty.**
   Reservations are cheap if utilised, expensive if not. Match
   the commitment level to the workload's certainty, not to the
   discount percentage.
5. **Treating "we don't know" as a reason to delay.** Every delay
   has an explicit cost — the discount not captured. State the
   cost of waiting; sometimes the right answer is to commit
   despite uncertainty, with a tight reversibility clause.
6. **Quantifying only the upside.** A memo that lists savings but
   not the sunk-cost exposure is one-sided and will be rejected.
   Balance both in the two-scenario analysis.
7. **No mid-term review.** A multi-year commitment with no
   scheduled re-brief is a fire-and-forget commitment. Finance
   does not approve fire-and-forget.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "Strategy memo" section there is the source of the five
  required elements (current spend, the bet, the two scenarios,
  reversibility, financial structure).
- [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md) — the
  case study whose decision criteria the memo applies to the
  learner's own organisation.
- [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md) — the
  stakeholder map that identifies which veto-holders must sign
  off before this memo can be executed.
- [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) — the
  roadmap that lays the memo's commitment onto the budgeting
  calendar.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md)
  — principal-track design philosophy, including "capital
  allocation under deep uncertainty."

### Official standards referenced in the worked answer

- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  "Govern" function covers resource allocation processes for
  AI systems, which is the altitude of this memo.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Referenced when the investment memo includes security controls
  on an ML platform.
- MITRE ATLAS — <https://atlas.mitre.org/>. Referenced when the
  memo funds internal threat-modelling capacity for ML
  workloads.
