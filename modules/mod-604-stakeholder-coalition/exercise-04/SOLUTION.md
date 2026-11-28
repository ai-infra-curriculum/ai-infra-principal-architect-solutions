# SOLUTION — mod-604 exercise-04 (Coalition Roadmap)

> Read this *after* attempting the roadmap deliverable. This
> is a rubric plus a worked structural template, not a model
> answer. The module-level framing lives in
> [`../SOLUTION.md`](../SOLUTION.md); this file expands the
> "roadmap" section into a per-exercise grading surface.
>
> The paired learner brief lives in
> `ai-infra-principal-architect-learning/lessons/mod-604-stakeholder-coalition/exercises/exercise-04-roadmap.md`.
> The scenario the learner submits against is defined by that
> brief and is authoritative for grading; this SOLUTION defines
> the shape and altitude a passing submission must hit.

## 1. Solution overview

The exercise asks the learner to produce **a coalition-building
roadmap for a specific AI-infrastructure decision** — the
time-sequenced plan of conversations, artifacts, and decision
points over a ~90-day window that moves the stakeholder map
from its current state (exercise-03 §2.2) to its target state
(exercise-03 §2.3) and culminates in the decision meeting
(exercise-05).

The characteristic failure the exercise exists to prevent:
engineers who sequence coalition work as an *engineering*
project (requirements, design, implementation, review) rather
than as *political* work. A coalition roadmap is sequenced
around **decision points and stakeholder moves**, not around
engineering milestones. The engineering milestones (the
prototype, the benchmark, the security exhibit) are *inputs*
to coalition moves; they are not the moves themselves.

Timing is load-bearing. The module teaches a ~90-day cadence
for significant architectural decisions: faster produces a
coalition that has not been pressure-tested; slower lets the
political winds shift mid-flight. A roadmap that compresses the
window below 30 days or extends it past 180 days must defend
the compression or extension explicitly.

## 2. Worked answer or implementation

A passing roadmap has six blocks. Expect 3–5 pages of Markdown
plus one Gantt-shaped visualization or table.

### 2.1 The decision anchor and timing (≈ ¼ page)

One short paragraph identifying the decision (same as
exercise-02 §2.1 and exercise-03 §2.1 if the learner is using
one scenario across exercises) *and* the external timing
constraint that fixes the decision meeting date: an upcoming
budget cycle, a renewal date, a planned reorg, a regulatory
deadline. Coalition work without a forcing function tends to
expand to fill available time; the forcing function anchors the
roadmap.

Example: "Decision meeting target: 2027-03-15, aligned with
the FY27 capex planning deadline. Coalition work runs
2026-12-14 → 2027-03-15 (13 weeks). Compressing below 10 weeks
is infeasible due to the compliance pre-review window;
expanding past 16 weeks risks a Q2 reorg announced for 2027-04."

### 2.2 Phase structure (≈ ½ page)

Name the four phases and their purposes. The canonical cadence:

| Phase            | Weeks | Purpose                                                                 | Key output                                                                 |
|------------------|-------|--------------------------------------------------------------------------|----------------------------------------------------------------------------|
| Discovery        | 1–4   | Elicit objections and leverage from every stakeholder before building   | 1-1 notes; updated stakeholder map; identified top 3 objections            |
| Prototype        | 5–8   | Produce the technical artifacts that address the top 3 objections       | Benchmark; security exhibit; compliance exhibit; peer architecture review  |
| Memo circulation | 9–12  | Draft the decision memo; circulate privately; collect written comments  | Signed-off memo; residual opposition named; approver pre-briefed           |
| Decision         | 13    | Ratify the decision in the scheduled meeting; initiate maintenance      | Approval with named conditions; monthly maintenance cadence committed      |

The phase structure is *the shape of the coalition*, not the
shape of the engineering work. Submissions that merge phases
("Discovery and Prototype in parallel") typically produce
prototypes that solve the wrong objections, because the
objections were not elicited before the build.

### 2.3 Weekly plan with milestones (≈ 1½ pages)

A week-by-week plan with explicit entries. Each week names:
(a) the stakeholder-facing move (1-1, exhibit share, review
session), (b) the artifact being produced or circulated, and
(c) the stakeholder-map delta expected.

**Phase 1 — Discovery (Weeks 1–4).**

