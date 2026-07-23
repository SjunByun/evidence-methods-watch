# Core Concepts in Pharmacoepidemiology: Quantitative Bias Analysis

> Reading note — fact layer / interpretation layer
> Date read: 2026-07-18

---

## TL;DR

- A teaching review of quantitative bias analysis (QBA): a family of sensitivity-analysis methods for asking, quantitatively rather than qualitatively, how far a study's result could move under residual bias — unmeasured confounding, misclassification, or selection.
- The organising idea is that these biases all stem from missing information, so QBA fills the gap with *bias parameters* (assumed values — a confounder's prevalence, a classifier's sensitivity and specificity, selection probabilities) and computes how the estimate would shift if the bias were removed.
- Methods range from simple algebraic formulas through probabilistic (Monte Carlo) analysis to bounding methods such as the E-value, which the paper notes is the least informative and the most often misused.
- **Practical implication:** QBA is only as good as its bias parameters, and specifying those before results are seen — and grounding them, where possible, in a small human-validated sample rather than in further assumption — is what separates a robustness check from a robustness performance.

---

## Paper profile

| | |
|---|---|
| **Authors** | Jeremy P. Brown (Harvard / LSHTM) and colleagues; several authors affiliated with GSK, and the lead author's studentship was GSK-funded. The paper declares no conflicts of interest |
| **Source** | Pharmacoepidemiology and Drug Safety, 2024;33(10):e70026. Peer-reviewed; "Core Concepts" educational series. CC BY 4.0 |
| **Type** | Teaching review. No new method; a structured map of existing QBA methods by bias type |
| **Scope** | Three residual biases — unmeasured confounding, misclassification, selection — with binary and time-to-event outcomes in view |

---

## 1. What the paper says

### The motivation

Residual bias in pharmacoepidemiology is usually handled qualitatively — named as a limitation in the discussion section and left there. But whether such a bias is large enough to overturn a result is not obvious from a verbal caveat, and a subjective read is error-prone. QBA is the set of methods for assessing that sensitivity quantitatively and transparently. The framing observation is that investigators routinely quantify uncertainty from random error (confidence intervals) but rarely quantify uncertainty from systematic error, and QBA is meant to close that asymmetry. It now appears in several recent design guidelines.

### The three biases

**Unmeasured confounding.** Even after adjusting for measured confounders, unmeasured or mismeasured ones can remain — the paper's example is a claims study where an SSRI–hip-fracture association was exaggerated without supplemental data on variables such as smoking that claims data measure poorly.

**Misclassification / measurement error.** Categorised as differential (error depends on other analytic variables) or non-differential, and as dependent or independent across variables. Non-differential misclassification of a binary exposure or outcome typically biases toward the null in expectation — with exceptions, one useful one being that risk-ratio estimates are unbiased under non-differential outcome misclassification when specificity is 100%. Differential misclassification can bias in either direction. Misclassification of a confounder generally produces residual confounding.

**Selection bias.** A systematic difference between the analytic sample and the target population; when selection is associated with both exposure and outcome, estimates can be distorted even with no true treatment–outcome association.

### The core logic

All three biases can be seen as arising from missing information — with complete information they would vanish. QBA fills the gap by making explicit quantitative assumptions, the *bias parameters*, and using them to compute how the estimate would differ absent the bias. Alternatively, one can leave parameters unspecified and compute bounds on what the estimate could be under a worst case.

### The methods (bias × technique)

Bias formulas (simple algebra; hard to incorporate measured covariates); likelihood-based approaches (modify the regression likelihood; handle covariates but computationally heavier, need record-level data); matrix methods (multi-category or dependent-error misclassification); multiple imputation for measurement error (when a validation subset exists, treat misclassification as a missing-data problem); inverse-probability-of-selection weights (for selection bias); and bounding methods, including E-values and Cornfield conditions.

### Where bias parameters come from

Ideally, estimated in a subset of the study population through a *validation study* — internal (a sample of the study population) or external (a similar population) — where additional data collection, such as chart review, establishes the truth against which the original classification is checked. Where that is not possible, the literature and external data sources are the fallback. The paper favours sensitivity and specificity over predictive values, because predictive values vary strongly with the underlying prevalence and so travel poorly between populations.

### Incorporating uncertainty, and E-values

Bias parameters are themselves uncertain. Rather than a single value, one can specify a distribution for each, draw repeatedly (e.g., 10,000 times), and rerun the analysis — *probabilistic bias analysis*, or Monte Carlo sensitivity analysis — summarised by a median and 95% simulation interval, with random error incorporated by bootstrapping. Bounding methods (E-value, Cornfield) instead ask what strength of unmeasured confounding would be needed to explain away a result. The paper is explicit that the E-value, while popular, is often misinterpreted and misused, and that bounding methods are less informative than methods that produce a bias-corrected estimate — a bound can rule a bias out, but cannot show that an unruled-out bias actually explains the finding.

