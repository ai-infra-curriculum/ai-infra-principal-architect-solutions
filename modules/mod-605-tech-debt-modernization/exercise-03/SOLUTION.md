# SOLUTION — exercise-03 Modernization Stakeholder Map

> Read this *after* drafting your own map. The paired learner prompt
> lives in the sibling learning repo at
> `lessons/mod-605-tech-debt-modernization/exercises/exercise-03-stakeholder-mapping.md`.

Module context: see [`../SOLUTION.md`](../SOLUTION.md) §"Stakeholder
mapping (exercise 03)" for the altitude and the two failure modes
named explicitly in the module ("skunkworks" modernization and
forgetting the depending teams). This exercise is the political
complement to [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md):
a memo that is correct but politically unmapped will not ship.

## 1. Solution overview

The deliverable is a **stakeholder map** — a one-page diagram plus a
supporting table — that covers *every* party whose cooperation,
tolerance, or formal approval the modernization program requires.
The map answers four questions per party:

1. **Who are they?** Named team or named role, not a vague
   organizational label.
2. **What do they stand to lose or gain?** The honest version.
3. **What is their minimum viable "yes"?** The smallest commitment
   they must give for the program to proceed.
4. **What is their escalation path?** If they say no, who overrides
   them and at what cost?

A passing map is **uncomfortably honest**. The team whose system is
being retired is going to resist; the depending teams are going to
feel ambushed; finance is going to want a payback curve the
engineers cannot yet produce. A map that reads as "everyone will
collaborate productively" has not been written yet.

For AI-infrastructure modernizations, the map must also cover
**risk/compliance partners** who inherit NIST AI RMF Govern-function
obligations when model infrastructure is replaced (see
`nist-ai-rmf`), and **security partners** who inherit the
ATLAS-threat and OWASP ML Top 10 attack-surface consequences of the
migration (see `mitre-atlas`, `owasp-ml-top-10`).

## 2. Worked answer or implementation

### 2.1 Four-quadrant mental model

Use a power / interest grid, lightly extended for modernization
politics:

```
           HIGH INTEREST
              |
   Manage ←---+---→ Partner
   closely   |     with
             |
LOW POWER ---+--- HIGH POWER
             |
   Keep      |     Keep
   informed  |     satisfied
              |
           LOW INTEREST
```

Four quadrants, but the quadrant that decides whether modernizations
ship is the **high-interest / high-power / currently-hostile** cell
at the top-right. The module names two populations that reliably
land there:

- **The legacy-system owning team.** High power (they alone know
  the system), high interest (their jobs are entangled with it).
- **The depending teams.** High power (they can veto the cutover
  timing), high interest (their customer-facing SLAs depend on the
  overlap period going right).

The worked map below is organized by quadrant and names the
honesty-forcing question for each.

### 2.2 Worked stakeholder table

A realistic principal-level stakeholder map runs 8–14 rows. Fewer
rows means someone has been forgotten; more means the author is
counting individuals, not groups.

