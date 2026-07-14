# LLM-Extracted Covariates for Clinical Causal Inference: Rethinking Integration Strategies

> Reading note — fact layer / interpretation layer
> Date read: 2026-07-14

---

## TL;DR

- The paper asks not *whether* an LLM can extract clinically relevant covariates from unstructured notes, but *where* those covariates should enter a causal inference pipeline. It compares seven integration strategies over the same underlying data.
- In this dataset and implementation, adding the LLM-extracted categorical covariates directly to the propensity score model produces the best observed covariate balance and the strongest semi-synthetic performance. Using those covariates as a matching-distance constraint performs no better than, and in some analyses worse than, the tabular-only baseline.
- The semi-synthetic validation requires careful interpretation. Its data-generating process treats the observed LLM outputs themselves as the true confounders, so the experiment establishes which integration strategy works best *conditional on* the extracted categories being the ground truth. It does not validate whether those categories represent the patients' underlying clinical states.
- **Practical implication:** an LLM-derived covariate is best treated as a model-generated measurement with an error process, not as an ordinary observed variable. Human validation, error characterization, and propagation of that uncertainty into the effect estimate belong to the causal analysis — not to an upstream NLP evaluation.

---

## Paper profile

| | |
|---|---|
| **Authors** | Lei Liu (Arcadia University), Jialin Chen (Yale University), Kathy Macropol (Arcadia University; corresponding author) |
| **Source** | arXiv:2604.16763v2, 21 April 2026. Preprint; not peer-reviewed. JMLR workshop-style template |
| **Data** | MIMIC-IV v3.1 and MIMIC-IV-Note. Adults meeting Sepsis-3 criteria, n = 21,859 (2,184 treated, 19,675 control). Overall 28-day mortality 17.3% |
| **Causal setup** | Exposure: vasopressor initiation within four hours of sepsis onset, analyzed as a point exposure. Outcome: 28-day all-cause mortality. Reported estimand: ATE on the risk-difference scale |
| **Core methods** | Logistic propensity scores; 1:1 nearest-neighbor matching with a 0.2-SD caliper; stabilized IPW; AIPW with five-fold cross-fitting; causal forests for heterogeneous treatment effects; E-values |

---

## 1. What the paper says

### The claimed gap

Previous work has shown that clinical text may contain confounders absent from structured EHR fields. This paper treats that premise as established and asks the next question: once text-derived covariates are available, how should they be incorporated into the causal estimation pipeline?

### Design

Three approaches to representing information from clinical notes are compared: TF-IDF (500 features); BioClinicalBERT, with 768-dimensional `[CLS]` embeddings reduced to 50 principal components; and zero-shot LLM extraction using GPT-4o-mini at temperature 0 with enum-constrained JSON output.

The LLM returns seven prespecified categorical variables. Five are designated core covariates — functional status, mental status, code status, infection source, and substance use. Two more, source control and family support, are reserved primarily for sensitivity analysis.

Seven strategies are then compared on the same cohort, differing only in how the text information is represented or placed.

| Method | Covariates | Estimation strategy |
|---|---|---|
| M1 | 26 tabular covariates | Propensity score matching; baseline |
| M2 | Tabular + TF-IDF | Propensity score matching |
| M3 | Tabular + BioClinicalBERT components | Propensity score matching |
| M4 | Tabular + five core LLM covariates | Direct propensity score augmentation |
| M5 | Tabular PS caliper, then minimum LLM Hamming distance | Constrained (dual-criterion) matching |
| M6 | Tabular + five core LLM covariates | Stabilized IPW |
| M7 | Tabular + all seven LLM covariates | Propensity score matching; sensitivity |

M5 is best understood not as exact matching on all LLM categories, but as selecting, within the tabular propensity-score caliper, the control with the smallest Hamming distance across the categorical LLM covariates.

### Reported results

**Covariate balance.** M4 produces the best reported balance: mean SMD 0.014, with all 26 tabular covariates below 0.1. The tabular-only baseline balances the tabular variables but leaves a mean absolute SMD of 0.058 across the LLM-derived covariates, with materially larger imbalance for some individual categories. M5 balances 24 of 26 tabular covariates; M6 balances 18 of 26, and its effective sample size falls from 2,184 treated patients to 1,433.

