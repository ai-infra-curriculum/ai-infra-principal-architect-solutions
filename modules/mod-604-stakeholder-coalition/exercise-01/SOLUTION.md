# SOLUTION — mod-604 exercise-01 (Coalition Case Study)

> Read this *after* attempting the case-study deliverable. This
> is a rubric plus a worked structural template, not a model
> answer. The module-level framing lives in
> [`../SOLUTION.md`](../SOLUTION.md); this file expands the
> "case study" section of that document into a per-exercise
> grading surface.
>
> The paired learner brief lives in
> `ai-infra-principal-architect-learning/lessons/mod-604-stakeholder-coalition/exercises/exercise-01-case-study.md`.
> The scenario the learner submits against is defined by that
> brief and is authoritative for grading; this SOLUTION defines
> the shape and altitude a passing submission must hit.

## 1. Solution overview

The exercise asks the learner to **analyze a real AI-infrastructure
coalition decision** — one where a technical proposal needed
cross-functional buy-in and either shipped or stalled — and to
reconstruct *why the political arc went the way it did*.
Candidate scenarios at AI-infrastructure principal altitude
include: adoption of a model-serving platform across an org that
already has three shadow deployments, approval of a
retrieval-augmented-generation (RAG) system that would ingest
regulated customer data, or retirement of a hand-rolled GPU
scheduler in favor of a managed platform.

A passing case study is **specific, recent, and politically
legible**. It names roles (not people, unless the scenario is
public), surfaces the map of interests at t₀, traces the moves
and counter-moves, and locates the moment of decision. The
learner should treat organizational outcomes as *contingent* —
luck, timing, and executive attention are part of the story —
not deterministic.

The failure mode this exercise exists to stamp out: engineers
who narrate coalition wins as "the better technology won" and
coalition losses as "politics killed a good idea." Both
narratives hide the actual mechanism. The submission must
expose the mechanism.

## 2. Worked answer or implementation

A strong case-study submission has six blocks. Each is short
(roughly a page or less), but each is load-bearing. Omitting
any one block drops the grade a level.

### 2.1 The decision at stake (≈ ½ page)

One paragraph naming the architectural proposal — what was
being changed, over what timeframe, affecting which teams. One
paragraph stating the decision asked of the coalition: budget
approval, platform selection, deprecation sign-off, exception
grant. Submissions that conflate "the idea" with "the decision"
usually can't locate the point of decision later, because there
wasn't one — the proposal drifted.

### 2.2 The map of interests at t₀ (≈ 1 page)

A short table naming the stakeholder roles in play, their
position at the start (support / neutral / oppose), their
source of leverage (budget authority, veto authority, platform
ownership, reputation, information), and what they stood to
gain or lose if the proposal shipped. Example shape:

| Role                           | t₀ position | Leverage                              | What they stand to gain / lose                                     |
|--------------------------------|-------------|---------------------------------------|---------------------------------------------------------------------|
| VP Platform Engineering        | Support     | Owns the target platform              | Gains strategic ownership; loses credibility if migration stalls   |
| Head of Security               | Neutral     | Veto on any new data path             | Gains controllable surface; loses if incident traces to new system  |
| Head of ML Research            | Oppose      | Owns the shadow deployments           | Loses current autonomy; gains SLO-backed infrastructure            |
| Compliance / Legal             | Neutral     | Veto on regulated data processing     | Loses time reviewing; gains auditable trail                         |
| Finance                        | Neutral     | Budget approval                       | Loses capex; gains consolidation savings over ~18 months           |
| Director, Product Platform     | Support     | Downstream consumer                   | Gains latency SLO; loses six months of migration work              |

The table is the baseline against which every move in §2.3 is
measured. A case study that skips the table cannot show
movement; it can only assert it.

### 2.3 The moves and counter-moves (≈ 1½ pages)

A chronological narrative — 6 to 12 moves is typical — of
specific things the proponent did and how the skeptics
responded. Each move has three parts: **what**, **to whom**,
and **what shifted**.

Representative shapes (pick the ones that fit the scenario; do
not invent):

- **A pre-aligned white paper**. Proponent circulates a 4-page
  technical write-up to the security and compliance leads a
  month before any wider meeting. Security raises three
  concrete objections tied to the OWASP ML Top 10 (see §6);
  the proponent files them as design constraints in the next
  draft. Security moves from Neutral to Weak Support.
- **A prototype that addresses the top objection**. Head of
  ML Research's stated objection is latency regression; a
  one-sprint benchmark harness demonstrates parity under
  representative workloads. Research moves from Oppose to
  Weak Oppose.
- **A silent veto surfaces**. Finance, invisible until budget
  season, raises a capex / opex reclassification concern that
  was never in the memo. Proponent spends three weeks working
  with the FP&A analyst; the issue resolves but the timeline
  slips a quarter.
