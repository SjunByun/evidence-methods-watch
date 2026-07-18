# Core Concepts in Pharmacoepidemiology: New-User Designs

> Reading note — fact layer / interpretation layer
> Date read: 2026-07-17
> *This note is deliberately summary-weighted: the paper is a teaching review, and the value is mostly in having the three designs laid side by side. Interpretation is kept short.*

---

## TL;DR

- A teaching review of three new-user designs in pharmacoepidemiology, organised by the clinical question each one answers: should a patient *start* a treatment (new-user vs non-user), *which* of two options should they take (active comparator new-user, ACNU), and should a patient already on treatment *switch* (prevalent new-user, PNU).
- The organising idea is that each design emulates a different target trial. The choice of design is therefore not a matter of methodological ranking but of which causal question is being asked.
- Practical differences concentrate in three places: how time zero is defined, what the comparator group is, and which biases the design does and does not address.
- **Practical implication:** the design one can use in practice is shaped as much by which questions are being asked and what regulators will accept as by the statistical properties described here.

---

## Paper profile

| | |
|---|---|
| **Authors** | Qoua L. Her (UNC Chapel Hill), Julie Rouette (GSK Montreal), Jessica C. Young (Karolinska), Michael Webster-Clark (UNC / McGill), John Tazare (LSHTM, corresponding) |
| **Source** | Pharmacoepidemiology and Drug Safety, 2024;33(12):e70048. Peer-reviewed; part of the journal's "Core Concepts" educational series. CC BY 4.0 |
| **Type** | Teaching review. No new method; three existing designs compared through one worked example |
| **Example** | Hormone replacement therapy and coronary heart disease, using a hypothetical new agent ("Newstogen") that showed cardiovascular benefit in a placebo-controlled Phase III trial |
| **Note** | Funding and conflict-of-interest statements were not part of the text reviewed here (not confirmed). One author is affiliated with GSK |

---

## 1. What the paper says

### The organising idea

Three common clinical questions map onto three designs, and each design emulates a different target trial:

| Question | Design | Comparator | Time zero |
|---|---|---|---|
| Should the patient start? | New-user vs non-user | Non-users ("untreated") | Treated: initiation. Untreated: first eligible time, or matched/randomly sampled to initiation times |
| Which of two options? | Active comparator new-user (ACNU) | Initiators of a clinically equipoise alternative | Initiation, for both arms |
| Should the patient switch? | Prevalent new-user (PNU) | Initiation of, *or continuation on*, the alternative | Initiation for both; for continuation observations, the time of therapy continuation |

The motivating backdrop is the HRT discordance: observational studies suggested cardiovascular benefit while the Women's Health Initiative found harm among initiators. A commonly cited explanation is that the "exposed versus unexposed person-time" structure of the observational studies did not correspond to any well-defined target trial.

### New-user versus non-user

*Question: what happens if patients initiate treatment compared with if they do not?*

A placebo arm cannot be emulated in routine data, so the question shifts to a more pragmatic one: initiation versus no therapy. New use is defined by a washout period of non-use before initiation, with a look-back period at least as long for measuring baseline covariates. Where detection bias is a concern, a lag period may be added — the paper notes that a lag period also modifies the causal question being asked.

Requiring all patients to begin follow-up with the same recent treatment history is what buys the design its main advantages: it avoids depletion of susceptibles (losing high-risk patients early in follow-up), left-truncation (exposure beginning before cohort entry), and adjustment for intermediate variables. If non-users are identified correctly, it also avoids immortal time bias.

The limitations are equally clear. Confounding by indication is hardest here, because the comparison is against people who are not being treated at all. Restricting to new users reduces sample size and precision. And defining the start of follow-up for non-users is genuinely ambiguous: simple options exist (first eligible time; matching or sampling on the initiation times of the treated), but more general solutions are sequential trial designs or clone–censor–weight approaches, which can also handle questions such as "initiate within 30 days of diagnosis" — provided immortal time is avoided and the data can support modelling time-varying reasons for censoring.

