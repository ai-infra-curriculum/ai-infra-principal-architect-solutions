# SOLUTION — exercise-02 Tech-Debt Strategy Memo

> Read this *after* drafting your own memo. The paired learner prompt
> lives in the sibling learning repo at
> `lessons/mod-605-tech-debt-modernization/exercises/exercise-02-strategy-memo.md`.

Module context: see [`../SOLUTION.md`](../SOLUTION.md) §"Strategy memo
(exercise 02)" for the altitude, the worked carrying-cost example,
and the three named failure modes (listing every annoyance as debt,
no do-nothing option, conflating preference with debt).

## 1. Solution overview

The deliverable is a **2–4 page portfolio memo** addressed to an
executive sponsor that:

1. **Inventories** the 10–20 biggest tech-debt items in the scope
   (not every annoyance — only items above a stated carrying-cost
   threshold).
2. For each item, states **carrying cost, retirement cost, interest
   rate, and optionality cost** in a uniform table row.
3. **Recommends** the 2–3 items to pay down this cycle, 1–2 to
   explicitly *not* pay down, and the one item that is "not debt"
   (i.e. the right choice that looks like debt).
4. Shows a **do-nothing baseline** so the sponsor sees the counterfactual.

A passing memo makes the recommendation **portfolio-shaped**: the
three items chosen for retirement are chosen *as a portfolio*, not
because each is the highest-interest item in isolation. A failing
memo is a wishlist with cost estimates.