**Semi-synthetic experiment.** Two hundred replications with a specified true effect of τ = −0.05.

| Method | Bias |
|---|---|
| M1 | 0.0143 |
| M3 | 0.0082 |
| M4 | 0.0003 |
| M5 | 0.0137 |

M4 achieves 97.0% confidence-interval coverage. The authors also report robustness after randomly corrupting up to 20% of the extracted categorical values.

**Real data.** Risk-difference estimates are 0.055 for tabular-only matching (M1), 0.027 for LLM-augmented matching (M4), 0.060 for Hamming-prioritized matching (M5), and 0.019 (95% CI −0.004 to 0.043) for AIPW. Reported E-values range from roughly 1.28 to 2.07.

**Extraction accuracy.** Against the paper's own reference labels, GPT-4o-mini reaches a mean accuracy of 55.6% across the core variables, with macro F1 of 0.448. Variable-level accuracy is 46.2% for mental status, 44.7% for substance use, and 17.6% for source control. A LoRA-fine-tuned Qwen3-14B raises mean core accuracy to 72.7%. The reference labels themselves come from a majority-vote consensus of three frontier LLMs, not from independent human chart adjudication.

**Heterogeneous treatment effects.** Code status, infection source, and functional status rank among the most important proposed effect modifiers. All reported subgroup confidence intervals include zero, and the authors appropriately characterize the findings as exploratory. There is some ambiguity in the specification: the methods describe the five core LLM covariates as candidate modifiers, whereas the results include source control — a sensitivity-only variable — and do not clearly display all five core variables.

### The authors' conclusion

The simplest integration strategy performs best: add the interpretable LLM-extracted variables directly to the propensity score model. M5's weaker performance is attributed to the matching mechanism, since prioritizing similarity across several multilevel categorical variables within an already restricted caliper may force the algorithm to accept less favorable matches on the continuous tabular variables that more strongly predict treatment. The authors' broader position is that the value of LLM extraction lies not in enabling a more sophisticated estimator, but in making previously unavailable clinical covariates available for adjustment at all.

### Limitations acknowledged by the authors

Discharge summaries are written after the clinical encounter and may contain post-treatment information; restricting extraction to admission-related paragraphs yields 0.026, close to the primary estimate of 0.027. Vasopressor initiation is inherently time-varying, whereas the analysis treats it as a point exposure, and the authors note that a marginal structural model or target trial emulation would be more appropriate. The data are single-center.

---

## 2. What it may mean in practice

*An interpretive reading rather than a restatement of the authors' claims. The arguments are intended to be contestable.*

### An observed variable, or a model-generated measurement?

The paper places `X_llm` beside `X_tab` in the adjustment set and largely treats the two as equivalent inputs. That equivalence is not self-evident.

Structured clinical measurements are not free from error either. Laboratory results are affected by analytic variation, timing, units, missingness, and recording error. But their measurement processes are usually defined through identifiable instruments, procedures, and time stamps. An LLM-assigned category such as "fully dependent" is different in kind: it is a model-generated classification of a partly latent clinical construct, based on text that was itself selectively documented. Its error process includes incomplete or ambiguous documentation, temporal ambiguity, variation in note length and detail, model and prompt dependence, category-definition ambiguity, and extraction misclassification — at minimum.

The paper reports only moderate agreement with its own reference labels (mean core accuracy 55.6%), and those reference labels are not based on independent clinical adjudication. The relevant question is therefore not only whether adding `X_llm` improves observed covariate balance, but how well `X_llm` measures the latent clinical variable that should be controlled.

Conditioning on a misclassified confounder will generally leave residual confounding. In multivariable, multilevel, and nonlinear settings, the direction and magnitude of that residual cannot be assumed to follow a simple attenuation rule; the adjusted estimate is not guaranteed to fall neatly between the unadjusted estimate and what would have been obtained with the true covariate. On this reading, the movement from 0.055 to 0.027 should not automatically be described as confounding removed. A more cautious description:

> The estimate changed after conditioning on model-derived proxies for clinically relevant covariates, but the amount of true confounding removed remains unknown.

A human-adjudicated validation sample could have supported a more informative analysis. For multilevel variables that would ideally mean category-specific confusion matrices, sensitivity and specificity where binary contrasts are meaningful, performance stratified by exposure and severity and note length and outcome risk, explicit treatment of unknown or undocumented categories, repeated-extraction stability, and propagation of that uncertainty into the causal estimate. With those in hand, one could apply probabilistic quantitative bias analysis, regression calibration, likelihood-based correction, or measurement-error multiple imputation. A single overall accuracy or F1 figure is not enough to characterize the causal consequences of extraction error.

### The semi-synthetic validation is conditional on the extractor being correct

The semi-synthetic experiment carries much of the paper's evidentiary weight, so its construction deserves attention. Treatment and outcome are generated from four tabular covariates together with indicator variables derived from the observed LLM-extracted categories. The simulation's true confounders are therefore the extractor's outputs.

Under that design, M4 adjusts for the very variables that generate treatment and outcome; M1 omits exactly those variables; and M3 receives a dense representation not explicitly aligned with the categorical variables in the data-generating process. It is unsurprising that M4 performs best.

The experiment is not meaningless. It answers a legitimate conditional question — *if the extracted LLM categories are taken as the true confounders, which integration strategy performs best in this data-generating process?* — and the answer appears to be direct propensity-score augmentation. What it does not answer is how much bias remains when the extracted categories differ from patients' actual clinical states. That question cannot be resolved when the extractor's own output defines the simulation truth.

The 20% corruption analysis does not close the gap. It adds random misclassification around the observed extractor output while that output continues to define the true data-generating variable. It therefore tests robustness to perturbation around an unvalidated reference point, not robustness to empirically observed disagreement with human-adjudicated clinical truth.

Two claims should accordingly be kept apart. The *integration claim* — that direct propensity-score augmentation performs well when the extracted categories are the relevant causal variables — is well supported. The *measurement claim* — that the extracted categories accurately represent the underlying clinical confounders — is not.

### The validation chain ends at other language models

Extraction accuracy is scored against a majority-vote consensus of three frontier LLMs rather than clinician-adjudicated chart review. The fine-tuned model is then trained to reproduce those consensus labels and evaluated against the same labeling framework, so its improved performance shows better agreement with the chosen target rather than greater clinical validity.

This matters because part of the stated motivation for structured LLM extraction is interpretability and auditability. A category such as "limited code" is easier to inspect than a 50-dimensional embedding, but interpretability of the output *format* is not the same as validity of the *label*. An auditable pipeline would ideally trace a full chain — source text, model output, human reference, error characterization, causal uncertainty. Here the human-reference step is missing.

### The real-data estimate is compatible with multiple explanations

The estimate falls from 0.055 to 0.027 after LLM augmentation, which the authors read as movement toward the near-null effect suggested by prior randomized evidence. That reading is plausible but not uniquely supported. The same movement could arise from adjustment for genuinely omitted baseline confounders, from incomplete adjustment using misclassified proxies, from adjustment for variables affected by early treatment or by evolving disease severity, from conditioning on mediators or colliders, or from outcome-informed documentation in the discharge summaries.

The admission-paragraph sensitivity analysis limits which parts of the summary are used, but it does not change *when* the summary was composed. Admission information inside a discharge summary is a retrospective selection and reconstruction of baseline events, and what gets included may be shaped by the later hospital course. The closeness of the primary and admission-only estimates is reassuring about gross section-level contamination; it does not demonstrate the absence of post-baseline leakage.

A defensible interpretation is that adding the LLM-derived variables changed the estimate in a clinically plausible direction, but that the study cannot determine whether the change reflects removal of baseline confounding, adjustment for downstream information, or both.

### The exposure strategy has a time-zero problem

