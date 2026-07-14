LLM-Extracted Covariates for Clinical Causal Inference: Rethinking Integration Strategies

Reading note — fact layer / interpretation layer
Date read: 2026-07-14

⸻

TL;DR

* This paper asks not whether an LLM can extract clinically relevant covariates from unstructured notes, but where those covariates should enter a causal inference pipeline. It compares seven integration strategies using the same underlying data.
* In this dataset and implementation, adding the LLM-extracted categorical covariates directly to the propensity score model produces the best observed covariate balance and the strongest semi-synthetic performance. Using those covariates primarily as a matching-distance constraint performs no better than, and in some analyses worse than, the tabular-only baseline.
* The semi-synthetic validation requires careful interpretation. Its data-generating process treats the observed LLM outputs themselves as the true confounders. The experiment therefore evaluates which integration strategy works best conditional on the extracted categories being the ground truth; it does not validate whether those categories accurately represent the patients’ underlying clinical states.
* The real-data estimate moves from a risk difference of 0.055 under tabular-only matching to 0.027 after LLM covariate augmentation. That shift is compatible with improved confounding adjustment, but it is also compatible with residual measurement error, post-treatment information leakage, or over-adjustment.
* Practical implication: an LLM-derived covariate is best treated as a model-generated measurement with an error process, not simply as an ordinary observed variable. Human validation, error characterization, and propagation of that uncertainty into the causal estimate are therefore part of the causal analysis—not merely an upstream NLP evaluation.
* A further concern is estimand alignment. The matching estimator is averaged over treated patients and is therefore closer to an ATT-type estimand, whereas the IPW and AIPW analyses are presented as population ATE estimators. Their numerical differences may reflect different target populations as well as different estimation methods.

⸻

Paper profile

	
Authors	Lei Liu (Arcadia University), Jialin Chen (Yale University), Kathy Macropol (Arcadia University; corresponding author)
Source	arXiv:2604.16763v2, 21 April 2026. Preprint; not peer-reviewed. Uses a JMLR workshop-style template
Data	MIMIC-IV v3.1 and MIMIC-IV-Note. Adults meeting Sepsis-3 criteria, n = 21,859: 2,184 treated and 19,675 controls. Overall 28-day mortality: 17.3%
Causal setup	Exposure: vasopressor initiation within four hours of sepsis onset, analyzed as a point exposure. Outcome: 28-day all-cause mortality. Reported estimand: ATE on the risk-difference scale
Core methods	Logistic propensity scores; 1:1 nearest-neighbor matching with a 0.2-SD caliper; stabilized IPW; AIPW with five-fold cross-fitting; causal forests for heterogeneous treatment effects; E-values

On arXiv. arXiv is a preprint server rather than a peer-reviewed journal. The paper may be cited as a preprint, but its posting does not indicate peer-review acceptance. It may be useful as methodological background or exploratory evidence, but it would be difficult to rely on it alone as validation of a method intended for regulatory decision-making.

⸻

1. What the paper says

The claimed gap

Previous work has shown that clinical text may contain potential confounders that are absent from structured EHR fields. This paper treats that premise as established and asks the next question:

Once text-derived covariates are available, how should they be incorporated into the causal estimation pipeline?

Text representations

The paper compares three approaches to representing information from clinical notes:

1. TF-IDF: 500 features.
2. BioClinicalBERT: 768-dimensional [CLS] embeddings reduced to 50 principal components.
3. Zero-shot LLM extraction: GPT-4o-mini with temperature 0 and enum-constrained JSON output.

The LLM is instructed to return seven prespecified categorical variables. Five are designated as core covariates:

* functional status;
* mental status;
* code status;
* infection source;
* substance use.

Two additional variables are reserved primarily for sensitivity analyses:

* source control;
* family support.

Integration strategies

Seven strategies are compared using the same cohort but different representations or placements of the text information.

