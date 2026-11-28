## SOLUTION — exercise-02 strategy memo

> Read this *after* attempting the strategy memo. The memo is a
> single document — typically one to two pages — that a sponsor
> executive could read, decide on, and sign in one sitting. The
> sections below are the memo's shape and the rubric graders apply.

## 1. Solution overview

The strategy memo answers one question: **for this standard, do we
adopt now, wait, or ignore?** The memo makes the recommendation,
quantifies the cost of the opposite recommendation, and lists the
conditions under which the recommendation would be revisited.

The memo is distinct from the case study in exercise 01. The case
study is retrospective; the memo is a live decision. The learner
should be able to hand the memo to a sponsor and the sponsor should
be able to act on it — or disagree with it — without a meeting.

A passing memo:

- names the standard, its competitors, and the window of the
  decision;
- answers the three principal questions — durability, cost of not
  adopting, cost of adopting too early — in that order;
- states the recommendation as one of the three canonical shapes
  (adopt now / wait with revisit criteria / ignore);
- attaches numbers wherever a claim implies them, each with a
  stated assumption; marks un-sourceable figures with
  `<!-- source-pending: ... -->` so the memo is not auto-mergeable
  until the author has done the work;
- is signable: the sponsor can approve, reject, or counter-propose
  without needing more context.

## 2. Worked answer or implementation

