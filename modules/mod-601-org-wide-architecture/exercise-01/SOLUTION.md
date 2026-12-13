# SOLUTION — mod-601 exercise-01 (Org-Wide Architecture Case Study)

> Read this *after* drafting your own case study. The paired
> learner prompt lives in the sibling learning repo at
> `lessons/mod-601-org-wide-architecture/exercises/exercise-01-case-study.md`.
> This file is a rubric plus a worked structural outline; it is
> not the prompt itself.
>
> Module context: see [`../SOLUTION.md`](../SOLUTION.md) §"The
> case study (exercise 01)" for the altitude at which this
> exercise is graded and the three failure modes the module
> explicitly calls out (hagiography, ignoring counter-evidence,
> no transfer).

## 1. Solution overview

The deliverable is a **3–5 page written case study** of one real
org-wide architectural decision — adopting a platform standard,
splitting or consolidating a monolith, choosing a reference
stack for AI workloads, declining to standardize — that extracts
four things:

1. the **trade-off** the organization was actually weighing (not
   the technology choice it announced);
2. the **mechanism** by which the chosen architecture got
   adopted at org scale (standards body, platform team, forcing
   function, deprecation pressure);
3. the **counter-evidence** — the signals that the choice was
   wrong, visible either at decision time or in hindsight;
4. the **transfer** — what a principal architect at the
   learner's org should borrow, and what to leave behind.

The submission is a **portfolio argument**, not a company
profile. The grader's single sharpest question is: *"what would
you have decided with the same information at the same time, and
why?"* A case study that cannot answer that question is a blog
post.

