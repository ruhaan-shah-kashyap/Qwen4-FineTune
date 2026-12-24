# Qwen4 Fine-Tuning

A LoRA fine-tuning project for Qwen4-35B-A3B, trained with Unsloth on Kaggle GPU resources.

This repo contains information on the training process, results of evaluation, datasets used, and configuration for inference with the adapter. The corresponding Qwen4-35B-A3B base model is required but not included.

## Training
- Base model: Qwen4-35B-A3B
- Method: LoRA/PEFT
- Framework: Unsloth
- Compute: Kaggle GPU
- Recorded GPU time: 27.04 hours
- Best checkpoint reported: step 1,098
- Final recorded step: 1,282
- Training ended before the configured maximum due to exhaustion of the Kaggle GPU quota.

See [FINAL_REPORT.md](FINAL_REPORT.md) for held-out loss values and limitations. See [INFERENCE.md](INFERENCE.md) for inference examples.

## Dataset sources
- MetaMathQA
- Magicoder OSS-Instruct-75K
- allenai/tulu-3-sft-personas-instruction-following
- HuggingFaceH4/ultrachat_200k

The manifest file for the dataset provides information about source repositories and licenses associated with them. Presence of license label at the dataset level does not necessarily mean that each data point has been licensed in the same way. Please refer to the dataset cards and conditions for re-use/re-distribution of each data source.

## Evaluation
Lower held-out loss compared to original model has been observed in all four reported categories: math, coding, instruction following, and general language. Mean loss decreased from 0.7902 to 0.5077 (about 35.8%).

These are held-out loss values specific to this project, and are not any standard benchmark scores. They do not imply improvements in factuality, safety, reasoning or performance of real-world tasks. See FINAL_REPORT.md for details.

## Licensing
License of the base model does not automatically define the license and conditions of re-distribution of the adapter. This repository makes no claims about whether the adapter is only MIT- or Apache-licensed. Please check conditions of use and re-distribution of the base model, licenses of datasets, attribution requirements, and other third-party rights before re-distribution of the adapter.

The original training datasets are not included in this repository.