Below is a worked memo at the shape and depth the rubric asks for.
The subject is **the NIST AI Risk Management Framework (AI RMF
1.0)** as the organisation-wide vocabulary for AI risk management.
The subject is chosen deliberately because the recommendation on it
is non-obvious: it is official (published by NIST at
<https://www.nist.gov/itl/ai-risk-management-framework>), it is
voluntary, and adoption cost is non-trivial.

### 2.1 Memo header

```
To:       [Sponsor executive]
From:     [Principal architect]
Date:     [YYYY-MM-DD]
Subject:  AI RMF adoption — recommendation and cost of inaction
Decision: Adopt, with a 12-month transition plan.
```

The decision line is required. A memo without a decision line is
not a decision memo.

### 2.2 Context (≤ ½ page)

- State of play: the organisation's AI risk vocabulary is currently
  ad hoc, with three different taxonomies in use across the data
  science, security, and compliance functions.
- External pressure: regulated customers and procurement
  questionnaires are increasingly asking "do you follow NIST AI
  RMF?" <!-- source-pending: cite the specific procurement
  questionnaires and when they began asking -->
- Alternatives considered: continue with the internal taxonomy,
  adopt a proprietary vendor framework, defer the decision pending
  further sector guidance.

The context section does not argue — it lays out the landscape so
the sponsor can judge whether the recommendation fits the landscape
the sponsor sees.

### 2.3 The three principal questions

#### Is this standard durable enough to bet on?

The signal-to-noise on NIST AI RMF 1.0:

| Signal | What to look for | Evidence |
|---|---|---|
| Authorship | Is the author's track record one of enduring frameworks? | NIST authored the Cybersecurity Framework (CSF), which became the default U.S. cyber-risk vocabulary. The AI RMF is the follow-on, released January 2023. |
| Independent implementations | Are multiple parties operationalising it? | Public resources include the NIST AI RMF Playbook and the Generative AI Profile. <!-- source-pending: current independent commercial or open-source tool implementations --> |
| Governance model | Is there a credible maintainer? | NIST maintains the framework and publishes updates via the AI RMF site. |
| Age | Has it survived at least one revision cycle? | Published 2023; a Generative AI Profile has since been added as a companion. |

Verdict: durable enough. The CSF analogy is load-bearing — if the
AI RMF follows the CSF's trajectory, early adopters will carry
lower translation cost later.

#### What does *not adopting* cost us?

- **Interop with regulated customers.** Procurement questionnaires
  are increasingly pre-formatted around the AI RMF's four functions
  (Govern, Map, Measure, Manage). Answering them from an internal
  taxonomy adds translation effort per deal.
  <!-- source-pending: average time per questionnaire under current
  taxonomy vs under AI RMF phrasing -->
- **Recruiting and onboarding friction.** Engineers and GRC staff
  entering the organisation are increasingly familiar with the AI
  RMF vocabulary. Internal taxonomy adds a training loop.
- **Translation cost at audit.** External auditors will frame
  questions in AI RMF terms; the organisation will spend audit
  cycles translating.

Order-of-magnitude estimate:
`<!-- source-pending: cost of translation-in-flight over the next
12 months at current deal cadence -->`

#### What does adopting *too early* cost us?

- **Framework-churn risk.** If the AI RMF is substantially revised
  before adoption stabilises, early tooling invested in Version 1.0
  phrasing may need rework.
- **Operational overhead.** Mapping existing risk registers to the
  AI RMF functions is a one-time cost estimated at
  `<!-- source-pending: engineer-weeks for a mapping exercise over
  the current risk register -->`.
- **Training cost.** Roll-out across data science, security, and
  compliance costs curriculum development and class time.

The recommendation accepts this cost because the standard's author,
cross-references, and trajectory indicate that the vocabulary is
stable enough for a 12-month commitment.

### 2.4 Recommendation

> **Adopt now, with a 12-month transition plan.** Publish a mapping
> between the current internal taxonomy and the AI RMF functions
> within 90 days. Require new risk entries to use the AI RMF
> vocabulary within six months. Deprecate the legacy vocabulary at
> month 12.

If the standard is not yet durable enough for the organisation, the
canonical alternative shapes are:

> **Wait.** The market has not yet picked between standard A and
> standard B. The cost of waiting is small; the cost of betting
> wrong is large. Re-evaluate at date D, triggered by signal S
> (e.g. "either standard crosses N independent production
> implementations").

> **Ignore.** The standard solves a problem the organisation does
> not have, or solves it worse than the current practice. Revisit
> only if condition C holds (e.g. "a major customer contractually
> requires it").

Every memo must pick one of the three shapes. "Explore" is not a
shape; it is a stall.

### 2.5 30 / 60 / 90 day commitments

A memo without dated commitments is advocacy, not strategy. Example:

| Horizon | Commitment | Owner |
|---|---|---|
| Day 30 | Publish internal taxonomy → AI RMF mapping | Head of AI governance |
| Day 60 | Train model-risk reviewers on the mapping | AI governance + L&D |
| Day 90 | Update new-risk intake to require AI RMF language | AI governance |

### 2.6 Length and shape

| Section | Target length | Purpose |
|---|---|---|
| Header + decision | 5 lines | Forces the author to commit |
| Context | ½ page | Landscape without argument |
| Three questions | 1 page | The analytic load |
| Recommendation | 1 paragraph | Signable commitment |
| 30/60/90 | ½ page | Converts strategy to action |

Total: one to two pages. If the memo is longer, the recommendation
is probably buried; cut.

## 3. Validation steps

A memo is validated by review, not by execution. Five passes:

1. **Decision-line test.** Read only the decision line at the top.
   Would a reasonable sponsor be able to approve, reject, or
   counter-propose on the strength of that one line? If not,
   rewrite.
2. **Three-question coverage test.** Confirm the durability, cost-
   of-inaction, and cost-of-premature-adoption questions are each
   answered — and that they are answered in that order. Memos that
   lead with cost always understate durability risk.
3. **Numbers-with-assumptions test.** For every dollar figure, hour
   estimate, or percentage, confirm an attached assumption. For
   every un-sourceable claim, confirm a `<!-- source-pending: ... -->`
   marker. The memo should not be auto-mergeable with un-sourced
   numbers in it.
4. **Sponsor cold-read test.** Hand the memo to a peer unfamiliar
   with the standard. Can they describe the recommendation and
   name the strongest counter-argument from the memo alone? If not,
   the argument is in the author's head, not on the page.
5. **Revisit-criteria test.** If the recommendation is "wait" or
   "ignore," confirm there is a named signal and date that would
   trigger re-evaluation. "Wait" without a trigger is "ignore
   forever."

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds for
revision.

- [ ] Memo has header with recipient, author, date, subject,
      decision line.
- [ ] Context section describes the landscape, does not argue.
- [ ] All three principal questions answered, in order.
- [ ] Recommendation is one of three canonical shapes (adopt now /
      wait with trigger / ignore with trigger).
- [ ] Every number has a stated assumption or a
      `<!-- source-pending: ... -->` marker.
- [ ] Dated 30/60/90 commitments with named owners.
- [ ] Memo is within the one-to-two page budget.
- [ ] If the recommendation is "wait" or "ignore," a revisit trigger
      is stated with a date or a measurable signal.

A distinction-level memo additionally does one or more of the
following, though none are required to pass:

- [ ] References adjacent standards it will co-adopt or deliberately
      *not* co-adopt (e.g. OWASP ML Top 10 and MITRE ATLAS alongside
      the AI RMF) and explains the shape of the combined
      vocabulary.
- [ ] Includes a **what would make us wrong** paragraph: the
      specific evidence that would retire the recommendation.
- [ ] Cross-references the architecture position in
      [`../../mod-601-org-wide-architecture/SOLUTION.md`](../../mod-601-org-wide-architecture/SOLUTION.md)
      so the standards bet is tied to the invariants it affects.

## 5. Common mistakes

1. **Adopt-because-it's-the-standard.** No quantification; no
   stated cost. The sponsor cannot sign it because it is not
   actually a bet, it is a slogan.
2. **"Wait" with no re-evaluation trigger.** Becomes "ignore
   forever," and the memo is useless as an artefact six months
   later. Every wait or ignore recommendation requires a dated
   trigger.
3. **Hacker-News volume as adoption signal.** Forum activity is a
   leading indicator at best. Pair it with a source like the CNCF
   survey, a vendor roadmap citation, or a procurement
   questionnaire sample before it counts as evidence.
4. **Point-estimate cost figures.** A six-month migration quoted
   as "$300k" with no assumption attached is a hostage to fortune.
   Every figure must declare the headcount, the hourly rate, or the
   workload it rests on.
5. **One-sided case.** A memo that never names the strongest
   counter-argument reads as advocacy. Graders will assume the
   counter-argument is strong and the author hid it.
6. **"We should explore adoption."** Exploration is not a decision.
   The memo must pick one of the three canonical shapes.
7. **Un-sourced metrics.** If a figure cannot be sourced to a public
   framework or a named internal measurement, mark it with
   `<!-- source-pending: ... -->`. The marker is the correct
   acknowledgement; silence about the source is a fail.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "strategy memo" section there is the source of the three-question
  shape used here.
- [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md) — the
  case study whose transferable lesson feeds the memo.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md) —
  principal-track design philosophy, including the "strategy
  survives stakeholder rotation" test.
- [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
  — financial framing for the cost-of-adoption and cost-of-inaction
  numbers.

### Official standards and projects referenced in the worked answer

- NIST AI Risk Management Framework (AI RMF 1.0) and Generative AI
  Profile — <https://www.nist.gov/itl/ai-risk-management-framework>.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE ATLAS — <https://atlas.mitre.org/>.
