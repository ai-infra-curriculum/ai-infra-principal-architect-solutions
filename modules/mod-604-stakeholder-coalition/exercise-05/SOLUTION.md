# SOLUTION — mod-604 exercise-05 (Decision Meeting Presentation)

> Read this *after* attempting the presentation deliverable.
> This is a rubric plus a worked structural template, not a
> model answer. The module-level framing lives in
> [`../SOLUTION.md`](../SOLUTION.md); this file expands the
> "presentation" section into a per-exercise grading surface.
>
> The paired learner brief lives in
> `ai-infra-principal-architect-learning/lessons/mod-604-stakeholder-coalition/exercises/exercise-05-presentation.md`.
> The scenario the learner submits against is defined by that
> brief and is authoritative for grading; this SOLUTION defines
> the shape and altitude a passing submission must hit.

## 1. Solution overview

The exercise asks the learner to produce **the decision-meeting
package for a specific AI-infrastructure decision**: the
presentation deck (or memo plus slide-set), the facilitation
plan, and the draft decision record. This is the Week 13
artifact that ratifies the coalition work done in exercises
02–04.

The module teaches a counter-intuitive principle: **the
decision meeting is not the moment of persuasion**. Persuasion
happens in 1-1s over Weeks 1–12; the meeting ratifies the
outcome those 1-1s have produced. A presentation that attempts
to persuade in the room has already lost — because if the
persuasion was needed in the room, the coalition was not built
in the 1-1s.

The characteristic failure the exercise exists to prevent:
engineers who treat the decision meeting as the start of the
political work and build a 40-slide deck designed to convince
skeptics they have never spoken to privately. A passing
submission produces a short package — 5–8 slides or a 2-page
executive memo — and treats the facilitation plan as
first-class content.

## 2. Worked answer or implementation

A passing submission has five blocks. Expect 2–4 pages of
Markdown plus a slide-set outline.

### 2.1 Meeting design (≈ ½ page)

Before any content, state the meeting design:

- **Attendees**. The approver, the vetoers, 3–5 named
  supporters, and any named-dissent stakeholders whose
  presence has been pre-agreed. 8–12 total. Larger rooms
  produce slower decisions. Attendees whose position has
  never been surfaced in Weeks 1–12 should not be in the
  room; invite them to pre-reads instead.
- **Agenda**. 15–30 minutes total:
  1. State the decision being asked (1 min).
  2. Walk the proposal at altitude (5 min).
  3. Acknowledge the dissent that was not resolved (2 min).
  4. Surface open questions and proposed answers (5 min).
  5. Move to decision (2 min).
  6. Reserved time for discussion and action items (remainder).
- **Pre-reads**. The exercise-02 decision memo v3 (sent
  3 business days in advance), the stakeholder-map residual
  opposition summary, the architecture review sign-off.
- **Facilitator**. Not the proponent. The proponent is the
  presenter; the facilitator is a separate role (manager,
  sponsor, or chair of the review venue). Submissions where
  the proponent facilitates their own decision meeting
  underestimate how hard it is to simultaneously present and
  manage the room.
- **Decision mechanism**. Named explicitly: approver-approves
  (most common), standing-committee-votes (less common), or
  consensus-with-named-dissent (rare at this altitude).
  Ambiguity here produces meetings that end without a decision.

### 2.2 The presentation shape (≈ 1 page)

A short, five-section deck outline. Slide count target: 5–8.
Submissions with 20+ slides are presenting the decision memo
instead of a decision; the memo is a pre-read.

**Slide 1 — The decision asked (1 min).** A single sentence
in the imperative. Example: "Approve the FY27 migration of all
internal LLM serving to the shared platform, funded from the
platform engineering capex pool, with a 9-month deprecation
window for the three existing shadow deployments." No
background, no history; this is the ask.

**Slide 2 — The proposal at altitude (2 min of the 5).** Three
bullets:

1. What changes (one sentence).
2. The forcing function (why now; one sentence).
3. The one metric that will measure success at the decision
   horizon (one sentence).