| # | Stakeholder | Power | Interest | Stance (today) | What they stand to lose/gain | Minimum viable "yes" | Escalation path |
|---|---|---|---|---|---|---|---|
| 1 | **Legacy-system owning team** (platform team A) | High | High | Hostile | Lose identity-with-system; gain career growth *if* repositioned on modernization team. | Commit 3 engineers to the modernization team with explicit "no RIF" guarantee. | CTO; cost = team morale, 1–2 quarter productivity dip. |
| 2 | **Depending teams** (payments, search, ingestion) | High | High | Anxious | Lose overlap-period stability; gain decommissioned-legacy simplicity. | Sign off on the migration-wave order and the SLO guardrails. | VP Eng; cost = schedule slip. |
| 3 | **Finance partner (FP&A)** | High | Medium | Skeptical | Lose predictable opex; gain reduced carrying cost. | Approve retirement cost + sign off on carrying-cost method. | CFO; cost = cycle slip. |
| 4 | **Product / business leaders** | High | Medium | Worried | Lose feature velocity during migration; gain post-migration capability unblocks. | Agree to 1 named feature slip per quarter during migration waves. | CPO; cost = roadmap credibility. |
| 5 | **Security partner** | Medium | High | Supportive-conditional | Lose overlap-period attack-surface clarity; gain reduced OWASP ML Top 10 exposure, ATLAS threat retirements. | Sign off on dual-run threat model and incident runbooks. | CISO; cost = migration delay if unsigned. |
| 6 | **Risk / compliance partner** | Medium | High | Uncertain | Lose audit-ready status during overlap; gain NIST AI RMF Measure/Manage coverage post-cutover. | Approve audit-continuity plan and governance-overlap runbook. | CRO / General Counsel. |
| 7 | **SRE / Platform oncall** | Medium | High | Reluctant | Lose quiet oncall; gain long-term incident reduction. | Commit to pre-cutover load testing + explicit rollback rehearsals. | Head of SRE. |
| 8 | **Data / ML platform team** (AI programs only) | Medium | High | Opportunistic | Gain managed-registry adoption lever; lose homegrown control. | Adopt managed registry and commit eval-lineage migration. | Head of ML Platform. |
| 9 | **HR / People partner** | Medium | Low | Neutral | Gain if "no RIF" commitment to legacy team holds; lose if it does not. | Approve team reorg paperwork; bless "no RIF" messaging. | CHRO. |
| 10 | **Executive sponsor** | High | High | The reason this exists | Reputation. | Named at kickoff; weighs in monthly. | Board / peer execs. |
| 11 | **End customers** (if externally visible) | Low (individually) | High | Unaware | Overlap-period incidents, long-term capability gains. | Clear communication plan; status-page discipline. | Support leadership. |
| 12 | **Vendor contacts** (incumbent + replacement) | Low | Medium | Mixed | Incumbent loses revenue; replacement gains it. | Formal transition plan; no surprise license actions. | Procurement. |

### 2.3 Named failure patterns, mapped

The module names two failure modes by name. The worked stakeholder
table above specifically guards against them:

- **"Skunkworks" modernization.** Mitigated by Row 1: the legacy
  team *is* the modernization team, with an explicit no-RIF
  commitment. The module is explicit (see
  [`../SOLUTION.md`](../SOLUTION.md) §"Stakeholder mapping"):
  modernization that spins up a separate team almost always
  produces a system the organization will not adopt.
- **Forgetting the depending teams.** Mitigated by Row 2:
  depending teams sign off on the wave order and the SLO
  guardrails *before* any cutover is scheduled. The failure mode
  is discovering the migration three weeks before cutover and
  revolting; the structural fix is giving them explicit veto power
  on timing, which converts revolt into negotiation.

### 2.4 Coalition path (what order you need the "yes" in)

A stakeholder map without a coalition sequence is a static
artifact; the sequence is what makes it useful. The honest
sequence for a modernization:

1. **Executive sponsor (Row 10).** Nothing else proceeds without
   an identified sponsor. If no exec will put their name on the
   program, the program is not real.
2. **Legacy-system owning team (Row 1).** Before the memo goes to
   finance, the legacy team must be on-side. Taking their
   objections to finance first is the fastest way to lose both.