Treatment is defined by whether vasopressors are initiated within four hours after sepsis onset. At the moment of onset, however, a patient's strategy group is not yet known: classification requires information from the subsequent four hours, since a treated patient must initiate during the grace period and an untreated patient must remain untreated throughout it. Eligibility, treatment assignment, start of follow-up, and baseline covariate measurement are therefore not fully synchronized.

Excluding ICU stays shorter than six hours does not necessarily resolve this. Because length of stay is determined after baseline, that exclusion may itself condition on future survival, discharge, transfer, or treatment trajectory.

A clearer target trial would specify time zero, eligibility at time zero, the competing treatment strategies, the four-hour grace period, the handling of death and discharge and treatment change during that period, and the censoring and weighting rules. A clone–censor–weight design is one natural approach; a carefully defined landmark analysis could be another, if its target population and survival condition were made explicit. The authors acknowledge the time-varying nature of the treatment, but this is more than a limitation of estimator choice — it affects the definition of the causal contrast itself.

### The reported estimands may not be aligned

The paper describes its target as the ATE, but the matching estimator is an average over treated individuals:

```
τ̂_PSM = (1 / N₁) · Σ_{i : Tᵢ = 1} ( Yᵢ − Y_{j(i)} )
```

That is conventionally closer to an effect among the treated — or at least within the matched treated population — than to a full-population ATE. Stabilized IPW and AIPW, by contrast, are both presented as targeting the population ATE.

The numerical differences between M4, M6, and AIPW may therefore reflect different target populations as much as different degrees of robustness or adjustment. Before comparing estimators, the study would ideally align target population, estimand, weighting or matching target, positivity population, and effect scale. Without that alignment, "matching outperformed IPW" is difficult to separate from "the analyses estimated different causal quantities."

### M5 may diagnose this matching implementation, not matching constraints in general

The recommendation to prefer direct propensity-score augmentation is supported for this cohort and this implementation. But the mechanism is specific. M5 restricts candidate controls using the tabular propensity-score caliper and then prioritizes minimum Hamming distance across five multilevel LLM covariates. With only 2,184 treated patients and a finite pool of eligible controls, this invites poor trade-offs: a control may be categorically similar but further away on the propensity score; rare category combinations may have few acceptable controls; missing or unknown categories may dominate the distance calculation; and the Hamming metric assigns equal weight to variables of very different clinical importance, treating a one-category difference uniformly across variables.

None of this establishes that matching constraints on text-derived covariates are generally inferior. Results might differ with a larger treated cohort, coarsened exact matching on selected high-priority variables, variable-specific penalties, optimal or cardinality matching, Mahalanobis distance within a propensity-score caliper, entropy balancing, or a soft rather than equal-weight Hamming penalty. The defensible conclusion is narrower:

> In this cohort, giving equal-weight Hamming similarity across several extracted categorical variables priority within the propensity-score caliper did not improve matching performance.

### The embedding comparison is structurally favorable to categorical extraction

The semi-synthetic data-generating process is built from the LLM-derived categorical variables, so M4 is handed the representation in which the true treatment and outcome mechanisms are explicitly encoded. BioClinicalBERT embeddings do not represent information in that prespecified categorical form; they may well contain the relevant signal, but the propensity-score model must recover it through a reduced, approximately linear representation after PCA.

The experiment therefore compares not only two text representations but two degrees of alignment with the data-generating process. This does not invalidate the result — it shows that interpretable categorical extraction is efficient when the downstream causal mechanism is defined in terms of those categories. It does not establish that dense embeddings are generally inferior for confounding adjustment, and the real-data balance results are insufficient to support that broader claim.

### The tabular-only baseline may not be fully isolated from LLM information

The paper describes using LLM covariates as auxiliary variables in multiple imputation, while also comparing baseline and LLM-augmented imputation procedures. It is not entirely clear from the main text which imputed dataset is used for each of M1–M3.

This matters: if LLM variables were included as auxiliary predictors when imputing the tabular variables used by M1, then the "tabular-only" baseline already contains information derived from the LLM. This may be only a reporting ambiguity, but it affects reproducibility and the interpretation of the baseline comparison. Imputation without text-derived variables, imputation using text-derived auxiliary variables, and causal adjustment using text-derived variables should be clearly distinguished.