Method	Covariates	Estimation strategy
M1	26 tabular covariates	Propensity score matching; baseline
M2	Tabular + TF-IDF	Propensity score matching
M3	Tabular + BioClinicalBERT components	Propensity score matching
M4	Tabular + five core LLM covariates	Direct propensity score augmentation
M5	Tabular propensity-score caliper, then minimum LLM Hamming distance	Constrained or dual-criterion matching
M6	Tabular + five core LLM covariates	Stabilized IPW
M7	Tabular + all seven LLM covariates	Propensity score matching; sensitivity analysis

M5 is best understood not as exact matching on all LLM categories, but as selecting, within the tabular propensity-score caliper, the control with the smallest Hamming distance across the categorical LLM covariates.

Reported results

Covariate balance

M4 produces the best reported balance:

* mean standardized mean difference: 0.014;
* all 26 tabular covariates below 0.1.

The tabular-only baseline balances the tabular variables but leaves imbalance in the LLM-derived covariates:

* mean absolute SMD: 0.058;
* maximum imbalance appears materially larger for some individual categories.

For the remaining methods:

* M5 balances 24 of 26 tabular covariates below 0.1;
* M6 balances 18 of 26;
* the reported effective sample size for IPW falls from 2,184 treated patients to 1,433.

Semi-synthetic experiment

The authors run 200 replications with a specified true treatment effect of:

[
\tau=-0.05
]

Reported performance includes:

Method	Bias
M1	0.0143
M3	0.0082
M4	0.0003
M5	0.0137

M4 achieves 97.0% confidence-interval coverage. The authors also report robustness after randomly corrupting up to 20% of the extracted categorical values.

Real-data analysis

Reported risk-difference estimates include:

* M1, tabular-only matching: 0.055;
* M4, LLM-augmented matching: 0.027;
* M5, Hamming-prioritized matching: 0.060;
* AIPW: 0.019, 95% CI −0.004 to 0.043.

Reported E-values range from approximately 1.28 to 2.07.

Extraction accuracy

Against the paper’s reference labels, GPT-4o-mini achieves:

* mean accuracy across the core variables: 55.6%;
* macro F1: 0.448.

Selected variable-level accuracies include:

* mental status: 46.2%;
* substance use: 44.7%;
* source control: 17.6%.

A LoRA-fine-tuned Qwen3-14B model increases the reported mean core accuracy to 72.7%.

The reference labels are based on a consensus procedure involving three frontier LLMs rather than independent human chart adjudication.

Heterogeneous treatment effects

Code status, infection source, and functional status rank among the most important proposed effect modifiers. All reported subgroup confidence intervals include zero, and the authors appropriately characterize the findings as exploratory.

There also appears to be some ambiguity in the reported HTE specification: the methods describe the five core LLM covariates as candidate modifiers, whereas the results include source control, a sensitivity-only variable, and do not clearly display all five core variables.

The authors’ conclusion

The authors conclude that the simplest integration strategy performs best: add the interpretable LLM-extracted variables directly to the propensity score model.

They attribute M5’s poorer performance to the matching mechanism. Within an already restricted propensity-score caliper, prioritizing similarity over several multilevel categorical variables may lead the algorithm to accept less favorable matches on the continuous tabular variables that more strongly predict treatment.

Their broader position is that the main value of LLM extraction lies not in enabling a more sophisticated estimator, but in making previously unavailable clinical covariates available for adjustment.

Limitations acknowledged by the authors

The authors note that:

* discharge summaries are written after the clinical encounter and may contain post-treatment information;
* limiting extraction to admission-related paragraphs yields an estimate of 0.026, close to the primary estimate of 0.027;
* vasopressor initiation is inherently time-varying, whereas the analysis treats it as a point exposure;
* a marginal structural model or target trial emulation may therefore be more appropriate;
* the analysis uses single-center data.

⸻

2. What it may mean in practice

The following section is an interpretive reading rather than a restatement of the authors’ claims. The arguments are intended to be contestable.

2.1 An observed variable, or a model-generated measurement?

The paper places X_llm beside X_tab in the adjustment set and largely treats the two as equivalent inputs. That equivalence is not self-evident.

Structured clinical measurements are not free from error. Laboratory results may be affected by analytic variation, timing, units, missingness, and recording errors. Their measurement processes, however, are usually defined through identifiable instruments, procedures, and time stamps.

