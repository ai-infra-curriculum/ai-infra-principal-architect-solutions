# SOLUTION — exercise-01 Modernization Case Study

> Read this *after* you have drafted your own case study. The paired
> learner prompt lives in the sibling learning repo at
> `lessons/mod-605-tech-debt-modernization/exercises/exercise-01-case-study.md`.
> This file is a worked example and grading rubric; it is not the
> prompt itself.

Module context: see [`../SOLUTION.md`](../SOLUTION.md) §"Case study
(exercise 01)" for the altitude at which this exercise is graded and
the failure modes the module explicitly calls out (survivorship bias,
underestimating duration, missing the business-continuity story).

## 1. Solution overview

The deliverable is a **3–5 page written case study** of one real
modernization effort — successful, failed, or deliberately-declined —
that extracts four things:

1. the **trigger** (what forced the organization off the status quo);
2. the **strategy** (strangler fig, big-bang rewrite, parallel build,
   or deliberate non-modernization);
3. the **business-continuity story** (how revenue, feature velocity,
   and incident posture held up while the migration ran);
4. the **transfer** (what a principal architect in a different org
   should borrow, and what not to copy).

It is a **portfolio argument**, not a war story. A passing case study
survives the grading question "what would you have done differently
with the same information at the same time, and why?" A failing case
study reads as narration: "then they did X, then Y, then Z," with no
decision structure.

The study is also the place where learners first exercise the
module's core framing: tech debt as a **portfolio of financial
liabilities** with carrying cost, retirement cost, and optionality
cost (see [`../SOLUTION.md`](../SOLUTION.md) §"What this module is
really teaching"). A case study that never names a carrying cost is
not operating at principal altitude.

For AI-infrastructure case studies specifically, the NIST AI Risk
Management Framework's four functions (Govern, Map, Measure, Manage)
give a useful audit spine for distinguishing *technical* debt from
*governance* debt — model registry cruft, drift monitoring gaps, and
evaluation-set rot are governance-shaped debt, and the modernization
story has to carry those forward (see `nist-ai-rmf`).

## 2. Worked answer or implementation

### 2.1 Candidate list (pick exactly one)

The module names five canonical candidates:

- **Twitter: Rails → Scala / JVM services.** A long multi-year
  decomposition initially framed around search latency and later
  expanded to timelines and ingest. Public characterization in
  engineering blog posts and conference talks. Pin specific year
  ranges and quoted latency improvements against the original
  Twitter Engineering blog posts before citing them.
- **LinkedIn: monolith → services.** A multi-year decomposition
  famously described by LinkedIn engineering as taking "over a
  decade," paired with Project Inversion (an internal reliability
  push) as a prerequisite. Confirm dates, headcount, and the
  specific "Inversion" timeline against LinkedIn Engineering
  publications before citing.
- **Stack Overflow: deliberate non-modernization.** The company
  famously ran a monolithic .NET / SQL Server stack long past the
  point most peers had decomposed, and their engineering blog is
  the public record of that choice. Before citing headline infra
  numbers (server counts, p95s), reread the current state of the
  Stack Overflow architecture posts; those numbers have drifted
  over the years.
- **A failed Kubernetes "migration for its own sake."** Common
  pattern — an org spends 18–24 months moving workloads into
  Kubernetes expecting ops-cost reduction, ends up carrying both
  the legacy stack and a new platform team. Cite this as an
  archetype with a named public post-mortem (e.g. a Dropbox,
  DoorDash, or similar public write-up) or label it clearly as a
  synthesized archetype.
- **An AI/ML-specific example from the learner's own org.** Model
  registry migration, feature-store cutover, or training-data
  lineage reconstruction are all first-class AI tech-debt targets
  and often map more cleanly to a principal's day-to-day than the
  famous generalist examples.

Pick **one**. A case study that compares three cases at surface level
grades worse than a case study that goes deep on one.

### 2.2 Worked structural outline

Use a six-section structure. Each section is 1–3 paragraphs; the
total stays under ~2,500 words.

#### §1 — System before modernization (≤1 page)

- What the system did (user-visible behavior, not component names).
- Who owned it and how old it was.
- The three most load-bearing design decisions and when they were
  made.
- The one or two decisions that in retrospect were the source of
  the debt.

A sharp §1 answers: *what did the original architects get right that
made this system last long enough to need modernizing?* A case study
that opens with "it was bad" loses credibility. Load-bearing systems
are load-bearing because someone made good decisions once.

#### §2 — The trigger

Every real modernization has a trigger. The trigger must be named
concretely. Typical shapes:

- **A specific outage** that made the carrying cost visible.
- **A hiring wall** — the team could no longer recruit against the
  stack.
