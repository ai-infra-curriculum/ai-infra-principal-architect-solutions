# SOLUTION — mod-604 exercise-02 (Coalition Strategy Memo)

> Read this *after* attempting the strategy memo deliverable.
> This is a rubric plus a worked structural template, not a
> model answer. The module-level framing lives in
> [`../SOLUTION.md`](../SOLUTION.md); this file expands the
> "strategy memo" section into a per-exercise grading surface.
>
> The paired learner brief lives in
> `ai-infra-principal-architect-learning/lessons/mod-604-stakeholder-coalition/exercises/exercise-02-strategy-memo.md`.
> The scenario the learner submits against is defined by that
> brief and is authoritative for grading; this SOLUTION defines
> the shape and altitude a passing submission must hit.

## 1. Solution overview

The exercise asks the learner to **write the internal
coalition-building memo for a specific AI-infrastructure
decision** — the document the proponent would use with a
co-author or sponsor, never the document that goes to the
decision meeting itself. A coalition strategy memo is a
*working* artifact: it names names, states positions candidly,
and prescribes concrete moves over a 30/60/90-day window.

The characteristic failure the exercise exists to prevent:
engineers who treat the strategy memo as a public-facing
document, hedge the sensitive content, and produce a plan that
is politically safe but operationally useless. A strategy memo
that would be comfortable to share with the opposition has not
done its job. The grading rubric below rewards candor; the
submission is expected to be marked *"Private: proponent and
sponsor only"* at the top.

The decision anchor is AI-infrastructure-shaped: adopting a
shared model-serving platform, approving a new vector DB for
regulated workloads, retiring a hand-rolled training cluster,
or granting an AI-exception path through the governance
pipeline. The memo is scoped to **one** such decision; memos
that try to cover two decisions at once invariably build one
coalition and lose the other.

## 2. Worked answer or implementation

A passing strategy memo has seven blocks. Length target is
4–6 pages in plain Markdown; coalition work does not benefit
from PowerPoint-length briefs at this stage.

### 2.1 The decision being sought (≈ ¼ page)

One sentence stating the decision in the imperative:
"Approve the FY27 migration of all internal LLM serving to the
shared platform, funded from the platform engineering capex
pool, with a 9-month deprecation window for the three existing
shadow deployments." Decisions stated as topics ("LLM serving
strategy") cannot be coalesced around; decisions stated as
imperatives can.

### 2.2 The decision-makers (≈ ½ page)

A short block identifying:

- **The approver** — the role (and name, if the memo is
  private) with formal authority to approve. Usually a single
  executive or a standing committee.
- **The vetoers** — the roles with veto authority *de jure*
  (Security Head's sign-off for data-handling changes;
  Compliance Officer's sign-off for regulated-data paths; CFO
  for capex above a threshold) and *de facto* (a product VP
  whose team the migration disrupts enough that their public
  opposition will tank the decision even if they cannot
  formally block).
- **The recommenders** — the roles whose formal
  recommendation the approver will seek before deciding.
  These are usually not the loudest voices in the room; they
  are the people the approver calls on Friday afternoon.

Submissions that collapse these three roles into "leadership"
cannot design a coalition strategy, because they cannot target
their moves.

### 2.3 Stakeholder list with t₀ positions (≈ 1 page)

A table listing 8–15 stakeholders. More than 15 is noise; fewer
than 8 means the proponent has not mapped the full org surface.
Each row names the role (anonymize if memo will circulate
beyond the sponsor), the team/function, t₀ position
(Strong Support / Weak Support / Neutral / Weak Oppose /
Strong Oppose), and leverage.

| Role                              | Function            | t₀ position     | Leverage                                 |
|-----------------------------------|---------------------|------------------|-------------------------------------------|
| VP Platform Engineering           | Platform            | Strong Support  | Owns the target platform; budget holder   |
| Head of Security                  | Security            | Neutral         | Veto on new data flow                     |
| Head of Compliance                | Legal / Compliance  | Neutral         | Veto on regulated-data paths              |
| Director, ML Research             | Research            | Weak Oppose     | Owns two shadow deployments; influence    |
| FP&A Business Partner             | Finance             | Neutral         | Budget review; capex/opex reclassification |
| Director, Product X               | Product Platform    | Strong Support  | Downstream SLO consumer; executive voice  |
| Director, Product Y               | Product Platform    | Weak Oppose     | Downstream; migration cost falls on team  |
| Head of Data Governance           | Data Platform       | Neutral         | Signs the data-contract exhibits          |
| Peer architect, Director level    | Architecture        | Neutral         | Review body sign-off                       |
| Engineering Manager, Training     | ML Research         | Strong Oppose   | Operates the deprecating system           |