| Week | Move                                                        | Artifact                                  | Map delta expected                                        | Dependency                           |
|------|-------------------------------------------------------------|-------------------------------------------|------------------------------------------------------------|---------------------------------------|
| 1    | 1-1 with Security Head; share threat model draft           | Threat model v0.1 (OWASP ML Top 10-mapped) | Security Head confidence → High                            | Proponent's own manager briefed       |
| 1    | 1-1 with Compliance Head                                   | Data-flow sketch; AI RMF mapping          | Compliance Head confidence → High                          | Manager briefed                       |
| 2    | 1-1 with Director, ML Research; ask about shadow deploys   | Discovery notes                           | Research position: Weak Oppose (confirmed) → actionable    | Week 1 learnings                      |
| 2    | 1-1 with Director, Product Y (migration burden on them)    | Discovery notes                           | Product Y confidence → High                                | —                                     |
| 3    | 1-1 with FP&A business partner                             | Draft cost model                          | FP&A confidence → High                                     | Preliminary capex estimate            |
| 3    | Proponent's skip-level brief                               | One-pager                                 | Management chain surprise-free                             | Manager alignment from Week 1         |
| 4    | 1-1 with Approver (CTO delegate)                           | Decision-shape one-pager                  | Approver aware; neutral but informed                        | All prior Discovery 1-1s complete     |
| 4    | Checkpoint: update stakeholder map; identify top-3 objections | Updated map; objections dossier         | Clear Prototype-phase targets                               | All Discovery 1-1s complete           |

**Phase 2 — Prototype (Weeks 5–8).**

| Week | Move                                                        | Artifact                                  | Map delta expected                                        | Dependency                           |
|------|-------------------------------------------------------------|-------------------------------------------|------------------------------------------------------------|---------------------------------------|
| 5    | Benchmark harness showing latency parity on representative workload | Benchmark report                   | Research: Weak Oppose → Neutral                            | Top objection from Week 4 dossier     |
| 6    | Security exhibit mapped to OWASP ML Top 10 and ATLAS tactics | Security exhibit v1                       | Security Head: Neutral → Weak Support                      | Threat model from Week 1              |
| 7    | Compliance exhibit mapped to NIST AI RMF functions          | Compliance exhibit v1                     | Compliance Head: Neutral → Weak Support                    | Data-flow from Week 1                 |
| 8    | Peer architecture review session                           | Peer review sign-off                      | Peer architect: Neutral → Weak Support                     | Benchmark, security, compliance exhibits complete |

**Phase 3 — Memo circulation (Weeks 9–12).**

| Week | Move                                                        | Artifact                                  | Map delta expected                                        | Dependency                           |
|------|-------------------------------------------------------------|-------------------------------------------|------------------------------------------------------------|---------------------------------------|
| 9    | Draft decision memo; circulate to full coalition            | Decision memo v1                          | Written feedback from all Support and Neutral              | Phase 2 exhibits                      |
| 10   | Second-round 1-1s with remaining Weak Oppose                | Memo v2; objection resolution log         | Remaining Weak Oppose: convert or formally dissent          | Memo v1 feedback                      |
| 11   | Approver pre-brief                                         | Executive summary (2 pages)               | Approver: Neutral → Weak Support                           | Memo v2 stabilized                    |
| 12   | Final memo v3; distribute to meeting attendees              | Decision memo v3                          | No surprises in Week 13                                     | Approver pre-brief complete           |

**Phase 4 — Decision (Week 13).**

| Week | Move                                                        | Artifact                                  | Map delta expected                                        | Dependency                           |
|------|-------------------------------------------------------------|-------------------------------------------|------------------------------------------------------------|---------------------------------------|
| 13   | Decision meeting                                           | Meeting minutes; decision record          | Approval with named conditions                              | Memo v3 distributed                   |

Each row justifies its own existence. "Generic communication"
entries ("send update to stakeholders") fail dimension 4 of the
rubric.

### 2.4 Parallel paths and critical path (≈ ½ page)

Two paragraphs plus a dependency sketch.

- **Parallel paths.** The Discovery 1-1s (Weeks 1–4) run in
  parallel. The Prototype artifacts (Weeks 5–8) run in
  parallel — the benchmark does not block the security
  exhibit. Memo circulation in Weeks 9–12 is partially
  sequential because feedback from v1 feeds v2.
- **Critical path.** Identify the single path that, if slipped,
  slips the decision meeting. In the worked example: the
  security exhibit depends on the threat model (Week 1) *and*
  the benchmark (Week 5 — security asks about model exfil
  risk under load); the compliance exhibit depends on the
  security exhibit (because the data-handling controls referenced
  in the compliance exhibit come from the security design).
  The critical path is therefore: Week 1 threat model →
  Week 5 benchmark → Week 6 security exhibit → Week 7
  compliance exhibit → Week 9 memo v1 → Week 11 approver
  pre-brief → Week 13 decision.

Submissions that identify a critical path shorter than 4 weeks
have mis-modeled the dependencies; submissions that identify
every entry as critical-path have not thought about the graph.

### 2.5 Post-decision maintenance cadence (≈ ½ page)

Two paragraphs plus a table.

