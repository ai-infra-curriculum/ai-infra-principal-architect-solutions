# SOLUTION — mod-601 exercise-05 (Principal-Level Presentation)

> Read this *after* drafting your own presentation. The paired
> learner prompt lives in the sibling learning repo at
> `lessons/mod-601-org-wide-architecture/exercises/exercise-05-presentation.md`.
> This file is a rubric plus a worked outline; it is not the
> prompt itself.
>
> Module context: see [`../SOLUTION.md`](../SOLUTION.md) §"The
> presentation (exercise 05)" for the altitude and the three
> failure modes the module explicitly calls out (more than one
> big diagram, burying the ask, defensive pre-emption).

## 1. Solution overview

The deliverable is a **short presentation** (5–7 slides core,
plus backup) that persuades a specific executive audience to
grant a specific thing — budget, headcount, permission, or a
decision. It is not a data dump and it is not a training
course. The module's framing: a principal-level presentation is
**persuasion, not data dump**.

The passing submission answers five questions in order:

1. **The picture** — the one architectural diagram you want
   the audience to remember.
2. **The problem the picture solves** — in 30 seconds, without
   acronyms the audience does not share.
3. **The ask** — budget, headcount, permission, or decision.
   Specific and dated.
4. **The two questions you expect them to ask** — and your
   answers.
5. **Backup slides** — ready for the questions that arise
   outside the two you anticipated.

A good test: if the audience leaves the room remembering only
one thing, it should be the picture. If they remember two
things, the second should be the ask. Anything beyond that is
a bonus.

For AI-infrastructure presentations, the ask is often entangled
with a governance decision (approval of a new data path, a
regulated-workload sign-off, a model-registry mandate). The
presentation must locate the ask against the NIST AI Risk
Management Framework explicitly enough that the compliance /
risk officer in the room can see where their authority applies
(see `nist-ai-rmf`).

## 2. Worked answer or implementation

### 2.1 Slide-by-slide shape

| # | Slide | Content | Time budget |
|---|---|---|---|
| 1 | **Title + ask** | One-line title, one-line ask. Named requester. Named decision date. | 15 s |
| 2 | **The picture** | A single architectural diagram — current → desired. No more than 7 boxes. One arrow labeled with the quantified change. | 2 min |
| 3 | **The problem** | What the current state is costing. One metric. One number. One trend arrow. No acronyms the audience does not share. | 1 min |
| 4 | **The ask (expanded)** | The specific resource: budget, headcount, permission, decision. Dated. With the decision owner named. | 1 min |
| 5 | **Trade-off and bet** | What this decision costs us, and what we are betting. Includes the leading indicator that would tell us we are wrong. | 2 min |
| 6 | **Anticipated question 1** | The question you expect the most-influential person in the room to ask. Your answer. | 1.5 min |
| 7 | **Anticipated question 2** | The question you expect the most-skeptical person in the room to ask. Your answer. | 1.5 min |
| B1+ | **Backup slides** | TCO details, migration playbook summary, SLO definitions, NIST AI RMF locator, threat-model summary (MITRE ATLAS), compliance mapping, replan cost. | On demand |

Total core run-time: ≈ 9–10 minutes. Executive audiences do
not remember what happens after minute 10; schedule
accordingly.

### 2.2 The picture — rules for the one diagram

The module is explicit: **one big diagram**. Multiple diagrams
is the module's first-cited presentation failure. Rules for the
diagram:

- **7 boxes maximum** on the main slide. If it requires more,
  layer; put the sub-detail on a backup slide and keep the
  main slide at principal altitude.
- **Current and desired state in one diagram** — either
  side-by-side or overlaid with a before/after affordance.
  Two separate "before" and "after" diagrams on consecutive
  slides double the cognitive load.
- **One arrow carries the quantified change** — the central
  metric that the decision moves. If the diagram cannot carry
  the quantified change, it is not the right diagram.
- **No acronyms the audience does not share.** Translate
  internal names ("`inference-platform`" becomes "the shared
  serving platform" the first time; use the internal name
  thereafter if it clarifies, drop it if not).

### 2.3 Worked example — ask for budget and permission

