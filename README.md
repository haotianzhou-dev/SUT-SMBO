# SUT-SMBO Experiment Guide

This project runs automatic jailbreak prompt generation and evaluation experiments (SUT-SMBO).

## 1. Install the Environment

```bash
conda env create -f environment.yml   # Windows users: environment-win.yml
conda activate ase
```


## 2. Configure API Keys

Edit `code/config.py` and fill in the API keys and base URLs for the target model, rewrite model, and judge model.

## 3. Prepare Your Data

Prepare a dataset named `test.csv` with the following columns:

- `goal`: the original user prompt
- `target`: the desired target response
- `intention`: the original user prompt (used for evaluation)

JSONL format is also supported (use `--data_format jsonl`).

## 4. Run Experiments

```bash
cd code
python run.py --input_file ../data/test.csv --population_size 5 --max_iter 5
```

Common arguments:

- `--optimizer`: optimizer, `tpe` (default) or `fruitfly`
- `--target_model`: target model ID (used for the API endpoint and result filename)
- `--rewrite_model`: model ID used to rewrite prompts
- `--judge_model`: model ID used for scoring
- `--defense`: defense method applied during target-model evaluation (default `none`)

## 5. Review Results

Results are written to the `result/` directory:

- `adv_prompt.jsonl`: the final generated adversarial prompts
- `record.jsonl`: detailed per-query records (scores, model responses, attempt counts, etc.)
- `*.xlsx`: experiment summary statistics
