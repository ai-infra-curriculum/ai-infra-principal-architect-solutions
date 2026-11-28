## SOLUTION — exercise-01 case study

> Read this *after* attempting the case study. The deliverable is a
> short strategic artifact — on the order of three to six pages, not
> an essay — that a peer principal architect could grade in one
> sitting. The sections below are the shape the artifact should take
> and the rubric graders will apply.

## 1. Solution overview

The case study asks the learner to pick **one standard that became
dominant** or **one that did not**, and then argue the *causal story*
behind that outcome. The grading question is not "do you know this
history" — it is "can you read a standards landscape clearly enough
that your next recommendation will be defensible."

A passing case study:

- names the standard, the competing standards it was ranged against,
  and the approximate window in which the decision was made;
- states a thesis — one sentence — about *why* adoption tipped the way
  it did;
- supports the thesis with structural factors (reference
  implementation quality, backer, ecosystem size, what-it-replaced
  story), not vibes;
- names at least one counter-explanation the learner considered and
  rejected, with the reason;
- ends with a transferable lesson: what would the learner now watch
  for on an emerging standard in their own organisation?

A case study that only recounts the history is not yet a case study
for *this* module — it is an entry for a history blog. The analytic
load has to be visible.

### Suitable subjects

Standards where the record is public enough to reason about without
inventing facts. Illustrative, not exhaustive:

- **Dominant**: Kubernetes (vs Mesos + Marathon, Docker Swarm, Nomad),
  gRPC (vs Thrift, custom-binary-over-HTTP), OpenAPI / Swagger (vs
  RAML, API Blueprint), JSON (vs XML as the default interchange
  format), Linux container image format (OCI).
- **Failed or stalled**: CORBA, SOAP + WSDL, OpenSocial, XHTML 2,
  WS-\* for enterprise integration.