- **A champion departs**. The VP Platform Engineering accepts
  an outside role two months before the decision meeting. The
  new interim VP has no history with the proposal. Proponent
  re-briefs from scratch. Submissions that omit *this kind of
  luck event* read as if coalitions existed in a vacuum.
- **A counter-move from the shadow owners**. Head of ML
  Research publishes a competing internal RFC proposing to
  "formalize" one of the shadow deployments. The proponent
  must now choose between absorbing it (slower, broader
  coalition) or defeating it (faster, narrower coalition).

Each entry names the specific objection or concession, not a
summary. "Security was onboarded" is not a move; "Security
accepted the data-flow design after the proponent agreed to a
quarterly red-team review mapped to MITRE ATLAS tactic IDs" is
a move.

### 2.4 The point of decision (≈ ½ page)

Name the meeting (or the memo, or the budget review) that
*actually* decided the outcome. Name the people in the room
and their t₀ vs. t_decision positions. Name what tipped — a
demo, a cited incident at a peer firm, a legal finding, a cost
model, a budget constraint that forced a merge or a kill. If
the case study is about a proposal that stalled rather than
died, name the *absence* of a decision point and why one never
materialized (no forcing function, no executive sponsor, no
budget cycle alignment).

Strong submissions name *one* decisive factor and defend it;
weak submissions name five and let the reader pick. The
discipline of naming the pivot is the discipline of being wrong
in public — which is what makes principal architects able to
teach.

### 2.5 What a replay would look like (≈ ½ page)

Treat the case as a retrospective: with the same information
the proponent had at t₀, what *should* have been done
differently? Three to five concrete alternative moves,
evaluated for whether they would have changed the outcome or
only the timeline. The deliberate instruction here is to
separate **moves that would change the outcome** from **moves
that would change the experience** — both are valuable, but
they are not the same lesson.

### 2.6 The generalized lesson (≈ ¼ page)