### What remains informative

Setting aside the more contestable causal interpretations, one empirical result stands: matching on structured EHR variables alone did not balance all characteristics represented by the LLM-derived text variables. The mean absolute SMD across those variables after tabular-only matching was 0.058, with larger imbalance in some individual categories.

This should not be overstated. The LLM categories are not independently validated clinical truths, and a mean SMD of 0.058 sits below the conventional 0.1 threshold. The result does not prove the existence or magnitude of residual confounding. What it does show is that balancing structured variables does not necessarily balance patient characteristics representable from narrative text — and that is enough to justify continued research into text-derived covariates.

The unresolved question is not whether text contains additional information. It is whether that information can be measured, temporally anchored, and incorporated with sufficient validity for causal interpretation.

### Regulatory reading

In an ICH M14, MFDS, PMDA, or comparable setting, the missing deliverables can be named concretely.

**Extraction validation.** A regulatory-grade workflow would likely require a prespecified human-adjudicated validation set with clinically qualified reviewers, reported inter-rater agreement, explicit adjudication procedures, category-level confusion matrices, performance by clinically meaningful strata, defined handling of undocumented and ambiguous cases, model and prompt and version provenance, reproducibility under repeated execution, and an assessment of temporal validity.

**Causal impact of extraction error.** The measured error should then be propagated into the treatment-effect analysis — through deterministic sensitivity analyses, probabilistic quantitative bias analysis, measurement-error multiple imputation, validation-subsample likelihood methods, Bayesian measurement models, or explicit differential-misclassification scenarios.

Balance diagnostics do not replace this step: they evaluate the distribution of the variables that entered the model, not whether those variables measured the intended constructs. E-values address a different problem again, summarizing the association strength an *unmeasured* confounder would need to explain away a result. They do not speak to misclassification of an *included* covariate, post-treatment adjustment, collider conditioning, time-zero misalignment, or outcome-informed documentation.

If a text-derived covariate enters a regulatory analysis, the most defensible framing is as **a derived clinical measurement accompanied by a prespecified validation and error model.** This paper demonstrates a potentially useful integration strategy, but it does not yet supply that evidentiary chain.

---

## 3. Limitations and open questions

**1. Is extraction error differential?** The paper introduces random misclassification but never characterizes empirically whether extraction accuracy varies by treatment, outcome risk, severity, note length, or documentation style. This matters because severely ill patients tend to have longer notes, more detailed functional descriptions, more explicit code-status discussion, and more frequent specialist documentation — and severity predicts both vasopressor initiation and mortality. Extraction error may therefore be differential with respect to the causal structure rather than independent noise, and differential misclassification can move estimates in either direction, amplifying rather than attenuating bias.

**2. Does documentation density track confounding strength?** A variable's extractability and its confounding contribution may both depend on severity. Code status, for instance, may be documented most clearly in the sickest patients, where its relationship with treatment and outcome is also strongest. If so, global metrics such as accuracy or F1 need not align with causal usefulness: improving average F1 does not necessarily reduce bias in the regions of the covariate space that matter most for treatment assignment. A more relevant evaluation would examine causal performance as a function of documentation density, severity, treatment propensity, overlap, category prevalence, and confounding strength.

**3. Were the extracted variables established as baseline confounders?** The five core covariates are motivated by prior literature, but the paper presents neither a causal diagram nor an explicit variable-by-variable temporal argument. Each should be assessed on whether it is measured before treatment assignment, is a common cause of treatment and outcome, is affected by prior treatment, proxies evolving severity, or acts as a mediator, collider, or instrument-like predictor. Source control is particularly problematic, since it may occur *after* vasopressor initiation. Moving it to sensitivity analysis acknowledges the temporal ambiguity without resolving whether adjusting for it would induce over-adjustment or collider bias.