The memo is where the module's core claim — tech debt is a portfolio
of financial liabilities, not a code-cleanliness complaint — becomes
load-bearing. Every row of the inventory names a number that a CFO
would recognize (see [`../SOLUTION.md`](../SOLUTION.md) §"What this
module is really teaching," item 1).

For AI-infrastructure portfolios, the inventory must also carry at
least one **governance-shaped** row (model inventory gap, missing
evaluation lineage, drift-monitoring gap) traced to a NIST AI RMF
function (see `nist-ai-rmf`). AI portfolios that only list
code/infrastructure debt systematically under-report their highest
interest-rate items.

## 2. Worked answer or implementation

### 2.1 Memo skeleton

Use this five-section skeleton in the stated order. Deviating from
the order is almost always a sign of narrative weakness — the memo
is not the right place to be inventive about structure.

1. **Position statement.** Two sentences, top of the memo:
   > "We are carrying \[$X\]M/year in tech-debt interest across
   > \[N\] items. This memo recommends paying down \[M\] items this
   > cycle at a one-time cost of \[$Y\]M, reducing carry to
   > \[$Z\]M/year within \[T\] months."
2. **Inventory table** (§2.2 below).
3. **Recommendations** (§2.3 below).
4. **Do-nothing baseline** (§2.4 below).
5. **Open questions for the sponsor** — explicit, numbered. Three
   questions, no more.

### 2.2 Worked inventory table

The inventory table is the heart of the memo. Every row has the
same six columns, filled in the same way, so the sponsor can scan
the table and compare rows at a glance.

| # | Item | Carrying cost (y) | Retirement cost | Interest rate | Optionality cost (what this blocks) |
|---|---|---|---|---|---|
| 1 | Hand-rolled deploy orchestration | ~$2.0M (2 eng FTE on deploy debugging) | ~$4.0M (1 team, 9 mo) | **50%** | Blocks weekly release cadence; blocks zero-downtime rollbacks. |
| 2 | Monolithic feature-flag service | ~$0.5M (1 eng half-time) | ~$6.0M (platform team rebuild) | **8%** | Blocks safe experimentation at scale. |
| 3 | Legacy ORM in checkout path | ~$1.2M (incident / performance) | ~$3.5M (rewrite + migration) | **34%** | Blocks subsecond p99; blocks regional cutover. |
| 4 | Dual auth stack (OIDC + legacy) | ~$0.8M (security + support) | ~$2.5M (migration campaign) | **32%** | Blocks SSO vendor consolidation; blocks audit scope reduction. |
| 5 | Shared Jenkins fleet | ~$0.4M (platform maintenance) | ~$3.0M (migrate to managed CI) | **13%** | Mostly cosmetic — team prefers newer CI. |
| 6 | Python 2 worker fleet (last ~5%) | ~$0.3M (patching + security) | ~$1.5M (final 5% migration) | **20%** | Blocks removing Python 2 security compensating controls. |
| 7 | Hand-maintained model registry | ~$0.6M (eng + risk) | ~$1.8M (adopt managed registry) | **33%** | Blocks eval-set lineage (NIST AI RMF Measure gap); blocks audit response SLAs. |
| 8 | Ad-hoc training-data access | ~$0.5M (security + eng) | ~$2.2M (data platform integration) | **23%** | Blocks row-level lineage; blocks ATLAS-aligned data-poisoning controls. |
| 9 | "Temporary" customer-data denormalization | ~$0.9M (bug tail + support) | ~$4.0M (re-normalization + backfill) | **23%** | Blocks regional tenant isolation. |
| 10 | Vendor-locked message bus | ~$0.3M (license) | ~$5.0M (migration) | **6%** | Blocks multi-cloud exit option. |

**How to read this table:**

- **Carrying cost** is expressed in dollars-equivalent per year.
  Translate engineer time at a fully-loaded rate the finance
  partner already recognizes.
- **Retirement cost** is one-time, inclusive of migration cost,
  parallel-running cost, and expected overrun. The module warns
  that initial estimates run ~2–3× too low (see
  [`../SOLUTION.md`](../SOLUTION.md) §"Case study" failure modes);
  the memo should already carry that multiplier.
- **Interest rate** = carrying ÷ retirement. The intuition: anything
  above ~30% is urgent, 15–30% is next cycle, below 10% is a carry.
  Treat the thresholds as defaults, not laws.
- **Optionality cost** is what the debt *prevents* — the thing that
  makes a 6% interest item still worth paying down if it is
  blocking a strategic bet.

The worked numbers above are plausible but illustrative; a real
memo must either tie each row to a documented source (incident
cost, hiring-cost analysis, finance partner's engineer-rate table)
or flag the row with a clearly-labeled source-pending note on that
row.

Source note on the worked table: the dollar-value columns above
are drawn from the module solution's worked example and are not
indexed to any specific organization. Real memos must substitute
org-specific numbers before presenting.

### 2.3 Recommendations

A worked recommendation block, three items in, one item explicitly
out, one item explicitly re-classified:

> **Pay down this cycle:**
>
> - **Item 1 (deploy orchestration).** Carrying cost dwarfs
>   retirement cost (~50% interest). The retirement is a
>   well-scoped team-sized bet. Do this first.
> - **Item 3 (legacy ORM in checkout).** 34% interest and the
>   optionality cost is the subsecond-p99 program, which is on
>   this year's exec-committed objectives. Blocking that program
>   makes this a forced move regardless of interest.
> - **Item 7 (hand-maintained model registry).** 33% interest,
>   but the deciding factor is the NIST AI RMF Measure-function
>   gap it creates (see `nist-ai-rmf`): we currently cannot
>   produce eval-set lineage in response to an audit. Retiring
>   it collapses an unbounded compliance tail.
>
> **Do *not* pay down this cycle:**
>
> - **Item 2 (monolithic feature-flag service).** 8% interest.
>   The carry is uncomfortable but affordable, and the
>   retirement is a 2-team, multi-quarter investment that would
>   crowd out items 1, 3, and 7. Reclassify as "monitor"; revisit
>   next cycle.
> - **Item 10 (vendor-locked message bus).** 6% interest, and
>   the optionality cost (multi-cloud exit) is a bet we have not
>   taken. Pay the carry.
>
> **Re-classified as not debt:**
>
> - **Item 5 (shared Jenkins fleet).** On examination, the only
>   argument for retiring it is team preference. Carry is low,
>   retirement is high, no strategic blocker. This is preference,
>   not debt (see [`../SOLUTION.md`](../SOLUTION.md) §"Common
>   failure modes," item 3).

Three recommendations is the right density. Two reads as
under-ambitious; four reads as over-ambitious given the module's
warning that modernization projects routinely take 2–3× their plan.

### 2.4 Do-nothing baseline

> If this memo is not approved, we will carry ~$7.5M/year in
> known interest across these 10 items (gross, before the
> re-classification of Item 5). Carry grows ~15–20%/year because
> the carrying cost of unaddressed items compounds: deploy
> failures increase the backlog on the deploy team, which
> increases the carrying cost of Item 1. We also absorb the
> optionality cost: no subsecond-p99 program (Item 3), no model
> registry audit readiness (Item 7), no safe Python 2
> decommission (Item 6). This is the status quo; it is survivable
> for one more cycle but reduces our ability to commit to new
> strategic work.

The do-nothing baseline is not optional. The module calls this out
by name (see [`../SOLUTION.md`](../SOLUTION.md) §"Common failure
modes" for the strategy memo). A memo without a baseline cannot be
evaluated as a decision; it can only be evaluated as a wishlist.

## 3. Validation steps

Self-check a draft against seven criteria before submitting:

1. **Threshold check.** Is there an explicit carrying-cost
   threshold below which items were excluded? A memo with 30 items
   and no threshold is almost always too broad.
2. **Column discipline.** Every row has all six columns filled.
   Missing cells either get a number, an explicit source-pending
   tag, or an explicit "n/a — see §X."
3. **Interest-rate sanity.** No row has an interest rate above 100%
   without a one-sentence explanation. Above 100% means retirement
   pays for itself in under a year — real but rare.
4. **Recommendation count.** 2–4 items recommended for paydown.
   Outside that band, re-examine; either you are hiding tradeoffs
   or you are under-ambitious.
5. **Do-nothing baseline present and quantified.**
6. **Reclassification present.** At least one item in the inventory
   is examined and *not* classified as debt. The absence of this
   discipline is the single easiest tell that the author is
   listing preferences.
7. **Governance row present (AI memos).** At least one row traces
   to a NIST AI RMF function or an ATLAS-aligned risk. Absence
   signals the AI-governance surface has not been audited.

Exec-readiness checks (ask a reviewer who is not a principal
architect to answer these from the memo alone):

- What does the memo cost, and what does it save?
- Which three items get paid down, and in what order?
- What are we deliberately *not* doing, and why?
- What breaks if the memo is not approved?

A memo a non-architect cannot answer those four questions against
is not exec-ready.

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes; ≤ 8 fails.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **Portfolio framing** | Items listed, not compared. | Carrying costs stated. | Full interest-rate table. | Interest rates + optionality costs + explicit reclassification of at least one item. |
| 2 | **Threshold discipline** | No threshold; 30+ items. | Threshold implied by inventory size. | Threshold stated. | Threshold stated + items excluded are listed for transparency. |
| 3 | **Recommendation quality** | Only "pay down X." | Pay down + do-nothing baseline. | Pay down + do-nothing + items *not* paid down, defended. | As above, plus one item reclassified as not debt. |
| 4 | **Do-nothing baseline** | Missing. | Qualitative only. | Quantified total carry. | Quantified total carry + compounding dynamics + optionality cost to the baseline. |
| 5 | **Exec legibility** | Reads as engineer-to-engineer. | Numbers present but buried. | Position-statement opening + clean table + 2–4 recommendations. | As above, plus the memo would survive a CFO question on any single row's carrying-cost method. |

Automatic cap: inventing dollar values with no source and no
source-pending tag caps the memo at 8. The module and this
packet are explicit that invented facts block auto-merge.

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) and from grader
experience:

1. **Listing every annoyance as debt.** The memo loses focus and
   the sponsor loses trust. Set a threshold.
2. **No do-nothing option.** The memo cannot be evaluated against
   anything. Always include the baseline.
3. **Conflating preference with debt.** "We should use Rust instead
   of Python" is not debt. Reclassify at least one such item in
   every memo for transparency.
4. **Carrying cost without a method.** "Deploy is painful" is a
   feeling; "deploy debugging consumes ~2 FTE/year, measured by
   on-call ticket categorization over the last two quarters" is a
   method. Every carrying-cost column should have a method one
   click away, even if the method lives in an appendix.
5. **Retirement cost without the 2–3× buffer.** Initial estimates
   of modernization effort are consistently low (module solution's
   named recurring finding). A memo that uses the raw team
   estimate is understating the retirement cost.
6. **Optionality cost missing.** Interest rate alone doesn't
   justify Item 7 (model registry). Optionality cost does. A memo
   that omits optionality cost cannot defend low-interest items
   that are strategically load-bearing.
7. **No governance row (AI memos).** The highest-interest items in
   a mature AI stack are frequently governance-shaped (NIST AI RMF
   Govern/Measure gaps, OWASP ML Top 10 exposure, ATLAS-threat
   coverage). A memo that omits them under-reports the portfolio.

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) — the
  authoritative rubric; the worked carrying-cost example in
  §"Strategy memo" is the direct lineage for the inventory table
  above.
- Related exercises:
  - [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md)
    — case study grounding for the carrying-cost framing.
  - [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
    — stakeholder map that this memo will be presented into.
  - [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
    — roadmap that sequences the recommendations in §2.3.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. Use the
  four functions (Govern, Map, Measure, Manage) to audit for
  governance debt that pure-engineering inventories miss.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>. Use to
  classify adversarial-threat-model debt items.
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Security-side checklist for any ML/data-pipeline debt row.
- Related modules:
  - [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
    — financial framing that the carrying-cost method should
    inherit.
  - [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
    — the coalition that must approve this memo.