The table is the *baseline*; §2.5 shows the plan to move it.

### 2.4 The ask per stakeholder (≈ 1 page)

For each Neutral, Weak Oppose, and Strong Oppose in §2.3, state:

- **What the proponent needs from them**. (Public support in
  the decision meeting? A written sign-off? Not actively
  opposing in the hallway? An NIH-equivalent — not formally
  opposing, just not raising objections?)
- **What they need from the proponent to give it**. (A
  benchmark result? A compliance mapping? A staffing
  commitment? A commitment to co-own a sub-decision?)
- **What they will walk away with**. The transactional view:
  coalition members give support because the deal is worth
  it. Naming the trade is honest; concealing it is naive.

The ask-per-stakeholder column is the single most-skipped
element of weak submissions. Submissions that skip it treat
the coalition as something the proponent *announces* rather
than *negotiates*.

### 2.5 The 30/60/90 plan (≈ 1½ pages)

Three sub-tables, one per 30-day window. Each entry names the
conversation or artifact, the audience, the outcome sought,
and the dependency on prior moves.

**Days 1–30 — Discovery and private pre-alignment.**

| Week | Move                                                               | Audience                                 | Outcome sought                                              |
|------|---------------------------------------------------------------------|-------------------------------------------|--------------------------------------------------------------|
| 1    | 1-1 with Head of Security; share draft threat model                | Security Head                            | Specific objections elicited; mapped to OWASP ML Top 10      |
| 1    | 1-1 with Head of Compliance; share data-flow sketch                | Compliance Head                          | Specific objections elicited; mapped to NIST AI RMF Govern   |
| 2    | 1-1 with Director, ML Research; ask about shadow deployments        | Research lead                            | Understand the hidden constraints the proponent does not know |
| 2    | 1-1 with Engineering Manager, Training                              | Training EM                              | Extract the strongest objection so it stops being rumor       |
| 3    | Pre-brief the proponent's manager chain                            | Proponent's manager and skip             | Manager is not surprised; has air cover for proponent        |
| 4    | 1-1 with FP&A Business Partner                                     | FP&A analyst                             | Understand the budget mechanics; prevent silent veto         |

**Days 31–60 — Prototype and address top objections.**

| Week | Move                                                               | Audience                                 | Outcome sought                                              |
|------|---------------------------------------------------------------------|-------------------------------------------|--------------------------------------------------------------|
| 5    | Benchmark harness demonstrating latency parity                      | Research lead; shared in writing         | Weak Oppose → Neutral or Weak Support                        |
| 6    | Draft security exhibit mapped to OWASP ML Top 10 items             | Security Head                            | Neutral → Weak Support; captured as design constraints        |
| 7    | Compliance exhibit mapped to NIST AI RMF functions                 | Compliance Head                          | Neutral → Weak Support                                        |
| 8    | Peer architect review session                                      | Architecture review body                 | Technical pass without surprises                              |

**Days 61–90 — Draft memo, recirculate, decision meeting.**

| Week | Move                                                               | Audience                                 | Outcome sought                                              |
|------|---------------------------------------------------------------------|-------------------------------------------|--------------------------------------------------------------|
| 9    | Share draft decision memo with every coalition member               | All Supporters and Neutrals              | Objections surface in writing before the meeting             |
| 10   | Second round of 1-1s with any remaining Weak Oppose                | Named skeptics                           | Convert to Neutral *or* name the unresolved dissent          |
| 11   | Pre-brief the approver                                             | Approver                                 | No surprises in the room; approver knows the shape           |
| 12   | Decision meeting; move to decision                                  | Full room                                | Approval with named conditions                                |

Each table entry must be defensible: why this conversation,
this week, this audience. Entries that read as "general
communication" are decorative.

