# India pipeline

[![Dataset](https://img.shields.io/badge/dataset-India-138A72)](README.md) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25268542.svg)](https://doi.org/10.5281/zenodo.25268542) [![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![Pipeline](https://img.shields.io/badge/pipeline-DENV%20E--gene-blue)](../TECHNICAL_REPORT.md)

This directory contains the India-specific complete E-gene serotyping workflow, robustness experiments, India epidemiological context analysis and shared GenBank genotype/lineage evaluation. Run notebooks from this directory.

**Project author:** [Om Pranab Mohanty](https://orcid.org/0009-0002-1773-971X)  \n**Archived release:** [Zenodo DOI: 10.5281/zenodo.25268542](https://doi.org/10.5281/zenodo.25268542)

## Scope and workflow

The serotype collection pools India GenBank and GISAID EpiArbo records. The target is the complete dengue envelope (E) gene: 1,485 bp for DENV-1, DENV-2 and DENV-4, and 1,479 bp for DENV-3. Inputs are padded to 1,485 positions.

The workflow performs reference-guided extraction, label auditing, exact duplicate removal, 99%-identity grouping and a 70/15/15 group-level split. It trains a VQ-VAE encoder and a three-member Transformer ensemble, then evaluates nearest-neighbour and k-mer baselines, transfer to the non-India collection, abstention, negative controls and synthetic mosaic tests.

## Notebook guide

| Notebook | Purpose |
|---|---|
| 01_preprocessing.ipynb | Load GenBank/GISAID India data, audit labels, extract complete E genes, deduplicate, cluster and split groups |
| 02_vqvae_generation.ipynb | Train EMA VQ-VAE, compress E genes to 371 discrete codes, inspect reconstruction and generate exploratory synthetic candidates |
| 03_classifier_transformer.ipynb | Train the serotype ensemble, calibrate on validation data, compare baselines and evaluate held-out/temporal tests |
| 04_epidemiological_forecasting.ipynb | Explore yearly serotype shares, climate covariates and reported case-count context; saved evaluation does not beat the climatological comparator |
| 05_ablation_study.ipynb | Compare 16 model/training variants and robustness on harder synthetic tests |
| 06_cross_dataset_and_grouped_cv.ipynb | Evaluate India-to-world transfer and five-fold grouped cross-validation |
| 07_refusal_sensitivity_and_realistic_damage.ipynb | Examine 75 refusal-threshold settings and sequence degradation scenarios |
| 08_negative_controls_and_leave_one_group_out.ipynb | Test non-dengue envelope controls and hold out data sources/laboratories |
| 09_mosaic_check_for_refusal_rule.ipynb | Evaluate a sliding-window mosaic screen on synthetic chimeras and real-sequence cost |
| 10_genotype_and_lineage_assignment.ipynb | Match India sequences to public genotype/lineage designations; support is insufficient for broad fine-grained claims |
| 11_genotype_and_lineage_diverse_genbank.ipynb | Build and evaluate a diverse GenBank genotype/lineage collection; main fine-grained evaluation |

Run notebooks 01, 02 and 03 first. Later notebooks depend on their outputs. Notebook 06 also requires the sibling world pipeline to be preprocessed. Notebook 11 downloads GenBank records in resumable batches and should be run once; its copy in the world folder is the same shared analysis.

## Expected inputs

~~~text
data/raw/
  gisaid_india/              GISAID EpiArbo India FASTA files
  sequences_india_full.fasta GenBank India sequences
  metadata_india_full.tsv    Accession and serotype metadata
  metadata_india.tsv         Additional date/state/institution metadata
  reference/                 Four RefSeq GenBank records (included)
  clinical/                  Case-count, census and seroprevalence tables
  climate/                   ERA5 and MEI files for notebook 04
~~~

GISAID input files and derived sequence arrays are intentionally excluded from version control. Obtain them through your own authorised GISAID access and follow current data-use and acknowledgement requirements. NCBI downloads require Bio.Entrez.email to be set to your own contact address.

## Recorded dataset and results

| Quantity | Value |
|---|---:|
| Labelled input records | 12,387 |
| Complete, clean E genes | 6,289 |
| Distinct sequences after exact deduplication | 2,709 |
| Final sequences after 20-per-group cap | 1,121 |
| Final 99%-identity groups | 407 |
| Train / validation / test | 783 / 169 / 169 |
| Held-out serotype test | 169/169 correct |
| India model on non-India distinct sequences | 29,467/29,467 correct |
| Grouped five-fold VQ evaluation | 0 errors across 407 groups |
| Non-dengue envelope controls answered by full rule | 0/317 |
| Synthetic chimeras with at least 20% foreign sequence declined by mosaic rule | 4,732 |

Nearest-neighbour lookup also reaches 100% on the reported serotype tests. The evidence does not demonstrate a deep-learning advantage over sequence-identity lookup. The saved forecasting evaluation contains 19 prediction pairs and does not beat the climatological baseline.

## Representative figures

These figures provide a visual entry point to the India workflow. The [technical report](../TECHNICAL_REPORT.md) contains the full set of India and world figures.

![India held-out serotype evaluation](results/confusion_and_roc_test.png)

![India grouped cross-validation](results/grouped_cv.png)

![India abstention and mosaic screening](results/mosaic_check.png)

![India model calibration](results/calibration_reliability.png)

![India genotype and lineage evaluation](results/lineage_genotype_confusion.png)

## Runtime and dependencies

Python 3.10 or newer; PyTorch, NumPy, pandas, SciPy, scikit-learn, Biopython, Matplotlib and Jupyter. Notebook 04 additionally uses xarray and netCDF4. CUDA is optional. The recorded training run used an NVIDIA RTX 3050 Laptop GPU.

~~~bash
python -m venv .venv
source .venv/bin/activate
python -m pip install torch numpy pandas scipy scikit-learn biopython matplotlib jupyter xarray netCDF4
jupyter lab
~~~

Open Jupyter from this directory and preserve notebook order/settings when reproducing saved outputs. Full methodology, numerical results and caveats are in the repository-level [technical report](../TECHNICAL_REPORT.md).

## Limitations

- Research prototype only; not a clinical diagnostic or patient-level decision tool.
- Complete E-gene scope; short amplicons and other genomic regions are not established use cases.
- GISAID data and trained weights are not redistributed.
- Zero observed errors do not establish zero population error.
- The world combined-damage experiment contains one accepted wrong answer.
- Synthetic mosaic tests do not prove detection of natural recombination.
- Genotype/lineage learned models are markedly weaker than nearest-neighbour lookup.
- Epidemiological forecasting does not outperform its climatological comparator.
