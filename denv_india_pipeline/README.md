# India pipeline

Complete E-gene typing for dengue sequences from India: serotype, genotype and lineage, with group-level evaluation and rules for declining unreliable input. Notebooks 01 to 11, run from inside this folder.

The code is identical to `../denv_world_pipeline/`. The only differences are the dataset switch in notebook 01 (`DATASET = "india"`), the input data, and notebook 04, which exists only here.

## Notebooks

| # | Notebook | What it does | Main outputs in `results/` |
|---|---|---|---|
| 01 | `01_preprocessing.ipynb` | Pools GenBank and GISAID India records, audits serotype labels against the four RefSeq E genes, cuts the exact complete E gene, removes exact copies, groups at 99% identity, caps 20 distinct sequences per group, splits whole groups 70/15/15 | `data/processed/data_accounting.csv`, `preprocessing_report.json` |
| 02 | `02_vqvae_generation.ipynb` | VQ-VAE that compresses each E gene to about 370 codes; exploratory sequence generator with a realism check | `generated_*`, `tsne_vqvae_codebook.png` |
| 03 | `03_classifier_transformer.ipynb` | Transformer ensemble (3 seeds), temperature scaling, refusal rule, held-out test, temporal hold-out, external validation on world sequences, lookup and 5-mer baselines, stress tests | `classifier_eval_report.json`, `confusion_and_roc_test.png`, `stress_tests.png`, `identity_gap.png` |
| 04 | `04_epidemiological_forecasting.ipynb` | Yearly serotype shares with climate features, nested validation of next-year dominant serotype, and a comparison of sequencing coverage with reported case counts | `trend_model_evaluation.json`, `case_context_*.csv`, `yearly_serotype_share.png` |
| 05 | `05_ablation_study.ipynb` | 16-variant ablation, nearest-neighbour and k-mer baselines on hard tests, learning curve, ensemble size, what each part of the refusal rule adds | `ablation/` |
| 06 | `06_cross_dataset_and_grouped_cv.ipynb` | Tests the saved India model on the world dataset without retraining, and pooled grouped 5-fold cross-validation over all groups | `cross_dataset_and_cv_report.json`, `grouped_cv.png` |
| 07 | `07_refusal_sensitivity_and_realistic_damage.ipynb` | 75-setting grid over the three refusal thresholds, ambiguous bases, 5'/middle/3' fragments, clipped ends, a combined damage case, group-level error bound | `refusal_threshold_grid.*`, `realistic_degradation.*` |
| 08 | `08_negative_controls_and_leave_one_group_out.ipynb` | Real envelope genes of eight other flaviviruses and alphaviruses fed to the ensemble; leave-one-laboratory/source-out testing | `negative_controls_*.csv`, `leave_one_group_out.*` |
| 09 | `09_mosaic_check_for_refusal_rule.ipynb` | Window-wise mosaic check, tuned on validation chimeras and tested once on test chimeras; cost on real sequences; comparison with an identity cut-off of 0.95 | `mosaic_*.csv`, `mosaic_check.png` |
| 10 | `10_genotype_and_lineage_assignment.ipynb` | Matches this folder's sequences to the public genotype and lineage designations and evaluates what can be evaluated | `lineage_*` |
| 11 | `11_genotype_and_lineage_diverse_genbank.ipynb` | Genotype and lineage on a diverse set of GenBank sequences from 96 countries: download, E-gene extraction, grouping, grouped cross-validation, leave-one-country-out. **Run once**: the copy in the world folder is identical | `lineage_*` |

Run 01, 02, 03 first, in order. Notebooks 04 to 10 need the outputs of 01 to 03. Notebook 06 needs the world folder to sit next to this one and notebook 01 to have been run in both.

## Data this folder expects

```
data/raw/
  gisaid_india/        GISAID EpiArbo downloads, one file per serotype (any file names)
  sequences_india_full.fasta, metadata_india.tsv, metadata_india_full.tsv
                       GenBank dengue records from India (NCBI Virus download)
  reference/           the four RefSeq GenBank records (included in the repository)
  (one more folder)    small CSV tables of reported case counts, census population and
                       serosurveys (notebook 04 only); these small tables are committed
  climate/             ERA5 monthly means and the MEI index (notebook 04 only)
```

Folders created by the notebooks: `data/raw/controls/`, `data/raw/lineages/`, `data/raw/lineage_genbank/`, `data/processed/`, `models/`, `generated/`, `results/`.

For the external test of the India model on world sequences, run notebook 01 in the world folder first and copy `../denv_world_pipeline/data/processed/for_india_model/*` into `data/processed/`.

GISAID sequences and everything derived from them are not stored in the repository (see `.gitignore`).

## Runtime and requirements

Python 3.10 or newer with `torch`, `numpy`, `pandas`, `scipy`, `scikit-learn`, `biopython`, `matplotlib`, `xarray` and `netCDF4`. A GPU is used when present. Indicative times on an RTX 3050: notebooks 02 and 03 together tens of minutes; notebook 11 about 10 to 20 minutes of download, 10 minutes of E-gene extraction and 30 to 60 minutes of Transformer folds. Set `Entrez.email` in notebooks that download from NCBI (08 and 11).

## Key numbers from this folder

| Quantity | Value |
|---|---|
| Complete E genes after redundancy control | 1,121 sequences in 407 groups (train 783, validation 169, test 169) |
| Test accuracy, held-out groups | 169/169 |
| India model on 29,467 distinct world sequences | 0 errors |
| Grouped 5-fold cross-validation | no error for the Transformer; exact 95% upper bound 0.73% per group |
| Real non-dengue controls answered by the full rule | 0 of 317 |
| Chimeras with at least 20% foreign sequence answered | 0 of 4,732 with the mosaic check |