### Active comparator new-user

*Question: what happens if patients initiate one treatment versus a therapeutic alternative?*

The single change from the previous design is the comparator: initiators of another treatment for the same or very similar indication, in patients at clinical equipoise. Washout must be satisfied for both treatments.

The stated main advantage is mitigation of confounding by indication, which the paper describes as tending to mitigate both measured and unmeasured confounding when the comparator is well chosen — while still recommending analytic adjustment for remaining differences. A secondary advantage is that time zero is unambiguous for both arms, which removes the follow-up-start problem of the non-user design.

Limitations: a suitable active comparator must exist. Where none does, an "inactive active comparator" (a medication that does not affect the outcome, and whose indication does not either) may attenuate some confounding — frailty, healthcare utilisation — but not confounding by indication. Sample size constraints are worse than in the non-user design, since new use is required in both arms. The design addresses initiation only, not switching or augmentation. And the paper is careful to note that a new treatment may not be fully interchangeable with its comparator: if it is preferentially prescribed to sicker or healthier patients, residual confounding remains. Immortal time can also reappear depending on how prior treatment is captured.

### Prevalent new-user

*Question: what happens to patients who switch from an existing treatment to a new one?*

The motivation is threefold: patients already on treatment often greatly outnumber new users; the effect of switching may differ substantially from the effect of initiating; and excluding non-naive patients limits generalisability.

Cohort construction begins as in ACNU — specify treatment and comparator, identify incident new users of both. It then diverges: each time a comparator user either continues the comparator or initiates the treatment of interest, a new observation is created, time-varying covariates are updated, and inclusion criteria are re-applied. Observations where someone initiates the treatment of interest become "prevalent new users." The final step builds *exposure sets*, pairing each prevalent new user with people of similar exposure history who continued the comparator instead. Exposure sets may be defined on calendar time, number of prescriptions, past adherence, or a combination, and ideally distinguish direct switchers from delayed and more complex ones.

The paper is explicit that the exposure sets are what allow prevalent users to be included without reintroducing depletion of susceptibles, left truncation, and adjustment for intermediate variables.

Its list of caveats is correspondingly the longest. Washout length and comparator choice matter as much as in the other designs. Analytic choices (matching, weighting, outcome modelling) become more complex because exposure sets must be incorporated, and if they are not implemented well, the very biases they exist to prevent return. Surveillance patterns may differ between switchers and continuers, which can be partly addressed by adding a healthcare-contact requirement to the exposure set (for example, a general practice visit within three months). Whether the incident-user and prevalent-user estimates should be combined at all, or whether combining them ignores heterogeneity, is left as a judgement. And decisions about time windows, switcher types, and grace periods each encode different assumptions about how exposure history, switching, and outcome relate.

### Conclusion of the paper

Design choice follows from the research question. The target trial framework is what makes that mapping explicit, and it also forces the assumptions of the emulation to be stated. The review deliberately excludes several practical matters: detailed eligibility criteria, dynamic or time-varying treatment strategies, and discontinuation and adherence (that is, per-protocol rather than intention-to-treat questions).

---

## 2. What it may mean in practice

*A short interpretive section. These readings are contestable.*

### Which design gets used is decided partly outside methodology

The paper presents three designs as parallel options selected by the research question. In practice the range of realistic options is narrower, and for reasons that are not methodological.

**Practitioner observation:** *PNU is only now beginning to appear, largely in the wake of obesity drugs, and is not yet established in applied regulatory work; the new-user designs remain what reviewers are comfortable with. Part of the reason is simply that switching questions are uncommon in this setting — most real-world evidence is commissioned to examine whether a new drug works, not whether patients already on something should move to it.* On that reading, PNU's limited uptake reflects the demand for the question rather than any weakness in the design. It is worth holding alongside the paper's framing: a design's availability and its adoption are governed by different things.