3. **Finance partner (Row 3).** With the sponsor and the owning
   team aligned, the memo of [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
   can get its carrying-cost method ratified.
4. **Depending teams (Row 2) + SRE (Row 7).** With a funded
   program, these two negotiate wave order and SLO guardrails.
   This is where the roadmap of
   [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
   earns commitments.
5. **Security / Risk / Compliance (Rows 5, 6).** Governance sign-
   off attaches to a concrete program with a concrete timeline;
   starting here produces an abstract, unreviewable ask.
6. **Product leaders (Row 4).** Converts the feature-slip
   negotiation into a quarterly plan.
7. **HR, Vendors, Customers (Rows 9, 11, 12).** Last, because
   they inherit decisions the other groups have already locked
   in.

Inverting any adjacent pair above is a recoverable mistake;
inverting the top two (sponsor → legacy team) is where
modernization programs die.

## 3. Validation steps

Self-check a draft against six criteria:

1. **Honesty audit.** For each row, is the "stance (today)" column
   non-trivial? Maps where every stance is "supportive" are
   usually wrong.
2. **Named not labeled.** Each row names a team or role, not a
   department ("security partner — Jamie's team, specifically the
   AppSec review subteam," not just "security").
3. **Power/interest independently assigned.** A map where every
   high-interest stakeholder is also high-power is almost always a
   conflation; depending teams are usually high-power *through*
   their SLOs, not through their org chart.
4. **Minimum viable "yes" per row.** This is what makes the map
   actionable. A row without a minimum viable yes is a worry, not
   a stakeholder.
5. **Escalation path per high-power row.** If a high-power
   stakeholder says no, the map must say who overrides them and at
   what cost. "No escalation" is a legitimate answer for some
   rows (the sponsor) but should be rare.
6. **Coalition sequence present.** A map that lists stakeholders
   but doesn't sequence the coalition is incomplete.

AI-specific additions:

7. **Governance rows present.** At least one row each for
   security, risk/compliance, and data/ML platform. Collapsing
   these into one row is the leading indicator that the author
   has not internalized the NIST AI RMF / ATLAS / OWASP ML Top 10
   separation of concerns.

## 4. Rubric or review checklist

Grade on five dimensions, 0–3 each. Total ≥ 11 passes.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| 1 | **Coverage** | ≤5 stakeholders; misses legacy team or depending teams. | 6–7 stakeholders; one named failure-mode mitigation present. | 8–12 stakeholders; both module-named failure modes mitigated. | As above, plus explicit AI-governance rows (security, risk, data platform). |
| 2 | **Honesty** | Every stance "supportive." | Mixed stances. | Mixed stances + explicit "hostile" or "resistant" rows where they exist. | As above, plus stated reasons for the stance that would survive a 1:1 with the stakeholder. |
| 3 | **Minimum viable yes** | Not stated. | Stated for most rows. | Stated for all rows. | Stated + testable (reviewer can tell whether the yes has been gotten). |
| 4 | **Escalation discipline** | No escalation paths. | Escalation path for only the most-hostile row. | Escalation path per high-power row, with cost. | As above, plus explicit "do not escalate" rows where that is right. |
| 5 | **Coalition sequence** | Missing. | Implicit in prose. | Explicit, numbered sequence. | As above, plus named reversal risks (which pair inversions are expensive). |

## 5. Common mistakes

Pulled from [`../SOLUTION.md`](../SOLUTION.md) and grader experience:

1. **Skunkworks framing.** The modernization team is drawn
   separately from the legacy team, with no explicit commitment
   that the latter staffs the former. The module names this
   failure mode first because it recurs.
2. **Depending teams absent.** The map names platform teams and
   execs but leaves out the teams whose SLOs break on the day of
   cutover. Those teams get the map ambushed three weeks before
   go-live.
3. **Finance as an afterthought.** Finance gets added after a memo
   is drafted. Maps that leave finance out pay for it in budget
   cycles.
4. **Treating product leaders as blockers.** They are legitimate
   stakeholders whose veto power is roadmap-shaped, not technical.
   The map should name them as partners, not blockers.
5. **No power/interest separation for security and compliance.**
   For AI programs, security is often high-interest-moderate-power
   and compliance is often moderate-interest-high-power. Rolling
   them together misreads both.
6. **Coalition order inverted.** Going to finance before the legacy
   team has been brought along is the fastest way to lose the
   program; this is the most expensive sequence error and the
   most frequent.
7. **Over-detailed map, under-detailed yes.** A map with 20 rows
   and no "minimum viable yes" column is a staffing exercise, not
   a coalition plan.

## 6. References

- Module solution: [`../SOLUTION.md`](../SOLUTION.md) —
  authoritative rubric; the two module-named failure modes (`skunkworks`,
  `depending teams`) are the primary grading targets.
- Related exercises:
  - [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
    — the memo that is presented into this coalition.
  - [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
    — the roadmap that the coalition commits to.
  - [`../exercise-05/SOLUTION.md`](../exercise-05/SOLUTION.md)
    — the presentation that names these stakeholders by role.
- `nist-ai-rmf` — NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  Govern function is specifically the lens for risk/compliance
  partner engagement.
- `mitre-atlas` — MITRE ATLAS — <https://atlas.mitre.org/>.
  Adversarial-threat lens for security partner engagement.
- `owasp-ml-top-10` — OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Security engagement checklist for ML-stack migrations.
- Related modules:
  - [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
    — the coalition-building discipline this map operationalizes.