Not an architecture diagram, not a data-flow, not a scope list.
Those are in the pre-read.

**Slide 3 — Coalition alignment (2 min of the 5).** A table
summarizing where the coalition stands at the time of the
meeting. Not individual positions (which would be
inappropriate in the room), but aggregate:

| Function           | Position at meeting | Named conditions attached        |
|--------------------|----------------------|-----------------------------------|
| Platform Eng       | Support             | Staffing plan to be confirmed Q1 |
| Security           | Support             | Quarterly red-team review (ATLAS-mapped) |
| Compliance / Legal | Support             | AI RMF Govern re-review at 6 months |
| Research           | Neutral             | Benchmarked latency parity retained as SLO |
| Product Platform   | Support             | Migration staffing from platform pool |
| Finance            | Support             | Capex/opex reclassification confirmed |
| Architecture       | Support             | None                               |

This slide is the *coalition proof*. It is also the slide the
approver will look at hardest.

**Slide 4 — Acknowledged dissent (1 min of the 5).** Name the
residual opposition. Example: "Director, ML Research holds
Neutral with named conditions above. Engineering Manager,
Training retains Weak Oppose; concerns documented in Appendix
B. We are proceeding with the opposition in view." The point
of this slide is **credibility**: if the approver hears about
dissent for the first time in the hallway afterward, the
proposal loses credibility. If the approver hears about it
from the proponent, the proposal gains it.

**Slide 5 — Open questions (2 min).** The 2–4 questions the
decision will *not* answer today, and the proposed forum and
timeline for answering them. Example: "The data-residency
exception for the EU tenants is still under discussion with
Compliance; proposed resolution in the Q2 governance review.
The budget reclassification for the training cluster
depreciation is deferred to FY27 Q1 close. The 2029 refresh
cycle is out of scope."

**Slide 6 — Ask (1 min).** Restate the decision asked (same
as Slide 1) and the named conditions the proponent is
accepting. Prompt the approver to decide.

**Slide 7 (optional) — Post-decision cadence.** One slide
naming the monthly coalition touchpoint and the quarterly
governance review for the first year.

**Slide 8 (optional) — Appendices location.** One slide
pointing to the decision memo, the architecture review, the
stakeholder map, and the roadmap. In the pre-read; not
re-presented.

### 2.3 Facilitation plan (≈ ½ page)

Write for the facilitator, not the proponent.

- **If the approver is ready to approve at Slide 1**: skip
  Slides 2–5 and go to Slide 6. The ratification is the
  outcome. Save the room's time.
- **If a skeptic re-opens a settled objection**: facilitator
  (not proponent) names where the objection was addressed in
  the pre-read and asks what *new* information has arrived
  since. If none, move on. If new information, pause the
  meeting and schedule a follow-up — do not debate in the
  room. The decision does not benefit from relitigation.
- **If a stakeholder surfaces a new objection**: facilitator
  asks whether the objection changes the ask (goes to kill
  criterion) or whether it can be captured as a named
  condition. If the former, reset; if the latter, add it to
  the record.
- **If the approver hesitates**: facilitator asks what single
  piece of information would make the decision possible, and
  schedules a follow-up focused on that one piece. Do not
  force the vote.

Submissions that skip the facilitation plan assume the room
will behave; rooms do not behave.

### 2.4 Draft decision record (≈ ½ page)

A short template the facilitator can fill in during the
meeting. The record names:

1. **The decision reached** (approved / conditionally
   approved / deferred / declined). Approvers who verbally
   approve without naming conditions should be prompted by
   the facilitator to name them; ambiguity in approval
   produces ambiguity in follow-through.
2. **The conditions attached** (bulleted). Each condition
   names an owner and a due date.
3. **The dissent recorded** (bulleted). Named residual
   opposition goes in the record, not in the hallway.
4. **The next review date** (specific date and venue).
5. **The attendees and absences** (list).

Submissions that end at "approved" and omit the record fail
dimension 5 of the rubric; without a written record, the
coalition work decays immediately.

