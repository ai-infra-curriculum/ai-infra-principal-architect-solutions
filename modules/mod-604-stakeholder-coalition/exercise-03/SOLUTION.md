# SOLUTION — mod-604 exercise-03 (Stakeholder Mapping)

> Read this *after* attempting the stakeholder-map deliverable.
> This is a rubric plus a worked structural template, not a
> model answer. The module-level framing lives in
> [`../SOLUTION.md`](../SOLUTION.md); this file expands the
> "stakeholder mapping" section into a per-exercise grading
> surface.
>
> The paired learner brief lives in
> `ai-infra-principal-architect-learning/lessons/mod-604-stakeholder-coalition/exercises/exercise-03-stakeholder-mapping.md`.
> The scenario the learner submits against is defined by that
> brief and is authoritative for grading; this SOLUTION defines
> the shape and altitude a passing submission must hit.

## 1. Solution overview

The exercise asks the learner to produce **two stakeholder
maps for a specific AI-infrastructure decision**: a
*current-state* map that captures where every stakeholder sits
today, and a *target-state* map that captures where they must
sit for the decision to pass. The delta between the two is
the political work to be done; the strategy memo (exercise-02)
and the roadmap (exercise-04) are what that work looks like
in time.

The module adds a third dimension to the traditional
influence/interest grid: **position** (support / neutral /
oppose). A principal architect doing coalition work must track
all three; a two-dimensional map (influence × interest) cannot
distinguish a high-influence supporter from a high-influence
opponent, and every move that follows depends on the
distinction.

The characteristic failure the exercise exists to prevent:
engineers who produce "all stakeholders need to be aligned"
maps and plans. Real coalitions pass with ~60–70% support,
tolerate 10–15% vocal opposition, and accept indifference from
the rest. A map that cannot express this is a map that cannot
be acted on.

## 2. Worked answer or implementation

A passing submission has five blocks. Expect 3–5 pages of
Markdown plus one or two image or table artifacts.

### 2.1 The decision anchor (≈ ¼ page)

One short paragraph, identical in substance to §2.1 of the
exercise-02 strategy memo (if the learner is building on the
same scenario). The map must be *for a decision*; abstract
"stakeholder maps of the organization" are not coalition
artifacts, they are org charts. Example: "Approve the FY27
migration of all internal LLM serving to the shared platform,
funded from the platform engineering capex pool."

### 2.2 The current-state map (≈ 1½ pages)

**Representation.** The map should express three dimensions
per stakeholder: influence over the decision (Low / Medium /
High), interest in the outcome (Low / Medium / High), and
position (Strong Oppose / Weak Oppose / Neutral / Weak Support
/ Strong Support). Two usable representations:

*(a) Table form — preferred for an internal working doc.*

| Role                              | Function            | Influence | Interest | Position        | Source of leverage                                 | What they want                                     | Confidence in their position (High/Med/Low) |
|-----------------------------------|---------------------|-----------|----------|------------------|-----------------------------------------------------|-----------------------------------------------------|----------------------------------------------|
| VP Platform Engineering           | Platform            | High      | High     | Strong Support  | Owns target platform; budget holder                | Successful migration; strategic win                | High                                         |
| Head of Security                  | Security            | High      | High     | Neutral         | Veto on new data flow                              | Reduced AI attack surface; auditable controls      | Medium                                       |
| Head of Compliance                | Legal / Compliance  | High      | High     | Neutral         | Veto on regulated data paths                       | AI RMF-aligned governance; clean audit trail       | High                                         |
| Director, ML Research             | Research            | High      | High     | Weak Oppose     | Owns shadow deployments                            | Latency parity; retained autonomy                  | Medium                                       |
| FP&A Business Partner             | Finance             | Medium    | Medium   | Neutral         | Capex approval; reclassification authority         | Visible savings within 18 months                   | High                                         |
| Director, Product X               | Product Platform    | Medium    | High     | Strong Support  | SLO consumer; executive voice                      | Lower latency; one fewer platform to think about   | High                                         |
| Director, Product Y               | Product Platform    | Medium    | High     | Weak Oppose     | Downstream consumer; migration cost on team        | No regression; staffing for the migration           | High                                         |
| Head of Data Governance           | Data Platform       | Medium    | Medium   | Neutral         | Signs the data-contract exhibits                   | Clear data-flow documentation                      | Medium                                       |
| Peer architect, Director level    | Architecture        | Medium    | Medium   | Neutral         | Review body sign-off                                | Technical soundness; no surprises                   | Medium                                       |
| Engineering Manager, Training     | ML Research         | Low       | High     | Strong Oppose   | Operates deprecating system                         | Relevance; career path post-migration              | High                                         |
| Approver (CTO / ETLT delegate)    | Executive           | High      | Medium   | Neutral         | Final authority                                     | Risk-adjusted strategic alignment                   | Low                                          |