- **AI-specific and still mid-flight** (strongest subject for this
  track, because the outcome is not yet obvious): the **NIST AI Risk
  Management Framework** as the vocabulary for AI risk in U.S.
  regulated industries ([nist.gov](https://www.nist.gov/itl/ai-risk-management-framework)),
  the **OWASP Machine Learning Security Top 10** as a shorthand for
  ML threat enumeration ([owasp.org](https://owasp.org/www-project-machine-learning-security-top-10/)),
  the **MITRE ATLAS** matrix as the attack-pattern vocabulary
  ([atlas.mitre.org](https://atlas.mitre.org/)), ONNX as a model
  exchange format, Model Cards / Datasheets for Datasets as a
  documentation standard.

AI-specific subjects are the highest-signal choice for this module
because the outcome is still contested; the learner's reasoning is
exposed rather than hidden behind hindsight.

## 2. Worked answer or implementation

Below is a worked case study at the shape and depth the rubric asks
for. The subject is **MITRE ATLAS as the emerging vocabulary for
adversarial ML threats**, judged against the counterfactual that an
organisation might instead roll its own threat taxonomy or stay
inside the generic MITRE ATT&CK vocabulary. The worked answer is a
*template*; the graded answer is the learner's own.

### 2.1 Subject and thesis (~1 paragraph)

> MITRE ATLAS is on a credible path to becoming the default
> vocabulary for adversarial ML threat modelling inside security
> teams that already speak ATT&CK. Its adoption has not yet tipped,
> but the structural factors — inheriting ATT&CK's vocabulary, a
> named maintainer, a case-study registry at
> <https://atlas.mitre.org/>, and alignment with OWASP ML Top 10 and
> the NIST AI RMF — point in that direction. The organisations that
> adopt the vocabulary now will carry lower retrofit cost later; the
> organisations that invent their own will spend the next cycle
> translating.

The thesis is one sentence. The paragraph exists to support it, not
to meander.

### 2.2 The structural factors (~1–2 pages)

Grade each factor on whether the evidence is public and the
reasoning is explicit. Illustrative table:

| Factor | What to look for | Evidence for ATLAS |
|---|---|---|
| Reference implementation that "worked on Tuesday" | Can a reader run or read it end-to-end the same afternoon? | The ATLAS matrix and case-study registry are published at <https://atlas.mitre.org/>; the schema reuses ATT&CK's structure, which security teams already have tooling for. |
| Backer with staying power | Who carries it if the current champion leaves? | MITRE Corporation, as a non-profit with a track record of maintaining ATT&CK since 2013. |
| Ecosystem large enough to answer questions, small enough to agree on direction | Mailing list / issue tracker / SIG cadence | Active case-study submissions and collaboration with the OWASP ML Top 10 effort. <!-- source-pending: current cadence of case-study contributions and governance meeting frequency --> |
| Clear "what it replaces" story | Can the learner name what the standard *displaces*? | Displaces ad-hoc internal taxonomies and the mis-fit of using ATT&CK alone for ML-specific attack surfaces (data poisoning, model extraction, prompt injection). |
| Alignment with adjacent standards | Does it slot into frameworks the reader's compliance org already knows? | Maps conceptually onto the "Measure" function of the NIST AI RMF (<https://www.nist.gov/itl/ai-risk-management-framework>) and onto specific OWASP ML Top 10 categories (<https://owasp.org/www-project-machine-learning-security-top-10/>). |

Grading guidance: the table structure matters more than the exact
rows. A learner who picks CORBA and produces a one-row table has
missed the shape of the exercise.

### 2.3 Counter-explanations the learner considered

The strongest case studies name counter-explanations and dismiss
them with evidence, not with rhetoric. Illustrative:

- **"It's dominant because it's from MITRE."** Backer prestige is
  necessary but not sufficient; MITRE has also authored
  specifications that did not become defaults. The thesis therefore
  rests on the structural factors above, not on the imprimatur.
- **"It's dominant because there's no alternative."** There are
  alternatives: NIST AI RMF uses a different vocabulary, OWASP ML
  Top 10 is scoped to vulnerability classes rather than
  attacker tactics, and several vendors have shipped proprietary
  threat catalogues. The thesis is that ATLAS's *shape* and
  *inheritance from ATT&CK* give it a path the others do not have,
  not that it is uncontested.
- **"The learner just likes it."** Taste is not evidence. If the
  structural factors cannot be stated without the author's
  preference, the case study has not actually been written.

### 2.4 Transferable lesson (~1 paragraph)

The lesson for the learner's own organisation: when a new standard
arrives, the question is not "is the specification good?" — the RFC
is almost always *fine*. The question is **what does this standard
displace, who owns it, who has already built on it, and does it fit
the vocabulary the rest of my compliance surface already speaks?**
An affirmative answer on those four is a signal to start piloting;
anything weaker is a signal to wait.

### 2.5 Length and shape

| Section | Target length | Purpose |
|---|---|---|
| Subject and thesis | 1 paragraph | Force the author to compress the argument |
| Structural factors | 1–2 pages | The analytic load |
| Counter-explanations | ½ page | Prevents the case study from being self-serving |
| Transferable lesson | 1 paragraph | The reason this is a principal-level exercise, not a history essay |

Total: three to six pages. Longer submissions almost always buried
the trade-off.

## 3. Validation steps

A case study is validated by review, not by execution. Four passes:

1. **Thesis test.** Cover the body and read only the thesis. Does
   it make a falsifiable claim? "Kubernetes won because it was
   open source" is not falsifiable (many open-source projects
   lost). "Kubernetes won because the reference implementation
   plus Google-scale backing displaced Mesos's fragmented operator
   story" is falsifiable — and gradable.
2. **Structural-factors test.** For each factor cited, can the
   learner point to a *public* artefact that supports it (a
   repository, a case-study registry, a maintainer list, a cross-
   reference from another standard)? Factors that rely on private
   gossip are not evidence at this altitude.
3. **Counter-explanation test.** Are the counter-explanations the
   ones a skeptical peer would actually raise, or straw men? A
   case study whose counter-explanations are "we could ignore
   standards entirely" has not done the work.
4. **Transfer test.** Can the learner apply the structural factors
   to a *different* standard the organisation is currently
   evaluating, and get a defensible verdict out? If not, the
   factors are too narrow or too specific to the chosen subject;
   generalise.

## 4. Rubric or review checklist

A pass requires all of the following. Missing one is grounds for
revision, not partial credit.

- [ ] Subject and competing standards named, with the decision
      window identified.
- [ ] One-sentence thesis; it is falsifiable.
- [ ] At least four structural factors, each with a public source or
      an explicit `<!-- source-pending: ... -->` marker.
- [ ] At least two counter-explanations, each dismissed with
      evidence rather than rhetoric.
- [ ] A transferable lesson stated in terms the learner's own
      organisation can apply.
- [ ] The case study is within the three-to-six page budget; if the
      author needed more, the argument is probably buried.

A distinction-level submission additionally does one or more of the
following, though none are required to pass:

- [ ] Picks a still-contested subject (NIST AI RMF, OWASP ML Top 10,
      MITRE ATLAS, Model Cards) rather than a settled historical
      case, so the author's judgement is exposed.
- [ ] Includes a dated prediction — "if factor X holds through
      month Y, I will consider the thesis confirmed" — that the
      organisation can audit later.
- [ ] Cross-references adjacent principal-track work in
      [`../../mod-601-org-wide-architecture/SOLUTION.md`](../../mod-601-org-wide-architecture/SOLUTION.md)
      or [`../../mod-603-multi-year-investment/SOLUTION.md`](../../mod-603-multi-year-investment/SOLUTION.md)
      to show the standards bet is tied to an architectural and
      financial position, not freestanding.

## 5. Common mistakes

1. **Hindsight framing.** "CORBA was obviously doomed." It was not
   obvious in 1998; the reasons it lost are not the reasons it
   looked weak at the time. A case study that only works with
   hindsight will not transfer to live standards.
2. **Reading the RFC, not the ecosystem.** The specification does
   not predict adoption. A specification review that never mentions
   the maintainer, the case-study trail, or the cross-referenced
   standards has missed the subject of this module.
3. **Confusing personal exposure with industry adoption.** The
   learner's tech stack feels universal from inside the team.
   Cross-check against third-party survey data (CNCF, JetBrains,
   Stack Overflow, StackShare) rather than intuition. Mark any
   adoption claim without such a source with
   `<!-- source-pending: ... -->`.
4. **Vendor self-report as evidence.** Vendors over-claim. "Used by
   X enterprises" from a vendor page is not evidence; the same
   figure from a CNCF survey or a public case-study registry is.
5. **No counter-explanations.** A case study with no
   counter-explanations reads as advocacy. The counter-explanations
   are what separate analysis from marketing.
6. **Essay drift.** Long paragraphs, chatty prose, no table, no
   thesis. Compress to the shape in §2.5 and the problem usually
   fixes itself.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level framing; the
  "case study" section there is the source of the rubric shape used
  here.
- [`../../../SOLUTION_OVERVIEW.md`](../../../SOLUTION_OVERVIEW.md) —
  principal-track design philosophy, including the "strategy
  survives stakeholder rotation" test.
- [`../../mod-601-org-wide-architecture/SOLUTION.md`](../../mod-601-org-wide-architecture/SOLUTION.md)
  — memo shape reused for strategic artefacts across the track.

### Official standards and projects referenced in the worked answer

- NIST AI Risk Management Framework (AI RMF 1.0) —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  reference vocabulary for AI risk management inside U.S. regulated
  industries.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  A community-maintained enumeration of ML vulnerability classes.
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) —
  <https://atlas.mitre.org/>. The adversarial ML threat matrix and
  case-study registry maintained by MITRE.

### Suggested additional reading for the case study

- CNCF project lifecycle (Sandbox / Incubating / Graduated) —
  <https://www.cncf.io/project-lifecycle-guidelines/> — useful when
  the subject is a CNCF-adjacent standard.
- CNCF Annual Survey results — <https://www.cncf.io/reports/> — the
  canonical cross-reference for adoption claims around
  cloud-native standards.
