# Technical Report: Dengue Virus E-Gene Typing, Abstention and Genotype/Lineage Evaluation

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/04pranab/denv-egene-typing/releases) [![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/) [![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange?logo=jupyter&logoColor=white)](https://jupyter.org/) [![Research](https://img.shields.io/badge/status-research%20prototype-informational)](TECHNICAL_REPORT.md)

**Repository:** 04pranab/denv-egene-typing  
**Status:** Research prototype with executed notebooks and saved result artefacts  
**DOI:** Not yet assigned  
**Scope:** DENV serotype assignment from complete envelope (E) genes; India/global transfer; input-quality abstention; exploratory sequence generation; genotype/lineage evaluation; India-only epidemiological context analysis.

---

## Abstract

This project evaluates sequence-based dengue virus (DENV) typing using the complete envelope (E) gene. It maintains two geographically separated serotype pipelines: an India collection combining GenBank and GISAID records, and a non-India collection based on GISAID EpiArbo records. Both pipelines extract a serotype-specific RefSeq E-gene interval, audit sequence labels, remove exact duplicates, group near-identical sequences at 99% identity, cap the contribution of each group and split whole groups between training, validation and test partitions. A convolutional vector-quantised variational autoencoder (VQ-VAE) compresses each E gene into a discrete representation, followed by a small Transformer ensemble for four-way serotype classification. Nearest-neighbour sequence identity and k-mer logistic regression provide non-neural baselines.

The saved results report 100% accuracy on the India held-out group test (169/169) and the world held-out group test (1,349/1,349). Cross-dataset experiments report zero errors on 29,467 non-India sequences for the India-trained model and zero errors on 1,121 Indian sequences for the world-trained model. Five-fold grouped cross-validation reports zero VQ-classifier errors across 407 India groups and 1,763 world groups. These results are strong within the available public sequence collections, but they do not establish clinical reliability. Crucially, nearest-neighbour lookup reaches the same serotype performance in the principal evaluations, so the current evidence does not show that the neural classifier improves on a simpler sequence-identity method.

The project also implements a refusal rule using calibrated model confidence, nearest-training-sequence identity and minimum covered sequence length, supplemented by a sliding-window mosaic screen. The rule declines all 317 tested non-dengue envelope controls. Synthetic chimeras with at least 20% foreign sequence are declined in the reported mosaic experiments. However, the world combined-damage experiment contains one accepted wrong answer, and synthetic chimera performance does not establish comprehensive detection of natural recombination.

A separate GenBank evaluation contains 3,898 complete E genes from 96 countries and 837 99%-identity groups. Nearest-neighbour lookup reaches 99.66% accuracy across 15 evaluable genotypes and 99.62% across 37 evaluable major lineages. The learned Transformer is substantially weaker, reaching 56.94% and 37.76%. The India-only epidemiological forecasting analysis has 19 evaluation pairs and does not beat its climatological comparator. The strongest demonstrated elements are therefore reference-guided preprocessing, leakage-aware evaluation, simple sequence-similarity baselines and explicit abstention. The neural genotype/lineage models and forecasting component require substantial further work.

## 1. Research questions and intended contribution

The project addresses five questions:

1. Can complete E-gene sequences be assigned to DENV-1 through DENV-4 using a reproducible processing and classification pipeline?
2. Do the results persist when near-identical sequences are prevented from crossing train, validation and test boundaries?
3. Does a model trained on one geographic collection transfer to the other without retraining?
4. Can the system decline incomplete, unfamiliar, non-dengue or potentially mosaic inputs instead of forcing a label?
5. Do the same representations and models support finer genotype and major-lineage assignment?

The methodological contribution is not simply a Transformer classifier. It is the combination of reference-guided E-gene extraction, sequence-label auditing, group-aware evaluation, explicit simple baselines and selective prediction. The results also reveal two important negative findings: the neural model has not demonstrated an advantage over nearest-neighbour lookup for serotyping, and the learned models are poor at genotype/lineage assignment relative to nearest-neighbour lookup.

## 2. Data sources and dataset accounting

### 2.1 India collection

The India collection pools GenBank India records and GISAID India EpiArbo sequences. The preprocessing report records 5,899 GenBank records, of which 5,194 pass the initial metadata/sequence validity check, and 7,193 GISAID India records. The notebook reports 12,387 labelled records. Complete E-gene extraction and subsequent quality control produce 1,121 sequences. After exact-copy removal and 99%-identity clustering with a maximum of 20 distinct sequences retained per group, the modelling collection contains 1,121 sequences across 407 groups. The split is 783 training, 169 validation and 169 test sequences.

### 2.2 World collection

The world collection is built from GISAID records after removing India records. The preprocessing report records 69,656 downloaded records, 7,211 India records excluded, and 62,410 labelled records entering the relevant processing stage. Complete E-gene extraction yields 52,137 sequences. Exact-copy removal produces 29,467 distinct sequences; the per-group cap reduces the modelling collection to 8,852 sequences in 1,763 groups. The split is 6,152 training, 1,351 validation and 1,349 test sequences. The collection spans 135 countries in the preprocessing report.

| Quantity | India | World, India excluded |
|---|---:|---:|
| Labelled input records | 12,387 | 62,410 |
| Complete E genes | 1,121 | 52,137 |
| Distinct sequences before group cap | 1,121 | 29,467 |
| Final modelling sequences | 1,121 | 8,852 |
| 99%-identity groups | 407 | 1,763 |
| Training / validation / test | 783 / 169 / 169 | 6,152 / 1,351 / 1,349 |

These are public sequence collections, not population-representative samples of dengue infections. They reflect availability, publication and submission practices, surveillance intensity, temporal coverage and source-database access conditions.

### 2.3 RefSeq reference records

Four NCBI RefSeq GenBank records are included:

| Serotype | Accession | E-gene length |
|---|---|---:|
| DENV-1 | NC_001477.1 | 1,485 bp |
| DENV-2 | NC_001474.2 | 1,485 bp |
| DENV-3 | NC_001475.2 | 1,479 bp |
| DENV-4 | NC_002640.1 | 1,485 bp |

The E-gene coordinates are obtained from annotated envelope-protein features. Model inputs are padded to 1,485 positions; DENV-3 therefore has six padding positions relative to the longest E-gene length.

### 2.4 Redistribution and data access

The repository contains notebooks, small metadata/accounting tables, public RefSeq reference records, selected processed summaries and evaluation outputs. It intentionally excludes GISAID sequences and files derived from them, including the main processed NumPy arrays. GISAID EpiArbo access requires the user's own authorised access and compliance with the applicable terms. Trained model weights are also not distributed; the notebooks retrain the VQ-VAE and classifier.

The genotype/lineage notebook downloads GenBank records by accession in resumable batches. The India forecasting notebook requires external ERA5 and Multivariate ENSO Index data. Reproduction therefore requires obtaining the same permitted source data and documenting retrieval dates and accession lists.

## 3. Sequence preprocessing and quality control

### 3.1 Serotype label audit

Serotype labels from metadata or FASTA headers are checked against the corresponding serotype-specific RefSeq E-gene reference. This avoids accepting a record's filename or metadata label without sequence-level plausibility checks. Conflicts and failed records are counted and recorded.

### 3.2 Complete E-gene extraction

The preprocessing notebook uses the annotated E-gene reference interval and local sequence alignment to identify the target region. The configured checks require:

- complete E-gene length, with zero tolerance for a length-changing insertion/deletion;
- alignment coverage of at least 98% of the reference E gene;
- alignment score of at least 70% of a perfect-match score;
- no internal stop codon in the translated E-gene reading frame;
- no more than 5% ambiguous bases under the configured sequence-quality check.

The reference length is 1,479 bp for DENV-3 and 1,485 bp for the other serotypes. Extracted sequences are padded to 1,485 positions. These strict criteria mean partial E-gene amplicons and other genomic regions are not equivalent inputs to the primary classifier.

The India preprocessing report records 6,289 successful extractions from the available candidates before subsequent deduplication, alongside rejections for short sequences, low similarity to the serotype reference, excessive ambiguous bases, incomplete alignment coverage, internal stop codons, length-changing indels and incomplete sequence ends. The world report records 52,137 successful extractions and corresponding rejection categories. Exact counts are retained in each pipeline's data/processed/preprocessing_report.json.

### 3.3 Redundancy control and group-level splitting

Exact sequence duplicates are removed before model splitting. Distinct sequences are then grouped by a centre-based greedy procedure at 99% nucleotide identity, separately by serotype. A maximum of 20 distinct sequences is retained per group to reduce domination by a large outbreak or submission cluster.

Entire groups, rather than individual sequence rows, are assigned to 70% training, 15% validation and 15% test partitions. Notebook assertions check that a 99%-identity group does not cross partitions. This is stronger than a random row-level split, although it does not guarantee independence at every phylogenetic, laboratory, temporal or epidemiological level.

### 3.4 Class balance

The collections are class-imbalanced. The notebooks compute class weights for training. The India training split contains 190 DENV-1, 314 DENV-2, 187 DENV-3 and 92 DENV-4 sequences. The world training split contains 1,544 DENV-1, 1,694 DENV-2, 1,040 DENV-3 and 874 DENV-4 sequences according to the notebook accounting. Group-size-aware sample weighting is also used in the India classifier implementation.

## 4. Model architecture

### 4.1 VQ-VAE representation

The VQ-VAE converts nucleotide sequences into a shorter sequence of discrete codebook indices. Nucleotide tokens are embedded and passed through one-dimensional convolutional layers with stride-two downsampling. Latent vectors are quantised by an exponential-moving-average (EMA) vector quantiser. The decoder uses transposed one-dimensional convolutions to reconstruct the input representation.

| Parameter | Recorded value |
|---|---:|
| Input length | 1,485 positions |
| Codebook size | 48 |
| Code vector dimension | 64 |
| Compressed positions | 371 |
| Approximate downsampling | 4:1 |
| VQ-VAE parameters | 247,302 |
| India training epochs | 80 |
| Batch size on recorded GPU run | 32 |
| Learning rate | 0.002 |

The quantiser uses EMA updates and a staleness-based dead-code revival mechanism. The recorded India run reports 100% codebook usage. Reconstruction identity on 50 held-out sequences has a mean of 99.0%, ranging from 96.4% to 99.9%. This measures reconstruction fidelity, not biological validity of generated sequences.

### 4.2 Exploratory sequence generation

The VQ-VAE notebook also creates candidate sequences by taking a real training sequence's code sequence, replacing a random 5% to 30% of positions with codes from a second sequence, and decoding the result. This is an exploratory latent crossover procedure, not a validated viral evolution model.

The India run generated 100 candidates, including 17 cross-serotype mixtures. The notebook reports median identity of 98.2% to the nearest real training sequence, but only 63 of 100 generated sequences had no stop codons. Candidates are synthetic outputs, not observed viruses, new isolates or evidence of viability.

### 4.3 Serotype Transformer ensemble

The serotype classifier receives the 371-position VQ code sequence. It uses a classification token (CLS), token embeddings, positional encoding and a Transformer encoder. The recorded architecture has a 64-dimensional model representation, four attention heads and two encoder layers. A feed-forward classification head maps the CLS representation to four serotype logits. Each member has 105,508 trainable parameters.

Three independently seeded members are trained. The ensemble averages member logits; disagreement between members is retained as an uncertainty signal. Training uses AdamW with learning rate 3 × 10^-4, weight decay 0.01, label smoothing 0.05, dropout, a cosine learning-rate schedule and early stopping. SpecAugment-style masking and random-window/crop augmentation are used. Training runs for up to 120 epochs subject to early stopping.

Temperature scaling is fitted on the validation set only. Test and external data are not used to fit the calibration temperature. The saved temperatures are approximately 0.242 for the India run and 0.246 for the world run.

### 4.4 Baselines

Two serotype baselines are evaluated:

1. **Nearest-neighbour identity:** assign the serotype of the most similar training sequence using nucleotide identity over comparable valid positions.
2. **5-mer logistic regression:** represent each sequence by normalised 5-mer frequencies and fit a multinomial logistic regression classifier.

For genotype and lineage, the notebook compares nearest-neighbour lookup, 5-mer logistic regression and a separate two-layer Transformer operating on 4-mer tokens. The 4-mer approach avoids fitting a learned sequence encoder on the genotype/lineage evaluation examples.

## 5. Evaluation design

The notebooks report several complementary evaluation settings:

- **Held-out group test:** the test partition consists of 99%-identity groups withheld from training and validation.
- **Temporal hold-out:** later collection years are held out for an additional test.
- **Cross-dataset transfer:** a model trained on one geographic collection is evaluated on the other without retraining.
- **Pooled grouped cross-validation:** five folds are formed at the 99%-identity group level.
- **Leave-one-source/laboratory/country-out:** groups touched by a held-out source or geographic unit are removed from training before evaluation.
- **Negative controls:** real envelope genes from eight other flaviviruses and alphaviruses are tested as out-of-domain inputs.
- **Synthetic stress tests:** substitutions, ambiguous bases, fragments, clipped ends, shuffled/random sequences and recombinant-like mixtures are used to examine model behaviour.
- **Ablation:** 16 variants are compared across architecture, tokenisation and training choices.
- **Uncertainty bounds:** exact binomial (Clopper-Pearson) upper error bounds are reported, including group-level bounds where the group is the evaluation unit.

Zero errors on a finite test set do not prove zero population error. Bounds depend on the number and independence of tested groups. Public sequence datasets may contain dependencies beyond those removed by the 99%-identity clustering.

## 6. Serotype results

### 6.1 Held-out group tests

| Evaluation | India pipeline | World pipeline |
|---|---:|---:|
| Held-out sequences | 169 | 1,349 |
| Correct | 169 | 1,349 |
| Accuracy | 100% | 100% |
| Macro-F1 | 1.000 | 1.000 |
| Macro ROC-AUC | 1.000 | 1.000 |
| Nearest-neighbour accuracy | 100% | 100% |
| 5-mer logistic regression | 88.17% | 100% |

The India test set contains 41 DENV-1, 67 DENV-2, 41 DENV-3 and 20 DENV-4 sequences in the classifier report. The world test set contains 422, 460, 297 and 170 sequences for DENV-1 through DENV-4.

The world k-mer baseline also reaches 100% on its held-out test. These results must not be attributed uniquely to the Transformer.

### 6.2 Temporal hold-out

The India temporal experiment uses a cutoff year of 2021, with 674 training and 341 later test sequences, and reports 100% accuracy. The world experiment uses a cutoff year of 2022, with 6,628 training and 1,432 later test sequences, and reports 100% accuracy. Temporal separation is useful, but the collections remain shaped by changing surveillance and submission practices.

### 6.3 Cross-dataset transfer

| Training collection | Evaluation collection | Sequences | Errors | Accuracy |
|---|---|---:|---:|---:|
| India | World, non-India | 29,467 | 0 | 100% |
| World, non-India | India | 1,121 | 0 | 100% |

The India-trained model answers 99.959% of the 29,467 world sequences under its configured decision rule, with zero wrong answers in the saved report. The world-trained model answers all 1,121 India sequences, also with zero wrong answers. These are transfer tests within the available source collections, not prospective evaluations on newly collected surveillance data.

### 6.4 Grouped cross-validation

The India five-fold grouped evaluation includes 1,121 sequences and 407 groups. The VQ classifier, 4-mer baseline and nearest-neighbour method each report zero errors. The exact 95% upper bound on group error is approximately 0.733%.

The world five-fold grouped evaluation includes 8,852 sequences and 1,763 groups. The VQ classifier and nearest-neighbour method report zero errors; the 4-mer baseline reports one error. The exact 95% upper bound on group error for zero observed errors is approximately 0.170%.

### 6.5 Interpretation

Serotype classification is highly separable in these complete E-gene collections. However, nearest-neighbour lookup performs as well as the neural classifier in the principal held-out, transfer and grouped-CV evaluations. The signal in these datasets may therefore be adequately captured by sequence similarity. The learned model's added value remains unproven. Future comparisons should include runtime, memory, robustness to genuinely novel lineages, calibration and failure modes, not accuracy alone.

## 7. Abstention and out-of-domain safeguards

### 7.1 Nominal refusal rule

The serotype pipeline does not rely on softmax confidence alone. The nominal rule requires:

- maximum calibrated ensemble confidence of at least 0.90;
- nearest-training-sequence identity of at least 0.85;
- at least 450 covered bases;
- passing preprocessing checks, including serotype/reference consistency and E-gene quality control.

An input that fails the rule receives no assignment. These are experimental thresholds, not universal clinical cut-offs.

### 7.2 Negative controls

The notebooks test 317 real non-dengue envelope-gene controls from eight other flaviviruses and alphaviruses. The full rule answers 0/317 in both pipelines. Confidence alone would have answered 186/317 in the India analysis and 294/317 in the world analysis. This demonstrates why a high softmax score alone does not establish that an input belongs to the target domain.

The control set is finite and selected. It does not represent every possible virus, host sequence, laboratory artefact or synthetic construct.

### 7.3 Degradation tests

Stress tests apply substitutions, ambiguous-base runs, partial windows and end clipping. The rule generally reduces coverage as inputs become more damaged or unfamiliar. In the world combined stress condition (3% substitutions, 3% ambiguous bases and a 600-bp 5-prime fragment), one wrong answer is accepted. The refusal rule is therefore not fail-safe.

### 7.4 Mosaic screen

The mosaic screen compares window-wise nearest-neighbour evidence across a sequence. The recorded settings use a 300-bp window, a 100-bp step and a 200-bp minimum window. The validation procedure tunes a threshold while constraining false declines on real validation sequences.

In the India evaluation, 4,732 synthetic chimeras with at least 20% foreign sequence are declined by the mosaic-augmented rule. In the world evaluation, the corresponding count is 22,400. Across both evaluations, 27,132 synthetic high-foreign-fraction chimeras are declined. The screen does not reliably catch the 5% and 10% synthetic mixtures. These results support detection of substantial mosaic structure under the constructed test design, not comprehensive recombination detection.

## 8. Genotype and major-lineage evaluation

### 8.1 Dataset construction

A public genotype/lineage designation table is used to select GenBank-accessible records. The notebook downloads 11,907 of 11,944 requested accession records, audits serotype labels, extracts complete E genes and groups sequences at 99% identity. The final collection contains 3,898 sequences, 837 groups and 96 countries.

| Serotype | Sequences |
|---|---:|
| DENV-1 | 1,301 |
| DENV-2 | 1,376 |
| DENV-3 | 717 |
| DENV-4 | 504 |

The evaluation includes 15 genotype classes with sufficient sequence/group support (3,869 sequences) and 37 major-lineage classes (3,387 sequences). Classes below the minimum support threshold are listed and excluded from the reported accuracy calculations. The headline metrics therefore do not cover every designation in the source table.

### 8.2 Five-fold grouped cross-validation

| Task | Method | Classes | Sequences | Accuracy | Errors |
|---|---|---:|---:|---:|---:|
| Genotype | Nearest neighbour | 15 | 3,869 | 99.66% | 13 |
| Genotype | 5-mer logistic regression | 15 | 3,869 | 90.44% | 370 |
| Genotype | 4-mer Transformer | 15 | 3,869 | 56.94% | 1,666 |
| Major lineage | Nearest neighbour | 37 | 3,387 | 99.62% | 13 |
| Major lineage | 5-mer logistic regression | 37 | 3,387 | 53.85% | 1,563 |
| Major lineage | 4-mer Transformer | 37 | 3,387 | 37.76% | 2,108 |

Nearest-neighbour genotype errors occur between genotypes within the same serotype in the saved error analysis. For major lineage, most nearest-neighbour errors occur within the same genotype. The Transformer has many more errors. Current evidence does not support presenting the learned genotype/lineage classifier as the preferred assignment method.

### 8.3 Leave-one-country-out evaluation

The notebook holds out the largest country groups while removing every 99%-identity cluster touched by the held-out country from training. Across eight listed countries (Thailand, Vietnam, China, Brazil, Singapore, India, USA and Nicaragua), 2,592 sequences are scored. Nearest-neighbour lookup makes 10 errors. The k-mer logistic-regression baseline makes substantially more errors. This is more challenging than a random split, but it still evaluates countries whose genotypes are represented in the remaining training data.

### 8.4 Selective genotype/lineage prediction

The notebook explores answering only when confidence and/or nearest-training identity exceed selected thresholds. For example, a genotype setting with minimum probability 0.70 and minimum identity 0.97 retains 8.71% of out-of-fold predictions at 99.7% accuracy (one error). A more conservative 0.99 identity setting retains 4.83% with zero observed errors. Low coverage illustrates that the current learned model cannot provide broad, reliable genotype/lineage calls.

## 9. India epidemiological context and forecasting

The India-only notebook aggregates yearly serotype shares and compares them with reported case-count context, population/census information, seroprevalence observations and climate indices. Climate inputs include ERA5 variables and the Multivariate ENSO Index. The analysis is ecological and based on annual aggregates; it does not estimate individual risk or establish causal climate effects.

The saved forecasting evaluation contains 19 prediction pairs. Nested evaluation accuracy is 73.68%, equal to the climatological comparator (73.68%). The persistence baseline is 68.42%, and a naive flat comparison is 78.95%. The saved report explicitly records that the model does not beat the baseline. This component should be described as exploratory context analysis, not a validated forecasting system or demonstrated predictive improvement.

## 10. Ablation and sensitivity analyses

The repository contains 16-variant ablation studies in both serotype pipelines, including changes to augmentation, tokenisation, model depth/width, dropout, weight decay and related training choices. The India ablation uses three seeds; the world ablation uses two seeds. The full model reaches 100% on the unmodified held-out test in both analyses, but harder mutation and fragment tests are more informative. The small seed counts mean small differences should not be overinterpreted.

The refusal sensitivity notebooks examine 75 threshold settings. In the India analysis, 15 settings are marked safe under the notebook's validation criterion; in the world analysis, 10 are marked safe. The nominal confidence/identity/coverage setting is not considered safe against the tested junk inputs without the mosaic logic. This supports using multiple independent checks rather than choosing thresholds from classifier accuracy alone.

## 11. Reproducibility and execution

### 11.1 Software

The notebooks use Python 3.10 or newer and the principal packages PyTorch, NumPy, pandas, SciPy, scikit-learn, Biopython, Matplotlib and Jupyter. The India forecasting notebook additionally uses xarray and netCDF4. CUDA is optional; the recorded training run used an NVIDIA RTX 3050 Laptop GPU.

### 11.2 Execution order

**India pipeline:** run notebooks 01, 02 and 03 first. Then run the epidemiological notebook 04, followed by ablation, cross-dataset/grouped-CV, refusal sensitivity, negative controls/leave-one-group-out, mosaic evaluation, India genotype/lineage matching and the diverse GenBank genotype/lineage notebook.

**World pipeline:** run notebooks 01, 02 and 03 first, then the remaining notebooks in their local numbering order. There is no epidemiological forecasting notebook in the world folder, so numbering after the classifier differs from the India folder.

The two directories must remain siblings. Cross-dataset notebooks require preprocessing outputs from both. Some notebooks download NCBI records and require Bio.Entrez.email to be set to the user's own contact address.

### 11.3 Reproduction checklist

- Record retrieval dates and accession lists for external datasets.
- Obtain GISAID data through authorised access; do not redistribute restricted inputs or derived files.
- Keep the four RefSeq versions fixed or document any updates.
- Preserve notebook settings and random seeds.
- Run preprocessing before encoding or training.
- Verify that group identifiers do not cross split boundaries.
- Fit thresholds on validation data, not the final test set.
- Retain negative-control, damage and abstention outputs, including failures.
- Record Python/package versions, GPU model, runtime and deviations from notebook defaults.

The repository currently has no pinned environment file or standalone Python package. The notebooks are the implementation source. A publication-quality release should add a tested requirements file or lockfile, an environment manifest, explicit data-version/accession manifests and a clean end-to-end execution log.

## 12. Limitations and threats to validity

1. **Public sequence sampling:** country, year, serotype and laboratory representation are uneven. Sequence counts are not infection incidence.
2. **Relatedness:** 99%-identity grouping reduces near-duplicate leakage but cannot remove every phylogenetic or institutional dependency.
3. **Complete-gene scope:** the primary task requires complete E-gene inputs under strict extraction rules. Short diagnostic amplicons are not established use cases.
4. **Baseline parity:** nearest-neighbour lookup matches the neural serotype classifier and is much stronger than the Transformer for genotype/lineage. Neural superiority is unsupported.
5. **No clinical validation:** there is no prospective clinical cohort, blinded laboratory validation or comparison against a clinical reference workflow.
6. **Finite negative controls:** 317 non-dengue envelope genes are not an exhaustive out-of-domain test.
7. **Synthetic mosaics and damage:** constructed chimeras and artificial perturbations do not fully represent natural recombination, sequencing errors or laboratory contamination.
8. **Non-zero failure:** the world combined-damage test contains one accepted wrong answer.
9. **Lineage class exclusions:** under-supported classes are excluded from reported metrics. The 15-genotype and 37-lineage results do not cover every known designation.
10. **Forecasting sample size:** 19 evaluation pairs are too few for strong claims; the selected model does not beat the climatological baseline.
11. **Missing reproducibility assets:** source GISAID data and trained weights are not in the repository; package versions are not pinned.
12. **No DOI or manuscript:** the archive DOI remains unassigned and the project is not thereby a peer-reviewed publication.

## 13. Conclusions and recommended next steps

The strongest supported result is that complete E-gene sequences in the evaluated public collections are highly separable by serotype, with no observed errors in the held-out, transfer and grouped-CV evaluations. Nearest-neighbour lookup reaches the same result, so the practical contribution should be framed around preprocessing, leakage-aware validation, domain checks and abstention rather than a novel neural architecture.

The most important negative result is that the current learned models do not solve genotype and lineage assignment: nearest-neighbour lookup is markedly stronger, and the Transformer has poor accuracy across the evaluable classes. The forecasting notebook likewise does not demonstrate improvement over its climatological comparator.

Recommended work before a manuscript or formal release:

1. Benchmark a reference-alignment/nearest-neighbour pipeline as the primary serotype method and quantify runtime, memory and failure modes against the Transformer.
2. Obtain a prospective or later-dated external dataset with accession-level provenance and independent laboratory representation.
3. Expand out-of-domain testing to more flaviviruses, alphaviruses, host sequences and realistic sequencing artefacts.
4. Validate abstention thresholds on a separate untouched validation collection and report coverage-risk curves with group-aware confidence intervals.
5. Treat genotype and lineage as a separate phylogenetic inference problem; compare against curated phylogenetic tools and nomenclature rather than attempting to rescue the current Transformer through threshold tuning alone.
6. Revisit forecasting only with longer time series, explicit uncertainty and stronger baselines.
7. Pin dependencies, publish permitted data manifests and archive a reproducible release with a Zenodo DOI.

## 14. Figure inventory

All 46 PNG figures committed to the repository are referenced below. India and world folders contain parallel figures for serotype, representation, robustness and lineage experiments. The India folder additionally contains epidemiological context figures.

### India pipeline

![India representativeness check](denv_india_pipeline/data/processed/representativeness_check.png)

![India ablation hard tests](denv_india_pipeline/results/ablation/ablation_hard_tests.png)

![India ablation learning curve](denv_india_pipeline/results/ablation/learning_curve.png)

![India attention attribution](denv_india_pipeline/results/attention_attribution.png)

![India calibration reliability](denv_india_pipeline/results/calibration_reliability.png)

![India case context](denv_india_pipeline/results/case_context.png)

![India classifier training curves](denv_india_pipeline/results/classifier_training_curves.png)

![India confusion and ROC](denv_india_pipeline/results/confusion_and_roc_test.png)

![India cross-dataset confusion](denv_india_pipeline/results/cross_dataset_confusion.png)

![India GC content comparison](denv_india_pipeline/results/gc_content_comparison.png)

![India generated sequence novelty](denv_india_pipeline/results/generated_novelty.png)

![India grouped cross-validation](denv_india_pipeline/results/grouped_cv.png)

![India identity gap](denv_india_pipeline/results/identity_gap.png)

![India leave-one-group-out](denv_india_pipeline/results/leave_one_group_out.png)

![India lineage answer or decline](denv_india_pipeline/results/lineage_answer_or_decline.png)

![India genotype and lineage confusion](denv_india_pipeline/results/lineage_genotype_confusion.png)

![India mosaic check](denv_india_pipeline/results/mosaic_check.png)

![India PCA and codebook usage](denv_india_pipeline/results/pca_and_codebook_usage.png)

![India realistic degradation](denv_india_pipeline/results/realistic_degradation.png)

![India refusal threshold grid](denv_india_pipeline/results/refusal_threshold_grid.png)

![India stress tests](denv_india_pipeline/results/stress_tests.png)

![India classifier embeddings](denv_india_pipeline/results/tsne_classifier_embeddings.png)

![India VQ-VAE codebook embeddings](denv_india_pipeline/results/tsne_vqvae_codebook.png)

![India yearly serotype share](denv_india_pipeline/results/yearly_serotype_share.png)

### World pipeline

![World representativeness check](denv_world_pipeline/data/processed/representativeness_check.png)

![World ablation hard tests](denv_world_pipeline/results/ablation/ablation_hard_tests.png)

![World ablation learning curve](denv_world_pipeline/results/ablation/learning_curve.png)

![World attention attribution](denv_world_pipeline/results/attention_attribution.png)

![World calibration reliability](denv_world_pipeline/results/calibration_reliability.png)

![World classifier training curves](denv_world_pipeline/results/classifier_training_curves.png)

![World confusion and ROC](denv_world_pipeline/results/confusion_and_roc_test.png)

![World cross-dataset confusion](denv_world_pipeline/results/cross_dataset_confusion.png)

![World GC content comparison](denv_world_pipeline/results/gc_content_comparison.png)

![World generated sequence novelty](denv_world_pipeline/results/generated_novelty.png)

![World grouped cross-validation](denv_world_pipeline/results/grouped_cv.png)

![World identity gap](denv_world_pipeline/results/identity_gap.png)

![World leave-one-group-out](denv_world_pipeline/results/leave_one_group_out.png)

![World lineage answer or decline](denv_world_pipeline/results/lineage_answer_or_decline.png)

![World genotype and lineage confusion](denv_world_pipeline/results/lineage_genotype_confusion.png)

![World mosaic check](denv_world_pipeline/results/mosaic_check.png)

![World PCA and codebook usage](denv_world_pipeline/results/pca_and_codebook_usage.png)

![World realistic degradation](denv_world_pipeline/results/realistic_degradation.png)

![World refusal threshold grid](denv_world_pipeline/results/refusal_threshold_grid.png)

![World stress tests](denv_world_pipeline/results/stress_tests.png)

![World classifier embeddings](denv_world_pipeline/results/tsne_classifier_embeddings.png)

![World VQ-VAE codebook embeddings](denv_world_pipeline/results/tsne_vqvae_codebook.png)

## References and external resources

- NCBI RefSeq nucleotide records: NC_001477.1, NC_001474.2, NC_001475.2 and NC_002640.1.
- NCBI Nucleotide: https://www.ncbi.nlm.nih.gov/nucleotide/
- NCBI Entrez Programming Utilities: https://www.ncbi.nlm.nih.gov/books/NBK25501/
- GISAID: https://gisaid.org/
- Copernicus Climate Data Store: https://cds.climate.copernicus.eu/
- NOAA Physical Sciences Laboratory, Multivariate ENSO Index: https://psl.noaa.gov/enso/mei/
- Genotype and lineage designation resource: Hill et al., PLoS Biology (2024); the notebook retrieves the public designation table and records its dated filename, lineage_designations_2023-07-28.csv.

---

**Reporting note:** Quantitative values above are transcribed from the committed notebooks and JSON/CSV result artefacts inspected in this repository. They describe the recorded analysis run. This report does not independently re-execute or independently audit the full analysis.