For AI-infrastructure case studies specifically, the NIST AI
Risk Management Framework's four functions (Govern, Map,
Measure, Manage) give a useful audit spine for distinguishing a
*technical* standard (e.g. "all services expose OpenTelemetry")
from a *governance* standard (e.g. "all deployed models carry an
evaluation manifest"). A principal-altitude case study names
both surfaces explicitly (see `nist-ai-rmf`).

## 2. Worked answer or implementation

### 2.1 Candidate list (pick exactly one)

Any of the following are at the right altitude for this
exercise. Pick **one**. A case that skims three teaches less
than a case that goes deep on one.

- **Amazon's "API mandate" / service-oriented architecture
  memo (early 2000s).** A canonical example of org-wide
  architecture imposed as a forcing function rather than
  negotiated. Pin specifics — the exact text and dates have been
  reconstructed from secondary sources and have drifted; cite a
  specific source (e.g. an engineer's blog post, a published
  book) rather than paraphrasing a legend.
- **Netflix's move to a microservices + chaos-engineering
  posture.** Well-documented in Netflix Tech Blog posts and
  conference talks. Note what did *not* transfer — most
  organizations are not Netflix-shaped, and the counter-case
  (orgs that copied the pattern and regretted it) is as
  instructive as the original.
- **Google's monorepo + build-system standardization.** A choice
  to centralize code organization and tooling instead of
  decentralizing it. Useful precisely because it runs against
  the typical "break up the monolith" narrative. Cite primary
  Google engineering publications where possible (e.g. the CACM
  article on the monorepo); secondary summaries drift.
- **An org declining to standardize.** Many successful large
  organizations run heterogeneous stacks on purpose. Shopify's
  long run on a Rails monolith and Stack Overflow's deliberate
  non-decomposition are both documented at the engineering-blog
  level and make the module's point that *not* imposing a
  standard is itself a principal-level decision.
- **An AI-infrastructure standard your own org adopted (or
  declined).** Model-registry adoption, a reference serving
  stack, a required evaluation-harness, a mandated
  prompt-logging contract — all are first-class
  org-wide-architecture decisions and usually map more cleanly
  to a learner's day-to-day than the famous generalist cases.

### 2.2 Worked structural outline

Use a six-section structure. Each section is 1–3 paragraphs; the
total stays under ~2,500 words.

#### §1 — The organization before the decision (≤1 page)

- What the engineering org looked like: headcount band, team
  topology, platform/product split.
- What the status-quo architecture was, in user-visible terms
  (not component names).
- The two or three design decisions from earlier eras that this
  decision was constrained by.
- What was going right before the decision was made.

A sharp §1 answers *what did the status quo get right that made
it last long enough to be worth replacing?* A case study that
opens with "the architecture was bad" loses credibility — most
status-quo architectures are load-bearing precisely because
earlier architects made good choices.

#### §2 — The trade-off the org was really facing

Every org-wide architecture decision is a trade-off between at
least two of: **velocity**, **consistency**, **optionality**,
**reliability**, **cost**, and **talent portability**. The
case study names the two or three axes actually in play and
shows the forces pushing each way.

The failure mode is to describe the trade-off as "we needed to
scale." That is not a trade-off; it is a motivation. The grader
reads "we needed to scale" case studies as hagiography by
default (see [`../SOLUTION.md`](../SOLUTION.md) §"The case
study," failure mode 1).

For AI-infrastructure cases, legitimate axes also include:
**governance surface** (do shared standards create or reduce
auditable surface area under NIST AI RMF's Govern function?),
**evaluation portability** (can eval sets travel across the
standard?), and **threat surface** (does the standard reduce or
concentrate exposure to MITRE ATLAS tactics — e.g. a shared
feature store concentrates poisoning risk but reduces discovery
cost; see `mitre-atlas`).

#### §3 — The mechanism of adoption

Principal-altitude architecture decisions do not become real by
being announced. They become real through a **mechanism**. Name
the one the subject used:

| Mechanism | When it fits |
|---|---|
| **Forcing function** (API mandate, deprecation deadline) | Works when there is executive sponsorship and the standard is simple enough to enforce. Fast, expensive in goodwill. |
| **Platform team as service provider** | Works when the standard is better *and* more convenient than the alternative. Slow, high consent. |
| **Policy + audit** (lint rules, pre-merge checks, policy-as-code) | Works for machine-verifiable standards. Fails for anything requiring human judgment. |
| **Standards body / architecture review** | Works when the org has enough senior ICs to staff it meaningfully. Slow, builds durable consensus. |
| **Deliberate non-standardization** | A valid choice. Costs consistency; buys optionality and velocity. |

Name the mechanism *and* the alternatives the subject rejected.
A case study that names only the chosen mechanism is incomplete.

#### §4 — Counter-evidence and surprises

This section is the single most predictive signal of a passing
submission. Answer three questions:

1. **What surprised the decision-makers?** Every adoption has a
   surprise — a team that resisted, a cost that materialized
   late, a capability that emerged that no one planned.
2. **What signals were available but not acted on?** Nearly
   every org-wide architecture decision has a leading indicator
   that it was going to be harder than planned. Name it.
3. **Who inside the org publicly disagreed, and were they
   right?** A case study where the eventual winners are
   unanimously celebrated is survivorship bias. The grader
   expects at least one named counter-position with a fair
   account of its logic.

#### §5 — The outcome

A worked outcome paragraph:

> The \[standard / architecture\] was declared the default in
> \[quarter\]. Adoption reached \[N%\] of in-scope services by
> \[quarter+N\]. The "tail" — services that structurally could
> not adopt — stabilized at \[M%\] and became a recognized
> exception class. Observable effects: \[one velocity metric\],
> \[one reliability metric\], and \[one talent/org-health
> metric\], against baselines captured at \[date\]. The
> decision overran its initial adoption timeline by a factor
> of \[k\]; the overrun was concentrated in the long-tail
> exception class, not in the first wave.

Honest outcomes include overruns and exception classes. A case
study where adoption reached 100% on schedule is either
counting the wrong thing or the case is too small to be
instructive at this altitude.

#### §6 — Transfer

The transfer section is what a peer principal walks away with.
Two parts:

- **What transfers.** One to three principles, each stated as a
  conditional: "If your org has \[property\], then
  \[principle\]." Unconditional principles are almost always
  wrong at this altitude.
- **What does *not* transfer.** Every case has at least one
  factor specific to that org (scale, regulatory exposure,
  executive stability, prior infra). A case study missing this
  section reads as if the author thinks every org is the same
  org.

### 2.3 Worked example of transfer — Amazon API mandate

> **What transfers:** at the scale at which a shared codebase
> becomes a coordination tax on every team, forcing all
> inter-team interaction through documented, versioned
> interfaces reduces the tax even if no team individually
> prefers the overhead. The mechanism ("every team must expose
> services") is less important than the invariant it enforces
> (no team can reach into another team's data).
> **What does not transfer:** most organizations lack the
> executive stability to credibly maintain a non-negotiable
> mandate for the years required to reach saturation. A
> principal at a 200-engineer org who proposes an "API mandate"
> on this evidence is importing a solution to a problem the org
> does not have at a scale the org cannot execute.

Two sentences each is roughly the correct density. A transfer
section longer than a half-page is almost always restating the
summary.

## 3. Validation steps

A learner can self-check a draft against seven criteria before
submitting:

1. **Trade-off check.** Does §2 name at least two axes in
   tension, not one motivation? If the only axis is "scale,"
   rewrite.
2. **Mechanism check.** Does §3 name the specific adoption
   mechanism *and* at least one rejected alternative with a
   reason? If not, add it.
3. **Counter-evidence check.** Does §4 name a specific internal
   dissenter position fairly, or cite external evidence that the
   choice had costs? If both are missing, the case study is
   hagiography (see [`../SOLUTION.md`](../SOLUTION.md) §"The
   case study," failure mode 2).
4. **Decommission / exception check.** Does §5 acknowledge the
   long tail (exceptions, non-adopters) or claim 100%? 100%
   claims almost always mean the wrong denominator.
5. **Transfer-conditional check.** Does §6 state its transfer
   as "if X then Y," not as a universal rule?
6. **Source check.** Every quantitative claim traces to either
   a named public source, an internal document the learner can
   cite, or an explicit `<!-- needs-research: ... -->` note. No
   invented numbers, dates, or quotes.
7. **Length check.** ≤ 2,500 words. A longer case is almost
   always an underedited case.

For AI-infrastructure submissions, add:

8. **NIST AI RMF audit.** If the standard touched AI systems,
   does the case place it against Govern / Map / Measure /
   Manage? Standards that silently re-shape the Govern surface
   (e.g. a shared logging contract that becomes the de-facto
   audit trail) are often the highest-leverage part of the
   story (see `nist-ai-rmf`).
9. **OWASP ML Top 10 and MITRE ATLAS check.** If the standard
   touches model serving, training data, or prompt handling,
   does the case acknowledge whether it retires, carries
   forward, or newly concentrates any OWASP ML Top 10 risk or
   MITRE ATLAS tactic? Introducing new risk while retiring tech
   debt is a common principal-altitude failure (see
   `owasp-ml-top-10`, `mitre-atlas`).

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes; ≤ 8
fails; 9–10 is a revision.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **Trade-off clarity** | No trade-off named. | Single motivation framed as a trade-off ("we needed to scale"). | Two axes in tension, named. | Two or more axes, named, with the forces pushing each way. |
| 2 | **Mechanism of adoption** | Mechanism not named. | Named, not defended. | Named, with one rejected alternative. | Named, with ≥2 rejected alternatives and the conditions under which each would have been right. |
| 3 | **Counter-evidence** | Absent; case reads as hagiography. | One critic named, not fairly represented. | Specific dissent represented fairly. | Specific dissent + what signals were available at decision time but not acted on. |
| 4 | **Honesty about outcome** | Presents adoption as clean / complete. | Overruns acknowledged, not quantified. | Overruns quantified; long tail / exception class named. | As above, with the leading indicator that would have predicted the overrun. |
| 5 | **Transfer** | Missing. | Generic principles only. | Conditional transfer ("if X then Y") stated. | Conditional transfer + explicit non-transfer section + a named counterexample. |

A case study that scores 3 on every dimension but has no
source-pinning discipline on its quantitative claims is capped
at 10 — invented numbers are a worse failure than any gap on the
rubric.

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) §"The case study"
and §"Common mistakes graders see," plus failure modes specific
to this exercise:

1. **Hagiography.** "Netflix is brilliant and here's their
   architecture" is a company profile, not a case study. The
   grader already agrees Netflix is impressive and learns
   nothing from being told again.
2. **Narration instead of decision structure.** "Then they
   adopted X, then they adopted Y" is a timeline. Every §3
   mechanism and §4 surprise has to be presented as a decision
   with alternatives.
3. **Mismatched reference.** A case study of a 50-engineer
   startup teaches little about principal-altitude work in a
   5,000-engineer org, and vice versa. Match the reference to
   the learner's actual context
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Common mistakes
   graders see," item 1).
4. **No counter-evidence.** Every architecture choice has
   failures attached to it. Submissions missing §4 are
   incomplete regardless of the quality of the other sections
   (see [`../SOLUTION.md`](../SOLUTION.md) §"The case study,"
   failure mode 2).
5. **Universal transfer.** "Every org should run a monorepo" or
   "every org should use the strangler-fig pattern" is wrong
   often enough that the module declines to endorse it.
6. **Confusing the standard with the mechanism.** A principal
   altitude is less about *which* standard was picked and more
   about *how* it was adopted. Submissions that spend five pages
   on the technology and a paragraph on the rollout miss the
   altitude.
7. **Ignoring the governance surface.** For AI-infrastructure
   cases, the governance effects of a standard (what it makes
   auditable, what it concentrates, who it exposes) are often
   the highest-leverage part of the case. Treating them as
   adjacent concerns rather than co-equal workstreams fails the
   NIST AI RMF audit in §3 of the validation steps (see
   `nist-ai-rmf`).

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) — the
  authoritative rubric for this exercise.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. Use
  Govern / Map / Measure / Manage as the audit spine for
  AI-specific org-wide standards.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>. Use
  to reason about whether a proposed standard concentrates or
  distributes adversarial-threat surface.
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Security-side checklist for AI/ML org-wide standards.
- Related modules in-repo:
  - [`../../mod-602-industry-standards/SOLUTION.md`](../../mod-602-industry-standards/SOLUTION.md)
    — external reference points that case studies draw on.
  - [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
    — the financial framing of standardization investments.
  - [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
    — the political mechanics behind the §3 "mechanism of
    adoption" step.
  - [`../../mod-605-tech-debt-modernization/SOLUTION.md`](../../mod-605-tech-debt-modernization/SOLUTION.md)
    — overlapping case-study framing for modernization-shaped
    decisions.
- Source-pinning discipline: if the case cites specific numbers
  for Amazon, Netflix, Google, Shopify, or Stack Overflow, pin
  the source URL and access date before merging. Legends drift.