- **The first two quarters.** The coalition that approved the
  decision will fragment unless maintained. A monthly 30-minute
  touchpoint with the coalition (or a written update plus
  asynchronous 1-1s with the three highest-leverage members)
  for the first two quarters is the right default. The content
  of the touchpoint is **progress against the commitments made
  at the decision meeting**, including the residual-opposition
  commitments.
- **The first year.** Quarterly review for the balance of the
  year, embedded into whatever governance venue already
  exists (architecture review board, platform council,
  governance council — see
  [`../../../projects/project-03-governance-framework/SOLUTION.md`](../../../projects/project-03-governance-framework/SOLUTION.md)).
  Coalition work is not "done" at Week 13; the decision
  commits the proponent to a multi-quarter maintenance
  obligation.

| Cadence   | Audience                                   | Format                   | Duration        |
|-----------|---------------------------------------------|---------------------------|-----------------|
| Monthly   | Coalition Supporters + Weak Supporters      | 30-min sync + written     | Q1 and Q2       |
| Monthly   | Residual-opposition stakeholders            | 1-1, written follow-up    | Q1 only         |
| Quarterly | Full coalition and governance venue         | Written update + readout  | Balance of year |
| Ad hoc    | Any stakeholder on triggered event          | 1-1                       | Ongoing         |

### 2.6 Risks and kill-criteria (≈ ½ page)

Name at least five risks the roadmap faces and the trigger
that would force a change of plan.

- **Sponsor departure in Weeks 1–8**: re-brief presumptive
  successor; delay decision meeting by one cycle if successor
  is unknown.
- **Peer-firm AI incident in Weeks 1–12**: accelerate security
  exhibit; expect Security position to move but confidence
  to drop.
- **Regulatory guidance published in Weeks 1–12**: pause
  compliance exhibit; re-scope data-handling section.
- **Budget freeze announced in Weeks 1–8**: switch to v2 scope
  (one workload migrated in FY27, remaining in FY28); re-confirm
  with FP&A.
- **Memo v1 reveals a load-bearing objection not surfaced in
  Discovery**: pause circulation; return to targeted 1-1 with
  the originating stakeholder; extend by one week.
- **Coalition cannot be assembled by Week 12**: *withdraw
  from the FY27 cycle* rather than force a vote the proponent
  will lose. Retry in H2 cycle with a revised proposal. This
  is the roadmap's kill-criterion; submissions without one are
  implicitly committed to forcing a bad decision.

## 3. Validation steps

A learner can self-check the roadmap against these gates
before submitting:

1. **Forcing-function gate**. Is the decision date anchored to
   a specific external event (budget cycle, renewal,
   regulatory deadline)? If not, the roadmap has no gravity
   and will drift.
2. **Phase-order gate**. Does the plan run Discovery → Prototype
   → Memo circulation → Decision, with Discovery completed
   before Prototype begins? Submissions that build the
   prototype before completing Discovery are optimizing for
   engineering comfort at the cost of coalition quality.
3. **Week-1 veto-stakeholder gate**. Are Security and
   Compliance 1-1s in Week 1 or 2? If they first appear in
   Phase 2 or later, the module §"Common mistakes" §3
   failure.
4. **Manager-chain gate**. Does Week 1 or 2 include the
   proponent's manager brief? If not, the roadmap repeats
   module §"Common mistakes" §2.
5. **Specificity gate**. Does every weekly entry name a
   move, an artifact, and an expected map delta? "Socialize
   with stakeholders" entries fail.
6. **Critical-path gate**. Does §2.4 name a specific critical
   path of 4–7 steps, with the slack on non-critical paths
   identified?
7. **Maintenance gate**. Does §2.5 commit to a
   post-decision cadence of at least 6 months? Without this,
   the coalition fragments before the project ships.
8. **Kill-criterion gate**. Does §2.6 name the condition
   under which the proponent would withdraw the proposal
   rather than force a losing vote? If not, the roadmap is
   committed to forcing an outcome regardless of readiness.
9. **Coherence gate**. Do the Phase 2 artifacts close the
   deltas named in exercise-03 §2.4, and does the Phase 3
   memo match exercise-02 §2.1? Internal inconsistency across
   coalition artifacts is the single most common grader catch.

The runnable validation for this exercise is a **sponsor
walkthrough**: a trusted peer or manager reads the roadmap and
asks, at each week, "what happens if this move does not land?"
If the proponent has an answer for more than half the weeks,
the plan has contingency; if not, the plan is a wish list.

## 4. Rubric or review checklist

Grade each dimension on a 1–4 scale. Total of 28 possible;
~ 21 is passing at principal-architect altitude.