One paragraph. The lesson must be a transferable principle
("security vetoes are strongest when invoked after a public
incident at a peer firm; bring the security coalition in
*before* the next peer incident makes the question urgent") —
*not* a restatement of the specific scenario ("in this case,
we should have talked to security sooner"). Submissions that
cannot generalize have not learned.

## 3. Validation steps

A learner can self-check the case study against these gates
before submitting:

1. **Specificity gate**. Can every claim be traced to a named
   role, meeting, artifact, or date? If three or more claims
   read as "the team believed," "leadership decided," or "the
   organization aligned," the submission is too abstract to
   grade and should be rewritten with names.
2. **Contingency gate**. Does the narrative contain at least
   one *luck event* (a champion departing, a peer-firm
   incident, a reorg, a budget shock)? If not, the author is
   narrating the outcome as deterministic and has not
   understood the module.
3. **Dissent gate**. Does at least one named skeptic get a
   substantive paragraph in their own voice — the objection
   stated as they would state it, not as the proponent would
   caricature it? If skeptics are only present as obstacles,
   the submission has ignored the module's §5 rule that
   *disagreement is information*.
4. **Mechanism gate**. Does §2.4 name a single tipping factor,
   and is that factor *mechanistically* linked to one or more
   moves in §2.3? If the pivot appears from nowhere, the moves
   section was decorative.
5. **Transferability gate**. Does §2.6 state a principle that
   a reader working on a *different* AI-infrastructure
   decision could apply next quarter? If the lesson is only
   true inside the scenario, it is a story, not a case study.
6. **Confidentiality gate**. If the case is drawn from the
   learner's own employer, have names been anonymized to
   roles, and have any specific dates, dollar figures, or
   incident details been generalized to the altitude that
   would be publishable? If not, the learner should refactor
   before sharing beyond the grading panel.

The "runnable" validation for this exercise is a **peer read**:
the submission should be legible to a senior architect who was
not in the room, with no further context required. If the peer
reader has to ask "who is X?" or "what does Y team own?" more
than twice, the case study is under-specified.

## 4. Rubric or review checklist

Grade each dimension on a 1–4 scale. Total of 24 possible;
~ 18 is passing at principal-architect altitude.

| # | Dimension                     | 1 (fail)                                       | 2 (weak)                                       | 3 (pass)                                                | 4 (distinction)                                                                 |
|---|-------------------------------|-------------------------------------------------|-------------------------------------------------|----------------------------------------------------------|---------------------------------------------------------------------------------|
| 1 | Specificity of the map        | Roles and positions not named                   | Named but no leverage column                    | Full table with leverage and gain/loss                   | Table plus a paragraph defending why these six (not twelve) were load-bearing   |
| 2 | Moves and counter-moves       | Narrated at the "we aligned" altitude           | Moves named but one-sided                       | Both proponent and skeptic moves, with cause and effect  | Includes at least one surprise move or luck event with how the proponent adapted |
| 3 | Pivot identification          | No pivot named, or five pivots listed           | A pivot named but not linked to a move          | Single pivot named, linked mechanistically to §2.3       | Pivot named, linked, and a counterfactual ("without move X, pivot does not happen") |
| 4 | Treatment of dissent          | Skeptics are obstacles                          | Skeptics quoted but refuted                      | Skeptics' concerns extracted as information              | Skeptic objection becomes a design constraint that survives into the final system |
| 5 | Contingency and luck          | Determinist narrative                            | One luck event, unexplored                       | Luck event named and how the proponent adapted           | Multiple contingencies; proponent's adaptations compared to a counterfactual     |
| 6 | Transferable lesson           | Restates the scenario                            | A principle, but scoped to one industry          | A principle generalized to AI-infra coalition work        | Principle plus two named analog scenarios where it would apply or break down     |

Grading is deliberately *coherence-weighted*: a case study that
scores 3 everywhere is stronger than one that scores 4 on two
dimensions and 1 on another. The pivot without the map does not
earn credit, because the pivot can only be mechanistically
grounded by the map.

## 5. Common mistakes

1. **"The better technology won."** Attributing coalition
   outcomes to technical merit. Kubernetes did not beat Mesos
   because of pod abstractions; it beat Mesos because of
   community-and-vendor coalition work. Case studies that
   explain outcomes through technical merit alone are not
   coalition analyses — they are marketing.
2. **Hero narrative.** Writing the case as if a single
   principal architect drove the outcome. Coalitions are
   produced by coalitions; a lone proponent who takes sole
   credit is either wrong about who did the work or has
   captured credit from colleagues. Name the co-proponents.
3. **Skeptic-as-villain.** Casting the Head of Security or
   Compliance or Finance as the obstacle. Security teams who
   veto bad AI-infrastructure proposals are doing their job
   correctly; the module treats their objections as
   first-class information. If the submission's skeptic sounds
   like a cartoon, the author has not done the 1-1s.
4. **Determinist narrative.** Writing as if, given the initial
   conditions, the outcome was inevitable. Real coalitions
   fail or succeed on luck events (a champion's departure, a
   peer-firm incident, a reorg). The submission must
   acknowledge at least one such event.
5. **Omitting the manager chain.** Narrating a peer-to-peer
   coalition without mentioning the management chain the
   proponent briefed in parallel. Principal architects who
   skip this layer repeat the mistake the module §"Common
   mistakes" §2 flags as nearly universal.
6. **Confidentiality leakage.** Writing a case drawn from the
   current employer with enough specificity that the subjects
   are identifiable. Anonymize to role, generalize dollar
   figures to ranges, and move dates to quarters. If the
   anonymization would weaken the case study materially, the
   case is not yet ready to publish — pick a different
   scenario.
7. **No counter-evidence for the lesson.** The generalized
   lesson in §2.6 should name at least one scenario where the
   lesson *would not apply*. Lessons without failure modes
   are superstitions.
8. **Treating "stalled" as "failed."** A proposal that neither
   shipped nor died is a common outcome and a rich teaching
   case. Submissions that pick only clean win/loss cases
   underweight the most common political outcome.

## 6. References

- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>
  . Used in the exercise as the kind of rubric a security
  stakeholder will invoke during coalition review of an AI
  infrastructure proposal. A case study that touches
  security-coalition dynamics should name the specific
  ML-Top-10 category the objection rested on.
- MITRE ATLAS — <https://atlas.mitre.org/>. The adversarial-ML
  threat framework security teams will frequently cite when
  objecting to a proposed AI system. A case study where
  security is a stakeholder should cite ATLAS tactic/technique
  IDs when the security objection maps to one; if the author
  cannot find a mapping, the case may be at the wrong
  altitude.
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>.
  The governance framework compliance and legal stakeholders
  will cite when evaluating AI-infrastructure proposals.
  Case studies drawn from regulated industries should trace
  objections to specific AI-RMF functions (Govern, Map,
  Measure, Manage).
- Module-level framing: [`../SOLUTION.md`](../SOLUTION.md)
  (in particular the "case study" section and the common
  mistakes list).
- Sibling capstones: [`../../../projects/project-03-governance-framework/SOLUTION.md`](../../../projects/project-03-governance-framework/SOLUTION.md)
  and [`../../../projects/project-05-thought-leadership/SOLUTION.md`](../../../projects/project-05-thought-leadership/SOLUTION.md)
  for the altitude at which coalition artifacts compose with
  governance and external-influence artifacts.
- Related modules: [`../../mod-601-org-wide-architecture/SOLUTION.md`](../../mod-601-org-wide-architecture/SOLUTION.md),
  [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md),
  [`../../mod-605-tech-debt-modernization/SOLUTION.md`](../../mod-605-tech-debt-modernization/SOLUTION.md)
  — the architectural, budgetary, and modernization decisions
  whose outcomes are determined by coalition quality.