*(b) 2×2 grid with position overlay — useful for executive
briefing but not for working.* A quadrant grid of Influence
(x) × Interest (y) is the classic representation; color or
glyph-code each dot by Position. Submissions that use the
grid should include the table as well, because grids lose the
"what they want" and "confidence" columns and those are where
the moves come from.

**Row discipline.** 8–15 rows is the right scale for most
AI-infrastructure decisions at principal altitude. Fewer than
8 and the author is almost certainly missing a veto holder
(Finance, Compliance, Security, a product-platform downstream,
or the approver themselves). More than 15 and the author is
mapping the organization rather than the decision; non-coalition
stakeholders can be collapsed into a "broader org" category.

**Confidence column.** The confidence-in-position column is
often what distinguishes serious maps from decorative ones.
A "Neutral, confidence Low" stakeholder is a stakeholder the
author has not yet talked to; the plan should surface this as a
discovery conversation, not pretend it is a settled datum.
Submissions without this column cannot distinguish "known
neutral" from "unknown neutral," and will mis-plan accordingly.

### 2.3 The target-state map (≈ ½ page)

Same stakeholder list, new Position column. The target is *not*
"everyone Strong Support." The target is the minimum coalition
required for the decision to pass with durability.

Example shape, same decision:

| Role                              | t₀ position     | Target position | Gap               | Priority to close (High/Med/Low) |
|-----------------------------------|------------------|-------------------|--------------------|------------------------------------|
| VP Platform Engineering           | Strong Support  | Strong Support   | None              | n/a                                |
| Head of Security                  | Neutral         | Weak Support     | +1                | High                               |
| Head of Compliance                | Neutral         | Weak Support     | +1                | High                               |
| Director, ML Research             | Weak Oppose     | Neutral          | +1                | High                               |
| FP&A Business Partner             | Neutral         | Weak Support     | +1                | Medium                             |
| Director, Product X               | Strong Support  | Strong Support   | None              | n/a                                |
| Director, Product Y               | Weak Oppose     | Neutral          | +1                | Medium                             |
| Head of Data Governance           | Neutral         | Neutral          | None              | Low (do not disturb)               |
| Peer architect, Director level    | Neutral         | Weak Support     | +1                | Medium                             |
| Engineering Manager, Training     | Strong Oppose   | Weak Oppose     | +1                | Low (acceptable residual)          |
| Approver                          | Neutral         | Weak Support     | +1                | High                               |

The target column embeds **three political judgments**:

1. **Who can be moved**, and by how much. Moving a Strong
   Oppose to Neutral is a *major* move; moving a Neutral to
   Weak Support is a *minor* move. A target map that flips
   three Strong Opposes is almost certainly fantasy.
2. **Who should be left alone.** Some stakeholders are
   currently Neutral and will stay Neutral if not provoked.
   Attempting to win them over surfaces objections that would
   otherwise sleep. The "do not disturb" category is real.
3. **Who should be allowed to stay opposed.** Some Strong
   Oppose stakeholders — typically the current owner of the
   system being replaced — will not be converted. The target
   state names them as residual opposition that the coalition
   will carry rather than suppress.

### 2.4 The delta analysis (≈ ½ page)

Two paragraphs plus a list.