An LLM-assigned category such as “fully dependent” is different in an important way. It is a model-generated classification of a partly latent clinical construct, based on text that was itself selectively documented. Its error process includes at least:

* incomplete or ambiguous documentation;
* temporal ambiguity;
* variation in note length and detail;
* model and prompt dependence;
* category-definition ambiguity;
* extraction misclassification.

The paper reports only moderate agreement with its own reference labels, with a mean core accuracy of 55.6%. More importantly, those reference labels are not based on independent clinical adjudication.

The relevant causal question is therefore not simply:

Does adding X_llm improve observed covariate balance?

It is also:

How well does X_llm measure the latent clinical variable that should be controlled?

Conditioning on a misclassified confounder will generally leave residual confounding. In multivariable, multilevel, and nonlinear settings, the direction and magnitude of the remaining bias cannot be assumed to follow a simple attenuation rule. The adjusted estimate is not guaranteed to fall neatly between the unadjusted estimate and the estimate that would have been obtained using the true covariate.

On this reading, the movement from 0.055 to 0.027 should not automatically be described as “confounding removed.” A more cautious description would be:

The estimate changed after conditioning on model-derived proxies for clinically relevant covariates, but the amount of true confounding removed remains unknown.

A human-adjudicated validation sample could have supported a more informative analysis. For multilevel variables, this would ideally include:

* category-specific confusion matrices;
* sensitivity and specificity where binary contrasts are meaningful;
* performance stratified by exposure, severity, note length, site, and outcome risk;
* explicit treatment of unknown or undocumented categories;
* repeated-extraction stability;
* uncertainty propagation into the causal estimate.

With those data, one could consider probabilistic quantitative bias analysis, regression calibration, likelihood-based correction, or multiple imputation approaches for measurement error. A single overall accuracy or F1 score is not enough to characterize the causal consequences of the extraction error.

⸻

2.2 The semi-synthetic validation is conditional on the extractor being correct

The semi-synthetic experiment provides much of the paper’s strongest-looking evidence, but its interpretation depends on how the data-generating process is constructed.

Treatment and outcome are generated using four tabular covariates together with indicator variables derived from the observed LLM-extracted categories. The simulation’s “true confounders” are therefore the extractor’s outputs.

Under that design:

* M4 adjusts for the variables that directly generate treatment and outcome;
* M1 omits those variables;
* M3 receives a dense text representation that is not explicitly aligned with the categorical variables used in the data-generating process.

It is therefore unsurprising that M4 performs best.

The experiment is not meaningless. It answers a legitimate conditional question:

If the extracted LLM categories are taken as the true confounders, which integration strategy performs best in this data-generating process?

The answer appears to be direct propensity-score augmentation.

What the experiment does not answer is:

How much bias remains when the extracted categories differ from the patients’ actual clinical states?

That question cannot be resolved when the extractor’s own output defines the simulation truth.

The 20% corruption analysis does not fully solve the problem. It adds random misclassification around the observed extractor output, while the original output continues to define the true data-generating variable. It therefore evaluates robustness to additional perturbation around an unvalidated reference point, not robustness to empirically observed disagreement with a human-adjudicated clinical truth.

The language should accordingly distinguish two claims:

1. Integration claim: direct propensity-score augmentation performs well when the extracted categories are the relevant causal variables.
2. Measurement claim: the extracted categories accurately represent the underlying clinical confounders.

The paper provides substantially stronger evidence for the first claim than for the second.

⸻

2.3 The validation chain ends at other language models

Extraction accuracy is evaluated against a majority-vote consensus from three frontier LLMs rather than against clinician-adjudicated chart review.

The fine-tuned model is then trained to reproduce those consensus labels and evaluated against the same labeling framework. Its improved performance therefore shows better agreement with the chosen target, but not necessarily greater clinical validity.

This distinction matters because the motivation for structured LLM extraction is partly interpretability and auditability. A category such as “limited code” is easier to inspect than a 50-dimensional embedding, but interpretability of the output format is not equivalent to validity of the label.

An auditable extraction pipeline would ideally provide a traceable chain:

[
\text{source text}
\rightarrow
\text{model output}
\rightarrow
\text{human reference}
\rightarrow
\text{error characterization}
\rightarrow
\text{causal uncertainty}
]

In the present study, the human-reference step is missing.

⸻

2.4 The real-data estimate is compatible with multiple explanations

The estimate decreases from 0.055 under tabular-only matching to 0.027 after LLM augmentation. The authors interpret this as movement toward the near-null effect suggested by prior randomized evidence.

That interpretation is plausible, but not uniquely supported.

The same movement could arise from:

* adjustment for genuinely omitted baseline confounders;
* incomplete adjustment using misclassified proxies;
* adjustment for variables affected by early treatment;
* adjustment for variables influenced by evolving disease severity;
* conditioning on mediators or colliders;
* outcome-informed documentation in discharge summaries.

The admission-paragraph sensitivity analysis limits which parts of the discharge summary are used, but it does not change when the summary was composed. Admission information in a discharge summary is a retrospective selection and reconstruction of baseline events. The content chosen for inclusion may be influenced by the later hospital course and outcome.

The similarity between the primary and admission-paragraph-only estimates is reassuring with respect to gross section-level contamination, but it does not demonstrate the absence of post-baseline information leakage.

A defensible interpretation is therefore:

Adding the LLM-derived variables changed the estimate in a clinically plausible direction, but the study cannot determine whether the change reflects removal of baseline confounding, adjustment for downstream information, or both.

⸻

2.5 The exposure strategy has a time-zero problem

The study defines treatment according to whether vasopressors are initiated within four hours after sepsis onset.

At the moment of sepsis onset, however, a patient’s strategy group is not yet known. Classification requires information from the subsequent four-hour period:

* a treated patient must initiate vasopressors during the grace period;
* an untreated patient must remain untreated throughout it.

This creates a time-zero alignment problem. Eligibility, treatment assignment, follow-up, and baseline covariate measurement are not fully synchronized.

Excluding ICU stays shorter than six hours does not necessarily resolve the issue. Because length of stay is determined after baseline, that exclusion may itself condition on future survival, discharge, transfer, or treatment trajectories.

A clearer target trial would need to specify:

* time zero;
* eligibility at time zero;
* the competing treatment strategies;
* a four-hour grace period;
* handling of death, discharge, and treatment changes during the grace period;
* censoring and weighting rules.

A clone–censor–weight design would be one natural approach. Alternatively, a carefully defined landmark analysis could be considered if its target population and survival condition were made explicit.

The authors acknowledge the time-varying nature of treatment, but this is more than a minor limitation of estimator choice. It affects the definition of the causal contrast itself.

⸻

2.6 The reported estimands may not be aligned

The paper describes its target as the ATE, but the matching estimator is written as an average over treated individuals:

[
\frac{1}{N_1}
\sum_{i:T_i=1}
\left(Y_i-Y_{j(i)}\right)
]

This is conventionally closer to an average treatment effect among the treated, or at least an effect in the matched treated population, than to a full-population ATE.

By contrast:

* stabilized IPW is presented as an ATE estimator;
* AIPW is also presented as targeting the population ATE.

The numerical estimates from M4, M6, and AIPW may therefore differ partly because they target different populations, not only because one method is more robust or better adjusted.

Before comparing estimators, the study would ideally align:

* target population;
* estimand;
* weighting or matching target;
* positivity population;
* treatment-effect scale.

Without that alignment, statements such as “matching outperformed IPW” are difficult to separate from “the analyses estimated different causal quantities.”

⸻

2.7 M5 may diagnose this matching implementation, not matching constraints in general

The authors recommend direct propensity-score augmentation over more complex integration strategies. The empirical result supports that recommendation for this cohort and implementation.

The mechanism, however, appears specific.

M5 first restricts candidate controls using the tabular propensity-score caliper and then prioritizes minimum Hamming distance across five multilevel LLM covariates. With only 2,184 treated patients and a finite pool of eligible controls, this can lead to poor trade-offs:

* a control may be categorically similar but less close on the propensity score;
* rare category combinations may have few acceptable controls;
* missing or unknown categories may dominate distance calculations;
* the Hamming metric assigns equal weight to variables with very different clinical importance;
* a one-category difference is treated uniformly across variables and categories.

This does not establish that matching constraints based on text-derived covariates are generally inferior. Results might differ with:

* a larger treated cohort;
* coarsened exact matching on selected high-priority variables;
* variable-specific penalties;
* optimal matching;
* cardinality matching;
* Mahalanobis distance within a propensity-score caliper;
* entropy balancing or calibration weighting;
* soft rather than equal-weight Hamming penalties.

The defensible conclusion is narrower:

In this cohort, giving equal-weight Hamming similarity across several extracted categorical variables priority within the propensity-score caliper did not improve matching performance.

⸻

2.8 The embedding comparison is structurally favorable to categorical extraction

The semi-synthetic data-generating process is built using the LLM-derived categorical variables. M4 is therefore given the representation in which the true treatment and outcome mechanisms are explicitly encoded.

BioClinicalBERT embeddings do not represent information in that prespecified categorical form. They may contain the relevant information, but the propensity-score model must recover it through a reduced, approximately linear representation after PCA.

The experiment therefore compares not only two text representations, but also two degrees of alignment with the data-generating process.

This does not invalidate the result. It shows that interpretable categorical extraction is efficient when the downstream causal mechanism is defined in terms of those categories. It does not establish that dense embeddings are generally inferior for confounding adjustment.

The real-data balance results also appear insufficient to make that broader claim.

⸻

2.9 The tabular-only baseline may not be completely isolated from LLM information

The paper describes using LLM covariates as auxiliary variables in multiple imputation, while also comparing baseline and LLM-augmented imputation procedures.

It is not entirely clear from the main text which imputed dataset is used for each of M1–M3.

This matters because, if LLM variables were included as auxiliary predictors when imputing the tabular variables used by M1, then the “tabular-only” baseline would already contain information derived from the LLM.

This may be only a reporting ambiguity, but it affects reproducibility and the interpretation of the baseline comparison. The analysis should clearly distinguish:

* imputation without any text-derived variables;
* imputation using text-derived auxiliary variables;
* causal adjustment using text-derived variables.

⸻

3. What remains informative

After setting aside the more contestable causal interpretations, one empirical result remains important:

Matching on structured EHR variables alone did not balance all characteristics represented by the LLM-derived text variables.

The mean absolute SMD across the LLM variables after tabular-only matching was 0.058, with larger imbalance for some individual categories.

This should not be overstated. The LLM categories are not independently validated clinical truths, and a mean SMD of 0.058 is below the conventional 0.1 threshold. The result does not prove the existence or magnitude of residual confounding.

It does, however, demonstrate something useful:

Balancing structured variables does not necessarily balance patient characteristics that can be represented from narrative text.

That observation is enough to justify continued research into text-derived covariates. The unresolved question is not whether text contains additional information. It is whether the additional information can be measured, temporally anchored, and incorporated with sufficient validity for causal interpretation.

⸻

4. Regulatory reading

In an ICH M14, MFDS, PMDA, or comparable regulatory setting, the missing deliverables can be stated concretely.

Extraction validation

A regulatory-grade workflow would likely require:

* a prespecified human-adjudicated validation set;
* clinically qualified reviewers;
* inter-rater agreement;
* explicit adjudication procedures;
* category-level confusion matrices;
* performance by clinically meaningful strata;
* handling of undocumented and ambiguous cases;
* model, prompt, and version provenance;
* reproducibility under repeated execution;
* assessment of temporal validity.

Causal impact of extraction error

The extraction error should then be propagated into the treatment-effect analysis through one or more of:

* deterministic sensitivity analyses;
* probabilistic quantitative bias analysis;
* measurement-error multiple imputation;
* validation-subsample likelihood methods;
* Bayesian measurement models;
* analyses under differential misclassification scenarios.

Balance diagnostics do not replace this step. They evaluate the distribution of the variables that entered the model, not whether those variables accurately measured the intended constructs.

