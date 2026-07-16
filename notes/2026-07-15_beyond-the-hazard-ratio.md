# Beyond the Hazard Ratio: Causal Inference from Time-to-Event Data with Dependent Censoring, Confounding, and Competing Risks

> Reading note — fact layer / interpretation layer
> Date read: 2026-07-15

---

## TL;DR

- A tutorial arguing that if the goal is causal inference, the hazard ratio should not be the primary target. Because the hazard conditions on having survived to each time point, the hazard ratio carries a built-in selection bias, and this is illustrated with a simple worked example.
- The proposed alternative is to target counterfactual risks or survival functions directly, treating the hazard as a building block rather than an effect measure. Confounding is handled by IPTW or the parametric g-formula; dependent censoring by IPCW; competing events by choosing a clearly defined estimand (total effect, net risk, or a separable effect).
- The methods are illustrated by revisiting a GLP-1RA versus DPP4i study on dementia, which is close to routine claims/EHR practice: propensity-score matching, a competing risk of death, and a diagnostic for residual confounding based on how early the incidence curves separate.
- **Practical implication:** the tutorial is sound, and the interesting question is not whether it is correct but how it sits against regulatory reality, where the hazard ratio remains the default. That default may reflect the hazard ratio's familiarity and ease of communication rather than any smaller assumption burden — a causal reading of the hazard ratio needs the same identification assumptions — so the transition is better framed as a question of interpretability and convention than of which measure asks less of the data.

---

## Paper profile