- **The coalition shape.** State in plain language the
  coalition that the target map produces. Example: "The
  decision passes with executive support (Approver +
  VP Platform), security and compliance consent (Weak Support
  from Security Head and Compliance Head), one downstream
  product support (Product X Director), and tolerated
  opposition from Research (Weak Oppose) and the Training EM
  (Strong Oppose residual)."
- **What becomes load-bearing.** List the 3–5 stakeholder
  moves that the coalition *cannot* survive without. If any
  one of these does not land, the decision will not pass.
  This is the critical path for the strategy memo (exercise-02)
  and the roadmap (exercise-04).

The delta analysis is where weak maps give themselves away. A
map whose critical path has 10 items is really saying the
author does not know which are load-bearing. Strong maps have
3–5.

### 2.5 Maintenance and decay plan (≈ ¼ page)

Two paragraphs on how the map is maintained *during* the 90-day
coalition window and *after* the decision:

- **During the window.** The map is re-reviewed every two
  weeks. Confidence drops as time passes without a 1-1;
  positions update as new information arrives. The author
  dates the map explicitly; stakeholder maps without dates
  will rot in-place.
- **After the decision.** Coalitions decay. The post-decision
  map should include a named monthly or quarterly
  re-engagement cadence (see exercise-04 §2.5 on coalition
  maintenance). Without this, the coalition built for the
  decision will not be there for the implementation.

## 3. Validation steps

A learner can self-check the map against these gates before
submitting:

1. **Three-dimension gate**. Does every stakeholder row have
   Influence, Interest, *and* Position? Two-axis maps fail.
2. **Confidence gate**. Does every row have a confidence
   score, and does the author have a plan for each Low-
   confidence row? If Low-confidence rows are not in the
   strategy memo's Days 1–30 1-1 list, the map and the memo
   are inconsistent.
3. **Veto gate**. Are Security, Compliance, Finance, and the
   Approver all in the map? For AI-infrastructure decisions,
   missing any of these four is almost always disqualifying.
4. **Row-count gate**. Is the row count in the 8–15 range,
   with an explicit paragraph justifying the exclusions
   (why these stakeholders, not those)?
5. **Realism gate**. Does the target map include at least one
   "do not disturb" neutral *or* at least one tolerated
   residual opposition? A map that proposes to flip every
   stakeholder to Support is politically immature.
6. **Critical-path gate**. Is §2.4's list of load-bearing
   moves limited to 3–5 entries? If the critical path is
   10 items long, the author is hedging about which moves
   are truly necessary.
7. **Dating gate**. Is the map dated and does §2.5 name a
   re-review cadence? Undated maps rot silently.
8. **Coherence gate**. Does the current-state map in §2.2
   agree with the stakeholder list in exercise-02 §2.3 (if
   the same scenario is used)? Inconsistencies across
   coalition artifacts are the single most common grader
   catch.

The runnable validation for this exercise is the **blind-peer
test**: a trusted peer reads *only* §2.2, §2.3, and §2.4 and
sketches the coalition strategy they think the map implies.
If their sketch matches the author's (which they have not
seen), the map is legible. If not, the map is ambiguous and
needs revision.

## 4. Rubric or review checklist

Grade each dimension on a 1–4 scale. Total of 24 possible;
~ 18 is passing at principal-architect altitude.

| # | Dimension                     | 1 (fail)                                       | 2 (weak)                                       | 3 (pass)                                                | 4 (distinction)                                                                 |
|---|-------------------------------|-------------------------------------------------|-------------------------------------------------|----------------------------------------------------------|---------------------------------------------------------------------------------|
| 1 | Decision anchor               | Map is scenario-less                            | Decision stated as a topic                      | Single imperative decision                               | Decision statement plus explicit scope-exclusions                                |
| 2 | Three-dimension representation| Influence × Interest only                       | Position added inconsistently                    | All three per row, with legend                           | All three plus "confidence in position" column                                   |
| 3 | Veto and approver coverage    | Security, Compliance, Finance, or Approver missing | All four present but under-characterized      | All four present with leverage and interest              | Veto holders include at least one de-facto vetoer (unofficial but material)     |
| 4 | Target map realism            | Every stakeholder flipped to Support            | Target is attainable but every row is a delta   | Mix of deltas, held positions, and tolerated residuals   | Explicit "do not disturb" and "tolerated opposition" categories                 |
| 5 | Critical-path identification  | Not identified, or 10+ items                    | 6–10 items                                      | 3–5 load-bearing moves named                             | Critical path tied to specific exercise-02 moves and exercise-04 milestones     |
| 6 | Maintenance plan              | None                                            | Mentioned                                       | Specific re-review cadence and post-decision upkeep      | Cadence tied to a named venue and a named trigger (incident, reorg, cycle)      |