E-values also address a different problem. They summarize the strength of association that an unmeasured confounder would need with treatment and outcome to explain an observed association. They do not directly assess:

* misclassification of an included covariate;
* post-treatment adjustment;
* collider conditioning;
* time-zero misalignment;
* outcome-informed documentation.

If a text-derived covariate enters a regulatory analysis, the most defensible framing is:

a derived clinical measurement accompanied by a prespecified validation and error model.

This paper demonstrates a potentially useful integration strategy, but it does not yet provide that full evidentiary chain.

⸻

5. Limitations and open questions

1. Is extraction error differential?

The paper introduces random misclassification but does not empirically characterize whether extraction accuracy differs by treatment, outcome risk, severity, note length, or documentation style.

This is important because severe patients may have:

* longer notes;
* more detailed functional descriptions;
* more explicit code-status discussions;
* more frequent specialist documentation.

Severity also predicts both vasopressor initiation and mortality. Extraction error may therefore be differential with respect to the causal structure, rather than independent random noise.

Differential misclassification can move estimates in either direction and may amplify rather than attenuate bias.

2. Does documentation density track confounding strength?

A variable’s extractability and its confounding contribution may both depend on disease severity.

For example, code status may be documented most clearly in patients who are severely ill, and its relationship with treatment and outcome may also be strongest in those patients.

If so, global extraction metrics such as accuracy or F1 may not align with causal usefulness. Improving average F1 does not necessarily improve bias reduction in the regions of the covariate space that matter most for treatment assignment.

A more relevant evaluation would examine causal performance as a function of:

* documentation density;
* severity;
* treatment propensity;
* overlap;
* category prevalence;
* confounding strength.

3. Were the extracted variables established as baseline confounders?

The five core covariates are motivated through prior literature, but the paper does not present a full causal diagram or an explicit variable-by-variable temporal argument.

Each proposed variable should be evaluated according to whether it is:

* measured before treatment assignment;
* a common cause of treatment and outcome;
* affected by prior treatment;
* a proxy for evolving severity;
* a mediator;
* a collider;
* an instrument-like predictor of treatment.

Source control is particularly problematic because it may occur after vasopressor initiation. Moving it to a sensitivity analysis recognizes temporal ambiguity, but does not resolve whether adjusting for it would induce over-adjustment or collider bias.

4. Is the randomized-trial comparison sufficiently aligned?

The paper reports a positive risk difference of 0.027 with p = 0.041 and discusses it as directionally consistent with a near-null randomized finding.

That comparison should be interpreted cautiously because the analyses may differ in:

* treatment strategy;
* treatment timing;
* patient population;
* outcome window;
* effect measure;
* estimand;
* co-interventions.

The discussion is more cautious than the abstract. A null or near-null trial result does not by itself establish that movement toward zero in an observational analysis represents successful confounding control.

5. Was the embedding comparison fair?

The semi-synthetic truth is encoded using the LLM-derived categorical representation. That setup naturally favors a method that directly includes those categories.

A more balanced simulation would define the latent clinical states independently and then generate:

* clinical text;
* LLM categories;
* embeddings;
* structured variables;

as separate noisy measurements of those states.

Such a design could compare representations according to their ability to recover the same independently defined causal information.

6. How should multiple extraction errors be modeled jointly?

The study evaluates several correlated categorical variables. Their errors are unlikely to be independent.

For example:

* functional status and mental status may be inferred from the same sentences;
* code status and family support may be documented together;
* infection source and source control may share terminology;
* missing documentation may affect all variables simultaneously.

A causal measurement-error analysis should therefore consider joint error structures rather than correcting each variable independently.

7. What is the effect of unknown or undocumented categories?

An “unknown” category can represent several distinct states:

* the information was not documented;
* the model failed to locate the information;
* the text was ambiguous;
* the clinical state was genuinely unknown;
* the category definition did not fit the patient.

These mechanisms have different causal implications. Treating them as one ordinary category may turn documentation behavior itself into an adjustment variable.

That may be useful if documentation behavior is a proxy for care intensity, but it may also introduce selection or collider structures.

8. Does LLM augmentation improve outcome estimation, or only observed balance?

