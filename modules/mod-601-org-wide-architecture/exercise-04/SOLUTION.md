# SOLUTION — mod-601 exercise-04 (Multi-Year Architecture Roadmap)

> Read this *after* drafting your own roadmap. The paired learner
> prompt lives in the sibling learning repo at
> `lessons/mod-601-org-wide-architecture/exercises/exercise-04-roadmap.md`.
> This file is a rubric plus a worked roadmap; it is not the
> prompt itself.
>
> Module context: see [`../SOLUTION.md`](../SOLUTION.md) §"The
> roadmap (exercise 04)" for the altitude and the three failure
> modes the module explicitly calls out (all build / no sunset,
> no decision points, one person's opinion).

## 1. Solution overview

The deliverable is a **multi-year architecture roadmap** that
spans three to five horizons (now / next / later, or
6mo / 1yr / 2yr / 3yr) and does five things:

1. Names cross-team dependencies across horizons.
2. Treats *sunsets* (what we are retiring) as first-class
   alongside builds.
3. Flags explicit decision points — "if we ship X by Q2, we
   proceed; if not, we re-plan."
4. States what is deliberately *not* on the roadmap, and why.
5. Carries the signature of at least three senior reviewers
   who pushed back and were incorporated.

A roadmap that ages well does not predict the future
accurately — it makes the dependencies visible so today's
decisions are aware of next year's commitments. The module's
single sharpest statement about roadmaps: *multi-year
architecture roadmaps are mostly wrong on the out-years, and
that is fine* (see [`../SOLUTION.md`](../SOLUTION.md) §"The
roadmap"). The point is the dependency graph and the decision
gates, not the Gantt-chart precision.

For AI-infrastructure roadmaps specifically, horizons should
include at least one **governance** workstream alongside the
**platform / model / data** workstreams. Evaluation-set
lifecycle, model registry, provenance, incident-reporting —
these are first-class items in a NIST AI RMF–aligned roadmap
and are often the workstreams that external forces
(regulators, auditors, procurement) will force first (see
`nist-ai-rmf`).

## 2. Worked answer or implementation

### 2.1 Required shape

A principal-altitude roadmap has four structural elements:

| Element | Purpose | Failure if missing |
|---|---|---|
| **Horizons** (3–5) | Make the time dimension explicit without false precision. | Month-by-month roadmaps age in weeks. |
| **Workstreams** (3–6) | Separate the concerns (platform, data, governance, decommission, enablement). | Single-workstream roadmaps hide dependency crossings. |
| **Decision points** | "If X by Q2, proceed; else replan." | Roadmaps without decision points become fictions the team defends forever (module failure mode 2). |
| **Sunset items** | Make retirement visible alongside build. | All-build roadmaps generate debt at a constant rate (module failure mode 1). |

### 2.2 Worked example — AI-infrastructure roadmap, mid-size org

The following is a worked three-year roadmap at the correct
altitude and density. It is illustrative — specific workloads,
counts, and dates are placeholders a learner would replace
with their own org's state. It continues the inference-platform
scenario from
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md).

#### Horizon 1 — 6 months ("Now")

| Workstream | Build | Sunset | Decision point |
|---|---|---|---|
| **Serving platform** | `inference-platform` gates on eval-manifest + provenance. First two Tier-1 workloads migrate. | FastAPI pattern frozen to new production workloads. | **If `inference-platform` holds p99 SLO across the first two workloads at +90 days**, proceed to H2 migrations. Else: freeze, root-cause, and replan at the horizon boundary. |
| **Evaluation** | Shared eval harness v1 — shipped as a library, opt-in. | Legacy per-team eval scripts documented but not yet deprecated. | Measure adoption: ≥3 teams on shared harness by end of horizon. If <3, re-scope. |
| **Governance** | Model registry populated for all production models. Incident contract published. | Shadow registries deprecated. | Model inventory completeness ≥95% by end of horizon (NIST AI RMF Govern function; see `nist-ai-rmf`). |
| **Enablement** | Migration playbook published; office hours stood up. | Ad-hoc migration consulting (free-form Slack support) wound down. | No decision point — this is overhead that must happen for the other workstreams to proceed. |

#### Horizon 2 — 12 months ("Next")

| Workstream | Build | Sunset | Decision point |
|---|---|---|---|
| **Serving platform** | 80% of Tier-1 workloads on `inference-platform`. First regulated workload live. | TF-Serving: begin decommission runbook (not yet deleted). | **Regulated-workload go/no-go** at month 9: either the compliance audit passes and we commit to the H3 timeline, or we scope back to internal workloads only. |
| **Evaluation** | Shared eval harness v2 — mandatory for new production models. CI integration. | Legacy per-team eval scripts formally deprecated with 2-quarter sunset. | Fail-rate on eval gates <10% for well-formed teams by end of horizon; else the gate design is wrong. |
| **Governance** | Provenance logging mandatory. Model incident contract tested with first simulated incident. | N/A — governance workstream adds without removing at this horizon. | NIST AI RMF Measure-function coverage audit — pass criteria defined at horizon start (see `nist-ai-rmf`). |
| **Threat modeling** | First org-wide MITRE ATLAS threat model exercise against the serving + registry surface (see `mitre-atlas`). | N/A — new workstream. | If threat model surfaces a high-severity gap, it preempts H3 planning. |
| **Enablement** | Migration SLA published. Platform SRE on-call stood up. | Original migration office hours wind down as playbook stabilizes. | No decision point. |

#### Horizon 3 — 24 months ("Later")

| Workstream | Build | Sunset | Decision point |
|---|---|---|---|
| **Serving platform** | 95%+ of production workloads on `inference-platform`. Tail stabilized as named exception class. | TF-Serving: full decommission. FastAPI pattern restricted to prototype only. | **End-state check:** the 5% exception class is documented, named, and has a business reason. If it is drift (teams who just didn't migrate), re-open H2 enablement budget. |
| **Evaluation** | Eval provenance in the model registry, queryable. | Any remaining per-team harness is removed. | Eval-data lineage audit against a defined slice; pass criteria set at horizon start. |
| **Governance** | Govern/Map/Measure/Manage coverage audit passes end-to-end (see `nist-ai-rmf`). | Legacy incident-reporting channels consolidated. | External audit readiness check — if we cannot pass a hypothetical regulator audit at this horizon, replan H4. |

#### Horizon 4 — 36 months ("Later still, mostly directional")

The roadmap at this horizon names *directions*, not
deliverables. It exists to constrain H1–H3 decisions, not to
commit to H4 artifacts. Typical content: "we expect the
industry to converge on \[standard X\]; we will not fork from
it in H1–H3 in ways that preclude adopting it at H4."

Submissions that fill H4 with specific deliverables are
usually overconfident; submissions that leave H4 blank are
missing the dependency-constraining function this horizon
serves.

### 2.3 What is *not* on this roadmap

The module requires an explicit "not on the roadmap" section.
Worked examples:

- **Model-training platform consolidation.** Known debt, not on
  this roadmap because the H1–H2 serving migration is the
  binding constraint on team attention. Revisit at H3 planning.
- **Multi-cloud serving.** Not on the roadmap because the
  business case for multi-cloud at our scale is thin. If the
  business case changes (acquisition, regulatory requirement),
  re-open as an H2 decision point.
- **Replacing the feature store.** Known pain point. Carrying
  cost has been measured and is below the retirement cost's
  interest at current rates. Revisit at H3.

A roadmap without a "not on the roadmap" section tells the
reader the author has not made the hard cuts — see
[`../SOLUTION.md`](../SOLUTION.md) §"The roadmap," point 5.

### 2.4 Review signatures

Named reviewers, with a one-line summary of pushback that
was incorporated:

- **\[Principal, Research Platform\]** — pushed back on the
  H1 TF-Serving freeze window, argued for an extra quarter of
  overlap; roadmap moved the TF-Serving decommission from H2
  to H3 as a result.
- **\[Director, ML Product\]** — argued the H2 regulated-workload
  go/no-go should have an explicit replan cost, not just a
  go/no-go; roadmap now names the replan scope.
- **\[Senior SRE, inference\]** — flagged that the H1 SLO gate
  was not operationally defined; the gate now names p99
  latency on named workloads, not an abstract SLO.

A roadmap without named reviewers and incorporated pushback
reads as the author's personal preference, not an architectural
position (see [`../SOLUTION.md`](../SOLUTION.md) §"The roadmap"
failure mode 3).

## 3. Validation steps

A learner can self-check a draft against seven criteria before
submitting:

1. **Horizon count check.** Are there 3–5 horizons, not
   month-by-month quarters? If month-by-month, collapse first.
2. **Sunset-visibility check.** Does every horizon have at
   least one sunset item? If H1 has only builds, the roadmap
   is adding debt (see [`../SOLUTION.md`](../SOLUTION.md)
   §"The roadmap," failure mode 1).
3. **Decision-point check.** Does every horizon have at least
   one named decision point with a measurable pass criterion?
   Decision points without measurable criteria do not actually
   gate anything.
4. **Dependency-crossing check.** Are there explicit arrows (in
   prose or diagram) linking workstreams across horizons? A
   per-workstream list without cross-workstream dependencies
   misses the point of the artifact.
5. **"Not on the roadmap" check.** Is there a section naming
   deliberately-excluded items with the reason? If not, add
   one (see [`../SOLUTION.md`](../SOLUTION.md) §"The roadmap,"
   point 5).
6. **Reviewer check.** Are there ≥3 named reviewers with
   incorporated pushback? If reviewers are named but no
   pushback was incorporated, either the roadmap is perfect
   (unlikely) or the reviewers did not engage (likely).
7. **Source-pinning check.** Every quantitative claim traces
   to an internal metric with a defined baseline, a public
   source with a URL + access date, or an explicit
   `<!-- needs-research: ... -->` note. No invented numbers.

For AI-infrastructure roadmaps, add:

8. **NIST AI RMF coverage check.** Across the roadmap, is
   each of Govern / Map / Measure / Manage touched by at
   least one workstream in at least one horizon? If a function
   is absent, note why (see `nist-ai-rmf`).
9. **Threat-surface check.** Does the roadmap include an
   explicit MITRE ATLAS exercise or equivalent in a named
   horizon? Roadmaps that treat threat modeling as "it will
   happen somewhere" tend not to actually do it (see
   `mitre-atlas`).
10. **OWASP ML Top 10 trace.** For each build item that
    touches serving / training / data, note which OWASP ML
    Top 10 risks it retires, carries, or newly creates (see
    `owasp-ml-top-10`).

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes; ≤ 8
fails; 9–10 is a revision.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **Structure** | No clear horizons / workstreams. | Horizons OR workstreams, not both. | 3–5 horizons × 3–6 workstreams, clearly labeled. | As above, plus the horizon definitions are defended (why 6/12/24/36 and not another choice). |
| 2 | **Sunsets** | No sunset items. | One token sunset. | Sunset items present in each horizon. | As above, plus the sunset list includes items the author regrets having to carry — i.e. trade-offs, not only easy wins. |
| 3 | **Decision points** | None, or vague ("we'll revisit"). | Named gates without measurable criteria. | Named gates with measurable pass criteria. | As above, plus the replan cost for each gate is estimated. |
| 4 | **Dependency visibility** | Per-workstream lists with no crossings. | Dependencies mentioned in prose. | Dependencies explicit (arrows, callouts) between horizons. | As above, plus at least one dependency crossing is a *constraint* on H1 decisions ("we cannot do X now because it forecloses Y in H3"). |
| 5 | **Review discipline** | One author, no review trail. | Reviewers listed, no pushback incorporated. | ≥3 reviewers with incorporated pushback. | As above, plus the roadmap carries a documented delta from a prior version. |

A roadmap that scores 3 on every dimension but invents
quantitative claims (team sizes, costs, latencies) is capped
at 10 — invented numbers are a worse failure than any gap on
the rubric.

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) §"The roadmap"
and §"Common mistakes graders see," plus failure modes
specific to this exercise:

