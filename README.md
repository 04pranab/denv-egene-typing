# DENV E-gene typing and sequence quality control

[![Version](https://img.shields.io/badge/version-1.0.1-blue)](https://github.com/04pranab/denv-egene-typing/releases) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25268542.svg)](https://doi.org/10.5281/zenodo.25268542) [![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/) [![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange?logo=jupyter&logoColor=white)](https://jupyter.org/) [![Research](https://img.shields.io/badge/status-research%20prototype-informational)](TECHNICAL_REPORT.md)

**Serotype assignment, genotype/lineage exploration and abstention-aware evaluation for complete dengue-virus envelope genes.**

**Project author:** [Om Pranab Mohanty](https://orcid.org/0009-0002-1773-971X)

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

| Collection | Labelled records | Complete clean E genes | Distinct after exact deduplication | Final sequences | Groups | Test |
|---|---:|---:|---:|---:|---:|---:|
| India | 12,387 | 6,289 | 2,709 | 1,121 | 407 | 169 |
| World, India excluded | 62,410 | 52,137 | 29,467 | 8,852 | 1,763 | 1,349 |

The world preprocessing report records 69,656 downloaded records, including 7,211 India records excluded from the non-India collection. The final modelling sets use a 99%-identity grouping procedure, a maximum of 20 retained distinct sequences per group and group-level 70/15/15 train/validation/test splits.

## Figures and visual results

The complete figure collection is maintained in the [technical report](TECHNICAL_REPORT.md), which embeds all 46 committed PNG figures. Pipeline-specific representative figures are shown in the corresponding [India README](denv_india_pipeline/README.md) and [world README](denv_world_pipeline/README.md). The main README is intentionally kept text-first for a concise project overview.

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

## Citation and archival record

The software release is archived on Zenodo and can be cited using its version-specific DOI:

- **Zenodo record:** [10.5281/zenodo.25268542](https://doi.org/10.5281/zenodo.25268542)
- **Record page:** [zenodo.org/records/25268542](https://zenodo.org/records/25268542)
- **Author:** [Om Pranab Mohanty](https://orcid.org/0009-0002-1773-971X)

For citation metadata, see [CITATION.cff](CITATION.cff). For Zenodo GitHub integration metadata, see [.zenodo.json](.zenodo.json).

See [TECHNICAL_REPORT.md](TECHNICAL_REPORT.md) for methodology, architecture, data accounting, quantitative results, validation design, limitations and all figure references.

## Acknowledgements

This work was carried out through an academic collaboration involving the **Sri Sathya Sai Institute of Higher Learning (SSSIHL)** and the **Manipal Academy of Higher Education (MAHE)**, through its **Manipal Institute of Virology (MIV)**. The **Center for Excellence in Mathematical Biology (CEMB), SSSIHL**, served as the coordinating centre for the collaboration. We acknowledge **Dr. Krishna Kiran Vamsi Dasu**, Coordinator of CEMB, for coordinating the collaboration and supporting the work.

We gratefully acknowledge **Mr. Prasad Varamballi** and **Mr. Ujwal Shetty** of MIV, MAHE, for their data support and domain-related assistance. The computational modelling and development of the project’s machine-learning framework were undertaken by the student research team at SSSIHL.

**Student research team**
- **Om Pranab Mohanty** — Fourth-year B.S. (Hons. with Research) student in Mathematical Sciences and Computing, SSSIHL.
- **Sai Shivam** — Third-year B.S. student in AI and Computational Biology, SSSIHL.

We also acknowledge the authors, originating laboratories and submitting laboratories who generated and shared sequence records through GISAID and GenBank, and the maintainers of the public reference and nomenclature resources used in this work. Data contributors retain the rights and attribution conditions defined by their respective providers.