### ACNU relocates confounding rather than removing it

The paper's strongest claim is that a well-chosen active comparator tends to mitigate unmeasured as well as measured confounding. This is plausible, but worth stating carefully: matching on indication removes one layer of confounding — why the patient is being treated — while leaving another, namely why *this* drug rather than the alternative. Clinicians choose between equipoise options for reasons, and where those reasons relate to the outcome they remain confounders. If anything, the more precisely indication is matched, the more the residual reasons for drug choice become clinical subtleties unlikely to appear in structured data. The paper does acknowledge this in passing, in noting that preferential prescribing to sicker or healthier patients leaves residual confounding; the point here is that this caveat may deserve more weight relative to the main claim, since whether equipoise genuinely holds cannot be checked against the data.

### A note on where drug choice actually comes from

**Practitioner observation:** *from the data side — without direct clinical experience, so this is offered tentatively — prescribing often looks less like patient-level optimisation than institutional habit. Different hospitals appear to have different default drugs, treatment tends not to be changed while things are going acceptably, and changes tend to follow problems.*

If that is broadly right, it cuts two ways for ACNU and neither direction is verifiable from the data. Where drug choice is driven by institutional convention rather than patient severity, assignment is closer to quasi-random, which would support the equipoise assumption. But institutions are not independent of their patients — a tertiary centre and a local clinic see different populations — so the same mechanism could shift confounding from the patient level to the institution level, where patient-level claims covariates will not capture it. One practical consequence, which the paper does not discuss, is that facility-level structure may deserve more attention in ACNU analyses than patient-level covariate adjustment alone.

The same observation touches PNU: if treatment is changed mainly when something has gone wrong, switchers are a selected group by construction. Exposure sets match on exposure *history* — timing, number of prescriptions, adherence — not on the *reason* for switching, which routine data rarely records.

---

## 3. Limitations and open questions

1. **Equipoise is assumed rather than assessed.** The paper offers no way to examine whether a chosen active comparator is genuinely equipoise in a given dataset. Some diagnostic — even a descriptive comparison of who receives each drug — would help distinguish a defensible comparator from a nominally similar one.

2. **Institution-level determinants of treatment are not addressed.** The discussion is entirely at the patient level. Where prescribing is substantially shaped by site, that structure sits between the design's assumptions and the data.

3. **Reasons for switching are outside the exposure set.** For PNU, exposure sets align exposure history but not the clinical reason for the switch, which is typically unrecorded in claims. How much this matters likely depends on the therapeutic area.

4. **Deliberate exclusions leave real gaps.** Dynamic and time-varying strategies, adherence, and per-protocol questions are named as out of scope. Many applied questions involve exactly these, so the review is a starting point rather than a full design guide.

---

## 4. Connections

### Target trial emulation as the organising frame

This review is a clear illustration of what the target trial framework does at the design layer: it does not supply new statistics, it makes explicit which trial each design is imitating. Read next to the TTE commentary from the previous note, the two fit together — the commentary argues TTE is a discipline rather than a method, and this paper shows what that discipline looks like when applied to a familiar set of pharmacoepidemiologic designs.

### Clone–censor–weight and the non-user time-zero problem

The review names sequential trial designs and clone–censor–weight as the general solutions to defining follow-up start for non-users, and to questions such as "initiate within 30 days of diagnosis." That connects directly to the causal survival note: cloning creates dependent censoring when observations stop being compatible with a strategy, which is what inverse-probability-of-censoring weighting exists to correct.

### Design-based versus analysis-based bias control

The three designs are all attempts to handle confounding through *design* rather than adjustment. That is a useful counterweight to the emphasis elsewhere in these notes on estimation and sensitivity analysis, and it is also a reminder of the limit: design choices reduce some biases by construction, but the assumptions they rest on — equipoise, correct washout, correctly specified exposure sets — are themselves unverifiable and belong in the same category as the identification assumptions discussed in the earlier notes.
