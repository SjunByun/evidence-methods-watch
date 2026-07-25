# Core Concepts: Self-Controlled Designs in Pharmacoepidemiology

> Reading note — fact layer / interpretation layer
> Date read: 2026-07-23

---

## TL;DR

- A teaching review of self-controlled designs, whose defining move is to compare *time periods within the same person* rather than different people — so every confounder that is stable over the observation window (genetics, and much else) is controlled by construction, whether or not it was measured.
- Two families: outcome-anchored (case-crossover and its variants) and exposure-anchored (self-controlled case series and its variants). Each rests on strong assumptions, several of them unverifiable — transient exposure (or transient effect), precisely timed acute outcomes, and, for the SCCS, event-independent exposure and observation.
- The review is candid that sensitivity-analysis tools — QBA, negative controls — have rarely been adapted to self-controlled settings, and that this is an open methodological gap rather than a solved problem.
- **Practical implication:** the design removes time-*fixed* confounding for free, but time-*varying* confounding remains — and the tools to quantify how much of it remains have not yet been built for this structure. The design's honesty about its own residual bias is, for now, methodologically unfinished.

---

## Paper profile

| | |
|---|---|
| **Authors** | Sophie H. Bots (Utrecht), Jeremy Brown (Harvard — also lead author of the QBA note read the day before), Angel Y. S. Wong, Ian Douglas, Anna Schultze (LSHTM), Ivonne Martin, Olaf Klungel (Utrecht) |
| **Source** | Pharmacoepidemiology and Drug Safety, 2025;34(1):e70071. Peer-reviewed; "Core Concepts" series. CC BY 4.0. No specific funding; no conflicts declared |
| **Type** | Teaching review with an annotated reference list. No new method; a map of designs, terminology, assumptions, and recent extensions |
| **Worked examples** | Case-crossover (clarithromycin and MI); case-time-control (fluoroquinolones and aortic aneurysm/dissection); SCCS (COVID-19 vaccine and GBS); SCRI (COVID-19 vaccine and myocarditis) |

---

## 1. What the paper says

### The core idea

Most pharmacoepidemiology compares exposed and unexposed *people* (cohort, case-control). Self-controlled designs instead compare *time periods within the same person*. Any confounder that does not vary over the observation period — genetics being the canonical case — is therefore implicitly controlled, whether or not it was measured, and no separate control group is needed. Analysis conditions on the individual (conditional Poisson or logistic regression), which is the mechanism that delivers the control of time-fixed confounders.

### Shared architecture (Table 1)

All self-controlled designs are built around one or more *anchors* — a reference point, either an exposure (exposure-anchored) or an outcome (outcome-anchored). Time is divided into *focal windows* (hypothesised elevated risk), *referent windows* (usual incidence), and *transition windows* (buffers excluded from both — wash-out, induction, pre-exposure, lag).

### Shared assumptions

Exposure should be transient — though a permanent exposure with a *transient effect* still qualifies (a vaccine causes injection-site pain only briefly). The outcome should be acute and precisely timed. And self-controlled designs are case-based, so they do not directly estimate absolute risks, only relative measures.

### Outcome-anchored: case-crossover

The case-crossover compares exposure frequency in a focal window just before the outcome against earlier referent windows. Its core assumption is no strong population-level time trend in exposure; a rising trend biases estimates upward, which a bidirectional design can address at the cost of assuming the outcome does not affect future exposure. The case-time-control variant adds an outcome-free control group to correct for exposure time trends, but assumes the trend is the same in cases and controls — which fails if cases are systematically sicker.

### Exposure-anchored: self-controlled case series

The SCCS anchors on exposure and typically treats all non-focal observation time as referent, making it bidirectional; a conditional Poisson model gives a rate ratio. It carries three key assumptions: the outcome must be independently recurrent or rare (<10%); exposure must be event-independent (the outcome must not change the probability of later exposure — important in drug safety, where an adverse event often delays or contraindicates re-treatment); and the observation period must be event-independent (violated when the outcome is death). The self-controlled risk interval variant restricts the referent to specific windows, is simpler to implement, and has similar bias sensitivity.

### Recent extensions and design choice

Extensions based on estimating equations handle violations of event-independent exposure (implemented in the R package SCCS, requiring unexposed cases); truncated SCCS and event-dependent-observation methods address other violations. The review notes self-controlled designs have historically been *under-used* — one review found the SCCS was a missed opportunity in about 15% of studies — and that recent work has placed the case-crossover in a formal causal framework, showing its odds ratio can approximate a hypothetical trial's hazard ratio when the listed assumptions hold.

### Sensitivity analysis (§6) — and the gap

Standard sensitivity analyses vary window lengths, plot exposure trends, and check event-dependence graphically. But the review is explicit that QBA and negative controls have *rarely* been applied to self-controlled settings, because the existing tools were built for between-person designs: summary-level QBA for misclassification is based on 2×2 contingency tables, which are less intuitive to construct here, and negative controls must be chosen to be subject to the same *time-varying* confounding, which is harder. The authors have begun adapting QBA for the SCRI but state that more work is needed. E-values can be computed for case-crossover and SCCS, but they quantify the strength of time-varying unmeasured confounding specifically.

### Conclusion