| # | Dimension                     | 1 (fail)                                       | 2 (weak)                                       | 3 (pass)                                                | 4 (distinction)                                                                 |
|---|-------------------------------|-------------------------------------------------|-------------------------------------------------|----------------------------------------------------------|---------------------------------------------------------------------------------|
| 1 | Forcing function              | Absent                                         | Mentioned but not date-anchored                 | Specific external event with a date                     | Date plus named fallback cycle if the window is missed                          |
| 2 | Phase structure               | One phase or non-standard ordering              | Phases named but overlap incorrectly            | Four standard phases in order                            | Phase boundaries have explicit entry/exit criteria                              |
| 3 | Weekly plan                   | Monthly bullets                                 | Weekly entries but generic                       | Weekly entries with move, artifact, map delta            | Weekly entries plus dependency graph                                            |
| 4 | Critical path                 | Not identified                                  | Every entry marked critical                      | Specific 4–7 step critical path identified               | Critical path plus slack analysis on non-critical paths                         |
| 5 | Parallel paths                | All sequential                                  | Some parallelism, undocumented                   | Explicit parallel paths with dependencies                | Parallel paths plus synchronization points named                                |
| 6 | Post-decision maintenance     | Absent                                         | Mentioned                                        | Specific cadence for ≥ 6 months                          | Cadence tied to a named governance venue and a named trigger                    |
| 7 | Risks and kill-criteria       | Absent                                         | ≤ 3 risks, no kill-criterion                     | ≥ 5 risks with mitigations; kill-criterion named         | Kill-criterion plus a specified fallback cycle for retry                        |

Grading is coherence-weighted: a roadmap that scores 3
everywhere is stronger than one that scores 4 on two rows and
1 on another. Inconsistency with the exercise-02 memo or the
exercise-03 map drops the overall grade below any
single-dimension score.

## 5. Common mistakes

1. **Engineering-shaped sequencing.** The roadmap reads as
   Requirements → Design → Implementation → Review and the
   coalition work is bolted on. Coalition work sequences
   around stakeholder moves, not engineering milestones.
2. **Prototype before Discovery.** Building the benchmark
   before eliciting the Research team's actual objection.
   The benchmark then addresses the proponent's imagined
   objection rather than the stakeholder's real one, and the
   Research position does not move.
3. **Veto holders in Phase 2 or later.** Security and
   Compliance pulled in once the exhibits are "ready."
   Rework is inevitable, and the delay compounds.
4. **No manager-chain brief.** Proponent and sponsor ride
   through Phase 1 without briefing the proponent's own
   manager. The manager finds out at Memo v1 and is annoyed.
5. **No kill-criterion.** The roadmap has no exit. By Week 11
   it is obvious the coalition is not there, but the plan has
   no permission to withdraw, so the proponent forces the
   vote and loses.
6. **Over-compressed window.** 30-day cadence for a decision
   that needs 90. Produces a coalition that has not been
   pressure-tested; stakeholders defect at Week 2 of
   implementation because they never fully committed.
7. **Over-expanded window.** 180+ day cadence. Political winds
   shift mid-flight; the proponent's sponsor rotates, a new
   priority displaces the proposal, or a reorg scrambles the
   stakeholder map. Coalition decay outpaces coalition building.
8. **Omitting maintenance.** The roadmap ends at Week 13. The
   coalition fragments by Q3 and the project loses air cover
   during implementation.
9. **"Communicate" entries.** Weekly plan rows that read
   "communicate with stakeholders" or "send update." Not
   plannable; not auditable.
10. **No parallel paths.** Serializing work that could run in
    parallel. The 1-1s with Security, Compliance, Research,
    and FP&A should run in parallel in Phase 1; serializing
    them turns a 4-week phase into an 8-week one and loses
    the forcing-function alignment.

## 6. References

- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>
  . Phase 1 Week 1 threat model and Phase 2 Week 6 security
  exhibit should both map to specific items in the OWASP ML
  Top 10.
- MITRE ATLAS — <https://atlas.mitre.org/>. Security
  stakeholders may require ATLAS tactic coverage as a
  condition of moving from Neutral; the Phase 2 Week 6 exhibit
  should cite ATLAS tactic / technique IDs for every
  adversarial scenario the proposed system claims to address.
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>.
  Phase 2 Week 7 compliance exhibit should map proposed
  controls to AI RMF Govern / Map / Measure / Manage
  activities; a compliance stakeholder will often review
  against this structure rather than ad-hoc.
- Module-level framing: [`../SOLUTION.md`](../SOLUTION.md)
  (in particular the "roadmap" section).
- Companion exercises: [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
  (strategy memo whose plan this roadmap operationalizes),
  [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
  (stakeholder map whose deltas the weekly plan closes),
  [`../exercise-05/SOLUTION.md`](../exercise-05/SOLUTION.md)
  (presentation that ratifies the Week 13 decision).
- Related modules: [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
  for the budget-cycle forcing functions and
  [`../../mod-605-tech-debt-modernization/SOLUTION.md`](../../mod-605-tech-debt-modernization/SOLUTION.md)
  for the modernization-decision shape that most commonly
  needs a coalition roadmap.
