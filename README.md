# denv-egene-typing

Dengue virus (DENV) **serotype, genotype and lineage assignment from the complete envelope (E) gene**, evaluated with group-level data splits, plus explicit rules for **declining input the system cannot assign reliably**.

Two pipelines with identical code are provided: one on sequences from **India** and one on sequences from **all other countries**.

DOI of the archived release: *to be added after the Zenodo deposit*

## What this repository contains

| Part | What it does |
|---|---|
| Complete E-gene extraction | Cuts the exact RefSeq-length E gene (1,485 bp for DENV-1, 2 and 4; 1,479 bp for DENV-3), checks every serotype label against the sequence, and rejects incomplete, frame-shifted or ambiguous sequences |
| Group-level splitting | Groups sequences at 99% nucleotide identity (centre-based), keeps at most 20 distinct sequences per group, and puts whole groups into training, validation or test. The notebooks assert that no group is split |
| Models | Transformer ensemble on vector-quantised codes or 4-mer tokens, compared with nearest-neighbour lookup and 5-mer logistic regression |
| Evaluation | Held-out groups, temporal hold-out, transfer between the Indian and the world dataset, pooled grouped cross-validation, leave-one-group-out, stress tests, a 16-variant ablation, exact (Clopper-Pearson) error bounds |
| Refusal rule | Answer only if calibrated confidence, ensemble agreement, similarity to the training set and sequence coverage all pass. A window-wise **mosaic check** declines inputs whose parts resemble different serotypes |
| Genotype and lineage | Assignment of genotype and major lineage with published designations, evaluated by grouped cross-validation and leave-one-country-out on a diverse GenBank set |

## Results at a glance

All numbers come from the notebooks in this repository (`results/` in each pipeline folder).

* **Serotype.** No error on held-out groups (India 169/169, world 1,349/1,349), in temporal hold-out, in transfer between the two datasets (India model on 29,467 distinct world sequences; world model on 1,121 Indian sequences), or in grouped cross-validation over 407 Indian and 1,763 world groups. Nearest-neighbour lookup scores the same.
* **Genotype and lineage** (3,898 GenBank sequences, 837 groups, 96 countries). Lookup reaches 99.66% for 15 genotypes and 99.62% for 37 major lineages in grouped cross-validation, and makes 10 errors in 2,592 sequences held out by country. The Transformer reaches about 57% and 38%, and 5-mer logistic regression 90% and 54%.
* **Refusal rule.** Confidence alone answers 70 to 80% of random sequences. The full rule answers none of them, and none of 317 real non-dengue envelope genes.
* **Mosaic check.** None of 27,132 synthetic chimeras with at least 20% sequence from a second serotype is answered (the nominal rule answers 43 to 45% of them), without lowering the share of real sequences answered.

### Limits

* Complete E genes only. Short amplicons and other genes are out of scope.
* The mosaic check does not detect foreign pieces of 10% or less, and the chimeras are synthetic.
* One wrong answer occurred in a combined worst-case damage test (world folder).
* For genotype and lineage, classes with fewer than 10 sequences or 5 independent groups are not scored. The learned models were clearly worse than lookup at that number of classes.
* The Indian public record is small and concentrated in a few years and laboratories.

## Repository layout

```
denv_india_pipeline/   notebooks 01 to 11, India data, forecasting and case-count context
denv_world_pipeline/   notebooks 01 to 10, data from all other countries
```

Each folder has its own `README.md` with the notebook list, the data it expects and the files it writes. The two folders must stay side by side with these names, because the cross-dataset notebooks read from both.

## Data

The repository holds code, notebooks, executed results, small summary tables and the four public RefSeq reference records. It does **not** hold:

| Not included | Why | How to obtain |
|---|---|---|
| GISAID sequences (`data/raw/gisaid_india/`, `data/raw/gisaid_world/`) and every file derived from them (`data/processed/*.npy`) | GISAID terms do not allow redistribution | Download from GISAID EpiArbo with your own access; accession lists are in the archived release |
| GenBank India records and metadata | Re-downloadable | NCBI Virus, dengue, host human, location India; see the India README |
| Genotype and lineage designation table | Third-party table | Downloaded automatically by the notebooks from the public repository of Hill et al. (PLoS Biol 2024); a copy can be placed in `data/raw/lineages/` |
| GenBank records for the genotype and lineage set (`data/raw/lineage_genbank/`) | Re-downloadable | Notebook 11 downloads them by accession, resumable |
| Non-dengue control sequences (`data/raw/controls/`) | Re-downloadable | Notebook 08 (India) and 07 (world) downloads them from NCBI |
| ERA5 and MEI climate files | Large third-party data | Copernicus Climate Data Store and NOAA PSL (India notebook 04 only) |
| Trained weights (`models/*.pt`) | Trained on GISAID-derived data | Retrained by notebooks 02 and 03; weights are available with the archived release |

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install torch numpy pandas scipy scikit-learn biopython matplotlib xarray netCDF4 jupyter
```

1. Put your data in the places listed in each pipeline's README.
2. In both folders run notebooks 01, 02 and 03 in order, from inside the folder.
3. Run the remaining notebooks in the order given in each pipeline's README.
4. Where a notebook downloads from NCBI, set `Entrez.email` to your own address first.

Python 3.10 or newer. A GPU is used when present; an RTX 3050 with 4 GB is enough. Seeds are fixed in every notebook.

## How to cite

Please cite the archived release (DOI above) and the accompanying manuscript once it is available.

## Licence

Code: to be added (MIT is recommended). Data remain under the terms of their original providers.

## Acknowledgements

We gratefully acknowledge all data contributors, i.e., the Authors and their Originating laboratories responsible for obtaining the specimens, and their Submitting laboratories for generating the genetic sequence and metadata and sharing via the GISAID Initiative, on which this work is based. We also thank the submitters of the GenBank records used here, and the authors of the dengue lineage nomenclature whose designation table supplies the genotype and lineage labels.