Grading is coherence-weighted: the map must agree with the
strategy memo and roadmap if the learner is submitting all
three for the same scenario. Internal inconsistency drops the
grade below any single-dimension score.

## 5. Common mistakes

1. **Two-dimension maps.** Influence × Interest grids with no
   Position dimension. These cannot drive coalition action
   because they cannot distinguish supporter-high-influence
   from opponent-high-influence. Fail at dimension 2.
2. **"Everyone aligned" target maps.** The target proposes
   every stakeholder at Strong Support. Politically naive;
   the module §"Common mistakes" §1 failure.
3. **Missing veto holders.** No Security, no Compliance, no
   Finance, or no Approver. For AI-infrastructure decisions
   in any regulated or data-sensitive context, all four are
   usually present; omitting any is almost always
   disqualifying.
4. **Over-broad maps.** 25+ rows that map the organization
   rather than the decision. The author cannot act on this;
   the coalition work drowns in breadth.
5. **Under-broad maps.** 3–5 rows that cover only the
   proponent's immediate collaborators. Misses the vetoers,
   misses the approver.
6. **No confidence column.** The map reads as if the author
   has confirmed every position, when in practice most
   confirmations are first-draft guesses. Confidence makes
   the uncertainty visible.
7. **Undated map.** No date stamp. Stakeholder maps rot; an
   undated one cannot be audited for freshness.
8. **Pretending opposition does not exist.** The target map
   has no residual opposition. Every real coalition carries
   some. Submissions that suppress residual opposition in the
   map suppress it in the plan, and the plan fails when the
   suppressed opposition surfaces in the decision meeting.
9. **No "what they want" column.** The map lists positions
   but not the underlying interest that drives the position.
   Without "what they want," the author cannot design an ask
   that moves the stakeholder.
10. **Confusing influence with seniority.** The Chief
    Architect's EM may have higher real influence on a
    specific decision than a VP in a different org. Mapping
    by title rather than by actual leverage misses the
    coalition shape.

## 6. References

- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>
  . The Security row's "what they want" column should map to
  specific OWASP ML Top 10 items. Security stakeholders whose
  interest is named only as "security" are under-characterized.
- MITRE ATLAS — <https://atlas.mitre.org/>. Security
  stakeholders may express their position relative to ATLAS
  tactic coverage ("we are Neutral until we have coverage for
  AML.T0043 and AML.T0051"). The map should capture this where
  it applies.
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>.
  Compliance stakeholders typically express positions via AI
  RMF functions. The Compliance row's "what they want" should
  identify which Govern / Map / Measure / Manage activities
  are the gating concern.
- Module-level framing: [`../SOLUTION.md`](../SOLUTION.md)
  (in particular the "stakeholder mapping" section).
- Companion exercises: [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
  (strategy memo whose §2.3 draws from this map),
  [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
  (roadmap whose milestones close the deltas named in §2.4),
  [`../exercise-05/SOLUTION.md`](../exercise-05/SOLUTION.md)
  (presentation at which the target-state map's residual
  opposition becomes the "acknowledge the dissent" slide).
- Related modules: [`../../mod-601-org-wide-architecture/SOLUTION.md`](../../mod-601-org-wide-architecture/SOLUTION.md)
  for the architectural altitude at which stakeholder maps
  compose with invariant catalogs.
