# SOLUTION — mod-601 exercise-02 (Strategy Memo)

> Read this *after* drafting your own strategy memo. The paired
> learner prompt lives in the sibling learning repo at
> `lessons/mod-601-org-wide-architecture/exercises/exercise-02-strategy-memo.md`.
> This file is a rubric plus a worked memo; it is not the prompt
> itself.
>
> Module context: see [`../SOLUTION.md`](../SOLUTION.md) §"The
> strategy memo (exercise 02)" for the altitude and the three
> failure modes the module explicitly calls out (no rejected
> alternatives, mushy commitments, no trade-off).

## 1. Solution overview

The deliverable is a **one-page strategy memo** (≈ 600–900 words
in the body, plus a one-line title and the 30-60-90 plan) that
names *one* architectural decision, defends it against the
obvious alternatives, and commits to a dated plan. The memo is
the principal architect's unit of durable influence: it survives
the author leaving the meeting, gets forwarded without
distortion, and is the artifact a VP can act on.

The module's shape is deliberately tighter than Bezos's six-pager.
Executive narrative memos are for cross-functional strategy at
C-level; engineering strategy memos lose credibility past a page.
The sharpest test is: *would a peer principal, reading cold,
disagree with the decision but understand the reasoning?* If yes,
the memo is good. If they say "I have no idea what they were
weighing," the memo fails regardless of length
(see [`../SOLUTION.md`](../SOLUTION.md) §"No metrics for
strategic quality").

For AI-infrastructure memos, the memo must also locate the
decision against the NIST AI Risk Management Framework's four
functions (Govern, Map, Measure, Manage). A memo that proposes
a new AI-infra standard without naming which function it
primarily shifts is operating below principal altitude (see
`nist-ai-rmf`).

## 2. Worked answer or implementation

### 2.1 Required shape

The memo has five sections. Each has a budget. Exceeding the
budget is the single most common reason a memo gets ignored.

| § | Section | Budget | Must contain |
|---|---|---|---|
| 1 | **Context** | 3–5 sentences | Current state, the two or three forces pushing on it, and the deadline (even if soft) that makes this memo relevant *now*. |
| 2 | **The decision** | 1–2 sentences | An imperative. "We will adopt X by Q3." Not "we propose to explore X." |
| 3 | **Rejected alternatives** | 3–6 bullets | Each bullet names an alternative *and the reason it was rejected*. A memo without this section is propaganda (module failure mode 1). |
| 4 | **What we're betting** | 1 paragraph | If we're wrong, what does the recovery cost? When will we know we're wrong? Name the leading indicator. |
| 5 | **30-60-90 day plan** | 3–6 bullets per horizon | Concrete, dated commitments. "p99 latency under 300ms by Q3" — not "we will improve performance." |

### 2.2 Worked example — adopting a shared inference-serving platform

The following is a worked memo at the correct altitude and
density. It is illustrative — the specific numbers, team names,
and dates are placeholders a learner would replace with their
own org's state.

---

> **Title: Adopt `inference-platform` as the default serving
> stack for all production AI workloads by end of Q3.**
>
> **1. Context.** We currently run \[N\] production AI
> workloads across three serving stacks: a legacy TF-Serving
> cluster (owned by Research Platform), a per-team ad-hoc
> FastAPI pattern (owned nowhere), and the new
> `inference-platform` (owned by ML Platform). Per-workload
> carrying cost has risen \[measured value\] over the past four
> quarters, concentrated in the FastAPI pattern. Three new
> regulated workloads are landing in H2; none of them can
> credibly ship on the FastAPI pattern.
>
> **2. Decision.** All new production AI workloads will deploy
> on `inference-platform` starting \[Q2 date\]. Existing
> workloads migrate on a published schedule ending
> \[Q3+1 date\]. TF-Serving is deprecated; FastAPI is
> restricted to prototype and internal-tooling workloads only.
>
> **3. Rejected alternatives.**
>
> - **Keep all three stacks and build a shared control plane
>   above them.** Rejected: doubles the surface area that has
>   to be audited under the \[regulated-workload\] obligations
>   in \[compliance regime\]. Control-plane alone does not
>   reduce carrying cost (see `nist-ai-rmf` Measure function).
> - **Standardize on TF-Serving.** Rejected: no primary
>   maintainer inside the org, and the external project's
>   activity signal is low enough that we would be assuming
>   long-term maintenance ourselves (verify against the
>   project's current release cadence before citing).
> - **Standardize on the FastAPI pattern.** Rejected: no
>   per-workload isolation, no shared observability contract,
>   and no owner. The pattern is cheap because no one is paying
>   its hidden costs; standardizing on it would make the hidden
>   costs explicit and we would reject it again.
> - **Do nothing; let teams converge over time.** Rejected: the
>   \[regulated-workload\] obligations in H2 force a decision
>   on a shorter timeline than natural convergence would reach.
>
> **4. What we're betting.** We are betting that
> `inference-platform` will hold its p99 latency SLO
> (\[target\]) and its uptime SLO (\[target\]) through the
> migration period. Leading indicator that we are wrong: p99
> regression >15% against baseline, sustained over two
> consecutive weeks on any Tier-1 workload. If that fires, we
> freeze new migrations, run a joint review with
> \[stakeholder teams\], and re-plan. Replanning cost: ≈ one
> quarter of ML Platform's roadmap.
>
> **5. 30-60-90 day plan.**
>
> - **Day 30:** `inference-platform` gates on the
>   \[regulated-workload\] obligations: eval-manifest check,
>   provenance log, incident-contract ownership. ML Platform
>   publishes the migration playbook. Deprecation notice goes
>   out for TF-Serving.
> - **Day 60:** First two Tier-1 workloads migrated; migration
>   runbook rewritten against the lessons from the first two.
>   FastAPI pattern frozen to new production workloads.
> - **Day 90:** 50% of Tier-1 workloads migrated. First public
>   carrying-cost measurement against the Q0 baseline. The
>   first live \[regulated-workload\] workload lands on
>   `inference-platform`.

---

This memo is roughly 480 words plus the plan — well under the
page budget. Submissions that come in longer are almost always
burying the decision.

### 2.3 Craft notes

- **State the decision as an imperative in §2.** Soft verbs
  ("propose," "explore," "consider") are the module's
  single-most-cited mushy-commitment failure (see
  [`../SOLUTION.md`](../SOLUTION.md) §"Strategy memo" failure
  mode 2).
- **§3 is where the memo earns credibility.** A memo that
  passes on alternatives signals to the reader that the author
  hasn't done the work. Three rejected alternatives is the
  practical minimum; six is a soft ceiling before the memo
  starts to lose focus.
- **§4 must name a leading indicator.** "We will reconsider in
  Q4" is not a bet; it is a deferral. The bet is a specific
  metric with a specific threshold — the equivalent of the
  carrying-cost baseline from mod-605 or the funding-review
  gate from mod-603 (see
  [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)).
- **§5 commitments must be dated and measurable.** Dates
  without metrics are theater; metrics without dates are
  aspirations.

## 3. Validation steps

A learner can self-check a draft against seven criteria before
submitting:

1. **Length check.** Is the memo (excluding the 30-60-90 plan)
   under one page / ≈ 900 words? If no, cut §1 first; it is
   usually the fattest section.
2. **Imperative check.** Does §2 use an imperative verb
   ("adopt," "deprecate," "require")? Soft verbs mean the
   memo has not committed.
3. **Alternatives check.** Does §3 name at least three
   alternatives *with reasons for rejection*? If any
   alternative is rejected on one word ("too expensive"),
   expand the reason.
4. **Bet check.** Does §4 name a specific leading indicator
   that would trigger re-planning, and the cost of
   re-planning? If not, add both.
5. **Date-and-metric check.** Does every §5 commitment have a
   date *and* a measurable outcome? Strike any bullet that has
   only one of the two.
6. **Reader test.** Hand the memo to a peer principal cold. If
   they can articulate the decision, the trade-off, and the
   rejected alternatives in one sentence after reading, the
   memo passes. If not, revise.
7. **Source-pinning check.** Every quantitative claim traces to
   either a named internal metric, a named public source, or an
   explicit `<!-- needs-research: ... -->` note. No invented
   numbers.

For AI-infrastructure memos, add:

8. **NIST AI RMF locator.** Name which Govern / Map / Measure /
   Manage function the memo primarily shifts and name at least
   one it secondarily shifts. A memo that touches no function
   is probably not an AI-infrastructure memo at principal
   altitude (see `nist-ai-rmf`).
9. **OWASP ML / MITRE ATLAS check.** If the decision touches
   serving, training, or data pipelines, does §4 ("what we're
   betting") acknowledge whether the decision retires, carries
   forward, or newly concentrates any OWASP ML Top 10 risk or
   MITRE ATLAS tactic? If yes, name it (see `owasp-ml-top-10`,
   `mitre-atlas`).

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes; ≤ 8
fails; 9–10 is a revision.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **Decision clarity** | No decision; essay only. | Decision stated but softened ("we propose"). | Decision as imperative. | Imperative decision, plus explicit scope (what is *not* decided). |
| 2 | **Rejected alternatives** | Section missing. | 1–2 alternatives, superficial reasons. | 3+ alternatives, each with a reason. | 3+ alternatives, reasons, and the conditions under which each would have been the right call. |
| 3 | **The bet** | No bet named. | Vague risk language, no leading indicator. | Named leading indicator, no replanning cost. | Named leading indicator + replanning cost + the reason the author believes the indicator will not fire. |
| 4 | **30-60-90 plan** | Missing or aspirational only. | Dated items without metrics (or vice versa). | Dated and measurable commitments. | As above, plus a 30-day commitment that is already underway or has an owner. |
| 5 | **Reader usability** | Memo requires author's presence to be legible. | Legible but longer than a page. | ≤ page, decision + trade-off recoverable on first read. | As above, plus a peer principal could forward it without caveats. |

A memo that scores 3 on every dimension but invents numbers or
cites unverifiable quotes is capped at 10 — the module's hard
rule about not inventing facts applies to memos more than to
any other artifact in this track.

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) §"Strategy memo"
and §"Common mistakes graders see," plus failure modes specific
to this exercise:

1. **No rejected alternatives.** The memo asserts the decision
   and moves on. The grader cannot tell whether the author
   considered the obvious counter-proposals, and the memo
   reads as propaganda
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Strategy memo,"
   failure mode 1).
2. **Mushy commitments.** "We will work toward improving
   latency" is not a 90-day commitment. "p99 under 300ms by
   Q3 on Tier-1 workloads" is. The module explicitly flags
   this as the second most common failure
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Strategy memo,"
   failure mode 2).
