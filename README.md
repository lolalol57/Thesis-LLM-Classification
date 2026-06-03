# Thesis LLM Classification

This repository contains the cleaned notebook code used for air quality classification experiments in a thesis study. The experiments compare a small fine-tuned Qwen3 model with prompt-based LLM classification strategies.

The notebooks are intentionally stored without cell outputs. Re-run the notebooks to reproduce predictions, metrics, and confusion matrices.

## Project Structure

```text
air-quality-llm-classification/
  data/
    air_quality_train.jsonl
    air_quality_val.jsonl
    air_quality_test.jsonl
  notebooks/
    fine_tuning/
      qwen3_base_colab_finetune.ipynb
      qwen3_extended_local_finetune.ipynb
    prompt_based/
      qwen3_zero_shot_thinking_off.ipynb
      qwen3_zero_shot_thinking_on.ipynb
      qwen3_few_shot_thinking_off.ipynb
      qwen3_few_shot_thinking_on.ipynb
      claude_haiku_zero_fewshot_openrouter.ipynb
```

Only the prepared JSONL splits are included. The raw tabular dataset and dataset preparation notebook/script are not included in this clean code export.

## Data

The `data/` folder contains three ready-to-use chat-format splits:

- `air_quality_train.jsonl`: training split
- `air_quality_val.jsonl`: validation split
- `air_quality_test.jsonl`: test split

Each JSONL record contains `system`, `user`, and `assistant` messages. The assistant answer is one of the four target labels:

- `Good`
- `Moderate`
- `Poor`
- `Hazardous`

## Notebooks

Recommended reading and execution order:

1. `notebooks/fine_tuning/qwen3_base_colab_finetune.ipynb`
2. `notebooks/fine_tuning/qwen3_extended_local_finetune.ipynb`
3. `notebooks/prompt_based/qwen3_zero_shot_thinking_off.ipynb`
4. `notebooks/prompt_based/qwen3_zero_shot_thinking_on.ipynb`
5. `notebooks/prompt_based/qwen3_few_shot_thinking_off.ipynb`
6. `notebooks/prompt_based/qwen3_few_shot_thinking_on.ipynb`
7. `notebooks/prompt_based/claude_haiku_zero_fewshot_openrouter.ipynb`

## Fine-Tuning Strategy

The base fine-tuning notebook was run on Google Colab. It uses Qwen3 0.6B with 4-bit loading and LoRA fine-tuning. This notebook represents the first controlled fine-tuning setup and is useful as the baseline fine-tuned model.

The extended fine-tuning notebook was run locally. It keeps the same task and model family but uses a more patient training setup, lower learning rate behavior, early stopping, and more detailed validation/test reporting. In the thesis experiments, this extended setup produced stronger validation and test results than the base fine-tune.

Both fine-tuned models are treated as thinking-off inference setups during evaluation.

## Prompt-Based Strategy

The Qwen3 prompt-based notebooks use the local Ollama `qwen3:0.6b` model. They compare:

- zero-shot vs few-shot prompting
- thinking off vs thinking on
- temperature 0 vs temperature 1

The Claude Haiku notebook uses OpenRouter and evaluates Claude Haiku 4.5 with zero-shot and few-shot prompts. It is prompt-based only and does not fine-tune the model.

## API Keys

No API keys or access tokens are stored in this repository.

For OpenRouter notebooks, set the API key before running:

```powershell
Set-Item Env:OPENROUTER_API_KEY "YOUR_OPENROUTER_API_KEY"
```

For Google Colab, set it in a notebook cell before running OpenRouter calls:

```python
import os
os.environ["OPENROUTER_API_KEY"] = "YOUR_OPENROUTER_API_KEY"
```

Optional Hugging Face Hub upload also reads tokens from environment variables:

```powershell
$env:HF_TOKEN="YOUR_HF_TOKEN"
$env:HF_REPO="your-username/air-quality-qwen3-06b-lora"
```

## Requirements

Install the shared Python dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Fine-tuning with Unsloth is GPU-dependent and is usually easiest on Colab or a Linux/CUDA environment. The Ollama notebooks require Ollama to be installed separately and the `qwen3:0.6b` model to be available locally.

## Notes

- Notebook outputs were cleared before committing.
- Generated result CSV files, checkpoints, logs, and model artifacts are ignored by git.
- The repository focuses on executable experiment code, not the thesis report text.
