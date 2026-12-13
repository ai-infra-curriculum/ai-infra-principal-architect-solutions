# SOLUTION — mod-601 exercise-03 (Stakeholder Mapping)

> Read this *after* drafting your own stakeholder map. The paired
> learner prompt lives in the sibling learning repo at
> `lessons/mod-601-org-wide-architecture/exercises/exercise-03-stakeholder-mapping.md`.
> This file is a rubric plus a worked map; it is not the prompt
> itself.
>
> Module context: see [`../SOLUTION.md`](../SOLUTION.md)
> §"Stakeholder mapping (exercise 03)" for the altitude and the
> three failure modes the module explicitly calls out
> (one-time artifact, skipping the "low influence, high
> interest" quadrant, confusing role with influence).

## 1. Solution overview

The deliverable is a **stakeholder map plus a set of planned
conversations** for one specific org-wide architecture
initiative. The map is a 2x2 on **influence vs interest** with
5–15 roles per quadrant for a mid-sized org; the planned
conversations are the actual output — the map exists to force
the conversations into existence.

Stakeholder maps are political artifacts disguised as
engineering ones. The failure mode the exercise is written
against is engineers who draw the matrix, stop there, and treat
drawing the matrix as the work. Drawing it is 10% of the work.
The other 90% is the conversation schedule and the briefing
materials the map prescribes
(see [`../SOLUTION.md`](../SOLUTION.md) §"Stakeholder mapping").

For AI-infrastructure initiatives, the stakeholder surface is
wider than for conventional platform initiatives because the
NIST AI Risk Management Framework's "Govern" function
implicates roles that conventional platform work does not —
legal, compliance, risk, model-safety review, data-rights
custodians (see `nist-ai-rmf`). A map that omits these roles
is operating on the wrong surface for AI-infra work.

## 2. Worked answer or implementation

### 2.1 The axes

- **Influence (vertical axis).** The stakeholder's ability to
  move, slow, or stop this initiative. This is not role
  seniority. A senior IC with the CTO's ear has more influence
  than a director without it. Map the reality, not the org
  chart (module failure mode 3).
- **Interest (horizontal axis).** The stakeholder's stake in
  the outcome — how much their quarter changes if this
  initiative ships. A stakeholder with high interest but low
  influence is often the single most valuable source of signal.

Each axis is high / low. The map does not need numeric scores;
the point is the quadrant assignment, not the precision of the
score.

### 2.2 The four quadrants and the standard play

The module names the quadrants and the standard play for each
(see [`../SOLUTION.md`](../SOLUTION.md) §"Stakeholder mapping"
table). The exercise asks the learner to populate each
quadrant with roles from their actual org and plan the
corresponding conversations.

| Quadrant | Typical roles | Standard play |
|---|---|---|
| **High influence, high interest** | VP Eng, CTO, lead architect, principal engineers on affected teams | Keep informed continuously. Co-author artifacts when possible. These are the people whose signature the initiative will eventually need. |
| **High influence, low interest** | CFO, head of legal, head of security (unless the initiative has a direct security angle), board-adjacent executives | Surface only the one or two things they need to decide. Do not overshare — their attention is the resource you're buying. |
| **Low influence, high interest** | Senior ICs and SREs on the teams the initiative affects, platform team members, model-safety reviewers | Bring in early. Their detailed feedback prevents rework. Skipping this quadrant is the module's second-cited failure mode. |
| **Low influence, low interest** | Adjacent teams, vendor PMs, tangential infra teams | Monitor. Do not over-invest. Avoid the common mistake of over-communicating to this quadrant to feel busy. |

### 2.3 Worked example — adopting a shared inference-serving platform

This continues the worked example from the strategy memo in
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md). It
is illustrative — the specific roles, names, and positions are
placeholders a learner would replace with their own org's
reality.

**High influence, high interest**

| Role | Why here | Planned conversation(s) |
|---|---|---|
| VP, ML Platform (initiative sponsor) | Owns the budget and the platform team. | Weekly 1:1 through migration. Co-authors §4 ("bet") of the strategy memo. |
| Principal engineer, Research Platform (owns TF-Serving) | Loses platform authority if initiative ships; owns the migration-receiver side. | Monthly working session through Q1; weekly during the first-wave migration. |
| Director, ML Product Platform (consumer) | Carries the downstream SLOs if migration regresses. | Weekly async status; monthly alignment with VP sponsor. |
| CTO | Sign-off on deprecation of TF-Serving. | Two scheduled checkpoints — at the decision and at the first production migration. |