### Conclusion

Not applying QBA and interpreting an estimate as causal amounts to assuming the absence of unmeasured confounding, measurement bias, and selection bias — an assumption hard to justify in practice.

---

## 2. What it may mean in practice

*Practitioner reading. These are my own arguments, offered to be argued with.*

### QBA belongs in the protocol, not the discussion section

QBA is not decoration added after a study ends. Because the analyst chooses the bias parameters, a QBA run after the results are known can be adjusted — knowingly or not — until the result looks robust. Specifying the bias parameters in advance, in the protocol, is what prevents this, and it is the same logic as pre-specifying the estimand: it guards against changing the analysis until the desired answer appears and then dressing the change as a sensitivity check. This aligns with the direction of ICH M14 and, I expect, with how regulators will increasingly want residual bias handled — not named as a possibility and passed over, but defined quantitatively in advance. Without pre-specification, QBA risks becoming a robustness *performance* rather than a robustness *check*.

### QBA trades one unverifiable assumption for another — unless it is anchored in data

There is a circularity worth being honest about. The paper argues that interpreting an estimate as causal without QBA assumes the absence of bias. True — but QBA replaces that assumption with assumptions about the bias parameters themselves. If we cannot know the prevalence of an unmeasured confounder, or a classifier's true sensitivity and specificity, then specifying them is still an assumption, and putting distributions over them only pushes the assumption up a level.

The paper points to the one thing that breaks the circle: estimating the bias parameters in a validation study. That is the move from assumption to measurement — and it means QBA's credibility ultimately rests on a small quantity of human-adjudicated truth, chart review on a subset. This is demanding in practice: such data are hard to obtain in a regulatory setting, and even when obtained, their own accuracy can be questioned. But the alternative is worse, and the requirement is worth stating plainly — *the validation standard has to be human, on a small sample.* That is precisely what an earlier note found missing in an LLM-covariate study, where the reference standard was a consensus of other language models and the audit chain never reached a person.

### Where this connects to a still-open problem

The QBA literature mapped here does not yet treat error from NLP or LLM extraction of variables as a bias source in its own right. That is an open gap, and a natural extension of probabilistic bias analysis: give the extraction error a distribution rather than a single value, and simulate how far the estimate moves across plausible error structures. Framed this way, such work is not a new method but an application of an established QBA idea to a bias source the field has not yet formalised — which is also what would make it defensible in a regulatory context rather than an ad hoc simulation.

---

## 3. Limitations and open questions

1. **Bias parameters without validation data are guesses with distributions.** The paper is candid that QBA's validity rests on the bias parameters and the assumptions (e.g., non-differential error) behind them. Where no validation sample exists and parameters come only from the literature, probabilistic QBA quantifies uncertainty precisely around a possibly wrong centre — a familiar hazard from the semi-synthetic critique in an earlier note.

2. **Multiple biases interact, and the order matters.** The paper notes that corrections for several biases should be applied in reverse order of how the biases arose. In routine data all three biases are usually present at once, and how sensitive the final correction is to that ordering is not something a teaching review can settle.

3. **The E-value's popularity outpaces its information content.** The paper says as much. Given how often an E-value is reported as if it settled the confounding question, a note of its own on what an E-value in the 1.5–2.0 range does and does not license would be worthwhile — a thread already flagged in the hazard-ratio note.

4. **Non-differential is an assumption, not a default.** Much of the reassurance from QBA leans on non-differential misclassification biasing toward the null. The paper lists exceptions, and the active-comparator case (where non-differential treatment misclassification need not bias toward the null) is one. Whether error is differential is itself often unverifiable without validation data.

---

## 4. Connections

### Sensitivity analysis as the load-bearing step

This paper is the concrete toolkit behind a thread running through the earlier notes: the credibility of a causal claim comes less from the estimator than from how thoroughly its dependence on unverifiable assumptions is probed. The LLM-covariate note asked for extraction error to be propagated into the estimate; the hazard-ratio note, for sensitivity to unmeasured confounding; the TTE commentary named QBA directly as the tool for data-inherent bias its framework cannot reach. This is the paper those three were pointing at.

### The validation standard has to be human

The circularity argument above closes a loop with the first note. QBA escapes "assumption checking assumption" only through a validation study, and a validation study's truth comes from human adjudication on a subset. The LLM-covariate paper's weakness was precisely that its reference standard was a consensus of language models — an audit chain that never reached a person. Read together, the two notes make one point from opposite sides: a bias analysis, or an extraction pipeline, is only as trustworthy as the human-verified data at the bottom of it.

### Definition, identification, estimation — and a fourth step

Earlier notes used the three-layer lens (define the estimand, identify it under assumptions, estimate it from data). QBA is, in effect, a disciplined fourth step: having estimated, ask how much the identification assumptions could have been wrong and what that would do to the answer. It does not remove the unverifiable assumptions of the identification step; it quantifies the cost of their being wrong.
