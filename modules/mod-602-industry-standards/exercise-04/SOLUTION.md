## SOLUTION — exercise-04 roadmap

> Read this *after* attempting the roadmap. The deliverable is a
> one- to two-page roadmap — most of it a phase table — that lays
> out the adoption curve for a chosen standard from pilot to
> sunset. The sections below are the shape and the rubric graders
> apply.

## 1. Solution overview

A standards-adoption roadmap is not a project plan. It is the
**cadence** at which an organisation moves from "we have heard of
this standard" to "we require this standard" to "we have retired
the previous one." The principal architect's job is to set the
cadence and to resist the two canonical failure modes: big-bang
mandate without pilot, and pilot forever without ever mandating.

A passing roadmap:

- names the standard, the scope of adoption (which systems, which
  teams, which product boundary), and the horizon;
- lays out the canonical five-phase shape — pilot, reference
  implementation, migration wave 1, mandate, sunset — with target
  durations and entry criteria;
- gives each phase an **entry criterion** (what must be true to
  start it) and an **exit / kill criterion** (what would trigger
  pausing or reversing it);
- names the artefacts the phase produces, so a reviewer knows what
  "pilot complete" actually looks like;
- places explicit dependencies on the stakeholder map from
  exercise 03 — a mandate cannot start until the veto-holders have
  given written endorsement.

The roadmap is *not* a Gantt chart with named sprints. It is a
quarter-granularity cadence document. If the dates are week-level,
the altitude is wrong.

## 2. Worked answer or implementation

Below is a worked roadmap at the shape and depth the rubric asks
for. The scenario is **adoption of MITRE ATLAS as the shared
adversarial-ML threat taxonomy across a five-to-ten platform-team,
fifty-to-hundred product-team organisation**. Scale matters: at
10× smaller scale, the roadmap collapses into a single phase; at
10× larger, every phase doubles.

### 2.1 Roadmap header

```
Standard:   MITRE ATLAS (adversarial ML threat taxonomy)
Scope:      All production ML systems; threat modelling template
            and audit vocabulary.
Horizon:    18 months, pilot through sunset.
Precedent:  Strategy memo [mod-602-industry-standards/exercise-02]
            adopted; stakeholder map [exercise-03] signed.
Author:     [Principal architect]
Date:       [YYYY-MM-DD]
```

The precedent line is required. A roadmap without a sponsoring
memo and a stakeholder map is building on sand.

### 2.2 Phase table

| Phase | Duration | Entry criterion | Activities | Produced artefact | Kill / pause criterion |
|---|---|---|---|---|---|
| Pilot | 1–2 quarters | Memo approved; one volunteer team identified | One team adopts ATLAS vocabulary inside its threat modelling, instrumented for honest comparison with the prior taxonomy | Pilot report: what mapped cleanly, what did not, time-cost delta | Pilot team pulls out; no mapping exists for ≥20% of prior threat IDs; audit process rejects the pilot artefact |
| Reference implementation | 1 quarter | Pilot report accepted; platform team has capacity | Platform team productionises the pilot's mapping; templates, intake forms, documentation updated | Reference templates and intake forms, reviewed by security & GRC | Template cannot pass security review; mapping requires per-team customisation (indicates the reference is not reusable) |
| Migration wave 1 | 2–3 quarters | Reference implementation reviewed and endorsed | Volunteer teams (three to five) migrate; learnings captured; reference is amended if needed | Migration playbook with the amendments | Wave 1 teams fail to complete inside the budget; migration playbook requires substantive rewrites (indicates reference was premature) |
| Mandate | 1–2 quarters | Wave 1 complete; CISO + legal endorsements in place | New systems must use ATLAS vocabulary; old systems enter sunset tier; exceptions granted via named-approver escape hatch | Policy document and exception process | Veto-holder withdraws endorsement; mandate is announced but exception rate climbs above a threshold (indicates premature mandate) |
| Sunset | 6–18 months | Mandate in effect for at least one quarter | Legacy systems migrate (most teams) or are formally deprecated; internal taxonomy retired | Archived legacy taxonomy; retirement record for each legacy entry | A critical system cannot migrate inside the window (triggers replanning); legal / audit rules require retaining the legacy vocabulary alongside |

### 2.3 Cadence commentary

The canonical durations above assume a 5–10 platform-team,
50–100 product-team organisation. Scale changes them:

- **At 10× smaller.** Pilot and reference implementation collapse
  into one phase with a single two-person team. The sunset phase
  often disappears because there was no prior taxonomy to retire.
- **At 10× larger.** Each phase approximately doubles, and the
  migration wave fractures into two or three waves (volunteer,
  regulated-business-unit, remainder). The mandate phase becomes
  the hardest, because the exception process has to be designed
  not to swallow the mandate.

A roadmap that uses the same durations at 10,000-engineer scale as
at 100-engineer scale has not thought about the scale question.

### 2.4 Dependencies

The roadmap does not stand alone. It depends on four artefacts
from elsewhere in the module and the track:

- **Memo** (`exercise-02/SOLUTION.md`) sets the recommendation that
  justifies the roadmap existing.
- **Stakeholder map** (`exercise-03/SOLUTION.md`) names the
  veto-holders whose endorsements are gating phases 2 through 4.
- **Investment thesis**
  (`../../mod-603-multi-year-investment/SOLUTION.md`) supplies the
  budget numbers that constrain the headcount in each phase.
