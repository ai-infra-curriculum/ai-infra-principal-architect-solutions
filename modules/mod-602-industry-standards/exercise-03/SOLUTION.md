## SOLUTION — exercise-03 stakeholder mapping

> Read this *after* attempting the stakeholder map. The deliverable
> is a one- to two-page document — most of it a table — that lists
> the stakeholders of a standards-adoption decision, each person's
> interest and influence, and the explicit **sequence of asks**. The
> sections below are the shape and the rubric graders apply.

## 1. Solution overview

Standards adoption is intensely political. The principal
architect's leverage is not technical correctness — the RFC is
almost always fine — but the ability to **predict who will say no,
and secure the yes-paths before the no-paths activate**. The
stakeholder map is the artefact that makes that prediction
visible.

A passing stakeholder map:

- names each stakeholder group, the specific individual (or role)
  with authority in that group, and their current position
  (supportive / neutral / opposed / unknown);
- places each stakeholder on an **influence × interest** matrix
  (two axes, four quadrants) and shows the sequence in which they
  will be engaged;
- identifies **veto power explicitly** — adopting a standard that
  has not survived security or procurement review is not adopted,
  it is in flight;
- gives each stakeholder an *ask* — the specific thing the
  principal needs from them (approval, headcount, sign-off,
  deprecation of a competing initiative, co-authored comms);
- flags the **political second-order effects** — stakeholders not
  obvious from the technical scope (vendor management, external
  partners, HR) who will nonetheless be surprised by the change.

The deliverable is *not* a listing of every person in the
organisation who might care. It is the much smaller set of
stakeholders whose position materially moves the adoption
timeline.

## 2. Worked answer or implementation

Below is a worked stakeholder map at the shape and depth the
rubric asks for. The scenario is **adoption of the MITRE ATLAS
vocabulary as the organisation's shared adversarial-ML threat
taxonomy**, replacing an ad-hoc internal taxonomy. ATLAS is
chosen because its blast radius crosses engineering, security,
procurement, and partner-facing teams — a realistic pattern for
AI-standard adoption.

### 2.1 Context header

```
Decision:  Adopt MITRE ATLAS as the shared adversarial-ML threat
           taxonomy; retire the internal taxonomy over 12 months.
Author:    [Principal architect]
Date:      [YYYY-MM-DD]
Horizon:   12-month adoption; first binding use at month 3.
```

### 2.2 Stakeholder table

Illustrative; the learner's map replaces these rows with the actual
organisation.

| Stakeholder (role) | Interest | Influence | Current position | Veto? | The ask |
|---|---|---|---|---|---|
| ML platform engineering lead | High (owns the migration) | High | Neutral | No | Named engineering owner for the mapping artefact; two engineer-quarters |
| Security engineering lead | High (threat modelling is their surface) | High | Supportive | **Yes** | Adoption of ATLAS IDs inside the organisation's threat-modelling template |
| CISO | High (organisation-wide risk) | High | Unknown | **Yes** | Written endorsement by month 2; reviewed by legal first |
| GRC / compliance lead | High (audit vocabulary) | Medium | Opposed | No | Mapping of current audit controls to ATLAS tactics; retain internal references for one audit cycle |
| Procurement / vendor management | Medium (vendor questionnaires) | Medium | Unknown | No (but can slow) | Insertion of ATLAS language into standard RFP template at next cycle |
| Data science leadership | Medium (consumer of the vocabulary) | Medium | Supportive | No | Named data-science-side reviewer of pilot artefacts |
| Legal | Low (unless disclosure obligations) | Medium | Unknown | **Yes** (effectively) | Review of external disclosure implications before public use |
| External partners (named 3) | Medium (interop) | Low–Medium | Mixed | No | Advance notice; interop test window before cutover |
| Executive sponsor (CTO or equivalent) | Medium (portfolio-level bet) | High | Supportive | No (but withdraws air cover) | Monthly 15-minute status; escalation path if a veto holder blocks |

Veto-holder count is the single most important number on the
table. In this example there are three (security, CISO, legal).
A standards adoption that has not sequenced the three veto-holder
engagements is not yet a plan.

### 2.3 Influence × interest matrix

Readers absorb a 2×2 faster than a table. Place each stakeholder
on one of four quadrants and state the engagement strategy per
quadrant.

```
               Low interest                High interest
             +----------------------+----------------------+
High         |  Monitor             |  Manage closely      |
influence    |  Executive sponsor;  |  CISO; Security      |
             |  Legal               |  engineering lead;   |
             |                      |  ML platform lead    |
             +----------------------+----------------------+
Low          |  Keep informed       |  Consult             |
influence    |  External partners   |  Data science leads; |
             |                      |  GRC; Procurement    |
             +----------------------+----------------------+
```

Guidance per quadrant:

- **Manage closely.** First to be convinced; first to receive
  drafts; co-authors of the public announcement. Nothing moves
  without their yes.
- **Consult.** Consulted before mandates affect them; their
  objections are escalated to the "manage closely" group only if
  unresolved.
- **Keep informed.** Pushed updates — not pulled; they should not
  learn about the change from outside the organisation.
- **Monitor.** Watch for shifts; a stakeholder who moves from
  "monitor" to "manage closely" has escalated, and the plan must
  respond.

### 2.4 Sequence of asks

The order is the deliverable. Example:

| Wave | Week | Ask | Why this order |
|---|---|---|---|
| 1 | 0 | Security engineering lead endorsement, in writing | Security carries the technical veto; without it the rest will stall |
| 1 | 2 | Legal review of disclosure implications | Must precede any external mention |
| 2 | 4 | CISO written endorsement | Needs the security lead's and legal's words to lean on |
| 2 | 6 | ML platform lead assigns migration owner | Needs the CISO's cover to defend the headcount cost |
| 3 | 8 | GRC / compliance mapping exercise commissioned | Needs the platform owner to co-author |
| 3 | 10 | Procurement RFP-template update scheduled | Rides the GRC mapping as source material |
| 4 | 12 | External partners notified | Only after internal commitments are firm |

An inverted sequence — telling external partners before the CISO
has agreed, for example — is the most common failure mode and
produces a retraction loop that destroys trust.

### 2.5 Second-order stakeholders

Groups the learner is expected to surface that do not appear in
the obvious technical scope:

- **Recruiting / HR.** New hires will be taught the vocabulary; the
  job descriptions and interview loops need updating.
- **Enablement / developer-experience.** Internal documentation,
  onboarding decks, and templated artefacts all carry the
  vocabulary and must be updated on the same calendar.
- **Incident response.** Post-incident reports are a public-facing
  surface; the vocabulary used there now reflects the new standard.
- **Marketing / comms.** External blog posts and conference talks
  referencing the organisation's security practices use the
  vocabulary, and their calendar must align with internal cutover.

A map that lists only engineering and security has missed the
majority of the political risk.

### 2.6 Length and shape

| Section | Target length | Purpose |
|---|---|---|
| Context header | 5 lines | Force commitment to a horizon |
| Stakeholder table | ½–1 page | The analytic load |
| Influence × interest matrix | ½ page | A reader can see the shape at a glance |
| Sequence of asks | ½ page | Converts map to plan |
| Second-order stakeholders | ½ page | Prevents surprise vetoes |

Total: one to two pages.

## 3. Validation steps

Five passes, in order:

1. **Veto-count test.** Count the veto-holders on the table. If
   the number is zero, the map is miscalibrated — all non-trivial
   standards adoptions have at least one veto holder (usually
   security, legal, or procurement). If the number is "most of the
   table," the author has confused influence with veto; a veto
   holder specifically can *block*.
2. **Quadrant-population test.** Confirm each of the four
   influence × interest quadrants has at least one stakeholder
   named. A quadrant with zero names is almost always an
   oversight.
3. **Sequence-sanity test.** Read the sequence as a calendar. Does
   each row depend only on rows above it? A wave that depends on a
   later wave is an impossible sequence.
4. **Second-order coverage test.** Confirm the map names at least
   one stakeholder outside the obvious technical surface
   (recruiting, procurement, comms, external partners). A map
   without second-order stakeholders will under-plan the political
   cost.
5. **Named-individual test.** Confirm each row names a role, not
   just a department. "Security" is not a stakeholder; "the CISO,
   currently [name or role]" is. Departments cannot approve;
   people (roles) can.

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds for
revision.

- [ ] Stakeholder table lists role, interest, influence, current
      position, veto status, and the specific ask — one row per
      stakeholder.
- [ ] At least one named veto-holder; the sequence of asks
      engages each veto-holder before downstream dependencies.
- [ ] Influence × interest matrix with all four quadrants
      populated.
- [ ] Sequence of asks is a calendar — each wave depends only on
      prior waves.
- [ ] At least one second-order stakeholder (recruiting,
      procurement, comms, external partners) is named.
- [ ] Every stakeholder is a role or named individual, not a
      department.
- [ ] Map fits within the one-to-two page budget.

A distinction-level map additionally does one or more of the
following, though none are required to pass:

- [ ] Names a **coalition risk** — the specific stakeholder whose
      departure or role change would retire the plan — and the
      mitigation (written endorsements, documented decisions).
- [ ] Includes a **withdrawal clause** — the signal under which
      the principal would pause the adoption and re-brief
      sponsors, rather than continue on autopilot.
- [ ] Cross-references the coalition-plan mechanics in
      [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md).

## 5. Common mistakes

1. **No veto holders named.** The plan looks consensual on the
   page and stalls in reality when a veto holder surfaces late.
   Name them explicitly.
2. **Skipping procurement.** Procurement is often a quiet veto —
   existing vendor contracts or RFP templates can block adoption
   months after the engineering decision is made. Procurement
   belongs in wave 2 or 3 at the latest, never after cutover.
3. **"Security is supportive" with no signature.** Supportive
   today, unknown next quarter. Convert support to a written
   endorsement; without a signature, the support is withdrawable.
4. **Stakeholder list that only contains engineers.** Engineers
   rarely veto; non-engineering functions (security, compliance,
   legal, procurement) do. A map that only contains engineering is
   the author mapping their comfort zone.
5. **Influence × interest matrix with empty quadrants.** Usually
   indicates the author missed the "keep informed" quadrant —
   external partners, downstream consumers. Empty quadrants are
   almost always oversights.
6. **Inverted sequence.** Announcing externally before internal
   veto-holders have agreed. The subsequent retraction destroys
   the principal's credibility; a sequence with external first is
   a near-certain fail.
7. **Single-sponsor dependence.** The plan works only if the
   current VP or CTO stays in role. Strategy survives stakeholder
   rotation (see [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md)
   on this point); a map that depends on one person is a project,
   not a strategy.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "stakeholder mapping" section there is the source of the
  veto-identification requirement.
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) — the
  strategy memo whose recommendation is what the stakeholder map
  has to carry.
- [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
  — the coalition-plan mechanics; this map is the first artefact
  the coalition plan builds on.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md) —
  principal-track design philosophy.

### Official standards referenced in the worked answer

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  compliance-side vocabulary most GRC stakeholders already know.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE ATLAS — <https://atlas.mitre.org/>. The worked example's
  subject.
