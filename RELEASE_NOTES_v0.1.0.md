# DENV E-Gene Typing: First Research Release

**Tag:** `v0.1.0`  
**Release type:** Initial research-prototype release  
**Project:** [04pranab/denv-egene-typing](https://github.com/04pranab/denv-egene-typing)

## Overview

This is the first documented release of the DENV E-gene typing research repository. It brings together the India and non-India sequence-processing pipelines, model-training and evaluation notebooks, saved analysis figures, pipeline-specific documentation, and the repository-level technical report.

The release focuses on reproducible research organisation and transparent reporting of what the current experiments do and do not demonstrate.

## Included

- **India pipeline:** GenBank/GISAID sequence preparation, complete E-gene extraction, serotype classification, robustness and abstention experiments, and exploratory epidemiological context analysis.
- **Non-India pipeline:** GISAID-based serotype workflow with India records excluded, cross-dataset evaluation, robustness tests and associated analyses.
- **VQ-VAE representation:** discrete sequence encoding and exploratory latent-space sequence generation.
- **Serotype classifier:** three-seed Transformer ensemble, with nearest-neighbour and k-mer baselines.
- **Evaluation:** group-aware splits, grouped cross-validation, temporal tests, cross-dataset transfer, negative controls, synthetic degradation and mosaic stress tests.
- **Fine-grained analysis:** exploratory genotype and major-lineage evaluation using a diverse GenBank collection.
- **Documentation:** root README, India and world pipeline READMEs, and the comprehensive `TECHNICAL_REPORT.md`.
- **Figures:** all 46 committed PNG figures are inventoried and referenced in the technical report.

## Selected reported results

These values describe the saved experimental outputs in the repository. They have not been independently reproduced as part of preparing this release.

- India held-out group test: **169/169 correct**.
- Non-India held-out group test: **1,349/1,349 correct**.
- India-trained model evaluated on the non-India collection: **29,467/29,467 correct**.
- Non-India-trained model evaluated on the India collection: **1,121/1,121 correct**.
- Full refusal rule on the evaluated non-dengue envelope controls: **0/317 answered**.
- Nearest-neighbour lookup matches the neural model on the principal serotype evaluations.
- Nearest-neighbour lookup substantially outperforms the learned Transformer in genotype and major-lineage assignment.
- The India epidemiological forecasting experiment does **not** outperform its climatological comparator.

## Important limitations

- This is a **research prototype**, not a clinical diagnostic, clinical decision-support system or patient-level decision tool.
- The primary serotype task is scoped to complete E-gene sequences. Short amplicons and other genomic regions are not established inputs.
- Zero observed errors in finite test collections do not establish zero real-world error.
- The refusal mechanism is not fail-safe; the world combined-damage experiment contains an accepted incorrect answer.
- Synthetic mosaic experiments do not establish comprehensive detection of natural recombination.
- GISAID sequences and derived restricted data are not redistributed. Users must obtain authorised access and follow current GISAID terms and acknowledgement requirements.
- Trained model weights and a pinned software environment are not included in this release.
- Genotype/lineage and forecasting findings are exploratory and have the limitations described in the technical report.
- No DOI has been assigned, and this release is not a peer-reviewed publication.

## Reproducing the work

Start with the root [README](README.md), then follow the [India pipeline guide](denv_india_pipeline/README.md) or [world pipeline guide](denv_world_pipeline/README.md). Read [TECHNICAL_REPORT.md](TECHNICAL_REPORT.md) for the full methods, result tables, figure inventory and limitations.

Reproduction requires obtaining the permitted external datasets, preserving the two pipeline directories as siblings, setting your own NCBI Entrez contact email where required, and following the notebook execution order.

## Acknowledgements

We acknowledge the sequence authors, originating and submitting laboratories, and the maintainers of GenBank, RefSeq, GISAID and the public climate-data resources used in this work. Please follow the source databases' attribution and data-use requirements when reusing the data.

---

**Release note:** This release packages the current research code/notebooks and documentation state. It does not certify clinical validity, independent reproducibility or peer-review status.
