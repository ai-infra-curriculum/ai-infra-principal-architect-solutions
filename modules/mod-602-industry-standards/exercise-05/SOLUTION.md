## SOLUTION — exercise-05 presentation

> Read this *after* attempting the executive presentation. The
> deliverable is a short slide deck (5–8 slides) plus a one-page
> speaker-notes document. The sections below describe the shape
> and the rubric graders apply.

## 1. Solution overview

The presentation translates the memo (`exercise-02`), the
stakeholder map (`exercise-03`), and the roadmap (`exercise-04`)
into an artefact an executive audience can decide on in **15 to 25
minutes**. The audience does not want technical merit; they want
**the cost of not deciding by date D**.

A passing presentation:

- opens with the decision being asked for, stated as an imperative;
- quantifies the cost of inaction with a date attached;
- quantifies the cost of adoption with a number and a stated
  assumption;
- names the alternatives seriously considered and the specific
  signals under which the answer would flip;
- is 5–8 slides, each with one claim per slide and the claim in the
  slide title (not buried in a bullet);
- is accompanied by a one-page speaker-notes doc that a stand-in
  executive could re-brief from if the principal were unavailable.

The presentation is *not* a condensed version of the memo. It is
a **decision instrument** for a room where half the audience will
not have read the memo. The visual budget is tight and every
slide must earn its space.

## 2. Worked answer or implementation

Below is a worked deck outline at the shape and depth the rubric
asks for. The subject is **adoption of MITRE ATLAS as the
organisation's adversarial-ML threat taxonomy**, presented to a
sponsor executive (CTO or CISO) with a budget decision implied.

### 2.1 Opening slide — "The decision we need from you today"

**Title (as shown on the slide):** *Adopt MITRE ATLAS as our shared
adversarial-ML threat taxonomy. Approval today unlocks a 12-month
transition starting Q[N].*

**Body:** one sentence.
**Speaker notes:** the memo context compressed to 30 seconds.

Rule: the decision is in the title, not in the body. Executives
scan titles. A deck whose first slide title reads "Agenda" wasted
its single highest-attention moment.

### 2.2 Slide — "What it costs us *not* to decide by [date]"

**Title:** *If we do not decide by [date], we will be translating
AI-risk vocabulary for every regulated-customer procurement cycle
for another 12 months.*

**Body:**
- Procurement questionnaires increasingly ask for AI RMF / MITRE
  ATLAS-shaped answers.
  <!-- source-pending: specific procurement cycle cadence and
  questionnaire counts for the organisation -->
- Audit cycles will continue to require translation from internal
  taxonomy to external standard vocabulary.
- Recruiting friction grows as candidates expect the standard
  vocabulary.

**Speaker notes:** this is the slide that answers "why today, not
next quarter."

### 2.3 Slide — "What it costs us *to* adopt"

**Title:** *Adoption cost: [X] engineer-quarters over 18 months,
concentrated in the first six months.*

**Body (table):**

| Phase | Cost | Assumption |
|---|---|---|
| Pilot | 1 engineer-quarter | One team volunteer; existing threat-modelling template as the starting point |
| Reference implementation | 2 engineer-quarters | Platform team absorbs; no new headcount |
| Migration wave 1 | 3 engineer-quarters across 3–5 teams | Each team absorbs within existing capacity |
| Mandate + sunset | [N] engineer-quarters | <!-- source-pending: estimate based on legacy-taxonomy footprint --> |

**Speaker notes:** every number has an assumption. If the
assumption changes, the number is explicitly wrong — this is the
right way to present forecasts to a CFO-minded audience.

### 2.4 Slide — "The alternatives, and why they lose"

**Title:** *We considered three alternatives; each has a higher
expected cost than adopting ATLAS now.*

**Body (three rows):**
- *Continue with internal taxonomy.* Requires per-customer
  translation indefinitely; retains recruiting friction.
- *Adopt a vendor framework.* Lock-in risk; no cross-industry
  legibility; reversibility cost high.