**4. Is the randomized-trial comparison sufficiently aligned?** The paper reports a significant positive risk difference (0.027, p = 0.041) and discusses it as directionally consistent with a near-null randomized finding. The two may differ in treatment strategy, timing, population, outcome window, effect measure, estimand, and co-interventions. The discussion is more cautious than the abstract. A near-null trial result does not by itself establish that movement toward zero in an observational analysis represents successful confounding control.

**5. Was the embedding comparison fair?** The semi-synthetic truth is encoded in the LLM's categorical representation, which naturally favors the method that includes those categories directly. A more balanced simulation would define the latent clinical states independently and then generate clinical text, LLM categories, embeddings, and structured variables as separate noisy measurements of those states — allowing representations to be compared on their ability to recover the same independently defined causal information.

**6. How should multiple extraction errors be modeled jointly?** The extracted variables are correlated, and their errors are unlikely to be independent: functional and mental status may be inferred from the same sentences; code status and family support are often documented together; infection source and source control share terminology; and missing documentation degrades all of them at once. A causal measurement-error analysis should consider joint error structures rather than correcting each variable in isolation.

**7. What is the effect of unknown or undocumented categories?** An "unknown" label can mean the information was not documented, the model failed to find it, the text was ambiguous, the clinical state was genuinely unknown, or the category definition did not fit the patient. These mechanisms have different causal implications. Treating them as a single ordinary category turns documentation behavior itself into an adjustment variable — potentially useful if documentation intensity proxies care intensity, but also a route to selection or collider structures.

**8. Does LLM augmentation improve estimation, or only observed balance?** Improved SMD is not sufficient evidence of lower causal bias. The LLM variables could improve measured balance while remaining poor proxies for the intended confounders, introducing post-treatment information, worsening overlap, increasing variance, adjusting for prognostic non-confounders, or obscuring residual imbalance in latent clinical states. Negative controls, plasmode simulation, or validation against a clinically adjudicated benchmark would strengthen the claim.

---

## 4. Connections

### Text-based confounding adjustment

This paper sits within a broader line of work using clinical narratives to identify or represent confounders unavailable in structured data. That literature generally rests on an assumption it rarely tests: that the text contains sufficient information about the relevant confounding structure, and that the chosen representation recovers it without importing harmful post-treatment information. The present paper advances the *integration* question while leaving that *measurement* assumption largely untested.

### High-dimensional propensity scores

hdPS is the structural analogue in claims data. Both approaches involve automated generation of candidate variables, large numbers of potential proxies, uncertainty about whether the selected features are causes or proxies or instruments or noise, and the risk of adjusting for variables with unclear temporal roles. The hdPS literature addressed these concerns partly through prespecified ranking algorithms, empirical evaluation, negative controls, and empirical calibration against known associations. Similar tools could be adapted to text-derived covariates, and were available here.

### E-values and sensitivity analysis

The paper reports E-values, but they answer a narrower question than the one LLM covariates raise. An E-value does not quantify the consequences of a known but imperfectly measured *adjustment* variable. What E-values in the 1.5–2.0 range do — and do not — support would be worth a note of its own.

### Quantitative bias analysis

This is the most direct methodological connection, and the one the paper omits. Where external or internal validation data supply an error matrix, QBA can evaluate how plausible extraction errors shift the estimated effect. For multilevel LLM covariates this would require probabilistic confusion matrices, correlated error models, differential-misclassification scenarios, and uncertainty distributions rather than fixed sensitivity and specificity values. An average extraction accuracy near 50–60% is not merely an NLP limitation — it is an input to the causal uncertainty analysis.

### Target trial emulation

Vasopressor initiation is a time-varying decision made in response to evolving physiology. A target trial framework would require explicit specification of eligibility, treatment strategies, assignment procedures, time zero, grace period, follow-up, outcome, causal contrast, and analysis plan. A clone–censor–weight approach is a natural candidate when patients remain compatible with multiple strategies during an initial grace period.

### Negative controls and empirical calibration

A panel of outcomes not plausibly affected by vasopressor initiation could help evaluate whether adding LLM-derived covariates reduces or increases residual systematic error. Negative-control exposures could similarly assess whether the extraction pipeline introduces associations through documentation intensity or outcome-informed note construction.
