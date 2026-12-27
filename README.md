# Lineage-aware AMR prediction in *Klebsiella pneumoniae*

Predicting antibiotic resistance from bacterial genomes, with a lineage-only control used to check what the models learned.

[![Overview](Overview%20Amr.png)](https://youtu.be/IyIohwhvvNk)

**▶ [Dashboard walkthrough](https://youtu.be/IyIohwhvvNk)**

---

## Overview

This project builds machine learning models that predict resistance to four antibiotics — tobramycin, ciprofloxacin, tetracycline and levofloxacin — from the genomes of 1,499 *Klebsiella pneumoniae* isolates.

Alongside each model it trains a control that uses bacterial lineage alone, so the two can be compared. Results, interpretation plots and an interactive dashboard are included.

## Problem

Resistance prediction from genomic data is confounded by population structure. *K. pneumoniae* isolates fall into lineages that share large stretches of genome, and resistance is distributed very unevenly across them. A model can learn to recognise which lineage an isolate belongs to, infer the resistance typical of that lineage, and score well without having learned anything about resistance biology.

Accuracy on its own does not distinguish the two cases.

![Resistance by lineage](EDA%20Amr.png)

The effect is apparent before any model is trained. For tobramycin, ST258 is 98% resistant and ST512 is 97%, while ST23 is 0%. Sequence type alone is therefore highly informative about resistance status.

## Approach

A second model was trained on sequence type and nothing else, with every resistance determinant withheld. If the control performs well, lineage and resistance are confounded, and any other model must exceed it before its performance can be attributed to resistance biology.

Evaluation was built around the same concern:

- **Lineages were split, not samples.** A hold-out of 243 genomes was sealed off by whole sequence type, scored once at the end, and never used for tuning.
- **Cross-validation on the remaining 1,256 was lineage-aware**, repeated across five seeds, so no lineage appeared on both sides of a split.
- **Hyperparameters were fixed in advance** rather than chosen on test folds.
- **The mechanism classifier is never shown CARD gene hits**, because those hits define its labels — feeding them back in would make the task circular.

## Results

Lineage-aware cross-validation, mean PR-AUC over five seeds:

| Antibiotic | Best model | Lineage-only control |
|---|---|---|
| Tobramycin | **0.94** | 0.44 |
| Ciprofloxacin | **0.91** | 0.51 |
| Tetracycline | **0.90** | 0.51 |
| Levofloxacin | **0.81** | 0.40 |

The control sits near the base rate throughout. The difference between the columns is what the genomic features add beyond lineage.

Sealed hold-out, scored once:

| Antibiotic | Best model | Lineage-only control |
|---|---|---|
| Ciprofloxacin | **0.99** | 0.69 |
| Tobramycin | **0.98** | 0.55 |
| Levofloxacin | **0.96** | 0.59 |
| Tetracycline | **0.94** | 0.57 |

The control's PR-AUC here is the class prevalence. Its balanced accuracy is 0.50, its F1 and MCC are both 0, and its ROC-AUC is 0.50 — on lineages it has not seen, it predicts one class and nothing more.

The same configuration performs best on all four drugs in both settings: resistance genes combined with the chromosomal mutation panel, gradient boosted. The pretrained embeddings and the CNN performed comparably without improving on it; the structure graph network performed worse than the embedding baseline it was meant to extend.

### Feature attribution

SHAP values indicate which features each model relies on.

For ciprofloxacin and levofloxacin the strongest are **parC:I80S**, **gyrA:S83F** and **gyrA:S83I** — target-site mutations in DNA gyrase and topoisomerase IV. For tetracycline, **tetA**, **tetC**, **tetD** and MFS efflux pumps. For tobramycin, **AAC(6')-Ib**, **AAC(3)-IIa** and **AAC(3)-IIc**, all aminoglycoside-modifying enzymes.

Each model draws on determinants established for its own drug class, and on a different set in each case.

### Unexplained resistance

Some isolates are resistant while carrying no CARD gene that accounts for the phenotype. The pipeline collects these and ranks the protein families enriched among them.

Ranking reintroduces the original confounder: a family enriched among unexplained resistant isolates may simply be common in a lineage that happens to be resistant. The ranking therefore uses a Cochran–Mantel–Haenszel test stratified by lineage, so an association has to hold within sequence types rather than only across them.

Ranked candidates for tobramycin are in `results/hypotheses_tobramycin.csv`. They are associations, not findings.

## Methods

Four feature types, from the explicit to the learned:

- **Resistance gene presence** from CARD annotation
- **Hashed canonical k-mers** — 11-mers across 16,384 buckets, which can capture signal that annotation does not cover
- **A chromosomal mutation panel** — *gyrA*, *parC*, *ompK35/36*, *mgrB*, *pmrB* and others, where resistance arises from point mutations rather than acquired genes
- **Protein language model embeddings** — ESM-2 over each isolate's resistance-relevant proteins, pooled through an attention network that reports which proteins it attended to

A convolutional network trained on raw protein sequence gives a no-pretraining comparison. Protein structures from AlphaFold DB and ESMFold are converted into residue contact graphs for a graph network, testing whether structural context adds anything beyond sequence.

## Dashboard

`dashboard.html` is a self-contained page that opens in any browser. It requires no server, installation or dependencies.

![Predict page](Predict%20Amr.png)

Eight pages cover data exploration, model results against their controls, SHAP and attention interpretation, unexplained resistance, protein structures, and a prediction page that runs in the browser. That page takes a set of genes and mutations and returns a probability per drug, with the model's score on unseen lineages and the features that moved the prediction.

## Data

Genome assemblies and resistance phenotypes come from **BV-BRC**, pulled live through its API. Resistance gene annotation uses **CARD**. Protein structures come from **AlphaFold DB**, with **ESMFold** filling gaps where no structure exists.

No genomes are stored in this repository. Running the notebook reproduces the dataset from scratch.

## Repository contents

| | |
|---|---|
| `AMR_Kpneumoniae.ipynb` | The full pipeline, from data retrieval to dashboard |
| `dashboard.html` | Interactive results page, self-contained |
| `results/cv_baselines.csv` | Cross-validation scores, baseline models, all seeds |
| `results/cv_deep.csv` | Cross-validation scores, embedding, CNN and attention models |
| `results/holdout_final.csv` | Sealed hold-out scores |
| `results/hypotheses_tobramycin.csv` | Ranked candidates from the discovery step |
| `results/parts/` | Per-drug, per-model fold scores behind the summary tables |
| `figures/` | PR-AUC comparisons, SHAP plots for each drug, EDA, saliency |
| `deploy_model.json` | The exportable logistic regression behind the prediction page |

Genome assemblies, ESM-2 embeddings, k-mer matrices and downloaded structures are not included — together they run to several hundred megabytes, and the notebook rebuilds all of them.

## Limitations

The hold-out splits by lineage, but both halves come from BV-BRC, so it tests generalisation to unseen lineages rather than to an independent collection.

The mechanism classifier was built but not scored in this run.

Candidate genes from the discovery step are statistical associations.

## Future work

Section 8b of the notebook is written to score against genomes from NCBI Pathogen Detection, which would test more than a lineage split can.

Scoring the mechanism classifier would complete the set of models the pipeline already builds.
