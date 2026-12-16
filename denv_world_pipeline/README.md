# World pipeline

[![Dataset](https://img.shields.io/badge/dataset-Non--India%20global-2364AA)](README.md) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25268542.svg)](https://doi.org/10.5281/zenodo.25268542) [![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![Pipeline](https://img.shields.io/badge/pipeline-DENV%20E--gene-blue)](../TECHNICAL_REPORT.md)

This directory contains the non-India complete E-gene serotyping workflow and associated cross-dataset, robustness, negative-control, mosaic and genotype/lineage analyses. Run notebooks from this directory.

**Project author:** [Om Pranab Mohanty](https://orcid.org/0009-0002-1773-971X)  \n**Archived release:** [Zenodo DOI: 10.5281/zenodo.25268542](https://doi.org/10.5281/zenodo.25268542)

## Scope and workflow

The serotype collection is built from GISAID EpiArbo records after removing records from India. The target is the complete dengue envelope (E) gene: 1,485 bp for DENV-1, DENV-2 and DENV-4, and 1,479 bp for DENV-3. Inputs are padded to 1,485 positions.

The workflow performs reference-guided extraction and label auditing, exact duplicate removal, 99%-identity grouping, a maximum of 20 retained sequences per group and a 70/15/15 group-level split. A VQ-VAE produces 371 discrete codes per E gene; a three-member Transformer ensemble predicts the four serotypes. Nearest-neighbour and k-mer baselines are retained as essential comparators.

## Notebook guide

| Notebook | Purpose |
|---|---|
| 01_preprocessing.ipynb | Load global GISAID data, remove India records, audit labels, extract complete E genes, deduplicate, cluster and split groups |
| 02_vqvae_generation.ipynb | Train the VQ-VAE representation and generate exploratory synthetic candidates |
| 03_classifier_transformer.ipynb | Train/calibrate the serotype ensemble, compare baselines and evaluate held-out/temporal tests |
| 04_ablation_study.ipynb | Compare 16 model/training variants and harder synthetic tests |
| 05_cross_dataset_and_grouped_cv.ipynb | Evaluate world-to-India transfer and five-fold grouped cross-validation |
| 06_refusal_sensitivity_and_realistic_damage.ipynb | Evaluate threshold sensitivity and damaged/partial sequences |
| 07_negative_controls_and_leave_one_group_out.ipynb | Test non-dengue envelope controls and hold out countries |
| 08_mosaic_check_for_refusal_rule.ipynb | Evaluate the sliding-window mosaic screen |
| 09_genotype_and_lineage_assignment.ipynb | Attempt matching the world GISAID set to public designations; label coverage is limited |
| 10_genotype_and_lineage_diverse_genbank.ipynb | Build and evaluate the diverse GenBank genotype/lineage collection; shared with the India pipeline |

Run notebooks 01, 02 and 03 first. Later notebooks depend on their outputs. Notebook 05 requires the sibling India pipeline to be preprocessed. Notebook 10 downloads GenBank records in resumable batches; run the shared analysis once. Notebook numbering differs from the India pipeline because this folder has no epidemiological forecasting notebook.

## Expected inputs

~~~text
data/raw/
  gisaid_world/   GISAID EpiArbo FASTA files from outside India
  reference/      Four RefSeq GenBank records (included)
~~~

Records from India are removed automatically during preprocessing. GISAID input files and derived sequence arrays are intentionally excluded from version control. Obtain files through your own authorised GISAID access and follow current data-use and acknowledgement requirements. NCBI downloads require Bio.Entrez.email to be set to your own contact address.

## Recorded dataset and results

| Quantity | Value |
|---|---:|
| GISAID records downloaded | 69,656 |
| India records excluded | 7,211 |
| Labelled records entering processing | 62,410 |
| Complete E genes | 52,137 |
| Distinct complete E genes before group cap | 29,467 |
| Final sequences after group cap | 8,852 |
| 99%-identity groups | 1,763 |
| Train / validation / test | 6,152 / 1,351 / 1,349 |
| Held-out serotype test | 1,349/1,349 correct |
| World model on India sequences | 1,121/1,121 correct |
| Grouped five-fold VQ evaluation | 0 errors across 1,763 groups |
| Non-dengue envelope controls answered by full rule | 0/317 |
| Synthetic chimeras with at least 20% foreign sequence declined by mosaic rule | 22,400 |

Nearest-neighbour lookup matches the reported serotype performance. The world combined-damage experiment includes one accepted wrong answer, so the refusal mechanism is not fail-safe.

## Representative figures

These figures provide a visual entry point to the non-India workflow. The [technical report](../TECHNICAL_REPORT.md) contains the full set of India and world figures.

![World held-out serotype evaluation](results/confusion_and_roc_test.png)

![World grouped cross-validation](results/grouped_cv.png)

![World abstention and mosaic screening](results/mosaic_check.png)

![World model calibration](results/calibration_reliability.png)

![World genotype and lineage evaluation](results/lineage_genotype_confusion.png)

## Runtime and dependencies

Python 3.10 or newer; PyTorch, NumPy, pandas, SciPy, scikit-learn, Biopython, Matplotlib and Jupyter. CUDA is optional. Preprocessing is CPU-intensive because it extracts E genes from tens of thousands of sequences. The recorded model runs used an NVIDIA RTX 3050 Laptop GPU.

~~~bash
python -m venv .venv
source .venv/bin/activate
python -m pip install torch numpy pandas scipy scikit-learn biopython matplotlib jupyter
jupyter lab
~~~

Open Jupyter from this directory and preserve notebook order/settings for reproducibility. Keep this folder beside denv_india_pipeline/. Full methodology, results and limitations are in the repository-level [technical report](../TECHNICAL_REPORT.md).

## Limitations

- Research prototype only; not a clinical diagnostic.
- Complete E-gene scope; short amplicons and other genomic regions are not established use cases.
- GISAID data and trained weights are not redistributed.
- Zero observed errors do not establish zero population error.
- One wrong answer is accepted in the combined world damage test.
- Synthetic mosaic tests do not establish comprehensive natural recombination detection.
- Fine-grained genotype/lineage Transformer results are poor relative to nearest-neighbour lookup.
