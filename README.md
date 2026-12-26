# Qwen4 Fine-Tune

This project is my experiment with fine-tuning Qwen4-35B-A3B using LoRA, PEFT, and Unsloth on Kaggle GPUs.

## Get the model

The adapter files are hosted on Hugging Face:

- [Qwen4-FineTune model repository](https://huggingface.co/ruhaan-shah-kashyap/Qwen4-FineTune)
- [Adapter files](https://huggingface.co/ruhaan-shah-kashyap/Qwen4-FineTune/tree/main)

This GitHub repository contains the documentation and dataset manifest. The adapter weights are on Hugging Face, not stored separately here. You also need the Qwen4-35B-A3B base model to use the adapter.

## Training details

- Base model: Qwen4-35B-A3B
- Fine-tuning method: LoRA/PEFT
- Framework: Unsloth
- Compute: Kaggle GPU
- Reported GPU time: 27.04 hours
- Best reported checkpoint: step 1,098
- Final recorded step: 1,282
- Training stopped early after the Kaggle GPU quota was reached.

The run did not reach the configured maximum number of steps. For the full training details, see [FINAL_REPORT.md](FINAL_REPORT.md). For usage examples, see [INFERENCE.md](INFERENCE.md).

## Dataset sources

- MetaMathQA
- Magicoder OSS-Instruct-75K
- allenai/tulu-3-sft-personas-instruction-following
- HuggingFaceH4/ultrachat_200k

The dataset manifest links to the source repositories and lists the license information found there. A dataset-level license label does not automatically mean every item in that dataset has the same licensing status.

## Evaluation

On the project's held-out test set, loss was lower for the fine-tuned adapter than for the base model in all four categories: math, coding, instruction-following, and general language. Mean loss went from 0.7902 to 0.5077 (about a 35.8% reduction).

These are measurements from this project's test setup, not standardized benchmark scores. They do not establish better factual accuracy, safety, reasoning, or overall real-world performance. The test set and evaluation details are discussed in [FINAL_REPORT.md](FINAL_REPORT.md).

## Licensing

The base model's license does not automatically determine the license of this adapter. This repository does not claim that the adapter is exclusively MIT- or Apache-licensed. Before redistributing it, review the base model and dataset terms, attribution requirements, and other third-party rights.

The original datasets are not included in this repository.
