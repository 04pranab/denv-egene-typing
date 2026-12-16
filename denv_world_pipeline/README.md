# World pipeline

Complete E-gene typing for dengue sequences from all countries except India: serotype, genotype and lineage, with group-level evaluation and rules for declining unreliable input. Notebooks 01 to 10, run from inside this folder.

The code is identical to `../denv_india_pipeline/`. The only differences are the dataset switch in notebook 01 (`DATASET = "world"`), the input data, the notebook numbering, and the absence of the forecasting notebook.

## Notebooks

| # | Notebook | What it does | Main outputs in `results/` |
|---|---|---|---|
| 01 | `01_preprocessing.ipynb` | Pools GISAID world records (Indian records removed), audits serotype labels, cuts the exact complete E gene, removes exact copies, groups at 99% identity, caps 20 distinct sequences per group, splits whole groups 70/15/15, and exports every distinct sequence for the India model | `data/processed/data_accounting.csv`, `data/processed/for_india_model/` |
| 02 | `02_vqvae_generation.ipynb` | VQ-VAE that compresses each E gene to about 370 codes; exploratory sequence generator | `generated_*`, `tsne_vqvae_codebook.png` |
| 03 | `03_classifier_transformer.ipynb` | Transformer ensemble (3 seeds), temperature scaling, refusal rule, held-out test, temporal hold-out, lookup and 5-mer baselines, stress tests | `classifier_eval_report.json`, `confusion_and_roc_test.png`, `stress_tests.png` |
| 04 | `04_ablation_study.ipynb` | 16-variant ablation, baselines on hard tests, learning curve, ensemble size, parts of the refusal rule | `ablation/` |
| 05 | `05_cross_dataset_and_grouped_cv.ipynb` | Tests the saved world model on Indian sequences without retraining, and pooled grouped 5-fold cross-validation | `cross_dataset_and_cv_report.json`, `grouped_cv.png` |
| 06 | `06_refusal_sensitivity_and_realistic_damage.ipynb` | 75-setting grid over the refusal thresholds, ambiguous bases, fragments, clipped ends, a combined damage case | `refusal_threshold_grid.*`, `realistic_degradation.*` |
| 07 | `07_negative_controls_and_leave_one_group_out.ipynb` | Real envelope genes of eight other viruses fed to the ensemble; leave-one-country-out testing | `negative_controls_*.csv`, `leave_one_group_out.*` |
| 08 | `08_mosaic_check_for_refusal_rule.ipynb` | Window-wise mosaic check, tuned on validation chimeras and tested once on test chimeras; cost on real sequences | `mosaic_*.csv`, `mosaic_check.png` |
| 09 | `09_genotype_and_lineage_assignment.ipynb` | Matches this folder's sequences to the public designations. Too few match (GISAID records are almost absent from the table), so it stops with a message | `lineage_report.json` |
| 10 | `10_genotype_and_lineage_diverse_genbank.ipynb` | Genotype and lineage on a diverse set of GenBank sequences from 96 countries. **Run once**: the copy in the India folder is identical | `lineage_*` |

### Numbering note

The notebook text refers to the numbering of the India folder. Here the files are numbered one lower from the ablation onward, because there is no forecasting notebook.

| In the notebook text | File in this folder |
|---|---|
| notebook 05 (ablation) | `04_ablation_study.ipynb` |
| notebook 06 (cross-dataset) | `05_cross_dataset_and_grouped_cv.ipynb` |
| notebook 07 (refusal sensitivity) | `06_refusal_sensitivity_and_realistic_damage.ipynb` |
| notebook 08 (controls, leave-one-group-out) | `07_negative_controls_and_leave_one_group_out.ipynb` |
| notebook 09 (mosaic check) | `08_mosaic_check_for_refusal_rule.ipynb` |
| notebook 10 (genotype, lineage) | `09_genotype_and_lineage_assignment.ipynb` |
| notebook 11 (diverse GenBank) | `10_genotype_and_lineage_diverse_genbank.ipynb` |

Run 01, 02, 03 first, in order. The later notebooks need the outputs of 01 to 03. Notebook 05 needs the India folder to sit next to this one, with notebook 01 run in both.

## Data this folder expects

```
data/raw/
  gisaid_world/        GISAID EpiArbo downloads, any file names, sub-folders allowed
  reference/           the four RefSeq GenBank records (included in the repository)
```

Folders created by the notebooks: `data/raw/controls/`, `data/raw/lineages/`, `data/raw/lineage_genbank/`, `data/processed/`, `models/`, `generated/`, `results/`.

Records from India that appear in the world files are removed automatically; they belong to the India folder. After notebook 01, copy `data/processed/for_india_model/*` into `../denv_india_pipeline/data/processed/` for the external test of the India model.

GISAID sequences and everything derived from them are not stored in the repository (see `.gitignore`).

## Runtime and requirements

Python 3.10 or newer with `torch`, `numpy`, `pandas`, `scipy`, `scikit-learn`, `biopython` and `matplotlib`. A GPU is used when present. Notebook 01 is CPU-bound (E-gene extraction for tens of thousands of sequences takes 10 to 20 minutes). Set `Entrez.email` in the notebooks that download from NCBI (07 and 10).

## Key numbers from this folder

| Quantity | Value |
|---|---|
| Records read / complete E genes / distinct sequences | 69,656 / 52,137 / 29,467 (135 countries) |
| Sequences after the cap per group | 8,852 in 1,763 groups (train 6,152, validation 1,351, test 1,349) |
| Test accuracy, held-out groups | 1,349/1,349 |
| World model on 1,121 Indian sequences | 0 errors |
| Grouped 5-fold cross-validation | no error for the Transformer; exact 95% upper bound 0.17% per group |
| Leave-one-country-out (10 countries, 5,668 sequences) | 0 errors for the Transformer, 4-mer and lookup models; upper bound 0.05% |
| Real non-dengue controls answered by the full rule | 0 of 317 |
| Chimeras with at least 20% foreign sequence answered | 0 of 22,400 with the mosaic check |