3. **Hiding the trade-off.** Every decision has a cost. A memo
   that presents only upside is hiding something — usually from
   the author themselves. Name the cost.
4. **Blog-post voice.** Chatty, anecdotal, no concrete
   commitments. Memos are instructions, not essays
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Common mistakes
   graders see," item 2).
5. **Writing the memo at the wrong altitude.** A memo that
   specifies which Kubernetes nodeSelector values to use is
   not a principal-architect memo; it is a design doc. A memo
   that says "we will be cloud-native" is not a memo either;
   it is a slogan. The right altitude is the altitude at
   which a peer principal could disagree on evidence.
6. **No leading indicator.** §4 "what we're betting" is often
   skipped. Without it the memo has no way to be wrong, and a
   strategy that cannot be wrong cannot be acted on.
7. **Over-citing without pinning.** Memos that reference
   external claims ("per Google's SRE book," "per a recent
   DeepMind paper") without a specific chapter, URL, and
   access date age badly. Pin sources inline the first time
   each is cited.

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) — the
  authoritative rubric for this exercise.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. Use
  Govern / Map / Measure / Manage to locate the decision.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>.
  Use when the decision affects adversarial-threat surface.
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Security-side checklist for AI-serving / training / data
  decisions.
- Related modules in-repo:
  - [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
    — financial framing used by the §4 "what we're betting"
    section.
  - [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
    — how a memo actually gets adopted after it is written.
  - [`../../mod-605-tech-debt-modernization/SOLUTION.md`](../../mod-605-tech-debt-modernization/SOLUTION.md)
    — overlapping framing for decisions that retire debt.
- Writing-craft reference: a principal-architect memo is in the
  same family as the internal design-document conventions that
  Google, Amazon, and others have described publicly. Learners
  may take the shape of this memo from those traditions, but
  the content and altitude are set here.