- **Architecture position**
  (`../../mod-601-org-wide-architecture/SOLUTION.md`) names the
  invariants that the standard is operationalising; the mandate
  phase cannot land without those invariants already stated.

A roadmap that invents its own numbers rather than deriving them
from these upstream artefacts will not survive first review.

### 2.5 Length and shape

| Section | Target length | Purpose |
|---|---|---|
| Roadmap header | 7 lines | Forces precedent awareness |
| Phase table | 1 page | The analytic load |
| Cadence commentary | ½ page | Demonstrates scale awareness |
| Dependencies | ½ page | Prevents the roadmap from floating free |

Total: one to two pages. A roadmap that fills more is either over-
promising detail or has slipped into project-plan altitude.

## 3. Validation steps

Five passes:

1. **Entry-and-kill-criterion test.** For each phase, read only
   the entry and kill criteria. Each phase must have both, and
   both must be measurable (observable from outside the team
   driving the phase). "Pilot complete" is not measurable; "Pilot
   report accepted by security review and exception rate below N"
   is.
2. **Veto-dependency test.** Cross-reference the phase table
   against the stakeholder map from exercise 03. Every phase that
   starts without a required veto-holder's endorsement is a
   near-certain stall; move it later.
3. **Scale-awareness test.** Cover the cadence commentary and
   read only the durations. If a reader at 10× the author's
   assumed scale could not use the roadmap, the cadence commentary
   is missing the work.
4. **Dependency-traceability test.** For each dependency (memo,
   stakeholder map, investment thesis, architecture position),
   confirm the roadmap cites the specific artefact and the
   specific commitment it inherits. Vague references do not
   count.
5. **Big-bang / pilot-forever test.** Confirm the roadmap has a
   pilot phase *and* a mandate phase, with the reference
   implementation between them. Missing the pilot is a big-bang
   plan; missing the mandate is a pilot-forever plan.

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds for
revision.

- [ ] Header names the standard, scope, horizon, and the
      precedent memo and stakeholder map.
- [ ] Phase table covers all five canonical phases (pilot,
      reference implementation, migration wave 1, mandate, sunset).
- [ ] Each phase has an entry criterion and a kill / pause
      criterion; both are observable from outside the driving
      team.
- [ ] Each phase names the artefact it produces, so "phase
      complete" is unambiguous.
- [ ] Cadence commentary acknowledges how the durations change at
      10× smaller and 10× larger scale.
- [ ] Dependencies on the exercise-02 memo and exercise-03
      stakeholder map are explicit; the roadmap does not restate
      numbers that belong upstream.
- [ ] Roadmap fits within the one-to-two page budget.

A distinction-level roadmap additionally does one or more of the
following, though none are required to pass:

- [ ] Includes a **what would make us wrong** signal for the
      overall adoption — the metric that, if it fails to move,
      means the standard is not performing and the roadmap should
      be paused.
- [ ] Notes the **escape-hatch** process for the mandate phase and
      names its owner, so exceptions do not silently swallow the
      mandate.
- [ ] Cross-references modernization-sequencing patterns in
      [`../../mod-605-tech-debt-modernization/SOLUTION.md`](../../mod-605-tech-debt-modernization/SOLUTION.md)
      for the sunset wave.

## 5. Common mistakes

1. **Big-bang mandate.** Author writes a one-phase roadmap: "all
   teams adopt by Q3." This is not a roadmap; it is a decree. It
   produces a predictable rebellion from the teams who have never
   touched the standard. Insert a pilot and a reference
   implementation.
2. **Pilot forever.** Author writes a pilot phase that never ends,
   either explicitly ("we will pilot indefinitely") or implicitly
   (no mandate phase). The pilot's learnings are wasted because no
   mandate ever forces the rest of the organisation to apply
   them.
3. **Week-level dates.** Author writes "Week 7: migration wave
   begins." The altitude is wrong — at this level of detail the
   roadmap is a project plan and will drift in the first month.
   Quarter-level granularity is the correct altitude.
4. **No kill criteria.** A roadmap with no kill criteria is a
   roadmap that cannot admit it is wrong. Real programs have at
   least one phase that stalls; name the signal.
5. **Scale blindness.** A roadmap that uses the same durations at
   all scales is the author universalising their current
   employer. Add the scale commentary.
6. **Numbers duplicated from the memo without reconciliation.** If
   the memo says "12-month adoption" and the roadmap says "18
   months" without explanation, one of the two is fictional.
   Either reconcile or flag the deliberate change.
7. **Mandate without an escape hatch.** A mandate with no
   exception process produces a shadow organisation that ignores
   the mandate. Name the exception process and the approver.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "roadmap" section there is the source of the five-phase cadence.
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) — the
  memo whose recommendation the roadmap operationalises.
- [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md) — the
  stakeholder map whose veto-holders gate the phases.
- [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
  — the investment thesis whose budget bounds the headcount in
  each phase.
- [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
  — coalition-plan mechanics for the mandate phase.
- [`../../mod-605-tech-debt-modernization/SOLUTION.md`](../../mod-605-tech-debt-modernization/SOLUTION.md)
  — blast-radius sequencing for the sunset wave.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md) —
  principal-track design philosophy.

### Official standards referenced in the worked answer

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  reference-implementation phase typically produces an AI RMF-shaped
  intake artefact.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE ATLAS — <https://atlas.mitre.org/>. The worked example's
  subject.
