SPARC-CLIP Anonymous Reproducibility Package
This repository contains the source code and supporting materials for SPARC-CLIP, a cross-generator AI artwork detection framework incorporating style-associated direction suppression, phase-aware compression conditioning, probabilistic prompt learning, and fixed-sequence risk-controlled selection. The package is organized for anonymous peer review and research reproducibility.
Repository Contents
Directory or file	Description
src/sparc_clip/	Core Python implementation of SPARC-CLIP, including model architecture, data processing, data auditing, fold construction, training utilities, loss functions, calibration, evaluation metrics, and statistical analysis.
configs/	YAML configuration files for the main model and baseline methods.
scripts/	Executable Python scripts for data preparation, model training, external validation, ablation studies, robustness analysis, statistical analysis, table reconstruction, and package validation.
manifests/	Documentation of the expected dataset directory structure and data manifest layout.
records/logs/	Reference execution logs for the experimental workflow.
records/results/	Machine-readable CSV files for experimental records and table reconstruction.
tests/	Automated tests for calibration, evaluation metrics, statistical functions, and data split integrity.
docs/	Supporting documentation, including the data card, reproducibility protocol, and anonymity checklist.
records/README.md	Documentation of the reference execution records.
environment.yml	Conda environment specification.
requirements.txt	Python package dependencies.
pyproject.toml	Python project configuration.
run_all.sh	Shell script for the experimental workflow.
.gitignore	Git exclusion rules.
LICENSE	MIT License for the repository source code.
Core Modules
Module	Purpose
model.py	SPARC-CLIP model architecture and its constituent components.
data.py	Dataset handling and input preparation.
audit.py	Data quality, duplication, and shortcut auditing.
splits.py	Dataset partitioning and fold construction.
engine.py	Model training and evaluation utilities.
losses.py	Learning objectives and loss functions.
calibration.py	Probability calibration and risk-controlled selection utilities.
metrics.py	Evaluation metric computation.
statistics.py	Statistical analysis utilities.
config.py	Configuration handling.
io.py	File input and output utilities.
__init__.py	Python package initialization.
Workflow Scripts
- prepare_data.py: Data preparation and manifest generation.
- train_fivefold.py: Five-fold model training and development evaluation.
- evaluate_external.py: External validation.
- run_ablation.py: Ablation studies.
- run_robustness.py: Robustness analysis.
- run_statistics.py: Statistical analysis.
- reproduce_tables.py: Table reconstruction from stored records.
- validate_package.py: Reproducibility package integrity checks.
The package does not redistribute dataset images or pretrained model weights.