### 2.5 Fallback plans (≈ ¼ page)

Two paragraphs on what the proponent does if:

- **The approver defers.** The proponent asks for the single
  piece of information needed and schedules a follow-up.
  Does *not* accept open-ended deferral; defers should have
  a return date within 30 days or they become kills.
- **The approver declines.** The proponent thanks the
  approver, asks for the one reason that would need to change
  for a future approval, and commits to revisit in a named
  future cycle. Does *not* attempt to reopen the decision in
  the room; losses relitigated immediately become harder
  losses.

## 3. Validation steps

A learner can self-check the presentation package against
these gates before submitting:

1. **Pre-read gate**. Does the package assume a 3-business-day
   pre-read of the decision memo? If the deck tries to deliver
   the content of the memo in the room, it is over-sized.
2. **Attendee-count gate**. Is the attendee list 8–12 people
   with named roles? Larger rooms slow decisions; smaller
   rooms exclude veto holders.
3. **Facilitator gate**. Is the facilitator a different person
   than the proponent? If not, the proponent will be unable
   to manage the room while presenting.
4. **Short-deck gate**. Is the deck 5–8 slides (excluding
   appendices and backup)? Longer decks are memos in
   disguise.
5. **Coalition-proof gate**. Does Slide 3 show aggregate
   coalition alignment with named conditions? If positions
   are not shown, the approver cannot see the coalition.
6. **Dissent-acknowledgement gate**. Does Slide 4 name the
   residual opposition? If dissent is hidden, the module
   §"Common mistakes" §5 failure.
7. **Decision-mechanism gate**. Does §2.1 name who decides and
   how? If the decision mechanism is ambiguous, the meeting
   will end without a decision.
8. **Record gate**. Does §2.4 produce a decision record
   immediately after the meeting? If not, the decision will
   be remembered inconsistently.
9. **Fallback gate**. Does §2.5 name specific fallbacks for
   defer and decline? If not, the proponent will improvise
   those under stress and improvise badly.
10. **Coherence gate**. Does Slide 1 match exercise-02 §2.1
    and exercise-04 §2.1? Internal inconsistency across
    coalition artifacts is the single most common grader
    catch.

The runnable validation for this exercise is a **dry-run with
a trusted facilitator**: present Slides 1–6 to a peer acting
as the approver, in 10 minutes. If the peer cannot answer "what
is being asked and what are the conditions?" the package is
not ready.

## 4. Rubric or review checklist

Grade each dimension on a 1–4 scale. Total of 28 possible;
~ 21 is passing at principal-architect altitude.

| # | Dimension                     | 1 (fail)                                       | 2 (weak)                                       | 3 (pass)                                                | 4 (distinction)                                                                 |
|---|-------------------------------|-------------------------------------------------|-------------------------------------------------|----------------------------------------------------------|---------------------------------------------------------------------------------|
| 1 | Meeting design                | Attendees unspecified                           | Attendees but no agenda                         | Attendees, agenda, pre-reads, facilitator               | Decision mechanism explicitly named                                             |
| 2 | Deck size and shape           | 20+ slides                                      | 10–20 slides, memo in disguise                  | 5–8 slides, no memo content                             | 5–8 slides plus an explicit skip-to-Slide-6 path for quick approvals            |
| 3 | Coalition proof               | No alignment slide                              | Positions shown but no conditions               | Aggregate positions with named conditions               | Conditions mapped to the strategy memo's ask-per-stakeholder column             |
| 4 | Dissent acknowledgement       | Dissent hidden                                  | Dissent mentioned generically                   | Named residual opposition with written-record pointer   | Opposition framed as retained information plus a specified re-engagement cadence |
| 5 | Decision record               | Verbal approval only                            | Record incomplete                               | Full record with conditions, owners, dates              | Record template filled in live by facilitator during the meeting                |
| 6 | Facilitation plan             | Absent                                          | Mentioned                                       | Full plan for the four common room dynamics             | Plan plus a named "skip ahead" path for fast approvers                          |
| 7 | Fallbacks                     | None                                            | Mentioned                                       | Specific plans for defer and decline                    | Defer has a return date ≤ 30 days; decline has a named future cycle              |

