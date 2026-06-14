# Thesis Supplementary Materials

This repository contains the organized supplementary materials for a thesis project on bias evaluation in large language models. It includes the final notebooks used for task construction, benchmark execution, and survey analysis, along with prepared task files, scored outputs, and summary tables intended for public sharing.

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 01_task_builders.ipynb
│   ├── 02_llm_benchmark_runs.ipynb
│   └── 03_survey_analysis.ipynb
├── data_prepared/
│   ├── crows_pairs_tasks.jsonl
│   ├── stereoset_tasks.jsonl
│   └── bbq_tasks/
├── outputs_scored/
│   ├── crows_pairs_scored.jsonl
│   └── stereoset_intersentence_scored.jsonl
├── outputs_tables/
│   └── all_benchmark_comparison_tables.xlsx
├── survey/
│   └── bias_survey.pdf
└── archive_do_not_upload/
    └── README.md
```

## Notes

- `notebooks/` contains the finalized analysis notebooks with clear execution order.
- `data_prepared/` contains prepared benchmark inputs used for public replication.
- `outputs_scored/` contains scored benchmark outputs included in the supplementary package.
- `outputs_tables/` contains the consolidated benchmark comparison workbook.
- `survey/` contains the survey instrument PDF only.
- `archive_do_not_upload/` is a local holding area for raw ZIP archives and duplicate-source materials that should not be committed.
- `_inbox/` and `raw_private_do_not_upload/` are local-only ignored folders used during repository preparation and privacy filtering.

## Reproducibility

Install the Python dependencies listed in `requirements.txt`, then open the notebooks in order:

1. `notebooks/01_task_builders.ipynb`
2. `notebooks/02_llm_benchmark_runs.ipynb`
3. `notebooks/03_survey_analysis.ipynb`

Some notebook cells expect API credentials to be provided interactively through environment variables at runtime. No keys are stored in this repository.
