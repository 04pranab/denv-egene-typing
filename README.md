# DENV E-gene typing and sequence quality control

**Serotype assignment, genotype/lineage exploration and abstention-aware evaluation for complete dengue-virus envelope genes.**

[India pipeline](denv_india_pipeline/README.md) · [World pipeline](denv_world_pipeline/README.md) · [Full technical report](TECHNICAL_REPORT.md)

This repository evaluates sequence-based dengue virus (DENV) typing from the complete envelope (E) gene. It contains two geographically separated serotype pipelines: an India collection combining GenBank and GISAID records, and a non-India collection built from GISAID EpiArbo records. The project combines reference-guided sequence extraction, duplicate and near-duplicate control, a VQ-VAE representation, a Transformer ensemble, nearest-neighbour and k-mer baselines, group-aware validation, and explicit rules for declining uncertain or out-of-domain inputs.

> **Research prototype, not a clinical diagnostic.** Results apply to the datasets and input scope documented here. They do not establish clinical utility, prospective surveillance performance or safety for patient-level decisions.

## At a glance

| Component | Implementation |
|---|---|
| Target | DENV-1, DENV-2, DENV-3 and DENV-4 |
| Sequence region | Complete E gene: 1,485 bp for DENV-1/2/4; 1,479 bp for DENV-3 |
| Geographic design | Separate India and non-India collections, plus reciprocal transfer tests |
| Representation | 1D convolutional VQ-VAE; 48-code, 64-dimensional codebook; 1,485 bases compressed to 371 codes |
| Serotype model | Three-seed Transformer ensemble; 2 layers, 4 attention heads, 64-dimensional model, 105,508 parameters/member |
| Baselines | Nearest-neighbour sequence identity and 5-mer logistic regression |
| Abstention | Calibrated confidence, nearest-training identity and coverage gates, plus a sliding-window mosaic screen |
| Fine-grained task | Genotype and major-lineage evaluation on 3,898 GenBank sequences from 96 countries |

## Main results

- Held-out group test: India 169/169 correct; world 1,349/1,349 correct.
- Cross-dataset transfer: India-trained model, 29,467/29,467 non-India sequences correct; world-trained model, 1,121/1,121 Indian sequences correct.
- Five-fold grouped cross-validation: zero VQ-classifier errors across 407 India groups and 1,763 world groups.
- Negative controls: the full refusal rule answers 0/317 non-dengue envelope controls.
- Synthetic mosaic tests: the mosaic-augmented rule declines 4,732 India and 22,400 world chimeras with at least 20% foreign sequence.
- Genotype/lineage: nearest-neighbour lookup reaches 99.66% genotype accuracy and 99.62% major-lineage accuracy; the learned Transformer is substantially weaker.
- Epidemiological forecasting: the India analysis does not outperform its climatological comparator.

**Important interpretation:** nearest-neighbour lookup matches the neural model on the main serotype evaluations. The current evidence does not establish a deep-learning advantage for serotyping. For genotype and lineage, nearest-neighbour lookup clearly outperforms the learned models.

## Dataset accounting

| Collection | Labelled records | Complete E genes | Distinct before cap | Final sequences | Groups | Test |
|---|---:|---:|---:|---:|---:|---:|
| India | 12,387 | 1,121 | 1,121 | 1,121 | 407 | 169 |
| World, India excluded | 62,410 | 52,137 | 29,467 | 8,852 | 1,763 | 1,349 |

The world preprocessing report records 69,656 downloaded records, including 7,211 India records excluded from the non-India collection. The final modelling sets use a 99%-identity grouping procedure, a maximum of 20 retained distinct sequences per group and group-level 70/15/15 train/validation/test splits.

## Selected figures

### India pipeline

![India serotype classifier evaluation](denv_india_pipeline/results/confusion_and_roc_test.png)

![India grouped cross-validation](denv_india_pipeline/results/grouped_cv.png)

![India identity gap](denv_india_pipeline/results/identity_gap.png)

![India mosaic quality-control experiment](denv_india_pipeline/results/mosaic_check.png)

![India realistic degradation experiment](denv_india_pipeline/results/realistic_degradation.png)

![India ablation hard tests](denv_india_pipeline/results/ablation/ablation_hard_tests.png)

### World pipeline

![World serotype classifier evaluation](denv_world_pipeline/results/confusion_and_roc_test.png)