### 2.6 Risks to the coalition (≈ ½ page)

Name at least five risks and a mitigation for each. Example
shapes:

- **Champion rotation.** The proponent's manager has been
  tenure-flagged for a cross-org move. Mitigation: brief the
  presumptive successor manager during Days 31–60, before the
  move is public.
- **Peer-firm incident.** A public AI-security incident at a
  comparable firm during Days 1–90 would shift the Security
  stakeholder's position sharply. Mitigation: do security
  pre-alignment early so the incident strengthens the proposal
  (we already have the controls) rather than killing it
  (security will not touch new systems until the dust settles).
- **Shadow-deployment entrenchment.** The Research team
  publishes a competing "formalize the shadow" RFC.
  Mitigation: offer co-authorship on the sub-decision for
  Research-specific latency SLOs.
- **Budget freeze.** CFO announces a hiring/capex freeze.
  Mitigation: have a reduced-scope v2 of the proposal ready
  (migrate one workload in FY27, remaining in FY28).
- **Regulator action.** A new regulatory guidance lands during
  the window. Mitigation: compliance pre-alignment with a
  named clause committing to re-review the memo if named
  guidance is published.

Submissions without a risks block have assumed the plan
survives contact with reality. It will not.

### 2.7 What success looks like (≈ ¼ page)

Two paragraphs. First: what the decision meeting outcome
should look like (approval conditional on named concessions;
specific headcount or budget commitments; a named follow-up
cadence). Second: what the *post-decision* coalition
maintenance looks like — a monthly touchpoint with the
original coalition for the first two quarters, so the
coalition does not fragment before the project ships (the
module §"Common mistakes" item 4).

## 3. Validation steps

A learner can self-check the strategy memo against these gates
before submitting.

1. **Privacy gate**. Is the memo marked as private, with names
   and candid positions? If the memo would be comfortable to
   share with the opposition, it has hedged too much. If the
   memo contains defamation or caricature of a colleague, it
   has hedged too little. Either extreme fails.
2. **Specificity gate**. Does every move in §2.5 name an
   audience, an artifact, and an outcome sought? Entries that
   read "socialize with leadership" fail.
3. **Transaction gate**. Does §2.4 name what each neutral or
   skeptic *walks away with*? If the memo describes support as
   unconditional, the proponent has not thought about why
   anyone would take political risk for them.
4. **Manager-chain gate**. Does §2.5 Days 1–30 include a brief
   of the proponent's own manager and skip-level? Memos that
   skip this step reliably produce the module §"Common
   mistakes" §2 failure.
5. **Veto-stakeholder gate**. Are Security and Compliance in
   §2.3 with positions and §2.4 with asks and §2.5 Week-1
   moves? If Security or Compliance appears only in Days 61–90,
   the memo has mis-sequenced the coalition.
6. **Risk-realism gate**. Does §2.6 include at least one risk
   that is not under the proponent's control (reorg, incident,
   budget shock, regulator action)? If every risk is "we might
   do this badly," the author has not considered the
   environment.
7. **Scope gate**. Is the decision in §2.1 *one* decision? If
   the memo is building a coalition for two things, split it.

The runnable validation for this exercise is a **sponsor read**:
a trusted peer or manager reads the memo and tells the author
whether they would, with this memo in hand, feel confident
walking into the decision meeting next quarter. If the sponsor
would not, the memo is not ready.

## 4. Rubric or review checklist

Grade each dimension on a 1–4 scale. Total of 28 possible;
~ 21 is passing at principal-architect altitude.

