# evidence-methods-watch

Reading notes on the methods that turn data into credible evidence.

The scope is deliberately wide: **epidemiologic study design, causal inference, statistical methodology, real-world evidence, and the AI/NLP techniques now entering all of them.** These fields are converging faster than any one of them is being read carefully, and the interesting questions increasingly live at the seams — where a method developed in one tradition is asked to carry weight in another.

Each note is written in two layers:

1. **What the paper says** — faithful to the source, following its own structure.
2. **What it means in practice** — my reading, stated as claims that can be argued with.

The second layer is the point. If the summary is longer than the interpretation, the note has failed.

Notes are written for my own use and made public because the reasoning is more useful visible than filed away. Corrections and disagreement are welcome.

---

## Notes

| Date | Paper | Topic | One-line take |
|---|---|---|---|
| 2026-07-14 | [LLM-Extracted Covariates for Clinical Causal Inference: Rethinking Integration Strategies](notes/2026-07-14_llm-extracted-covariates.md) | `AI/NLP` `causal-inference` `RWE` | An LLM-derived covariate is a model-generated measurement with an error process, not an ordinary observed variable — and the paper's semi-synthetic validation is conditional on that measurement being correct. |
| 2026-07-15 | [Beyond the Hazard Ratio: Causal Inference from Time-to-Event Data](notes/2026-07-15_beyond-the-hazard-ratio.md) | `epidemiology` `causal-inference` `RWE` | If the goal is causal, the hazard ratio carries a built-in selection bias; target counterfactual risks instead. The regulatory default for hazard ratios reflects interpretability and convention, not a lighter assumption burden. |
| 2026-07-16 | [Target Trial Emulation — A Unifying Approach (Invited Commentary)](notes/2026-07-16_tte-unifying-approach-commentary.md) | `epidemiology` `causal-inference` `RWE` `regulatory` | TTE is a discipline (define the question, align time zero), not a new method — so the framework endures. Its suggestion as a gold standard for externally controlled analyses meets data, identification, and institutional obstacles worth keeping in view. |
| 2026-07-17 | [Core Concepts in Pharmacoepidemiology: New-User Designs](notes/2026-07-17_new-user-designs.md) | `epidemiology` `pharmacoepi` `RWE` | Three designs for three questions — start, choose, or switch — each emulating a different target trial. Which one gets used in practice depends as much on question demand and regulatory comfort as on statistical merit. |
| 2026-07-23 | [Core Concepts in Pharmacoepidemiology: Quantitative Bias Analysis](notes/2026-07-23_quantitative-bias-analysis.md) | `epidemiology` `pharmacoepi` `RWE` `regulatory` | QBA quantifies how far a result could move under residual bias. It belongs in the protocol, not the discussion — and it only escapes assumption-checking-assumption through a small, human-validated sample. |
| 2026-07-25 | [Core Concepts: Self-Controlled Designs in Pharmacoepidemiology](notes/2026-07-25_self-controlled-designs.md) | `epidemiology` `pharmacoepi` `RWE` | Comparing time periods within a person removes time-fixed confounding for free — but time-varying confounding stays, and the QBA tools to quantify what remains have not yet been built for this structure. |

---

## Topics

`epidemiology` · `causal-inference` · `statistics` · `RWE` · `AI/NLP` · `regulatory`

---

## Conventions

- One note per paper, in `notes/YYYY-MM-DD_slug.md`.
- Preprints are labelled as such. A preprint is citable; it is not peer-reviewed evidence.
- Where I could not verify something against the source, the note says so.
- Interpretations that originate with me are marked as **practitioner observations**, to keep them separable from what the paper actually claims.

---

## Related

**[evidence-regulation-watch](https://github.com/SjunByun/evidence-regulation-watch)** — the companion repository, tracking regulatory guidance and its implementation. Methods here; the rules they have to satisfy there.