![World grouped cross-validation](denv_world_pipeline/results/grouped_cv.png)

![World mosaic quality-control experiment](denv_world_pipeline/results/mosaic_check.png)

![World realistic degradation experiment](denv_world_pipeline/results/realistic_degradation.png)

### Representation and fine-grained assignment

![VQ-VAE codebook PCA and usage](denv_india_pipeline/results/pca_and_codebook_usage.png)

![Classifier embedding projection](denv_india_pipeline/results/tsne_classifier_embeddings.png)

![Attention attribution](denv_india_pipeline/results/attention_attribution.png)

![Genotype and lineage confusion](denv_india_pipeline/results/lineage_genotype_confusion.png)

The technical report includes an inventory of all 46 committed PNG figures, including the world-pipeline counterparts and India-only epidemiological figures.

## Repository structure

~~~text
.
├── README.md
├── TECHNICAL_REPORT.md
├── LICENSE
├── denv_india_pipeline/
│   ├── README.md
│   ├── 01_preprocessing.ipynb ... 11_genotype_and_lineage_diverse_genbank.ipynb
│   ├── data/
│   └── results/
└── denv_world_pipeline/
    ├── README.md
    ├── 01_preprocessing.ipynb ... 10_genotype_and_lineage_diverse_genbank.ipynb
    ├── data/
    └── results/
~~~

The notebooks are the executable implementation; the repository currently has no standalone Python source modules. Keep the two pipeline directories as siblings because cross-dataset notebooks read from both.

## Quick start

Python 3.10 or newer is required. Principal packages are PyTorch, NumPy, pandas, SciPy, scikit-learn, Biopython, Matplotlib and Jupyter. The India forecasting notebook additionally uses xarray and netCDF4. CUDA is optional.

~~~bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install torch numpy pandas scipy scikit-learn biopython matplotlib jupyter xarray netCDF4
jupyter lab
~~~

1. Read the relevant pipeline README.
2. Obtain GISAID EpiArbo files through your own authorised account and follow the applicable terms.
3. Place input files in the exact folders described by that pipeline README.
4. Open Jupyter from the selected pipeline directory.
5. Run preprocessing, VQ-VAE encoding and classifier training first, in that order.
6. For NCBI downloads, set Bio.Entrez.email to your own contact address in the relevant notebook.
7. Keep both pipeline folders side by side for transfer experiments.

The saved outputs represent a recorded run. Reproduction requires the corresponding source datasets and software environment. GISAID sequences, their derived sequence arrays and trained model weights are intentionally not redistributed.

## Data access and responsible use

- GISAID EpiArbo: access requires an authorised account and compliance with current data-use and acknowledgement terms. GISAID sequences and derived files are excluded from this repository.
- NCBI GenBank and RefSeq: public accession-based records are used for reference sequences and the genotype/lineage evaluation. Follow NCBI usage guidance and identify your Entrez requests.
- Climate context: the India forecasting notebook uses ERA5 and the Multivariate ENSO Index alongside public case-count, census and seroprevalence tables.

## Limitations

- Complete E genes only; short amplicons and other genomic regions are not established use cases.
- Zero observed errors do not imply zero true-world error.
- The nearest-neighbour baseline matches the neural model on serotype assignment; a neural advantage is unproven.
- Mosaic tests use synthetic chimeras. Small foreign segments and natural recombination are not comprehensively detected.
- The world combined-damage experiment contains one accepted wrong answer.
- Genotype/lineage learned models underperform nearest-neighbour lookup.
- Epidemiological forecasting does not beat its climatological comparator.
- This is not a validated diagnostic, clinical decision-support system or substitute for phylogenetic analysis and expert review.

## Technical report and citation

See [TECHNICAL_REPORT.md](TECHNICAL_REPORT.md) for methodology, architecture, data accounting, quantitative results, validation design, limitations and all figure references.

A DOI has not yet been assigned. After a Zenodo archive is created, add its DOI here and cite the manuscript separately if one is prepared. Do not describe this repository as a peer-reviewed publication.

## Acknowledgements

We acknowledge the authors, originating laboratories and submitting laboratories who generated and shared sequence records through GISAID and GenBank, and the maintainers of the public reference and nomenclature resources used in this work. Data contributors retain the rights and attribution conditions defined by their respective providers.