| | |
|---|---|
| **Authors** | Takuya Kawahara (Univ. of Tokyo Hospital), Sho Komukai (Tokyo Medical Univ.), Kosuke Inoue (Kyoto Univ.), Tomohiro Shinozaki (Univ. of Tokyo) |
| **Source** | Journal of Epidemiology, JE20250662, accepted April 2026, released online May 2026. Peer-reviewed; part of the JEA Methodological Tutorial Series. CC BY 4.0 |
| **Type** | Invited tutorial / review. Not a new method, but a structured overview of causal survival analysis |
| **Illustration** | Re-analysis of a GLP-1RA vs DPP4i study on incident dementia in older adults with type 2 diabetes (1:2 PS matching, 50+ covariates) |
| **Materials** | Simulation R code publicly available (author's GitHub) |

---

## 1. What the paper says

### The claimed gap

Observational survival analysis has defaulted to the "KM–logrank–Cox" triad, borrowed from the randomized-trial setting. The authors argue that transplanting these tools into observational data does not automatically yield good causal inference, because exposure assignment and censoring are no longer under experimental control. Their organizing move is to separate three things that are usually bundled together: the *effect measure* one reports, the *counterfactual quantity* one actually wants, and the *estimator* used to recover it.

### Why the hazard ratio is problematic for causal inference (§2.4)

The central argument is compact and rests on one worked example (Table 1). Consider an unmeasured variable U that affects both an early event Y₁ and a later event Y₂, while a randomized treatment A affects only Y₁. At the first interval the stratum-specific hazard ratios and the crude hazard ratio all equal 0.5, in agreement. At the second interval, even though A has no direct effect on Y₂, the crude hazard ratio is 1.43 rather than 1.

The reason is that the hazard is a conditional measure, defined only among those still event-free. Because treatment reduced early events, the treated group at the second interval contains a higher proportion of high-risk (U = 1) survivors than the control group. The two groups are no longer the same population, so the hazard ratio at the later interval no longer contrasts like with like. The authors describe this as a built-in selection bias, understood as a form of collider-stratification bias induced by conditioning on survival. The hazard ratio therefore has a clean causal interpretation only in special cases: under the null of no effect, or under proportional hazards, and even then only as a ratio of log-survival rather than as a risk contrast.

### The proposed alternative (§2–3)

Rather than the hazard ratio, target counterfactual survival functions or counterfactual risks, which can be defined without reference to a statistical model and are more directly interpretable. The hazard is retained, but as a building block for reconstructing those risks rather than as the effect measure itself. Two estimators are developed in a discrete-time framework:

Confounding is addressed either by inverse probability of treatment weighting applied to the Kaplan–Meier estimator, or by a parametric g-formula built on a pooled logistic hazard model. Dependent censoring — censoring that depends on covariates — is addressed by inverse probability of censoring weighting, whose weights are inherently time-varying. When both are present, the treatment and censoring weights are multiplied, or the g-formula is used. The two approaches trade off in a familiar way: weighting requires modeling only the treatment and censoring mechanisms but can become unstable when weights are extreme, while the g-formula requires correctly specifying the hazard model but can be more efficient when that model holds.

### Competing events (§4)

A competing event is one that makes the event of interest impossible (for example, death before disease onset). The authors argue that neither cause-specific hazard models nor the Fine–Gray subdistribution model resolves the causal difficulty, because any hazard ratio — cause-specific or subdistribution — remains subject to the same built-in selection bias. The emphasis therefore shifts from method to estimand. They review three counterfactual targets: the *total effect* (risk without eliminating competing events, capturing effects through and around the competing event); the *net risk* (risk in a hypothetical world where competing events are removed, a controlled-direct-effect type quantity familiar from cancer epidemiology, though the eliminating intervention may not be feasible); and *separable effects*, which decompose the treatment into components acting on different pathways and so isolate a direct effect without having to eliminate the competing event.

### Illustration (§5)

The tutorial revisits a comparative-effectiveness study of GLP-1RAs versus DPP4is on incident dementia. Two points are drawn out. First, a residual-confounding diagnostic: if incidence curves separate implausibly early — within months, before any biological effect could plausibly appear — that early separation may signal unmeasured confounding rather than a real effect. Second, competing risk: with death occurring in 2.0% versus 3.2% of the two groups against a dementia incidence of about 4–4.5%, death is not negligible. The Aalen–Johansen total effect (30-month risk difference −0.93%) and the controlled direct effect (−1.03%) were similar here, but a simulation shows that total, controlled-direct, and separable-direct effects can all take different values and can be affected differently by unmeasured common causes. The practical lesson is that the estimand must be chosen deliberately, especially where competing events are common.

### The authors' conclusion

The message is to complement, not discard, the conventional triad: when the goal is causal, move beyond the hazard ratio toward counterfactual risks. The authors are explicit that these methods rest on assumptions — correct model specification and no unmeasured confounding for both treatment and censoring — that warrant careful consideration in practice.

---

## 2. What it may mean in practice

*An interpretive reading rather than a restatement of the authors' claims. The arguments are contestable and are meant to be.*

### The regulatory default is about interpretability, not a lighter assumption burden

In regulatory-facing time-to-event work, the hazard ratio is still the usual primary measure, and it is tempting to read that either as pure habit or as a choice that somehow asks less of the data. Neither framing is quite right.

**Practitioner observation:** *a causal reading of the hazard ratio requires the same identification assumptions as a counterfactual-risk analysis — conditional exchangeability, positivity, correct specification — and, on top of those, adds the proportional-hazards and built-in-selection issues that the counterfactual-risk framing avoids.* So the hazard ratio is not the lighter-assumption option; if anything it carries more. What it does have is familiarity and a mode of communication that clinicians, statisticians, and reviewers already share. A reviewer favoring it is choosing an interpretable, conventional measure whose limitations are widely understood, rather than choosing the measure that asks less of the data.

Read this way, the default is defensible without pretending the hazard ratio is assumption-light. The transition away from it will be paced less by the availability of alternative methods, which already exist, than by how convincingly the shared assumptions can be defended and communicated in a given dataset.

### The paper offers something usable regardless of the estimand debate

Whatever one concludes about hazard ratio versus counterfactual risk, the residual-confounding diagnostic in Figure 3 is separable from that debate and immediately practical. Reading the *timing* of curve separation — treating implausibly early divergence as a possible signal of unmeasured confounding — is a check one can apply to existing analyses without committing to any particular estimator. It speaks directly to the common worry that these methods rest on too many assumptions: it does not remove the assumptions, but it gives a way to look for evidence that one of them has failed.

### Where "we only report association" holds, and where it stops holding

A common and honest practice is to use Fine–Gray or a Cox model and describe the result as association rather than causation. That framing is a reasonable defense, but Table 1 suggests a limit to it. The built-in selection bias does not require any causal claim to bite: in the worked example the later-interval hazard ratio is 1.43 when the true relationship is null. So the issue is not only that the hazard ratio may be a poor causal measure — even read as association, it can drift away from the underlying relationship as differential depletion of the risk sets accumulates. The size of that drift is not governed by follow-up length or event count alone; it also depends on how strongly an unmeasured common cause operates and on how the treatment effect interacts with it. Short follow-up and few events tend to limit the distortion, but do not guarantee its absence, and the safest reading is to treat the "association only" defense as weakening whenever the risk sets in the compared groups can plausibly become dissimilar over time — not to assume a fixed threshold below which it holds.

### Fine–Gray: what the critique targets

Relatedly, the force of the competing-risk critique depends on what is being claimed for the subdistribution hazard ratio. If it is read as a causal effect, the paper's objection applies in full. It is worth being careful, though, not to treat the subdistribution hazard ratio as if it were a plain description of the cumulative incidence: it is a ratio of subdistribution hazards, a modeled quantity whose relationship to the CIF runs through the whole censoring and risk-set construction of the Fine–Gray model, and it inherits the same conditioning-on-survival structure as any hazard ratio. So "we are only summarizing incidence, not making a causal claim" is a weaker shield than it first appears — the descriptive reading is more defensible than the causal one, but it does not place the measure entirely outside the concern the tutorial raises. Where the actual quantity of interest is the incidence itself, reporting the cumulative incidence function directly is cleaner than leaning on the subdistribution hazard ratio as a stand-in for it.

### What survives

Set aside the question of how quickly practice should change, and one point stands on its own: the estimand deserves to be specified before the estimator is chosen. Whether or not one moves away from the hazard ratio, deciding in advance whether the quantity of interest is a total effect, a net risk, or a separable effect — and stating the assumptions under which it is identified — is a discipline that does not depend on any particular method surviving. That part of the tutorial is not really contestable, and it is the part most likely to remain useful as specific estimators come and go.

### Regulatory read

For an ICH M14 / MFDS / PMDA context, the tutorial does not by itself change what is required, but it clarifies what a stronger submission would show. If a time-to-event analysis reports a hazard ratio, it is worth stating whether the interpretation is causal or associational, and acknowledging the built-in selection bias rather than leaving it implicit — particularly wherever the compared risk sets can plausibly become dissimilar over follow-up. Where competing events are material, naming the estimand (total, net, or separable) and the identifying assumptions is more informative than defaulting to a single hazard model. None of this requires abandoning familiar measures; it asks that the causal question and its assumptions be made explicit alongside them.

---

## 3. Limitations and open questions

1. **Is there a settled method for causal inference, or only a settled logic?** The tutorial is clearest at the level of definition (what counterfactual quantity is wanted) and identification (under what assumptions it becomes an observed quantity). At the level of estimation — IPTW, g-formula, and their alternatives — it is more a menu than a verdict. This seems to reflect the field rather than the paper: the definition and identification layers appear stable, while the estimation layer is still consolidating. It is an open question, for a practitioner, how much of current method choice is principled and how much is provisional.

2. **The g-formula fills counterfactuals by model, not by matched people.** Where the covariate region is well populated in both treatment arms, that filling is close to interpolation and rests on data. Where it is not — where positivity is weak — the same procedure extrapolates from functional-form assumptions, and the output is then a product of the model rather than of the data. The g-formula does not, on its own, mark the boundary between the two. Weighting is more transparent here, since a thin overlap shows up as unstable weights. This is worth checking explicitly rather than trusting a smooth fitted curve.

3. **The identification assumptions are, by construction, uncheckable.** Correct model specification can be partly examined; conditional exchangeability and positivity for both treatment and censoring cannot be verified from the data. A perfectly fitted model can still be quietly wrong under unmeasured confounding. This is not a criticism of the tutorial, which says as much, but it bounds how much reassurance any single analysis can offer.

4. **Feasibility of the eliminating intervention.** The net risk is defined under a hypothetical world in which competing events are removed. As the authors note, whether such an intervention is even conceivable is unclear in many settings, which is part of the appeal of separable effects. For a given applied question it is worth asking whether the more interpretable estimand is also the more realistic one.

---

## 4. Connections

### Definition, identification, estimation

A useful lens for the whole area, and one this tutorial supports, is to keep three layers apart. *Definition* writes down the counterfactual quantity of interest and commits to nothing empirical. *Identification* uses assumptions — exchangeability, consistency, positivity — to rewrite that quantity as something observable; this step is where the causal content lives, and its assumptions are not testable. *Estimation* then recovers the observable quantity from data by standard statistical means, and this step is checkable. Much of the confusion around "estimating something we cannot observe" dissolves once these are separated: definition is free, identification is assumption, estimation is statistics.

### Sensitivity analysis as the real source of confidence

If identification rests on assumptions that cannot be verified, then the credibility of a causal claim comes not from the method but from how thoroughly its dependence on those assumptions is probed. This connects the tutorial to the broader role of sensitivity analysis: the point is less to select a superior estimator than to quantify how far a conclusion could move if an assumption failed. It also links this note to the earlier one on LLM-extracted covariates, where the same principle appeared in a different guise — there, propagating extraction error into the estimate; here, examining sensitivity to unmeasured confounding and to model specification. In both cases the worth of a causal claim tracks how well its vulnerability to its own assumptions has been characterized.

### Target trial emulation and clone–censor–weight

Target trial emulation belongs to the definition layer: it forces the counterfactual question to be written as an explicit protocol (eligibility, time zero, strategies, outcome) before any estimation, which is where many observational biases are actually introduced. Clone–censor–weight is a technique used within that framework when a strategy cannot be classified at time zero — the treated-versus-untreated label depends on later behavior. Cloning duplicates each person into both strategies, censoring removes a clone when its strategy is violated, and weighting corrects the selection this censoring creates. That correction is exactly the inverse-probability-of-censoring weighting this tutorial develops: the censoring induced by clone–censor–weight is dependent censoring, so the two ideas connect directly. Matching, weighting, and the g-formula are then three ways of filling the same counterfactual once the time-zero question has been posed cleanly; clone–censor–weight sits upstream of that choice rather than competing with it.

### Cause-specific versus subdistribution hazards

The competing-risk discussion sits alongside a longer methodological conversation about when to use cause-specific hazards, when to use the Fine–Gray subdistribution model, and what each answers. The tutorial's contribution is to reframe that choice: rather than asking which hazard model is right, it asks which counterfactual risk is the target, and treats the hazard models as tools that may or may not serve it.
