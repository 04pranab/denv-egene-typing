# Technical Report: Dengue Serotype and Genotype Assignment from the Envelope Gene

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/04pranab/denv-egene-typing/releases) [![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/) [![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange?logo=jupyter&logoColor=white)](https://jupyter.org/) [![Research](https://img.shields.io/badge/status-research%20prototype-informational)](README.md) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25268084.svg)](https://doi.org/10.5281/zenodo.25268084)

**Project:** DENV E-Gene Typing  
**Author:** Om Pranab Mohanty  
**Affiliation:** B.S. (Hons. with Research) in Mathematical Sciences and Computing, DMACS, Sri Sathya Sai Institute of Higher Learning, Sri Sathya Sai District, Andhra Pradesh, India  
**Repository:** [04pranab/denv-egene-typing](https://github.com/04pranab/denv-egene-typing)  
**Report basis:** Research manuscript dated 16 December 2026 and the repository's associated notebooks and result artefacts  
**Release target:** v1.0.0  
**DOI:** [10.5281/zenodo.25268084](https://doi.org/10.5281/zenodo.25268084)  
**Research status:** Computational research prototype; not a clinical diagnostic tool

---

## Abstract

Dengue virus (DENV) serotype assignment from sequence data can appear deceptively easy when highly similar records from the same outbreak or surveillance programme are randomly distributed across training and test sets. This study evaluates serotype assignment from the complete envelope (E) gene using group-aware splits, temporal hold-outs, cross-dataset transfer, pooled grouped cross-validation and comparisons with simple sequence-based baselines. It also examines whether a model should abstain when an input is incomplete, unfamiliar, non-dengue or potentially mosaic, and whether the same approaches can support genotype and major-lineage assignment.

Three sequence collections were analysed. The primary India collection contained 1,121 sequences after exact-duplicate removal, 99%-identity clustering and a maximum of 20 sequences per cluster. The non-India collection contained 8,852 sequences after the same redundancy controls. A separate GenBank collection for genotype and lineage evaluation contained 3,898 complete E genes from 96 countries and 837 groups. Whole 99%-identity groups were kept within a single partition.

A vector-quantised autoencoder (VQ-VAE) encoded E genes into 371 discrete positions, followed by a Transformer classifier. The Transformer was compared with nearest-neighbour identity lookup and 5-mer logistic regression. The Transformer made no errors on the India held-out group test (169/169) or the non-India held-out group test (1,349/1,349). Temporal hold-outs, cross-dataset transfer and pooled grouped cross-validation also showed no serotype errors for the VQ model. However, nearest-neighbour lookup achieved the same principal serotype results, and the 5-mer baseline was also error-free in most of these evaluations. The experiments therefore do not demonstrate a meaningful accuracy advantage for the learned classifier.

A refusal rule combined calibrated confidence, ensemble agreement, nearest-training-sequence identity and minimum coverage. It answered none of 317 real non-dengue envelope controls. A further window-wise mosaic check declined all 27,132 tested synthetic chimeras containing at least 20% foreign sequence, without declining real sequences in the reported evaluation. It did not reliably detect foreign fragments of 10% or less, and one wrong answer occurred in a combined worst-case damage test.

For genotype and major-lineage assignment, nearest-neighbour lookup achieved 99.66% accuracy across 15 evaluable genotypes and 99.62% across 37 evaluable major lineages in grouped cross-validation. The Transformer achieved approximately 57% and 38%, respectively. The learned model was therefore substantially weaker than lookup for these finer labels. Finally, an India-only forecasting analysis did not outperform its climatological comparator.

The central result is not that a neural network has surpassed existing sequence-similarity methods. Rather, the study demonstrates the importance of leakage-aware evaluation, simple baselines, domain checks and explicit abstention. The findings apply to the specific complete-E-gene collections and evaluation protocols described here. They do not establish clinical validity, prospective surveillance performance or reliable typing of short amplicons and unrepresented lineages.

## 1. Background and research questions

Dengue is caused by four antigenically distinct serotypes, DENV-1 through DENV-4. Serotype assignment is a well-established sequence-analysis task, and alignment-based methods already perform strongly on suitable viral sequence data. Consequently, a high accuracy figure for a new classifier is not informative by itself. It must be evaluated against simple alternatives and under a split design that prevents closely related sequences from appearing in both training and evaluation partitions.

Public viral sequence collections have two particular complications:

1. **Clustered submissions:** sequences from an outbreak, laboratory or surveillance programme may be near-identical. Random row-level splitting can place near-duplicates in both training and test sets, inflating apparent generalisation.
2. **Unrestricted predictions:** a conventional classifier can return a confident label for inputs that are truncated, heavily mutated, non-dengue or otherwise outside its training distribution.

The study asks:

1. How accurately can the complete DENV E gene be assigned to a serotype when entire clusters of near-identical sequences are withheld?
2. Does a Transformer improve on nearest-neighbour identity lookup or a 5-mer logistic-regression baseline?
3. Do results persist under temporal hold-out, cross-dataset transfer and pooled group-level cross-validation?
4. Can explicit rules decline inputs that should not receive a serotype assignment?
5. Do the same methods support genotype and major-lineage assignment under group-aware evaluation?
6. Do Indian public sequence records provide a sufficiently representative basis for descriptive epidemiological comparisons or dominant-serotype forecasting?

The work is deliberately framed around complete E-gene sequence analysis. It does not evaluate clinical diagnosis, patient-level risk, short diagnostic amplicons or whole-genome phylogenetic reconstruction.

## 2. Data sources and sequence construction

### 2.1 Primary India and non-India collections

Indian sequences were obtained from GenBank and GISAID. The non-India collection used records from the same source databases for countries other than India. Serotype labels were taken from source records and audited against the serotype-specific reference sequence. GISAID data were used under the applicable access terms and are not redistributed in this repository.

The E gene was extracted by aligning records to the corresponding NCBI RefSeq coding region:

| Serotype | RefSeq accession | Complete E-gene length |
|---|---|---:|
| DENV-1 | NC_001477.1 | 1,485 bp |
| DENV-2 | NC_001474.2 | 1,485 bp |
| DENV-3 | NC_001475.2 | 1,479 bp |
| DENV-4 | NC_002640.1 | 1,485 bp |

A record was retained for the primary complete-E-gene analysis only when the complete target region was covered, no insertion/deletion altered the target length, reference similarity was adequate, no more than 5% of E-gene positions were ambiguous, and no internal stop codon was present. Conflicting serotype labels were removed (India: 0; non-India: 20). The label audit also identified records located in a file for a different serotype from their own label (India: 7; non-India: 69).

### 2.2 Dataset accounting

The manuscript's data accounting is summarised below. The counts at each stage represent different processing states and should not be conflated.

| Processing stage | India | Non-India |
|---|---:|---:|
| Records read | 13,092 | 69,656 |
| Labelled records examined | 12,387 | 62,410 |
| Complete, clean E genes | 6,289 | 52,137 |
| Exact copies removed | 3,580 | 22,670 |
| Distinct sequences after exact deduplication | 2,709 | 29,467 |
| 99%-identity groups | 407 | 1,763 |
| Largest group as share of distinct sequences | 51.4% | 9.7% |
| Sequences removed by 20-per-group cap | 1,588 | 20,615 |
| Final modelling sequences | 1,121 | 8,852 |
| Train / validation / test | 783 / 169 / 169 | 6,152 / 1,351 / 1,349 |
| Test sequences at least 99% identical to nearest training sequence | 95 (56%) | 779 (58%) |

The complete, clean E-gene count is the result of sequence extraction and quality control. The final modelling count is smaller because exact copies are collapsed, near-identical sequences are grouped, and a maximum of 20 distinct sequences is retained per group.

The final India test set contains 41, 67, 41 and 20 sequences for DENV-1 to DENV-4, respectively. The non-India test set contains 422, 460, 297 and 170 sequences. No exact sequence is shared between the train, validation and test partitions. Two non-India test sequences differ from a training sequence only at ambiguous bases.

### 2.3 Redundancy control and group assignment

Exact copies were collapsed before clustering. Distinct sequences were clustered separately by serotype using a centre-based greedy procedure at 99% identity. Single-linkage clustering at the same threshold was rejected because chaining would merge very large components: it joined 82.5% of Indian DENV-2 and 78.2% of Indian DENV-3 into a single component.

To limit domination by a single outbreak or submission cluster, at most 20 distinct sequences were retained per group. Groups, not individual sequence rows, were assigned to training, validation and test sets in a 70/15/15 allocation stratified by serotype. A second temporal evaluation trained on records up to 2021 for India and up to 2022 for the non-India collection, then evaluated later records.

This design reduces near-duplicate leakage. It does not guarantee complete independence by phylogeny, country, laboratory, year or surveillance programme.

### 2.4 Sampling representativeness

The sequence collections are not representative samples of infections or transmission. In India, 2017 contributed 18.3% of records; only 40.2% of records carried a state label; Delhi accounted for 44.8% of state-labelled records; and one institute contributed 18.4% of records. In the non-India collection, Thailand contributed 11.1% of records and 2019 was the most represented year (7.4%). The 29,467 distinct non-India sequences came from 135 countries.

These imbalances are important when interpreting geographic transfer, state-level comparisons and forecasting. The number of sequences from a location is a measure of available sequence submissions, not the incidence of dengue infection in that location.

## 3. Model architecture and training

### 3.1 VQ-VAE sequence representation

Each complete E gene was encoded as a sequence of 371 discrete codes by a vector-quantised autoencoder. The codebook contains 48 entries of dimension 64, and the VQ-VAE has 247,302 parameters. The encoder and quantiser were trained using the training split only.

The discrete representation reduces the sequence length while retaining local sequence information for the downstream classifier. The representation model is a learned compression stage, not a biological alignment method and not a phylogenetic model.

### 3.2 Transformer classifier

The classifier is a Transformer encoder operating on the 371 discrete codes, with a class token used to produce the four-way serotype output. The classifier has 105,508 parameters.

Training used:
- SpecAugment-style masking;
- random input cropping with probability 0.5 and a minimum crop length of 300 nucleotides;
- label smoothing of 0.05;
- AdamW with weight decay 0.01;
- class and group weighting;
- early stopping based on validation loss;
- three independently seeded model runs combined as an ensemble; and
- temperature scaling fitted on the validation set.

The ensemble and temperature calibration are used by the selective prediction rule. Test data are not used to set the calibration temperature or refusal thresholds.

### 3.3 Baselines

Two baselines were evaluated alongside the learned representation and Transformer:

1. **Nearest-neighbour identity lookup:** assigns the label of the most similar training sequence. This is a deliberately simple reference method and is especially important because viral sequence datasets contain strong local sequence similarity.
2. **5-mer logistic regression:** represents each sequence using 5-mer counts and fits a logistic-regression classifier.

A separate grouped genotype/lineage experiment also evaluates a Transformer using 4-mer tokens, logistic regression on 5-mer counts and nearest-neighbour lookup.

### 3.4 Ablation and model-design comparisons

Sixteen model variants were evaluated, changing augmentation and weighting components, depth, width, positional encoding and sequence representation. Comparisons included vector-quantised codes, 4-mer tokens, an order-free bag of codes and a one-dimensional convolutional network. Harder test conditions included 10% and 20% substitutions, 450-bp and 300-bp windows, and test sequences below 98% identity to training data.

India ablation experiments used three seeds and non-India experiments used two. A difference was treated as clear only when it exceeded both one percentage point and twice the spread across seeds. These small seed counts limit the strength of conclusions about modest performance differences.

## 4. Evaluation design

The study used complementary evaluations rather than relying on one random split:

- **Held-out group test:** all sequences from a 99%-identity group remain in one partition.
- **Temporal hold-out:** training is restricted to records up to a specified year, and later records are tested.
- **Cross-dataset transfer:** the India-trained model is applied unchanged to non-India sequences and vice versa.
- **Pooled grouped five-fold cross-validation:** all groups are distributed across five folds; each fold is predicted by a model trained on the other four folds, with a portion of training groups held out for early stopping.
- **Leave-one-group-out analyses:** countries, laboratories or data sources are removed together with every cluster they touch.
- **Input stress tests:** substitutions, truncation, ambiguous bases, shuffled/random inputs and recombinant-like constructions are tested.
- **Negative controls:** real non-dengue envelope genes are presented to the prediction and refusal systems.

For perfect or near-perfect results, exact one-sided 95% upper confidence bounds on the error rate are reported. Bounds are calculated at sequence and group levels. Cluster-bootstrap intervals are also used where applicable. Sequence-level bounds can be optimistic when sequences within a cluster are correlated.

## 5. Serotype assignment results

### 5.1 Held-out group test

The Transformer made no errors on either held-out group test:

| Measure | India | Non-India |
|---|---:|---:|
| Test sequences | 169 | 1,349 |
| Transformer correct | 169/169 | 1,349/1,349 |
| AUC | 1.00 for all serotypes | 1.00 for all serotypes |
| Upper 95% error bound per sequence | 1.76% | 0.22% |
| Upper 95% error bound per group | 4.25% (69 groups) | 0.99% (301 groups) |
| Nearest-neighbour lookup | 100% | 100% |
| 5-mer logistic regression | 88.2% | 100% |
| Transformer/lookup disagreements | 0 | 0 |

The shuffled-label controls achieved 40.1% accuracy in India and 34.4% in the non-India collection. These values are near the majority-class level and provide a check against apparent performance arising solely from memorising test labels.

The zero-error result should be interpreted with its confidence bounds. In particular, the India test contains only 169 sequences and 69 groups, so the observed absence of errors does not imply a zero underlying error rate.

### 5.2 Temporal hold-out

The temporal evaluation was also error-free:

| Dataset | Cut-off year | Training sequences | Later test sequences | Correct |
|---|---:|---:|---:|---:|
| India | 2021 | 674 | 341 | 341/341 |
| Non-India | 2022 | 6,628 | 1,432 | 1,432/1,432 |

Temporal hold-out provides a useful check against simple random-split optimism. It remains affected by the changing composition and submission practices of public sequence databases.

### 5.3 Cross-dataset transfer

Each saved model was applied to the other dataset without retraining, early stopping, recalibration or threshold changes.

| Evaluation | Sequences | Accuracy | Refusal-rule answers | Wrong answers |
|---|---:|---:|---:|---:|
| India-trained model on distinct non-India sequences | 29,467 | 100% | 29,455 (99.96%) | 0 |
| Non-India-trained model on Indian sequences | 1,121 | 100% | 1,121 (100%) | 0 |

For the India-trained model evaluated on non-India sequences, 4,647 sequences (15.8%) had 90–95% identity to their nearest India training sequence, and 12 had 80–85% identity. The refusal rule declined those 12 lower-identity inputs; their unfiltered predictions were also correct. The non-India model answered all Indian sequences.

These tests show transfer within the available public sequence collections. They are not prospective evaluations on newly collected sequences, and they do not establish performance on unrepresented sylvatic strains or new genotypes.

### 5.4 Pooled grouped five-fold cross-validation

All sequences in each dataset were pooled and divided into five folds by 99%-identity group, stratified by serotype.

| Dataset | Method | Sequences | Errors | Groups with error | Upper 95% group-error bound |
|---|---|---:|---:|---:|---:|
| India | VQ codes + Transformer | 1,121 | 0 | 0/407 | 0.73% |
| India | 4-mer tokens | 1,121 | 0 | 0/407 | 0.73% |
| India | Nearest neighbour | 1,121 | 0 | 0/407 | 0.73% |
| Non-India | VQ codes + Transformer | 8,852 | 0 | 0/1,763 | 0.17% |
| Non-India | 4-mer tokens | 8,852 | 1 | 1/1,763 | 0.27% |
| Non-India | Nearest neighbour | 8,852 | 0 | 0/1,763 | 0.17% |

The 4-mer evaluation removes dependence on a learned VQ encoder for the test-fold representation. Its close agreement with the VQ model indicates that the encoder's training-sequence overlap does not explain the zero-error result. Nearest-neighbour lookup remains equally strong.

### 5.5 Interpretation of serotype results

Within the complete E-gene scope and the evaluated collections, serotype assignment is highly separable. The Transformer performs strongly, but nearest-neighbour identity lookup performs just as well in the principal evaluations. The study therefore does not claim that the Transformer improves serotype accuracy over a simple lookup baseline.

A plausible biological explanation is that different serotypes are substantially more divergent from one another than many within-serotype sequences are. In the test collections, more than half of test sequences are at least 99% identical to a training sequence. This makes a strong nearest-neighbour baseline essential.

The contribution supported by these experiments is the careful evaluation framework and the investigation of selective prediction, not a demonstrated neural accuracy gain.

## 6. Refusal rule and out-of-domain evaluation

### 6.1 Nominal refusal rule

The system returns a serotype only when all four conditions hold:

1. calibrated ensemble confidence is at least 0.90;
2. all ensemble members agree;
3. the nearest training sequence has at least 85% identity; and
4. at least 450 bp of the E gene are covered.

Otherwise, the system declines to assign a serotype. The conditions are combined rather than treated as interchangeable signals. Confidence alone is not a reliable test of whether an input belongs to the target domain.

These thresholds were selected for the evaluated datasets and stress tests. They are not universal biological or clinical cut-offs.

### 6.2 Real non-dengue controls

The negative-control collection contained 317 envelope-gene records from eight viruses: Zika, West Nile, Japanese encephalitis, yellow fever, tick-borne encephalitis, St. Louis encephalitis, Usutu and chikungunya E1. Controls were presented as downloaded and after placement into the E-gene frame by local alignment.

The full refusal rule answered none of the 317 controls. Confidence-only and confidence-plus-ensemble-agreement rules answered substantially more controls, showing why model confidence should not be used as the only out-of-domain safeguard.

| Model | Presentation | Confidence only | Confidence + agreement | Full rule |
|---|---|---:|---:|---:|
| India | As given | 186 | 61 | 0 |
| India | E-frame aligned | 177 | 58 | 0 |
| Non-India | As given | 294 | 30 | 0 |
| Non-India | E-frame aligned | 302 | 9 | 0 |

The controls were relatively distant from dengue training sequences, with maximum identity around 0.37–0.38. They demonstrate rejection of these selected non-dengue records, not exhaustive detection of every possible out-of-domain sequence or close evolutionary relative.

### 6.3 Damaged and incomplete inputs

Stress tests included:
- random substitutions from 0% to 30%;
- truncation to windows between 200 and 1,485 bp;
- ambiguous-base perturbations;
- shuffled and random sequences;
- recombinant-like concatenations of two serotypes;
- realistic fragments of 800 bp and 500 bp from different gene regions; and
- a combined case containing substitutions, ambiguous bases and a 600-bp 5′ fragment.

The refusal rule is designed to reduce forced predictions as coverage and similarity decline. It is not fail-safe: the combined worst-case test produced one accepted wrong answer in the non-India analysis.

### 6.4 Mosaic screening

A sequence containing material from two serotypes can pass a global identity threshold when most of the sequence comes from one serotype. To address this, the mosaic check examines overlapping windows:

- window length: 300 aligned positions;
- step size: 100 positions;
- minimum informative bases per valid window: 200;
- at least two valid windows are required;
- valid windows must not indicate more than one serotype; and
- each valid window must meet a minimum identity floor selected on validation data.

The identity floor was selected from a predefined grid to maximise chimera detection while declining no more than 1% of real validation sequences. It was fixed before testing.

Synthetic chimeras were created by replacing 5%, 10%, 20%, 30%, 40% or 50% of a sequence with the corresponding region from another serotype, either at an end or as an inserted segment. The evaluation also included additional substitution damage and combined stress cases.

The mosaic-augmented rule declined all 27,132 tested synthetic chimeras containing at least 20% foreign sequence. The nominal rule without the mosaic check answered 43–45% of those high-foreign-fraction chimeras. The mosaic check did not reduce the number of real sequences answered in the reported test. Foreign fragments of 10% or less could escape detection.

The result is limited to synthetic chimeras generated under the stated design. It does not establish comprehensive detection of natural recombination, short recombinant segments or all forms of contamination. The mosaic check was not rerun on the 317 real non-dengue controls.

## 7. Genotype and major-lineage assignment

### 7.1 Designation source and sequence collection

Genotype and major-lineage labels were taken from the dengue lineage designation table of Hill et al. (2024), based on whole-genome phylogenies. The table contained 12,476 records and was dated 28 July 2023. Indian and non-India primary datasets were first matched to the table by accession. These matches were too few or too uniform for a useful broad evaluation, so a separate GenBank-accessible collection was constructed.

Of 11,944 requested GenBank-style accessions, 11,907 were retrieved, 11,899 passed the serotype audit and 11,535 contained a complete E gene. After exact-duplicate removal and 99%-identity grouping with a maximum of 20 sequences per group, the final dataset contained 3,898 sequences from 96 countries and 837 groups.

| Serotype | Sequences |
|---|---:|
| DENV-1 | 1,301 |
| DENV-2 | 1,376 |
| DENV-3 | 717 |
| DENV-4 | 504 |
| **Total** | **3,898** |

Fifteen genotypes (3,869 sequences in 821 groups) and 37 major lineages (3,387 sequences in 689 groups) met the minimum support criteria. Classes with fewer than 10 sequences or fewer than five independent groups were not scored. Minor lineages were not evaluated.

### 7.2 Grouped five-fold cross-validation

| Task | Method | Evaluated classes | Accuracy | Errors |
|---|---|---:|---:|---:|
| Genotype | Nearest neighbour | 15 | 99.66% | 13 |
| Genotype | 5-mer logistic regression | 15 | 90.44% | 370 |
| Genotype | Transformer, 4-mer tokens | 15 | 56.9–57.4% | 1,648–1,666 |
| Major lineage | Nearest neighbour | 37 | 99.62% | 13 |
| Major lineage | 5-mer logistic regression | 37 | 53.85% | 1,563 |
| Major lineage | Transformer, 4-mer tokens | 37 | 37.6–37.8% | 2,108–2,115 |

Nearest-neighbour genotype errors were all to a neighbouring genotype of the same serotype. Nine of the 13 lineage errors remained within the correct genotype. The weakest reported classes included genotype 1IV (90.7% recall; 86 sequences in 28 groups) and lineage 1I J (92.1% recall; 38 sequences in six groups).

The learned models were markedly weaker than lookup. The study does not support presenting the Transformer as a reliable genotype or lineage classifier.

### 7.3 Leave-one-country-out evaluation

For each held-out country, all its sequences and every 99%-identity cluster touched by those sequences were removed from training. The eight largest countries and India were evaluated. The test included 2,592 sequences.

| Held-out country | Sequences | Clusters removed | Lookup errors | 5-mer logistic-regression errors |
|---|---:|---:|---:|---:|
| Thailand | 990 | 200 | 3 | 646 |
| Vietnam | 331 | 53 | 1 | 1 |
| China | 294 | 135 | 4 | 50 |
| Brazil | 257 | 59 | 0 | 8 |
| Singapore | 205 | 96 | 0 | 27 |
| India | 197 | 83 | 2 | 46 |
| USA | 195 | 46 | 0 | 8 |
| Nicaragua | 123 | 16 | 0 | 0 |
| **Total** | **2,592** |  | **10** | **786** |

The lowest identity between a held-out sequence and the remaining training data was 0.943. No held-out genotype was absent from the remaining training data. This is a country-level generalisation test within represented classes, not evidence for reliable assignment of previously unseen genotypes.

### 7.4 Interpretation

For the available complete E genes and supported classes, nearest-neighbour lookup is a strong genotype and major-lineage baseline. The Transformer and logistic regression perform substantially worse. This suggests that the E-gene sequence similarity structure contains useful fine-grained signal, but the current learned classifiers do not exploit it effectively.

Genotype and lineage labels in the source table derive from whole-genome phylogenies. E-gene-only assignment is therefore an approximation to a label whose original definition may rely on broader genomic evidence. The study does not replace phylogenetic analysis or official lineage designation.

## 8. Indian sequence coverage and epidemiological context

The India analysis compared reported national dengue cases with the number of sequence records and compared state-level case shares with the shares of state-labelled sequences. This is a descriptive comparison, not an incidence estimator.

National reported cases and sequence counts both peaked in 2023, but the relationship varied by year. The five-year case/sequence correlation was 0.77, based on only five annual points. Delhi accounted for 91.3% of state-labelled sequences but 5.2% of reported cases. Uttar Pradesh, West Bengal, Karnataka, Maharashtra and Tamil Nadu together accounted for about 41% of reported cases but only 2.6% of state-labelled sequences. Approximately 60% of records lacked a state label.

This geographic imbalance makes the Indian sequence collection unsuitable for national inference without substantially improved and more representative sampling. Case-reporting completeness also varies by state and year, and the sequence and case datasets have different observation processes.

## 9. Forecasting dominant serotype: negative result

The forecasting analysis combined yearly serotype proportions among deduplicated Indian records with ERA5 climate variables and the Multivariate ENSO Index. Model selection and scoring used nested leave-one-year-out validation across 19 year pairs from 2006–2024.

The selected model used genomic and ENSO features with logistic regression (C = 0.5). It was correct in 73.7% of years, equal to the climatological baseline of always predicting DENV-2 (73.7%) and below the naive flat baseline (78.9%). Persistence scored 68.4%.

The model therefore did not outperform the baseline. Its 2025 projection, which placed DENV-3 slightly ahead of DENV-2, was contradicted by the observed 2025 sequence records (n = 85): DENV-2 68%, DENV-1 24%, DENV-3 8% and DENV-4 0%. DENV-4 was never the dominant serotype in the target series.

This is a negative result. The projections are not recommended for use. The limited number of annual evaluation pairs and the non-representative nature of public sequence submissions further restrict forecasting claims.

## 10. Calibration and interpretability checks

Temperature scaling produced temperatures below one (0.24 for India and 0.25 for the non-India model), sharpening the output distributions. Because the principal held-out results had 100% accuracy, calibration error was zero by construction in those evaluations; these data therefore cannot establish that the confidence estimates are well calibrated on difficult or out-of-domain examples.

Attention maps concentrated on a small number of positions. Attention weights are not, by themselves, an explanation of a model's decision and are treated only as a sanity check.

The VQ-VAE generator was explored by producing sequences through latent-code mixing. Generated sequences were assigned a serotype in 92% of India cases and 88% of non-India cases. They were somewhat less similar to real sequences than real test sequences were, and only 63% of India and 73% of non-India generated candidates were free of stop codons. This generator is exploratory and is not used as a validated biological sequence generator.

## 11. Software, notebooks and reproducibility

### 11.1 Analysis workflow

The study was implemented in Python notebooks with relative paths. The India and non-India folders contain corresponding processing and modelling workflows, with dataset-specific inputs and settings. The manuscript records the following notebook stages:

1. data preparation;
2. model training;
3. evaluation;
4. forecasting and case context;
5. ablation;
6. cross-dataset testing and grouped cross-validation;
7. refusal-rule sensitivity and realistic damage;
8. non-dengue controls and leave-one-group-out testing;
9. mosaic screening;
10. genotype and lineage analysis in the India and non-India datasets; and
11. genotype and lineage evaluation on a diverse GenBank set.

The India and non-India pipelines use matching core code. The India folder additionally contains the epidemiological context and forecasting analysis.

### 11.2 Reproduction requirements

A faithful reproduction requires more than cloning the repository:

- Obtain GenBank records and permitted GISAID data through the appropriate access routes.
- Use the same accession lists and record retrieval dates where available.
- Do not redistribute GISAID sequences or derived data contrary to the applicable terms.
- Preserve the RefSeq accession versions used for E-gene extraction.
- Retain the 99%-identity grouping and group-level split logic.
- Fit model calibration and refusal thresholds on validation data only.
- Keep all test and cross-dataset evaluations untouched during threshold selection.
- Record software versions, random seeds, hardware and any deviations from notebook defaults.
- Preserve failed and abstained predictions, not only successful assignments.

The repository is notebook-centred. A fully reproducible archival release should include a tested dependency lockfile, environment manifest, permitted accession manifests, explicit data provenance and end-to-end execution logs. Restricted source data and trained weights are not redistributed.

### 11.3 Statistical reporting

Exact one-sided 95% upper bounds are reported for zero-error evaluations. Group-level bounds are especially important because sequences within a cluster are correlated. A zero observed error count does not prove a zero population error rate. The manuscript also reports cluster-bootstrap intervals for selected comparisons.

## 12. Limitations and threats to validity

1. **Complete E-gene scope.** The main serotype analysis requires complete E genes. It does not establish performance on short amplicons, partial sequences or other genomic regions.
2. **Public-data sampling bias.** The collections are skewed by year, country, laboratory and data source. India is especially concentrated by state and institution.
3. **Residual dependence.** Grouping at 99% identity reduces near-duplicate leakage but cannot remove all phylogenetic, temporal, laboratory or epidemiological dependence.
4. **Nearest-neighbour parity.** The Transformer does not outperform nearest-neighbour lookup for the principal serotype results. The study does not claim neural superiority.
5. **Genotype/lineage scope.** Only classes meeting minimum sequence and group support were scored. Minor lineages were not tested, and the designation table is based on whole-genome phylogenies.
6. **Learned fine-grained models.** The Transformer and logistic regression perform substantially worse than lookup for genotype and major lineage. They should not be used as preferred assignment methods on the evidence presented.
7. **Finite external transfer.** Cross-dataset tests use public submitter-labelled records. The non-India collection is correlated, and the transfer tests do not establish prospective performance on new surveillance data or unrepresented sylvatic strains.
8. **Label provenance.** Labels are derived from source records. Conflicts and obvious misfiles were audited, but a consistent incorrect source label could remain.
9. **Finite non-dengue controls.** The 317 negative controls cover eight selected viruses and are not an exhaustive out-of-domain benchmark. Their maximum identity to dengue training sequences was only about 0.38.
10. **Synthetic stress tests.** Artificial substitutions, truncations, shuffled sequences and synthetic chimeras do not reproduce all real sequencing errors, contamination or natural recombination.
11. **Mosaic detection limits.** Foreign segments of 10% or less can escape the window-wise mosaic check. The mosaic test was performed on synthetic chimeras and not on the non-dengue controls.
12. **Non-zero failure.** One wrong answer occurred in a combined worst-case damage test. The refusal system is not fail-safe.
13. **Threshold dependence.** Confidence, identity and coverage thresholds were selected for these datasets and must be re-derived for any new application.
14. **Calibration.** Perfect accuracy on the principal tests prevents a meaningful calibration assessment from those test sets.
15. **Forecasting.** The 19-pair evaluation is small and did not beat the climatological baseline. The forecast is not recommended.
16. **Data access and reproducibility.** GISAID data cannot be redistributed; exact reconstruction requires authorised access. The repository does not provide a complete pinned environment or trained weights.
17. **No clinical validation.** No prospective clinical cohort, blinded diagnostic comparison or clinical utility evaluation was performed.

## 13. Conclusions

For complete E genes in the evaluated public collections, DENV serotype assignment is highly separable under group-aware, temporal and cross-dataset evaluation. The Transformer made no observed errors in the principal evaluations, but nearest-neighbour identity lookup achieved the same results. A simple sequence-similarity baseline should therefore be reported in future DENV serotype-classification studies.

The practical value demonstrated by the learned system is its integration with explicit refusal conditions, rather than a proven accuracy advantage. The combined confidence, ensemble, identity and coverage rule rejected all 317 selected real non-dengue controls. A window-wise mosaic check rejected the tested synthetic chimeras containing at least 20% foreign sequence, while its limits on shorter foreign segments and combined damage cases remain important.

For genotype and major-lineage assignment, nearest-neighbour lookup was substantially stronger than the learned models in the evaluated dataset. The current Transformer should not be presented as a reliable fine-grained typing method. The India sequence collection is also too geographically and institutionally concentrated to support national inference or useful dominant-serotype forecasting.

The most defensible contribution is therefore a leakage-aware evaluation of complete E-gene typing, an explicit comparison with simple sequence-similarity methods, and an experimentally assessed abstention framework with clearly documented failure modes. Further work should prioritise prospective external validation, broader out-of-domain data, robust provenance, improved reproducibility and phylogenetically grounded genotype/lineage methods.

## 14. Recommended next steps

1. Establish nearest-neighbour identity lookup as a mandatory reference baseline and compare its runtime, memory use and failure modes with the Transformer.
2. Evaluate on a later, independently collected dataset with accession-level provenance and representation from additional laboratories and regions.
3. Expand out-of-domain controls to closer flavivirus relatives, host sequences, laboratory contaminants and realistic sequencing artefacts.
4. Report coverage-risk curves and group-aware uncertainty intervals for the refusal system.
5. Test the mosaic screen on additional independently sourced sequences and natural recombination candidates; explicitly quantify its sensitivity to short foreign segments.
6. Treat genotype and lineage as a phylogenetic inference problem and compare with curated phylogenetic workflows and current nomenclature.
7. Revisit forecasting only with longer time series, improved geographic sampling, uncertainty estimates and stronger baselines.
8. Pin software dependencies, publish permitted accession manifests and preserve a complete end-to-end execution record.
9. Preserve the Zenodo archive as the citable snapshot; for future versions, verify data-access compliance before creating a new release and corresponding archive.

## 15. Figure inventory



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

## Citation and archive

The project and its associated research artefacts are archived on Zenodo.

**Suggested citation**

Mohanty, O. P. (2026). *DENV E-gene typing and sequence quality control* (Version 1.0.0). Zenodo. [https://doi.org/10.5281/zenodo.25268084](https://doi.org/10.5281/zenodo.25268084)

The DOI identifies the archived record. It should not be interpreted as evidence of peer review, journal acceptance or clinical validation. GISAID sequence data and derived files remain subject to their original access and use restrictions and are not redistributed through this repository.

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
