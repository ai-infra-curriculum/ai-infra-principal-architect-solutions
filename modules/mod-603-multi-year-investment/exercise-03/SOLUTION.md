## SOLUTION — exercise-03 stakeholder mapping

> Read this *after* attempting the stakeholder map. The
> deliverable is a one- to two-page document — most of it a table
> and a 2×2 — that lists the stakeholders of a multi-year
> infrastructure investment, each person's interest and
> influence, and the explicit **sequence of asks**. The sections
> below are the shape and the rubric graders will apply.

## 1. Solution overview

Multi-year investment decisions are approved by finance, not by
engineering. The principal architect's leverage is not technical
correctness — the forecast model is almost always *fine* — but
the ability to **predict who will say no, and secure the
yes-paths before the no-paths activate**. The stakeholder map is
the artefact that makes that prediction visible.

What distinguishes a multi-year-investment stakeholder map from
other principal-level maps is that **finance is the first-class
stakeholder**. The CFO, finance business partner, and procurement
function hold the veto; engineering stakeholders hold the
technical merit. A map that puts engineering first and finance
second has misread the altitude of the exercise.

A passing stakeholder map:

- names each stakeholder group, the specific role with authority
  in that group, and their current position (supportive /
  neutral / opposed / unknown);
- places each stakeholder on an **influence × interest** matrix
  (two axes, four quadrants) and shows the sequence in which
  they will be engaged;
- identifies **veto power explicitly** — a commitment that has
  not survived finance, procurement, and (where applicable)
  security review is not approved, it is in flight;
- gives each stakeholder a specific **ask** — approval, headcount,
  sign-off, co-authored comms, deprecation of a competing
  initiative;
- flags the **political second-order effects** — stakeholders not
  obvious from the technical scope (vendor management, internal
  audit, HR) who will nonetheless be surprised by the change.

The deliverable is *not* a listing of every person in the
organisation who might care. It is the much smaller set of
stakeholders whose position materially moves the commitment.

## 2. Worked answer or implementation

Below is a worked stakeholder map at the shape and depth the
rubric asks for. The subject is the split-commitment memo from
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md): a
3-year reserved GPU capacity agreement for the baseline portion
of training spend, with the variable portion on on-demand. The
worked map is a *template*; the graded map is the learner's own.

### 2.1 Context header

```
Decision:           3-year reserved GPU commitment (baseline 50 %)
Horizon of approval: Q[N] close of this fiscal year
Veto holders:       CFO, procurement director, security engineering
                    lead (if the vendor is new)
```

The header locks the author into a horizon and names the
veto-holders explicitly. A map without named veto-holders is
not yet a map.

### 2.2 Stakeholder table

| Role | Interest | Influence | Current position | Veto? | Ask |
|---|---|---|---|---|---|
| CFO | High (any multi-year commitment hits their balance-sheet forecast) | High | Unknown — will become high-interest at approval | **Yes** | Written approval of the reserved commitment and the accounting treatment |
| Finance business partner (ML / platform) | High | Medium (prepares the CFO briefing) | Supportive if the memo is numerate | No, but their framing shapes the CFO's reading | Partnership on the two-scenario analysis; they co-author the P&L view |
| Procurement director | High (contract terms, vendor relationship) | High | Neutral; will become opposed if the memo locks the vendor without alternatives | **Yes** | Written sign-off on the contract shape; agreement on the multi-vendor leverage plan |
| VP Engineering (or equivalent) | High (owns the roadmap the bet funds) | High | Supportive | No, but withdrawal retires the memo | Public endorsement; headcount commitment for the migration |
| ML platform lead | High (operates the capacity) | Medium | Supportive | No | Operational plan for utilisation tracking |
| ML workload owners (model team leads) | Medium (the bet is funded on their behalf) | Low on the financial decision; high on technical impact | Mixed | No | Accurate forecast inputs; buy-in on the variable-vs-baseline split |
| Security engineering lead | Medium (only if the vendor is new or the data surface changes) | High when relevant | Unknown | **Yes, conditional** | Security review of the vendor before contract execution |
| Internal audit / risk | Low until the memo is signed; then high | Medium | Neutral | No, but can delay | Awareness of the multi-year commitment; audit trail of the approval |
| Vendor account team | Very high | Low inside the organisation; high at the negotiating table | Supportive (of our commitment) | No | Discount clarification; reversibility clause in writing |
| Comms / IR (public companies only) | Low | Low | Not involved unless the commitment is material | No | Coordinated messaging if the commitment is material for disclosure |