**High influence, low interest**

| Role | Why here | Planned conversation(s) |
|---|---|---|
| CFO | Signs the capex for `inference-platform` capacity; otherwise indifferent to the stack. | One memo at decision time with the TCO delta. One checkpoint at the Q3 cost readout. |
| Head of Legal | Signs off that the deprecation and the new regulated workloads are compatible with the current `<!-- needs-research: specific-regulatory-regime -->` obligations. | One intake meeting; one review before the first regulated workload lands. |
| Head of Security | Signs off on the new control-plane's attack surface (overlap with MITRE ATLAS tactics; see `mitre-atlas`). | One review at platform-selection time; one at pre-GA; standing escalation path thereafter. |

**Low influence, high interest**

| Role | Why here | Planned conversation(s) |
|---|---|---|
| ML Platform tech lead | Will own the platform day-to-day. Knows where the current abstractions bend. | Weekly 1:1 with initiative lead; co-authors the migration playbook. |
| Senior SRE, inference stack | Carries the on-call pager. Highest-signal source on whether the control-plane assumptions hold. | Pre-GA review session; monthly through migration. |
| Model-safety reviewer | Owns eval-manifest conformance under the AI RMF Govern function. | One scoping session; standing check at each Tier-1 migration. |
| Representative IC from each consumer team (3–5 people) | Carry the migration load team-by-team. | Rotating weekly office hours; one-on-ones at escalation. |

**Low influence, low interest**

| Role | Why here | Planned conversation(s) |
|---|---|---|
| Adjacent data-platform team (upstream of training, not serving) | Not directly affected but will hear about it. | Monthly newsletter inclusion. No scheduled 1:1s. |
| External vendor PM (serving-adjacent SaaS) | Tracks our stack choices; no decision authority. | Quarterly check-in at most. |
| Infra teams whose scope is orthogonal (networking, storage) | Receive migration-wave load but no decision authority. | Named in migration playbook; included in release-note distribution. |

### 2.4 The conversations are the output

The map is the input; the **conversation schedule** is what
gets graded. A map with twelve roles but no scheduled
conversations is theater. The passing submission includes:

- **Owner per conversation.** Who runs it, not "the team."
- **Cadence.** Weekly, monthly, quarterly, or one-off with a
  trigger.
- **Decision this conversation is in service of.** Every
  stakeholder conversation serves either a *decision* (we
  need their signature or their input to a choice) or a
  *signal path* (we need their information to tune the plan).
  Conversations that serve neither should be cut.
- **A review trigger.** Org changes, team reorgs, and
  executive turnover invalidate quadrant placement. Name the
  trigger that re-opens the map.

## 3. Validation steps

A learner can self-check a draft against seven criteria before
submitting:

1. **Quadrant count check.** Are there 3–15 roles per quadrant
   on a mid-sized org map? Quadrants with one role are usually
   missing people
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Common mistakes
   graders see," item 3).
2. **Influence-vs-role check.** Does any placement rely purely
   on org-chart seniority? If yes, re-examine whether the real
   influence is in the same place as the formal authority.
3. **"Low influence, high interest" check.** Is this quadrant
   populated and does it have the richest cadence (weekly /
   early)? If this quadrant is sparse, the initiative is about
   to accrue rework.
4. **Conversation-owner check.** Does every planned
   conversation have a named owner, a cadence, and a decision
   or signal path it serves?
5. **Review-trigger check.** Is there a named event (quarterly,
   reorg, executive change) that re-opens the map?
6. **Over-communication check.** Are "low influence, low
   interest" stakeholders getting monthly cadence or better?
   If yes, cut it — attention burned on this quadrant is
   attention not spent on the other three.