- **A business lock-in** — a new product bet required a capability
  the legacy system could not provide (and could not be extended to
  provide without the cost of a rewrite).
- **An external deadline** — a vendor EOL, a regulatory change, or a
  compliance finding.
- **A strategic re-platforming** — e.g. cloud migration, on-prem
  consolidation, or AI stack unification.

For AI-infrastructure case studies, legitimate triggers also include
**governance triggers** — a NIST AI RMF "Govern" function gap
(missing model inventory, missing eval provenance) that regulators,
auditors, or internal risk partners flagged, or a MITRE ATLAS
threat-model gap that a red team or adversary surfaced (see
`mitre-atlas`).

The failure mode here is a diffuse trigger: "we felt we should
modernize." That is not a trigger. The grader reads diffuse-trigger
case studies as projects that will stall the first time budget gets
tight — which the module explicitly flags as the common ending
(see [`../SOLUTION.md`](../SOLUTION.md) §"Common mistakes graders
see," item 2).

#### §3 — The strategy

Four strategies, pick one and defend it:

| Strategy | When it fits |
|---|---|
| **Strangler fig** | Default for any system with live users. New writes/reads move to the new system behind a façade; the legacy shrinks. |
| **Parallel build** | When the legacy must stay fully functional until cutover (regulated domains, offline systems). More expensive but lowest-risk. |
| **Big bang** | Only legitimate when the system is small *and* the legacy stack is genuinely unsupportable (vendor bankruptcy, hardware EOL). |
| **Deliberate non-modernization** | When the carrying cost is below the retirement cost's interest. Must be defended in writing with the carry math. |

Name the strategy the case subject chose, *and* name the alternatives
they rejected. A case study with only one strategy named is
incomplete — the grader cannot tell whether the subject chose well
or chose first.

#### §4 — The business-continuity story

This section is the single most predictive signal of a passing
submission.

Answer three questions:

1. **What was still shipping to users during the migration?** Zero
   feature delivery during a multi-year modernization is the
   hallmark of a project that lost its political cover and will be
   cancelled.
2. **How did incident posture change during the overlap period?**
   Running two systems is strictly worse than running one until the
   legacy is decommissioned. The case must either show incident
   count holding flat (good) or acknowledge it got worse during
   overlap (honest, usually also good).
3. **How was the carrying cost measured?** If the case has no
   baseline measurement, it fails the grader's instrumentation
   check — modernization cannot be shown to have worked without a
   before/after number.

#### §5 — The outcome

A worked outcome paragraph:

> The legacy system was decommissioned in \[quarter\]. Carrying
> cost dropped from \[baseline\] engineer-weeks/quarter to \[final\]
> engineer-weeks/quarter — a \[X%\] reduction. One new capability
> (\[example\]) shipped in \[months\] that was previously estimated
> at \[months before migration\]. The migration overran its initial
> timeline by a factor of \[N\]; the overrun was concentrated in
> the long-tail decommission phase.

Honest outcomes include overruns. A case study where the
modernization came in exactly on schedule is either lying or the
case is too small to be instructive.

#### §6 — Transfer

The transfer section is what a peer principal architect walks away
with. Two parts:

- **What this case teaches that generalizes.** One to three
  principles, each stated as a conditional: "If your org has
  \[property\], then \[principle\]." Unconditional principles are
  almost always wrong.
- **What does *not* transfer.** Every case has at least one factor
  that is specific to that org (scale, team culture, regulatory
  context, prior infra). A case study without this section reads
  as if the author thinks every migration is the same migration.

### 2.3 Worked example of transfer — Twitter → Scala

> **What transfers:** at the scale at which a single-language
> monolith becomes a hiring constraint, the cost of maintaining the
> monolith silently rises and the cost of a decomposition silently
> falls. By the time the hiring constraint is felt as a crisis,
> the decomposition is already overdue.
> **What does not transfer:** most organizations are not at Twitter
> scale. A principal architect at a 200-engineer org who proposes a
> JVM decomposition on this evidence is misapplying the lesson.

That is roughly two sentences and it is the correct density. A
transfer section that runs more than a half-page is almost always
restating the summary.

## 3. Validation steps

A learner can self-check a draft against six criteria before
submitting:

1. **Carrying-cost check.** Does the case name a specific carrying
   cost (dollars, engineer-weeks, incident count, or opportunity
   cost)? If not, revise §4 before anything else.
2. **Alternative-strategy check.** Does §3 name at least one
   strategy the subject rejected, with reason? If not, add it.
3. **Decommission check.** Does §5 say the legacy system is *off*,
   or does it admit it is still running and explain why? "Still
   running" with no explanation is the module's single most-cited
   failure mode (see [`../SOLUTION.md`](../SOLUTION.md) §"Common
   mistakes," item 4).
4. **Transfer-conditional check.** Does §6 state its transfer as
   "if X then Y," not as a universal rule?
5. **Source check.** Every quantitative claim traces to either a
   named public source, an internal document the learner can cite,
   or an explicit source-pending note. No invented numbers.
6. **Length check.** ≤2,500 words. A longer case is almost always
   an underedited case.

For AI-specific submissions, add:

7. **NIST AI RMF audit.** Does the case explicitly place its
   debt items against Govern / Map / Measure / Manage? Governance
   debt is the debt that regulators and risk partners will surface
   first, and omitting it is the most common AI-track blind spot
   (see `nist-ai-rmf`).
8. **OWASP ML Top 10 check.** If the modernization touched model
   serving, training, or data pipelines, does the case acknowledge
   whether any OWASP ML Top 10 risks were retired, carried
   forward, or newly created? Introducing new OWASP-shaped risk
   while retiring tech debt is a common failure (see
   `owasp-ml-top-10`).

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes; ≤ 8 fails;
9–10 is a revision.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **Trigger clarity** | No trigger named. | Trigger named but diffuse ("we felt it was time"). | Concrete trigger (outage / hiring wall / deadline). | Concrete trigger, plus the earlier signals the org missed. |
| 2 | **Strategy defense** | One strategy named, not defended. | Named and defended against one alternative. | Named, defended, and the discard reasons for 2+ alternatives are stated. | As above, plus the case explains the conditions under which a discarded strategy would have been right. |
| 3 | **Business-continuity story** | Not addressed. | Feature velocity mentioned anecdotally. | Velocity + incident posture + carrying-cost baseline all named. | As above, with the baseline instrumentation strategy described. |
| 4 | **Honesty about overruns** | Case presents the modernization as perfectly on-plan. | Overruns acknowledged but not quantified. | Overruns quantified and attributed to a phase. | Overruns quantified, attributed, and the case explains what earlier signal would have predicted them. |
| 5 | **Transfer** | Missing. | Generic principles only. | Conditional transfer ("if X then Y") stated. | Conditional transfer + explicit non-transfer section + a named counterexample. |

A case study that scores 3 on every dimension but has no
source-pending discipline on its quantitative claims is capped at
10, because invented numbers are a worse failure than any gap on
the rubric.

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) §"Case study" and
§"Common mistakes graders see," plus failure modes specific to this
exercise:

1. **Survivorship bias.** The cases with blog posts are the ones
   that someone was proud enough to write about. The quiet "we
   stayed on the old stack and it was fine" cases are invisible.
   Address this explicitly in §6.
2. **Narration instead of decision structure.** "Then they did X,
   then they did Y" is not a case study; it is a timeline. Every
   §3 strategy and §4 continuity choice has to be presented as a
   decision with alternatives.
3. **Universal transfer.** Stating transfer as "always do strangler
   fig" is wrong often enough that the module declines to endorse
   it (see [`../SOLUTION.md`](../SOLUTION.md) §"Trade-offs we
   deliberately accepted").
4. **No baseline.** A case that cannot name a pre-modernization
   number has no basis to claim improvement. Instrumentation is the
   first phase of every real modernization, including retroactive
   case writeups.
5. **Skipping decommission.** A "successful" modernization that
   left the legacy still running is at best half-successful. The
   decommission phase is where projects stall forever (see
   [`../SOLUTION.md`](../SOLUTION.md) §"Roadmap" failure modes).
6. **Rewriting the module's own examples without adding new
   analysis.** Using Twitter → Scala as the case subject is fine;
   restating the module's framing of it with no additional analysis
   is not.
7. **Ignoring the governance surface.** For AI modernizations, the
   governance story (eval provenance, model inventory, incident
   reporting) is on the critical path. A case study that treats
   those as adjacent concerns rather than co-equal workstreams has
   not internalized NIST AI RMF's framing (see `nist-ai-rmf`).

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) — the
  authoritative rubric for this exercise.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. Use the
  Govern / Map / Measure / Manage functions to audit AI-specific
  debt items in the case.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>. Use to
  classify adversarial-threat-model debt (e.g. a modernization that
  introduces or retires attack surface).
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Use as the security-side checklist for AI/ML modernizations.
- Related modules in-repo:
  - [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
    — financial framing of modernization investments.
  - [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
    — stakeholder path to actually shipping modernization.
- Suggested external reading (named in the module solution):
  Michael Feathers, *Working Effectively with Legacy Code*.
- Source-pinning discipline: if the case cites specific Twitter,
  LinkedIn, Stack Overflow, or Kubernetes-migration numbers, pin
  the source URL and access date before merging.