Observed SMD improvement is not sufficient to demonstrate lower causal bias.

The LLM variables could improve measured balance while:

* remaining poor proxies for the intended confounders;
* introducing post-treatment information;
* worsening overlap;
* increasing variance;
* adjusting for prognostic variables that are not confounders;
* obscuring residual imbalance in latent clinical states.

Independent negative controls, plasmode simulations, or validation against a clinically adjudicated causal benchmark would strengthen the claim.

⸻

6. Connections

Text-based confounding adjustment

This paper belongs to a broader line of work using clinical narratives to identify or represent confounders unavailable in structured data.

That literature generally relies on an important assumption:

The text contains sufficient information about the relevant confounding structure, and the chosen representation recovers it without introducing harmful post-treatment information.

The present paper advances the integration question, but largely leaves that measurement assumption untested.

High-dimensional propensity scores

High-dimensional propensity scores provide a useful structural analogue in claims data.

Both hdPS and LLM-derived adjustment involve:

* automated generation of candidate variables;
* large numbers of potential proxies;
* uncertainty about whether selected features are causes, proxies, instruments, or noise;
* risk of adjusting for variables with unclear temporal roles.

The hdPS literature partly addressed these concerns through:

* prespecified ranking algorithms;
* empirical evaluation;
* negative controls;
* empirical calibration;
* comparisons with known associations.

Similar tools could be adapted to text-derived covariates.

E-values and sensitivity analysis

The paper reports E-values, but E-values answer a narrower question than the one raised by LLM covariates.

An E-value does not quantify the consequences of a known but imperfectly measured adjustment variable. A separate note would be useful on what E-values in the approximate 1.5–2.0 range do—and do not—support.

Quantitative bias analysis

Quantitative bias analysis is the most direct methodological connection.

Where external or internal validation data provide an error matrix, QBA can evaluate how plausible extraction errors change the estimated treatment effect.

For multilevel LLM covariates, this may require:

* probabilistic confusion matrices;
* correlated error models;
* differential misclassification scenarios;
* uncertainty distributions rather than fixed sensitivity and specificity values.

An average extraction accuracy near 50–60% is not merely an NLP limitation. It is an input to the causal uncertainty analysis.

Target trial emulation

Vasopressor initiation is a time-varying clinical decision made in response to evolving physiology.

A target trial framework would require explicit specification of:

* eligibility;
* treatment strategies;
* assignment procedures;
* time zero;
* grace period;
* follow-up;
* outcome;
* causal contrast;
* analysis plan.

A clone–censor–weight approach is a natural candidate when patients may remain compatible with multiple treatment strategies during an initial grace period.

Negative controls and empirical calibration

The paper could also be connected to negative-control methods.

A panel of outcomes not plausibly affected by vasopressor initiation could help evaluate whether adding LLM-derived covariates reduces or increases residual systematic error.

Similarly, negative-control exposures could assess whether the text-extraction pipeline introduces associations through documentation intensity or outcome-informed note construction.

⸻

7. Own research thread

This paper is a direct conceptual antecedent of a planned MIMIC-IV plasmode study involving a text-derived smoking-status extractor and transport to a claims-based target population.

The central design principle carried forward is negative but load-bearing:

The true confounder must be defined independently of the extractor.

Otherwise, the quantity of interest—bias propagated from extraction error—disappears from the design.

A more informative plasmode would distinguish at least four layers:

1. Latent clinical truth
    The independently defined smoking status or other target confounder.
2. Documentation process
    Whether, where, and how that truth appears in the clinical text.
3. Extraction process
    The probability that the LLM correctly identifies the state from the available text.
4. Causal analysis
    The treatment-effect bias that remains after conditioning on the extracted proxy rather than the latent truth.

This structure would allow separate estimation of:

* documentation error;
* extraction error;
* transport error;
* residual confounding;
* total bias in the transported treatment effect.

The key question is therefore not simply whether an LLM can recover a covariate with acceptable F1.

It is:

Under realistic documentation and extraction errors, when does a text-derived proxy reduce causal bias, when does it merely repackage residual confounding, and when can it make the estimate worse?
