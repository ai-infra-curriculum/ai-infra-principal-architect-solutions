# SOLUTION — exercise-04 Modernization Roadmap

> Read this *after* drafting your own roadmap. The paired learner
> prompt lives in the sibling learning repo at
> `lessons/mod-605-tech-debt-modernization/exercises/exercise-04-roadmap.md`.

Module context: see [`../SOLUTION.md`](../SOLUTION.md) §"Roadmap
(exercise 04)" for the standard phase shape and the three named
failure modes (no visible value until phase N, no still-on-track
checkpoint, underweighting decommission).

## 1. Solution overview

The deliverable is a **phase-by-phase modernization roadmap** that
shows business value *at each phase*, not only at the end. It has
four mandatory parts:

1. A **phase table** with duration, scope, and the specific business
   value visible at the end of the phase.
2. A **checkpoint discipline** — the explicit go / pause / unwind
   decision each phase ends with.
3. A **decommission plan** for the legacy system, with its own
   phase and exit criteria.
4. An **assumptions-and-reversals list** — the top 3–5 things that
   could change the plan, and what the roadmap does in each case.

A passing roadmap can be read by an executive and answered with
"here is when I first see benefit; here is when the program is at
risk." A failing roadmap is a Gantt chart with no decision structure.

For AI-infrastructure roadmaps, each phase must also carry its
**governance posture change**: what NIST AI RMF function (Govern,
Map, Measure, Manage) coverage improves at the end of the phase,
and what new OWASP ML Top 10 / ATLAS exposure the phase creates or
retires (see `nist-ai-rmf`, `owasp-ml-top-10`, `mitre-atlas`).

## 2. Worked answer or implementation

### 2.1 Phase table

The module's standard five-phase shape, filled in with worked
business-value language:

| Phase | Duration | Scope | Business value visible at end-of-phase | Checkpoint |
|---|---|---|---|---|
| **0. Instrumentation** | 1 quarter | Measure carrying cost of legacy; establish baseline incident rate, deploy duration, and audit-readiness state. | A believed, numeric carrying cost. The exec sponsor can defend the program's premise with a number. | Go / pause: carrying cost measured ≥ threshold? |
| **1. Strangler-fig start** | 1–2 quarters | Façade in front of the legacy; new writes land in the new system; reads still split; no customer-visible change. | No regression. Dual-run proven safe. One new write path demonstrated end-to-end. | Go / pause: dual-run clean for 2 consecutive weeks? |
| **2. Migration wave 1** | 2–4 quarters | First major workload (highest-carry) moved to the new system; legacy retains tail workloads. | Carrying cost drops materially (target: ≥30% of baseline). First audit-readiness improvement visible. | Go / pause: carrying-cost drop measurable? Depending teams' SLOs intact? |
| **3. Migration waves 2…N** | 1–2 quarters each | Remaining workloads, in dependency order, one wave at a time. | Carrying cost continues to drop; each wave retires a specific capability on the legacy. | Per-wave checkpoint: does the next wave still have positive carrying-cost math? |
| **4. Decommission** | 1–2 quarters | Tail users migrated; legacy traffic goes to zero; legacy is turned off and removed. | Carrying cost approaches zero. Legacy-team headcount redeployed. One-time write-down booked. | Go / unwind: anyone still on the legacy without a dated cutover? |

### 2.2 Why each phase is sized the way it is

- **Phase 0 is a quarter because instrumentation always takes
  longer than the originating team thinks.** A modernization that
  skips phase 0 cannot defend its own ROI; the module names this
  as the module's most-cited failure mode (see
  [`../SOLUTION.md`](../SOLUTION.md) §"Common mistakes graders
  see," item 1).
- **Phase 1 is short because the point is to prove dual-run is
  safe, not to migrate any workload.** A long phase 1 is almost
  always a sign that the façade is being used to delay harder
  decisions.