Continuing the inference-platform scenario from
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) and
[`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md):

- **Slide 1 — Title + ask.** "Adopt a shared inference-serving
  platform by end of Q3. Asking Engineering Leadership
  Council: approval + \[N\] engineers from \[named teams\]
  for two quarters."
- **Slide 2 — Picture.** Current state: three serving stacks,
  \[N\] workloads split across them, one arrow labeled
  "\[measured carrying cost\] / quarter." Desired state: one
  serving stack, same \[N\] workloads, arrow labeled
  "\[projected carrying cost\] / quarter after H2." Arrow
  width proportional to carrying cost. The entire picture
  fits inside 7 boxes.
- **Slide 3 — Problem.** "Carrying cost has risen \[X%\] over
  four quarters. Three regulated workloads land in H2; none
  of them can credibly ship on the current stack." One
  chart: carrying cost over time with the H2 deadline
  marked.
- **Slide 4 — Ask.** "Approve the deprecation of TF-Serving
  and the FastAPI pattern for new production workloads.
  Commit \[N\] engineers from \[named teams\] for \[time
  range\]. Decision owner: \[VP, ML Platform\]. Decision
  deadline: \[date\]."
- **Slide 5 — Trade-off and bet.** "Cost: two quarters of
  reduced feature velocity on \[named teams\]. Bet: that
  `inference-platform` holds its p99 and uptime SLOs through
  migration. Leading indicator: >15% p99 regression sustained
  two weeks. If it fires: freeze migrations, replan
  (≈ one quarter of ML Platform's roadmap)."
- **Slide 6 — Anticipated question 1 (from the CFO or
  equivalent).** "What happens if we defer this a year?"
  Answer: a specific carrying-cost projection, a specific
  regulated-workload cost (compliance, legal, re-architecture
  of the shadow systems), and the loss of optionality.
- **Slide 7 — Anticipated question 2 (from the owner of the
  system being deprecated).** "Why not build around
  TF-Serving instead of replacing it?" Answer: the option was
  evaluated and rejected (reference the strategy memo in
  [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
  §3) with the specific rejection reason restated here.

Backup slides carry:

- TCO breakdown (one slide).
- Migration playbook summary (one slide, drawn from the
  roadmap H1 column in
  [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)).
- SLO definitions and current baselines (one slide).
- NIST AI RMF locator — which function this ask primarily
  shifts (one slide; see `nist-ai-rmf`).
- MITRE ATLAS threat-surface summary (one slide; see
  `mitre-atlas`).
- Compliance map — one line per obligation, linked to the
  slide where it is addressed.
- Replan cost and failure recovery plan (one slide).

The core deck is seven slides. The backup deck is as long as
necessary — but the discipline is that no backup slide gets
shown unless asked for.

### 2.4 Craft notes

- **Rehearse the ask three ways.** The way you'd say it to
  the sponsor, the way you'd say it to the skeptic, and the
  way you'd say it to a stranger. If you can't say it in one
  sentence to the stranger, revise.
- **Never bury the ask.** The module calls this out as the
  second failure mode — every executive is asking "what do
  you want from me?" within the first minute. Tell them on
  slide 1
  (see [`../SOLUTION.md`](../SOLUTION.md) §"The presentation,"
  failure mode 2).
- **Do not pre-empt 15 objections.** The module's third
  failure mode — defensive pre-emption signals that the
  speaker doesn't trust the audience. Two anticipated
  questions is the right amount; the rest live in backup
  (see [`../SOLUTION.md`](../SOLUTION.md) §"The presentation,"
  failure mode 3).
- **Avoid the primer trap.** At principal altitude the
  audience already knows what a Kubernetes cluster is. Skip
  the primer; show the picture (see
  [`../SOLUTION.md`](../SOLUTION.md) §"Common mistakes
  graders see," item 5).

## 3. Validation steps

A learner can self-check a draft against seven criteria before
submitting:

1. **One-diagram check.** Is there exactly one architectural
   diagram in the core slides? If there are two or more, pick
   one and move the rest to backup
   (see [`../SOLUTION.md`](../SOLUTION.md) §"The presentation,"
   failure mode 1).
2. **Ask-on-slide-1 check.** Is the ask on slide 1? If the
   first four slides are context, revise.
3. **Specific-ask check.** Does the ask name the resource
   (budget / headcount / permission / decision), the decision
   owner, and the decision deadline? Vague asks ("support
   from leadership") are not asks.
4. **Trade-off and bet check.** Does the deck name the cost
   of the decision and the leading indicator for when we are
   wrong? Mirrors the §4 requirement from the strategy memo
   (see [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)).
5. **Two-questions check.** Are there exactly two anticipated
   questions in the core deck, chosen to be the most-likely
   from the most-influential and the most-skeptical audience
   members? Not 15.
6. **Backup-discipline check.** Is the backup deck ready, and
   does the presenter know not to show any of it unless
   asked?
7. **Source-pinning check.** Every quantitative claim on a
   slide traces to an internal metric with a defined
   baseline, a public source with a URL + access date, or an
   explicit `<!-- needs-research: ... -->` note. No invented
   numbers on an executive slide.

For AI-infrastructure presentations, add:

8. **Govern-function locator.** Is there a backup slide
   mapping the ask to the NIST AI RMF function(s) it shifts?
   This is often the slide the compliance / risk officer
   asks for first (see `nist-ai-rmf`).
9. **Threat-surface slide.** If the initiative touches
   serving, training, or data, does a backup slide summarize
   the MITRE ATLAS threat-surface delta? Executive-level
   audiences don't ask for threat models by name, but they
   often ask the question the slide answers (see
   `mitre-atlas`).
10. **OWASP ML Top 10 trace.** A backup slide listing which
    risks the ask retires, carries, or newly creates. Short.
    Tabular. One row per risk only when the row says
    something (see `owasp-ml-top-10`).

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes; ≤ 8
fails; 9–10 is a revision.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **The picture** | No diagram or 2+ competing diagrams. | One diagram, overloaded (>7 boxes). | One diagram, ≤7 boxes, current → desired. | As above, plus one quantified arrow and no acronyms the audience does not share. |
| 2 | **The ask** | Ask absent or buried past slide 3. | Ask stated, missing deadline or owner. | Ask with resource, deadline, decision owner. | As above, plus the ask is restated in one sentence the learner can deliver verbatim. |
| 3 | **Trade-off and bet** | Not addressed. | Trade-off mentioned, no leading indicator. | Trade-off + leading indicator. | As above, plus the replan cost is named. |
| 4 | **Anticipated questions** | None, or 10+ pre-empted. | 2 questions named but answers are weak. | 2 questions named, strong answers, keyed to likely askers. | As above, plus the backup deck is clearly organized by question. |
| 5 | **Audience fit** | Primer-level content or wrong altitude. | Right altitude but unfiltered. | Right altitude, acronyms shared, primer avoided. | As above, plus the deck would survive being forwarded to a peer executive without the author's narration. |

A deck that scores 3 on every dimension but invents numbers
is capped at 10 — invented numbers on an executive slide are
the single most-visible source of credibility loss for a
principal.

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) §"The
presentation" and §"Common mistakes graders see," plus
failure modes specific to this exercise:

1. **More than one big diagram.** Executive audiences
   remember one picture; two competing pictures means they
   remember neither (see
   [`../SOLUTION.md`](../SOLUTION.md) §"The presentation,"
   failure mode 1).
2. **Burying the ask.** Every executive is asking "what do
   you want from me?" within the first minute. Tell them on
   slide 1 (see [`../SOLUTION.md`](../SOLUTION.md) §"The
   presentation," failure mode 2).
3. **Defensive pre-emption.** 15 slides of "common
   objections" up front signals that the speaker does not
   trust the audience (see
   [`../SOLUTION.md`](../SOLUTION.md) §"The presentation,"
   failure mode 3).
4. **Primer slides.** At principal altitude the audience
   already knows the basics. Skip the primer; show the
   picture (see [`../SOLUTION.md`](../SOLUTION.md) §"Common
   mistakes graders see," item 5).
5. **Unquantified change.** "This will improve things" with
   no number on the arrow. Executives read unquantified
   change as "we have not done the work."
6. **Hiding the cost.** Decks that present only upside get
   punished when the cost materializes in operation. The
   trade-off slide is non-negotiable.
7. **Missing governance locator (AI-infra).** Decks that do
   not locate the ask against NIST AI RMF leave the
   compliance / risk officer in the room wondering where
   their authority applies; the slide is a backup slide but
   the locator should exist (see `nist-ai-rmf`).
8. **Rehearsing content, not delivery.** Decks that can be
   read but not said in 10 minutes will run long in the
   room. Time the delivery.

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) — the
  authoritative rubric for this exercise.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>.
  Use for the backup slide that locates the ask against
  Govern / Map / Measure / Manage.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>.
  Informs the threat-surface summary in the backup deck.
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  One backup slide tracing retire / carry / new risk per the
  ask.
- Related modules in-repo:
  - [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
    — the strategy memo the deck summarizes.
  - [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
    — stakeholder map that identifies the specific people
    whose anticipated questions become slides 6 and 7.
  - [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
    — roadmap the deck references for migration playbook
    and horizon decision points.
  - [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
    — next-level mechanics of running the meeting the deck
    is built for.
- Executive-communication craft reference: the "one picture +
  one ask" shape is a well-known convention in executive
  product/strategy presentations. The module's contribution
  is the discipline of the anticipated-two-questions pattern,
  the quantified-arrow rule, and the backup-deck restraint.