| # | Dimension                     | 1 (fail)                                 | 2 (weak)                                 | 3 (pass)                                                   | 4 (distinction)                                                                 |
|---|-------------------------------|-------------------------------------------|-------------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------------------------|
| 1 | Decision statement            | Topic, not decision                       | Decision, but ambiguous scope             | Single imperative with scope and timeframe                   | Imperative plus explicit non-scope ("not deciding X, deciding Y")                |
| 2 | Decision-maker map            | "Leadership"                              | Approver named, vetoers not               | Approver, vetoers, recommenders all named                   | Includes de-facto vetoers and the Friday-call recommenders                      |
| 3 | Stakeholder table             | 3–5 rows; no leverage                     | 8–15 rows; position only                  | 8–15 rows with leverage and t₀ position                     | Table plus a paragraph defending the row count (why these, not those)           |
| 4 | Ask per stakeholder           | Missing                                   | Generic ("support")                       | Specific ask + what they give + what they get               | Includes the ask that was consciously *not* made and why                        |
| 5 | 30/60/90 plan                 | Generic "socialize" cadence               | Time-ordered but unsequenced              | Sequenced with dependencies                                 | Dependencies named; parallel paths used for independent coalition arms          |
| 6 | Risks                         | None, or only proponent-side risks        | ≤ 3 risks, no mitigations                 | ≥ 5 risks with named mitigations                             | Includes exogenous risks (reorg, incident, regulator) with pre-committed responses |
| 7 | Post-decision maintenance     | Absent                                    | Mentioned                                 | Specific cadence and audience                                | Links to a named governance venue and a named review trigger                    |

Grading is deliberately coherence-weighted: a memo that scores
3 everywhere is stronger than one that scores 4 on two rows
and 1 on another. A memo with a brilliant stakeholder table
and no ask-per-stakeholder column scores worse than one with
average rows across the board.

## 5. Common mistakes

1. **Public-facing voice.** Writing the memo as if it could be
   leaked without consequence. Hedged memos produce vague
   plans; the point of a private memo is to think clearly.
2. **Skipping Security and Compliance in Week 1.** The two
   most common silent vetoers. Submissions that put them in
   Days 61–90 are repeating the module §"Common mistakes" §3
   failure.
3. **No manager-chain brief.** Peer-level coalition work with
   no parallel manager brief. The proponent's manager finds
   out about the proposal from the Head of Compliance, and
   the manager's credibility hit becomes the proposal's
   credibility hit.
4. **Over-broad coalition.** Trying to build consensus across
   30+ stakeholders. Most AI-infrastructure decisions pass
   with 8–12 named coalition members and a tolerable level of
   indifference from the rest; a memo that targets 30 is
   building unnecessary friction.
5. **Treating Finance as a signoff, not a coalition member.**
   Finance has veto power on anything with capex. The FP&A
   business partner is a coalition member, not an obstacle.
6. **No kill-criterion for the coalition itself.** If the
   coalition cannot be assembled by Day 90, what then? Strong
   memos name the point at which the proponent would withdraw
   the proposal and retry in a future cycle, rather than
   force a vote they will lose.
7. **Burning coalition members for one win.** A memo that
   proposes high-pressure tactics (going over heads,
   forcing a public commitment before private alignment) may
   win this decision and poison the next three. Note the
   long-term coalition cost.
8. **Forgetting post-decision maintenance.** A coalition that
   approves the project and never hears from the proponent
   again will not be there for the next decision — and will
   not defend the current one when it hits trouble.

## 6. References

- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>
  . Security-stakeholder pre-alignment in §2.5 Week 1 and the
  security exhibit in Week 6 should map to specific items in
  the OWASP ML Top 10 (adversarial examples, data poisoning,
  model inversion, membership inference, etc.). A strategy
  memo that cannot name which items apply is under-specified.
- MITRE ATLAS — <https://atlas.mitre.org/>. Security
  stakeholders may prefer ATLAS tactic/technique IDs when
  specifying the adversarial-ML threat model. Coalition
  conversations with a security team that uses ATLAS
  internally should cite ATLAS IDs, not OWASP categories.
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>.
  Compliance stakeholders will typically rely on the AI RMF's
  Govern / Map / Measure / Manage functions. The compliance
  exhibit in §2.5 Week 7 should map coalition concessions to
  specific AI RMF functions.
- Module-level framing: [`../SOLUTION.md`](../SOLUTION.md)
  (in particular the "strategy memo" section and the common
  mistakes list).
- Companion exercises: [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md)
  (case study the memo should treat as prior art),
  [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
  (the stakeholder map that this memo depends on),
  [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
  (the roadmap this memo seeds).
- Related modules: [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
  for the budget conversation the memo must survive, and
  [`../../mod-605-tech-debt-modernization/SOLUTION.md`](../../mod-605-tech-debt-modernization/SOLUTION.md)
  for the modernization-decision shape the memo often targets.