- **Phase 2 is intentionally longer than phase 1 and shorter than
  the sum of phases 3…N.** This is the phase where the carrying
  cost first visibly drops — if phase 2 does not produce a
  carrying-cost drop, phase 3 will not get funded.
- **Phases 3…N are per-wave, 1–2 quarters each.** Each wave gets
  its own checkpoint. A plan that batches multiple waves without
  intermediate checkpoints is the shape that reaches phase N
  without discovering that phase 3 drifted off.
- **Phase 4 (decommission) is always longer than planned.** The
  module warns that the last 10% of users on the legacy are the
  hardest to migrate (see [`../SOLUTION.md`](../SOLUTION.md)
  §"Roadmap" failure modes). Reserve two quarters even if the
  team thinks it can be done in six weeks.

### 2.3 Checkpoint discipline

Every phase ends with the **same three-option decision**:

- **Go.** Continue to the next phase as planned.
- **Pause.** Hold at the current state for one cycle; re-examine
  the assumption that failed. Pause is not failure; pause is the
  mechanism that keeps the program honest.
- **Unwind.** Undo the façade / reverse the dual-run / repay the
  legacy team. Unwind must be a live option at every checkpoint,
  not only in theory. A roadmap that cannot name a way to unwind
  has silently committed to going forward regardless of evidence.

The critical checkpoint is at the end of **phase 2**, where the
carrying-cost math first gets re-validated with real data from the
first wave. A go at that checkpoint commits the organization to
the rest of the waves; a pause here is dramatically less expensive
than a pause at phase 4.

### 2.4 Decommission plan

The decommission phase is a standalone artifact, not a bullet in
phase 4. It has its own exit criteria, its own owner, and its own
budget. The module is specific that the decommission is where
modernizations stall forever (see [`../SOLUTION.md`](../SOLUTION.md)
§"Roadmap" failure modes).

**Decommission exit criteria (all must be true):**

1. Legacy traffic has been below \[threshold\] for \[N\]
   consecutive weeks.
2. No internal team has a dependency on the legacy system in its
   SLO document.
3. The legacy codebase has been archived (read-only), not merely
   deprecated.
4. The platform team no longer carries oncall for the legacy.
5. The financial write-down (or capital release) has been booked
   with finance.
6. (AI-specific) Any NIST AI RMF Measure-function obligations the
   legacy carried have been transferred to the new system, not
   silently retired.

If any criterion is not met, the program is **not** done. The
temptation to call the program "effectively complete" when traffic
is below 5% but the system is still running is the single most
expensive mistake in the exercise.

### 2.5 Assumptions and reversals

Every roadmap must name the 3–5 things that would change the plan,
and say what the plan does in each case:

| # | Assumption | Reversal |
|---|---|---|
| 1 | Carrying-cost measurement in phase 0 confirms the premise (carrying ≥ X$/y). | If carrying is materially lower, pause after phase 0 and re-write the memo. Do not continue on momentum. |
| 2 | Dual-run in phase 1 is safe. | If dual-run surfaces data-consistency problems, pause and reduce scope of phase 2's first wave rather than pushing through. |
| 3 | Phase 2 produces a measurable carrying-cost drop. | If phase 2 completes without a measurable drop, the carrying-cost method itself is wrong. Re-measure before funding phase 3. |
| 4 | Depending teams' SLOs hold during the overlap. | If any depending team's SLO is breached, pause phase 3 until the root cause is understood. |
| 5 | The legacy team continues to staff the modernization team. | If the legacy team attrites, slow phase 2–3 cadence; do not substitute "new team" headcount as a replacement (see [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md) on the skunkworks failure mode). |

The assumption list is the single most compressed signal that the
roadmap has been written honestly. Rose-tinted roadmaps omit this
table; roadmaps that will survive their first stress test do not.

## 3. Validation steps

Self-check a draft against seven criteria:

1. **Phase 0 present.** Instrumentation has its own quarter. A
   roadmap that compresses phase 0 into "pre-work" or "setup"
   will not be able to defend the ROI math.