Self-controlled designs are a useful complement to between-person designs when strong, time-stable, unmeasured confounding is the concern. They rest on strong and partly unverifiable assumptions, and formalising those assumptions — including through target-trial and estimand frameworks — remains active work.

---

## 2. What it may mean in practice

*Practitioner reading. These are my own arguments, offered to be argued with.*

### Why self-controlled designs skip QBA — and what that says

There are two common misconceptions about why self-controlled studies rarely use QBA. The first is that mentioning QBA would make the design's headline strength look weaker, so residual bias is left unexamined. The second is that, because the design already handles unmeasured and time-fixed confounding, QBA feels unnecessary. Both are answered at once: what the design controls is *time-fixed* confounding only, and time-*varying* confounding remains — so there is no good reason not to interrogate it.

The real reason is simpler. Existing QBA is built on 2×2 contingency tables that cross one person against another, whereas a self-controlled design splits a single person into focal and referent windows and compares *within* time — so it does not fit that structure directly. This is not a flaw in the design but an open gap: the tools to quantify the residual time-varying confounding have not yet been developed to fit this comparison. Read against the thread running through these notes — that the worth of a causal claim tracks how well its vulnerability to its own assumptions is quantified — the self-controlled design is a case where that quantification is, for now, methodologically unfinished. It removes one large class of confounding by construction, and leaves another class without a mature way to measure what remains.

### Event-dependence is a matter of degree, not a yes/no gate

It is tempting to say that where the SCCS assumptions are violated, one simply does not use it. That is right as a principle but too quick in practice. Event-dependent exposure — an adverse event making re-treatment less likely — is exactly the situation seen constantly in claims data, and it is not all-or-nothing: an anaphylactic reaction strongly suppresses re-exposure, a mild rash weakly, and many events barely at all. The practical judgement is therefore not "is the assumption violated?" but "is it violated strongly enough to break the estimate, or mildly enough that an extension can correct it?" — which is precisely what the estimating-equation extensions exist to handle. Knowing where that boundary sits, for a given drug and outcome, is the real content of choosing the design.

### Regulatory justification does not come from a design being assumption-free

Self-controlled designs carry an attractive pitch — no unmeasured time-fixed confounding — but the price is a set of unverifiable assumptions. The right way to defend the choice to a reviewer is not to claim an assumption-free design exists; none does. A between-person design leans on no-unmeasured-confounding; a self-controlled design leans on event-independence and no time-varying confounding. Neither is free. The defensible position is to choose the design that fits the question, state the assumptions it rests on, argue their plausibility for this data and this outcome, and show where the estimate would move if they failed. The justification comes from quantifying the assumptions' vulnerability — which loops back to the previous point, since for self-controlled designs that quantification tool is still being built.

---

## 3. Limitations and open questions

1. **The residual-bias tooling is genuinely missing, not just underused.** The review is honest that QBA and negative controls are hard to port to this setting. Until adapted tools mature, a self-controlled analysis can state its time-varying-confounding assumption but cannot easily quantify sensitivity to it — a real asymmetry with between-person designs, where such tools exist.

2. **Event-dependence violations are common in drug safety specifically.** The event-independent-exposure assumption is most fragile in exactly the setting pharmacoepidemiology cares about — safety outcomes that alter subsequent prescribing. How much the estimating-equation extensions fully repair this, versus attenuate it, is not something a teaching review settles.

3. **Absolute risks are not directly available.** Being case-based, these designs give relative measures; deriving absolute effects depends on external denominator information and is discouraged when that information is uncertain. For decisions framed on absolute risk, this is a real limitation.

4. **Design choice is question-dependent, and the question is sometimes wrong.** The designs suit transient exposures and acute, precisely-timed outcomes. For chronic exposures or diffuse-onset outcomes, forcing a self-controlled design answers a different question than the one asked — the failure is upstream, in the mapping of question to design.

---

## 4. Connections

### The mirror image of the QBA note

Read immediately after the QBA note (same lead author), this paper is its structural mirror. QBA says: accept that unmeasured confounding exists and quantify its impact. Self-controlled designs say: remove time-fixed confounding by construction so it need not be quantified. The two meet exactly where this note's second-layer argument sits — the design removes one class of confounding but leaves time-varying confounding, and the QBA machinery to quantify that residual has not yet been adapted to the within-person structure. The two notes together describe a boundary: design-based control handles what it can eliminate; analysis-based quantification is needed for what it cannot — and for self-controlled designs the second half is still under construction.

### Definition, identification, estimation

Self-controlled designs are an identification-layer move: they change the comparison (within-person time contrast) so that a whole class of confounders drops out of the identifying assumptions. What they cannot do is make the *remaining* assumptions — event-independence, no time-varying confounding — verifiable. They trade one set of unverifiable assumptions for a smaller, different set. That is progress, not escape.

### An open thread — the mathematics of QBA itself

A question this note raises but does not resolve: *why* is there no QBA formulation for the self-controlled structure? Answering that properly means understanding how the standard misclassification correction is built from the 2×2 table — how sensitivity and specificity enter the bias formula — and seeing precisely where that construction fails to translate to a within-person time contrast. That is a separate, deeper reading (the QBA methods literature, not a tutorial), and worth doing on its own: the same correction mathematics underlies probabilistic bias analysis generally, so understanding it is prerequisite to using it well rather than by analogy.