- *Defer 12 months.* Decision does not improve; procurement cost
  compounds over the deferral window.

**Speaker notes:** this slide prevents the audience from thinking
the principal stopped thinking after picking the preferred option.
The alternatives must be the ones a smart peer would actually
propose.

### 2.5 Slide — "What would make us wrong"

**Title:** *We revisit this decision if any of three signals
appear.*

**Body:**
- NIST AI RMF or MITRE ATLAS is substantially revised within 12
  months, invalidating the mapping work.
- A regulated-customer-heavy competitor publicly commits to an
  alternative taxonomy that reaches ≥N large adopters.
- Pilot report at month 3 shows mapping coverage below 80% of
  prior taxonomy's threat entries.

**Speaker notes:** this is the slide that distinguishes a bet from
a slogan. Executives who have been burned by past adoptions will
look for exactly this slide; omitting it signals the principal
does not know they are making a bet.

### 2.6 Slide — "The 30 / 60 / 90 day plan"

**Title:** *First commitments are dated; first binding use is at
month 3.*

**Body (table):** inherited from the strategy memo — see
`../exercise-02/SOLUTION.md §2.5` — day 30 mapping, day 60
training, day 90 intake update.

**Speaker notes:** the executive cannot approve an open-ended
commitment; they can approve a dated one.

### 2.7 Slide — "Who has agreed; who is being asked today"

**Title:** *Written endorsements are in place from security
engineering and legal; the ask today is executive sponsorship and
headcount commitment.*

**Body:** short extract from the stakeholder map (`exercise-03`),
naming the endorsed parties and the remaining asks.

**Speaker notes:** this slide is why the stakeholder map must
precede the deck. A presentation that opens without the veto-
holder agreements already secured is a plan the executive will
send back to get those agreements.

### 2.8 Closing slide — "The decision we need from you today" (reprise)

**Title:** *Adopt. Fund [N] engineer-quarters. First check-in at
[date].*

**Body:** one sentence.
**Speaker notes:** close by restating the opening. The audience
should leave the room with the decision line fresh.

### 2.9 Speaker-notes document (one page)

Separate from the slide notes. Written so a stand-in — a peer
principal or a senior architect — could re-brief the deck if the
author is unavailable. Contains:

- the one-sentence thesis;
- the three alternatives and the reason for rejection;
- the top three executive questions anticipated, each with a
  one-sentence answer;
- the location of the full memo, stakeholder map, and roadmap for
  anyone who wants to read in.

### 2.10 Length and shape

| Artefact | Target length |
|---|---|
| Deck | 5–8 slides |
| Each slide title | Full sentence containing the claim |
| Each slide body | One table or ≤4 bullets |
| Speaker-notes doc | 1 page |

Decks that stretch past 8 slides almost always lose their decision
line. If the deck needs a 9th slide, trim to 7 instead.

## 3. Validation steps

Five passes, in order:

1. **Title-only read.** Read only the slide titles, in order. Can
   the audience follow the argument? If the titles read as
   headings ("Context," "Options," "Recommendation"), rewrite
   each title to contain the claim.
2. **Decision-line test.** Confirm the opening and closing
   slides both state the decision as an imperative with a date.
   If the deck can be read without the decision ever being
   stated, the author buried it.
3. **Cost-of-inaction test.** Confirm there is a slide dedicated
   to "what it costs us *not* to decide," with a date. Executives
   do not respond to "this is technically better"; they respond
   to "deferring this by a quarter costs X."
4. **Numbers-with-assumptions test.** For each cost figure,
   confirm an attached assumption. `<!-- source-pending: ... -->`
   markers are acceptable while the deck is in draft; the final
   deck should either have the number sourced or the marker
   resolved. Silent un-sourced numbers fail.
5. **Stand-in-brief test.** Hand the deck and speaker-notes doc to
   a peer who did not author them. Can they deliver the deck and
   answer at least the three anticipated executive questions? If
   not, the speaker notes are under-written.

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds for
revision.