2. **Business-value column filled per phase.** No phase has "see
   phase N+1" in the business-value column. If phase K has no
   business value, phase K should not exist.
3. **Checkpoint discipline per phase.** Go / pause / unwind
   present as a live option, not a formality.
4. **Phase 2 is specifically defended.** The carrying-cost drop
   target is stated numerically.
5. **Decommission is a phase, not a bullet.** Phase 4 has its own
   exit criteria.
6. **Assumptions-and-reversals table present** with ≥3 rows.
7. **No Gantt chart.** The module is specific that month-by-month
   bar charts over-fit (see
   [`../../project-02-technology-roadmap/SOLUTION.md`](../../../projects/project-02-technology-roadmap/SOLUTION.md),
   §"What the deliverable is not"). Use phases and durations, not
   bars.

AI-specific additions:

8. **Governance-posture column present.** Each phase names which
   NIST AI RMF function coverage improves at end-of-phase, and
   which OWASP ML Top 10 / ATLAS exposures the phase creates or
   retires.

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **Phase shape** | Fewer than 4 phases, or phase 0 absent. | 5 phases present but durations unrealistic. | 5 phases, realistic durations, decommission as its own phase. | As above, plus each phase has a stated reason for its duration. |
| 2 | **Business value visibility** | Value only at end of program. | Value at mid-program. | Value at end of every phase. | As above, plus each value statement is testable (a number or an audit outcome). |
| 3 | **Checkpoint discipline** | No checkpoints. | Checkpoint language at some phases. | Go / pause / unwind at every phase. | As above, plus the end-of-phase-2 checkpoint is explicitly load-bearing. |
| 4 | **Decommission** | Treated as a bullet. | Treated as a phase. | Phase with exit criteria. | Phase with exit criteria + financial write-down / capital release named. |
| 5 | **Honesty (assumptions & reversals)** | Missing. | 1–2 reversals named. | 3–5 reversals in a table. | As above, plus each reversal names the earliest signal that would trigger it. |

Automatic cap: a roadmap with a Gantt chart but no checkpoints
caps at 8.

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) and grader
experience:

1. **All cost, no visible value until phase N.** The named #1
   failure mode for modernization roadmaps. Phase 0's instrument-
   measure-publish is the earliest business value the program can
   produce; use it.
2. **No still-on-track checkpoint.** Modernizations drift when the
   program cannot answer "are we still going to decommission the
   old system?" Build that question into every checkpoint.
3. **Underweighting decommission.** The last 10% of users are the
   stall point. Reserve a full phase. The alternative is "two
   systems forever," which the module calls the worst outcome.
4. **Gantt-chart roadmaps.** Month-by-month bar charts optimize
   for the day the plan is published and rot immediately.
5. **No "reversals" story.** A roadmap that cannot say what would
   change the plan has not internalized that modernization plans
   predictably break at phase 2 (first real data) and phase 4
   (long tail).
6. **Phase 2 scoped as "first big thing."** Phase 2 must be scoped
   to produce the earliest carrying-cost drop measurement; that
   constrains scope, not team preference.
7. **Governance posture absent (AI roadmaps).** Each phase's
   governance change (NIST AI RMF function coverage, OWASP ML Top
   10 exposure delta, ATLAS threat retirement) must be named.

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) —
  authoritative rubric; §"Roadmap" provides the five-phase shape
  used above.
- Related exercises:
  - [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
    — the memo that funds the roadmap.
  - [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
    — the coalition that signs off on each phase.
  - [`../exercise-05/SOLUTION.md`](../exercise-05/SOLUTION.md)
    — the presentation of the roadmap.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>.
  Govern / Map / Measure / Manage are the function coverage
  deltas each phase should be tagged with.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>.
  Threat-model delta per phase.
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Per-phase ML security exposure delta.
- Related capstone:
  [`../../../projects/project-02-technology-roadmap/SOLUTION.md`](../../../projects/project-02-technology-roadmap/SOLUTION.md)
  — the capstone the roadmap plugs into for the full strategic
  package.