Grading is coherence-weighted: a presentation that scores 3
everywhere is stronger than one that scores 4 on two rows and
1 on another. Inconsistency with the exercise-02 memo, the
exercise-03 map, or the exercise-04 roadmap drops the overall
grade below any single-dimension score.

## 5. Common mistakes

1. **Persuading in the room.** The deck attempts to win over
   stakeholders who have never been briefed privately. If
   persuasion is needed in the meeting, the coalition work in
   Weeks 1–12 was incomplete. The meeting is for ratification.
2. **Hiding the dissent.** Slide 3 or 4 either omits residual
   opposition or paints a false "everyone aligned" picture.
   The approver will hear about dissent from someone else
   later, and the proposal's credibility collapses.
3. **Over-sized deck.** 20+ slides. A decision deck is not a
   design doc. Move the architecture, the threat model, and
   the migration plan to the pre-read.
4. **Proponent facilitates own meeting.** The proponent
   cannot both present and manage room dynamics. A separate
   facilitator is required for all but the smallest meetings.
5. **No decision mechanism named.** Meeting ends with "let's
   keep talking." Decision mechanism must be named in the
   meeting design and restated at Slide 6.
6. **Over-wide attendee list.** 20+ people in the room,
   including stakeholders never briefed privately. Produces
   late-surfacing objections; slows the decision; sometimes
   kills it.
7. **Too-narrow attendee list.** Missing a veto holder. The
   missing stakeholder vetoes the decision in the hallway
   afterward and the proponent must restart the Phase 3
   coalition circulation.
8. **No decision record.** Verbal approval, no written
   follow-up. The decision is remembered inconsistently
   across coalition members; residual opposition is
   forgotten; conditions attached by the approver go
   unfulfilled.
9. **Relitigating a loss.** The approver declines and the
   proponent reopens the discussion in the room. Produces
   harder future losses; signals desperation.
10. **No post-decision cadence.** The deck ends at approval,
    with no slide (optional Slide 7) committing to the
    coalition maintenance cadence from exercise-04 §2.5.
    Coalition fragments within one quarter.
11. **Reading the slides.** The proponent reads the deck
    aloud rather than speaking to it. Signals unfamiliarity
    with the material and consumes the meeting's budget.

## 6. References

- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>
  . Slide 3's Security condition should reference specific
  OWASP ML Top 10 categories (often accompanied by a
  commitment to a quarterly review). The decision record in
  §2.4 should capture the specific items under which the
  security coalition member gave Support.
- MITRE ATLAS — <https://atlas.mitre.org/>. If the security
  coalition is sophisticated, Slide 3's security condition
  will reference ATLAS tactic / technique coverage (e.g. "red
  team coverage for AML.T0043 Craft Adversarial Data, AML.T0051
  LLM Prompt Injection"). The decision record captures the
  specific tactics committed.
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>.
  Slide 3's Compliance condition should reference AI RMF
  functions. A common condition shape at the 6-month mark is
  "AI RMF Govern re-review"; the decision record names the
  specific sub-category under re-review.
- Module-level framing: [`../SOLUTION.md`](../SOLUTION.md)
  (in particular the "presentation" section and the common
  mistakes list).
- Companion exercises: [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
  (strategy memo; the pre-read for this meeting),
  [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
  (stakeholder map; whose residual opposition populates
  Slide 4), [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
  (roadmap; this presentation is its Week 13 culmination).
- Related modules: [`../../mod-601-org-wide-architecture/SOLUTION.md`](../../mod-601-org-wide-architecture/SOLUTION.md)
  for the architectural altitude the decision ratifies, and
  [`../../../projects/project-03-governance-framework/SOLUTION.md`](../../../projects/project-03-governance-framework/SOLUTION.md)
  for the governance venues the post-decision cadence will
  attach to.