- [ ] Deck is 5–8 slides.
- [ ] Opening slide title states the decision as an imperative with
      a date.
- [ ] A dedicated "cost of inaction" slide with a date.
- [ ] A dedicated "cost of adoption" slide with numbers and
      assumptions.
- [ ] A dedicated "alternatives considered" slide with at least
      three alternatives and the reason each was rejected.
- [ ] A dedicated "what would make us wrong" slide with named
      signals.
- [ ] A 30 / 60 / 90 plan slide, consistent with the strategy memo.
- [ ] A one-page speaker-notes document that a stand-in could
      re-brief from.
- [ ] Each slide's title contains the slide's claim — not a label
      like "Context" or "Agenda."
- [ ] Numbers either have stated assumptions or are flagged with
      `<!-- source-pending: ... -->`; no silent un-sourced figures.

A distinction-level presentation additionally does one or more of
the following, though none are required to pass:

- [ ] Opens with the cost-of-inaction framing rather than the
      decision line, when the audience is hostile and the
      principal needs to earn attention before asking for a yes.
- [ ] Includes a one-slide **decision rehearsal** — "if you approve
      today, here is the first announcement I will send in the
      next 48 hours" — so the executive can preview the
      downstream.
- [ ] Cross-references the executive-communication patterns in
      [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md).

## 5. Common mistakes

1. **Agenda-first opening.** The first slide reads "Agenda:
   Context / Options / Recommendation." The highest-attention
   moment of the deck is spent on a table of contents instead of
   the decision. Replace with the decision line.
2. **Technical-merit framing.** "ATLAS is better aligned with
   modern ML threat modelling." This is a true sentence that
   executives will not act on. Reframe as cost of inaction with a
   date.
3. **Alternative-free deck.** The deck recommends adoption and
   never names alternatives. Executives trained on ambiguous
   recommendations will assume the author stopped thinking after
   picking the preferred option; they will push back to hear the
   alternatives in the meeting, which wastes the meeting.
4. **Point-estimate costs.** A slide that says "adoption will cost
   $450k" with no assumption attached is a hostage to fortune.
   Every cost figure must declare the headcount, rate, or workload
   it rests on.
5. **No cost-of-inaction slide.** The deck details what adopting
   costs but never names what not adopting costs. Executives who
   are being asked to spend money will ask "and what if we don't"
   — if the deck does not answer, the recommendation becomes
   optional.
6. **Overloaded slides.** A slide with 12 bullets or three tables
   has stopped functioning as a decision instrument and started
   functioning as a document. If the material does not fit in one
   claim + one table + ≤4 bullets, split the slide or move the
   detail to the memo.
7. **Titles as labels.** Slide titled "Options" instead of "We
   considered three alternatives; each has a higher expected cost
   than adopting ATLAS now." Readers skim titles; waste the title,
   waste the slide.
8. **No speaker-notes document.** The deck cannot be re-briefed by
   anyone but the author. When the author is unavailable — illness,
   attrition, calendar conflict — the deck becomes undeliverable.
   Write the one-page notes.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "presentation" section there is the source of the four-item
  framing (decision / cost of inaction / cost of adoption / cost
  of wrong standard).
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) — the
  strategy memo the deck compresses into a decision instrument.
- [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md) — the
  stakeholder map whose endorsements are summarised on the
  "who-has-agreed" slide.
- [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) — the
  roadmap whose 30/60/90 commitments are reproduced on the deck.
- [`../../mod-604-stakeholder-coalition/SOLUTION.md`](../../mod-604-stakeholder-coalition/SOLUTION.md)
  — executive-communication patterns for the presentation surface.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md) —
  principal-track design philosophy.

### Official standards referenced in the worked answer

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  vocabulary the executive audience most often sees in audit and
  procurement.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE ATLAS — <https://atlas.mitre.org/>. The worked example's
  subject.