7. **Source-pinning check.** Role placements based on recent
   events (e.g. "the head of X has signaled opposition in
   last month's architecture council") cite the specific
   event or are labeled `<!-- needs-research: ... -->`. No
   invented positions.

For AI-infrastructure initiatives, add:

8. **Govern-function coverage check.** Does the map include
   roles that own NIST AI RMF's Govern function in your org —
   model-safety review, compliance, data-rights, legal, risk?
   An AI-infra map without these roles is incomplete (see
   `nist-ai-rmf`).
9. **Adversarial-surface stakeholder check.** If the initiative
   touches serving, training, or data pipelines, is the role
   that would own response to a MITRE ATLAS event (red team,
   security engineering, incident response) on the map? If no,
   add it (see `mitre-atlas`).

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes; ≤ 8
fails; 9–10 is a revision.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **Quadrant completeness** | One or more quadrants empty. | All four populated but with only 1–2 roles each. | 3–15 roles per quadrant on a mid-sized org map. | As above, plus explicit absence notes ("no CISO because we don't have one; the Head of Security covers this"). |
| 2 | **Influence modeling** | Role mapped straight from org chart. | Some placements explain *why* influence differs from role. | All placements explain the source of influence. | As above, plus the author names where influence will shift during the initiative. |
| 3 | **"Low influence, high interest" depth** | Quadrant empty or token. | Populated with 2–3 ICs but no planned engagement. | Populated and brought in early (weekly / pre-decision). | As above, plus their feedback has an explicit pathway into the strategy memo or roadmap. |
| 4 | **Conversation plan** | Map with no plan. | Cadences named, owners unclear. | Owners + cadences + decision each conversation serves. | As above, plus the plan names the first two conversations that will happen *this week*. |
| 5 | **Review trigger and dynamics** | Static map, no review trigger. | Quarterly review stated. | Quarterly review + named reorg/executive-turnover triggers. | As above, plus a documented delta from a prior version of the map. |

A map that scores 3 on every dimension but names real people
without authorization to publish their positions is capped at 10
and must be anonymized before submission. Stakeholder maps are
politically sensitive — use roles, not names, unless the
scenario is historical and public.

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) §"Stakeholder
mapping" and §"Common mistakes graders see," plus failure modes
specific to this exercise:

1. **One-time artifact.** Drawing the map once and never
   revisiting it. Stakeholders shift position with each org
   change; the map needs a quarterly review and an
   event-triggered review (reorgs, exec turnover)
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Stakeholder
   mapping," failure mode 1).
2. **Skipping "low influence, high interest."** The highest-
   signal engineers are in this quadrant. Missing them is the
   module's second-cited failure mode
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Stakeholder
   mapping," failure mode 2).
3. **Confusing role with influence.** Treating every director
   as high-influence and every IC as low-influence. The real
   influence often lies with ICs who have executive
   relationships and with directors who have been politically
   deprioritized
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Stakeholder
   mapping," failure mode 3).
4. **One stakeholder per quadrant.** Real orgs have 5–15 per
   quadrant. One-per-quadrant maps are almost always missing
   the people whose quiet opposition will slow the initiative
   (see [`../SOLUTION.md`](../SOLUTION.md) §"Common mistakes
   graders see," item 3).
5. **Over-communicating to the wrong quadrant.** Weekly
   newsletters to the "low influence, low interest" quadrant
   are not stakeholder management; they are the illusion of
   stakeholder management. Spend that attention on the "low
   influence, high interest" quadrant instead.
6. **Treating the map as the output.** The map is the
   artifact; the conversations are the output. A submission
   that stops at the matrix is incomplete.
7. **Ignoring the Govern surface.** For AI-infra work, legal,
   compliance, and model-safety roles often sit in "high
   influence, low interest" — and if they are not on the map,
   the first regulated workload will be the thing that
   surfaces them (see `nist-ai-rmf`).

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) — the
  authoritative rubric for this exercise.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  Govern function enumerates the AI-specific roles that must
  appear on the map.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>.
  Informs which security / red-team roles must appear when the
  initiative touches serving, training, or data pipelines.
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Checklist for which risks drive which stakeholders onto the
  map.
- Related modules in-repo:
  - [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
    — the strategy memo this stakeholder map is in service of.
  - [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
    — the next-level mechanics of actually turning a stakeholder
    map into shipping coalitions.
- The 2x2 influence-vs-interest matrix shape is a
  long-standing convention in project management; the
  module's contribution is the per-quadrant play and the
  requirement that the conversations are the output, not the
  matrix.