1. **All build, no sunset.** A roadmap that only adds systems
   is a roadmap that generates tech debt at a constant rate.
   Carrying this forward is the module's single most-cited
   roadmap failure
   (see [`../SOLUTION.md`](../SOLUTION.md) §"The roadmap,"
   failure mode 1).
2. **No decision points.** "We'll know by Q3" is not a
   decision point; it is a deferral. A real decision point
   has a measurable criterion, a date, and a named replan
   cost
   (see [`../SOLUTION.md`](../SOLUTION.md) §"The roadmap,"
   failure mode 2).
3. **One person's opinion.** A roadmap that hasn't survived
   pushback from at least three senior engineers is untested.
   This is the module's third roadmap failure mode and the
   most common reason strategic plans fall apart on first
   contact
   (see [`../SOLUTION.md`](../SOLUTION.md) §"The roadmap,"
   failure mode 3).
4. **No kill criteria.** A project without "we'd stop this
   if X" is a project that will live forever even when it is
   obviously failing
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Common mistakes
   graders see," item 4).
5. **Month-by-month precision.** Roadmaps that commit to
   specific deliverables in month 29 are overconfident. The
   point of H4 is to constrain H1–H3, not to predict H4.
6. **Missing governance workstream (AI-infra).** AI-infra
   roadmaps that have only platform and model workstreams
   miss the governance surface that external forces will
   force first (see `nist-ai-rmf`).
7. **Confusing roadmap with backlog.** A principal-altitude
   roadmap is 3–6 workstreams × 3–5 horizons = 9–30 cells.
   A roadmap with 200 line items is a backlog, and will be
   treated like a backlog (ignored).

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) — the
  authoritative rubric for this exercise.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>.
  Use Govern / Map / Measure / Manage as the spine of the
  governance workstream.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>.
  Informs the threat-modeling items in the roadmap.
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Trace per-build-item which risks are retired, carried, or
  newly created.
- Related modules in-repo:
  - [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
    — the strategy memo this roadmap executes.
  - [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
    — stakeholder map that owns each workstream.
  - [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
    — financial framing of the investments across horizons.
  - [`../../mod-605-tech-debt-modernization/SOLUTION.md`](../../mod-605-tech-debt-modernization/SOLUTION.md)
    — debt-portfolio framing that feeds the sunset items.
- Roadmap-as-dependency-graph is a long-standing architecture
  convention; the module's contribution is the insistence on
  sunset visibility, decision points with replan cost, and
  the "not on the roadmap" section.