A map that does not name procurement and does not name the CFO
is not yet calibrated to the altitude of this exercise.

### 2.3 Influence × interest matrix

Readers absorb a 2×2 faster than a table. Place each stakeholder
on one of four quadrants and state the engagement strategy per
quadrant.

```
               Low interest                High interest
             +----------------------+----------------------+
High         |  Monitor             |  Manage closely      |
influence    |  Internal audit;     |  CFO; procurement    |
             |  comms / IR          |  director; VP Eng;   |
             |                      |  security lead       |
             +----------------------+----------------------+
Low          |  Keep informed       |  Consult             |
influence    |  Vendor account team |  Finance business    |
             |  (inside org);       |  partner; ML platform|
             |  workload owners     |  lead; ML workload   |
             |                      |  owners (on inputs)  |
             +----------------------+----------------------+
```

Guidance per quadrant:

- **Manage closely.** First to be convinced; first to receive
  drafts; co-signers (or co-rejectors) of the memo. Nothing
  moves without their yes.
- **Consult.** Consulted before the memo goes to the sponsor; the
  financial partner co-authors the P&L view, the platform lead
  co-authors the utilisation monitoring plan, and workload
  owners provide forecast inputs.
- **Keep informed.** Pushed updates; they should not learn about
  the commitment from an all-hands or a vendor announcement.
- **Monitor.** Watch for shifts. A stakeholder who moves from
  "monitor" to "manage closely" (internal audit, for example,
  after a material event) has escalated, and the plan must
  respond.

### 2.4 Sequence of asks

The order is the deliverable. Example:

| Wave | Week | Ask | Why this order |
|---|---|---|---|
| 1 | 0 | Finance business partner co-authors the two-scenario analysis | The P&L framing must be theirs, or the CFO reading will be second-hand |
| 1 | 1 | ML workload owners confirm trailing-12-month forecast inputs | The spend profile in the memo has to be accurate before anyone else sees it |
| 2 | 2 | Security engineering lead reviews vendor (if new) | Security's veto is binary; resolve before procurement engages |
| 2 | 3 | Procurement director reviews the contract shape | Procurement needs time to pull comparables; blocking the memo late is more expensive than consulting early |
| 3 | 4 | VP Engineering endorses the memo in writing | The memo now has engineering, security, and procurement in support; the CFO briefing is anchored |
| 3 | 5 | CFO briefing | Approval decision; co-sign on the accounting treatment |
| 4 | 6 | Internal audit awareness / audit trail | After approval, the audit trail is created for the multi-year commitment |
| 4 | 7 | Vendor contract execution | Signed only after the internal approvals are in hand |

An inverted sequence — approaching the CFO before procurement has
seen the contract, for example — produces a retraction loop that
destroys the principal's credibility.

### 2.5 Second-order stakeholders

Groups the learner is expected to surface that do not appear in
the obvious technical scope:

- **FP&A / budgeting.** The commitment affects next year's
  operating plan; the FP&A team needs the number early enough
  to fold into the plan.
- **Internal audit.** A multi-year commitment is an audit trail
  that must survive personnel changes; the audit function should
  know it exists.
- **Tax / treasury.** Reserved capacity accounting can have
  cash-flow and tax implications that engineering did not model;
  flag early.
- **Legal.** Multi-year contracts include indemnities and data-
  processing terms that legal must review before procurement
  signs.
- **Recruiting / HR.** If the memo funds a platform build-out,
  the headcount plan hits recruiting; flag before the first
  requisition.

A map that lists only engineering, finance, and procurement has
missed the second-order surface.

### 2.6 Length and shape

| Section | Target length | Purpose |
|---|---|---|
| Context header | 5 lines | Horizon and veto-holders made explicit |
| Stakeholder table | ½-1 page | The analytic load |
| Influence × interest matrix | ½ page | A reader can see the shape at a glance |
| Sequence of asks | ½ page | Converts map to calendar |
| Second-order stakeholders | ¼ page | Prevents surprise vetoes |

Total: one to two pages.

## 3. Validation steps

Five passes, in order:

1. **Veto-count test.** Count the veto-holders in the table. For
   a multi-year investment, the number is at least two — CFO and
   procurement at minimum. If the map lists zero, it is
   miscalibrated. If it lists "most of the table," the author has
   confused influence with veto; a veto holder can *block*.
2. **Quadrant-population test.** Confirm each of the four
   influence × interest quadrants has at least one stakeholder
   named. An empty quadrant is almost always an oversight — most
   often "keep informed" (comms, audit, vendor account) or
   "monitor."
3. **Sequence-sanity test.** Read the sequence as a calendar.
   Does each wave depend only on waves above it? A wave that
   depends on a later wave is an impossible sequence; a CFO ask
   before procurement has seen the contract is a common inverted
   sequence.
4. **Second-order coverage test.** Confirm the map names at least
   two stakeholders outside the obvious scope — FP&A, audit,
   legal, tax, HR. A map without second-order stakeholders will
   under-plan the political and procedural cost.
5. **Named-role test.** Confirm each row names a role, not just
   a department. "Finance" is not a stakeholder; "CFO" and
   "finance business partner for the ML platform" are.
   Departments cannot approve; people (roles) can.

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds for
revision.

- [ ] Stakeholder table lists role, interest, influence, current
      position, veto status, and the specific ask — one row per
      stakeholder.
- [ ] CFO and procurement are both named veto-holders.
- [ ] Influence × interest matrix with all four quadrants
      populated.
- [ ] Sequence of asks is a calendar — each wave depends only on
      prior waves; the CFO is briefed after procurement, security,
      and engineering sign-offs are in hand.
- [ ] At least two second-order stakeholders are named (FP&A,
      audit, legal, tax, HR).
- [ ] Every stakeholder is a named role, not a department.
- [ ] Map fits within the one-to-two page budget.

A distinction-level map additionally does one or more of the
following, though none are required to pass:

- [ ] Names a **coalition risk** — the specific stakeholder whose
      departure or role change would retire the commitment — and
      a mitigation (written approvals, documented decisions in
      the memo).
- [ ] Includes a **withdrawal clause** — the signal under which
      the principal would pause the commitment and re-brief
      sponsors, rather than continue on autopilot.
- [ ] Cross-references the roadmap in
      [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
      and the coalition-plan mechanics in
      [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md).

## 5. Common mistakes

1. **No finance veto-holder named.** The map is written as if
   engineering can approve the commitment. Multi-year
   commitments are approved by finance; name the CFO.
2. **Skipping procurement.** Procurement is often a quiet veto —
   existing vendor contracts, framework agreements, or RFP
   obligations can block the commitment weeks after engineering
   has committed. Procurement belongs in wave 2, never after the
   CFO.
3. **"Security is supportive" with no signature.** When the
   vendor is new or the data surface changes, security's
   position must be in writing before procurement moves. Without
   a signature, the support is withdrawable.
4. **Stakeholder list that only contains engineers.** Engineers
   rarely veto multi-year commitments; finance, procurement, and
   legal do. A map that only contains engineering is the author
   mapping their comfort zone.
5. **Influence × interest matrix with empty quadrants.** Usually
   indicates the author missed the "keep informed" quadrant —
   comms, audit, workload owners who are not yet politically
   engaged.
6. **Inverted sequence.** Approaching the CFO before procurement
   has seen the contract, or notifying the vendor before
   internal approvals are in hand. Either produces a retraction
   loop.
7. **Single-sponsor dependence.** The map works only if one
   specific VP or CFO stays in role. Strategy survives
   stakeholder rotation (see
   [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md));
   a map that depends on one person is a project, not a
   strategy.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "Stakeholder mapping" section there is the source of the
  "finance is a stakeholder" quadrants used here.
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) — the
  memo whose recommendation this map has to carry.
- [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) — the
  roadmap, which lays the sequence of asks onto the budgeting
  calendar.
- [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
  — coalition-plan mechanics; this map is the first artefact the
  coalition plan builds on.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md)
  — principal-track design philosophy, including "strategy
  survives stakeholder rotation."

### Official standards referenced in the worked answer

- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  "Govern" function explicitly names the roles and processes by
  which an organisation makes AI investment and risk decisions,
  which is the altitude of this map.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Referenced when security's veto turns on ML-specific threat
  surface.
- MITRE ATLAS — <https://atlas.mitre.org/>. Referenced when the
  security review uses adversarial-ML threat vocabulary.
