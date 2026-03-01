# FewShot Boost — Benchmark Results

Benchmark evaluating few-shot example selection strategies for Small Language Models (SLMs) on the [BoolQ](https://huggingface.co/datasets/google/boolq) binary question-answering dataset.

## Setup

| Parameter | Value |
|---|---|
| Dataset | BoolQ (yes/no QA) |
| Train pool | 50 examples |
| Test set | 100 questions |
| Shots | 3 (few-shot) / 0 (zero-shot) |
| Runs per seed | 5 |

### SLMs evaluated
- `HuggingFaceTB/SmolLM2-135M-Instruct`
- `HuggingFaceTB/SmolLM2-360M-Instruct`
- `HuggingFaceTB/SmolLM2-1.7B-Instruct` *(seed=42 only)*

### Selection strategies
| Strategy | Description |
|---|---|
| `zero_shot` | No examples — SLM answers with instruction only |
| `random` | 3 examples sampled uniformly at random |
| `llm_assisted (claude-haiku-4-5)` | Claude Haiku selects the 3 most relevant examples |
| `llm_assisted (gpt-4o-mini)` | GPT-4o-mini selects the 3 most relevant examples |
| `llm_assisted (gpt-4o)` | GPT-4o selects the 3 most relevant examples |

### Seeds used
`42`, `123`, `456` (Claude), `789` (OpenAI)

## Files

| File | Description |
|---|---|
| `all_results_summary.csv` | Mean accuracy ± std + 95% CI per strategy × model × seed |
| `all_results_per_question.csv` | Individual question-level correctness for every run |
| `all_results_per_category.csv` | Accuracy broken down by BoolQ passage category |

## Key Findings

- **LLM-assisted selection consistently outperforms random** across all models and seeds (+2–14 pp).
- **GPT-4o-mini as selector outperforms GPT-4o** as selector (e.g. 0.632 vs 0.574 on 135M, seed=789).
- **Zero-shot reveals the capability floor**: 135M hovers near chance (0.49–0.52); 360M shows modest comprehension (0.54–0.57).
- **135M benefits more from good selection** than 360M, as its zero-shot baseline is weaker.
- **1.7B model** (seed=42, Claude selector): random=0.732, llm_assisted=0.728 — strong baseline, minimal selection benefit.
