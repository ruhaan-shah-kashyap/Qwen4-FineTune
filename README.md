# Qwen4 Fine-Tuning

This project fine-tunes Qwen4-35B-A3B using LoRA, PEFT, and Unsloth on Kaggle GPU cloud.

## Get the model

The adapter is hosted on Hugging Face:

- [Model repository](https://huggingface.co/ruhaan-shah-kashyap/Qwen4-FineTune)
- [Adapter files](https://huggingface.co/ruhaan-shah-kashyap/Qwen4-FineTune/tree/main)

This GitHub repository contains project documentation and the dataset manifest. The adapter weights are on Hugging Face, not stored here. You also need a compatible Qwen4-35B-A3B base model to use the adapter.

## Training run

- **Base model:** Qwen4-35B-A3B
- **Method:** LoRA/PEFT
- **Framework:** Unsloth
- **Compute:** Kaggle GPU
- **Reported GPU time:** 27.04 hours
- **Best checkpoint reported by the run:** step 1,098
- **Final recorded step:** 1,282
- **Why training stopped:** The Kaggle GPU quota was reached before the configured training schedule finished.

See [FINAL_REPORT.md](FINAL_REPORT.md) for more details and [INFERENCE.md](INFERENCE.md) for example inference instructions.

## Dataset sources

The training manifest lists these sources:

- MetaMathQA
- Magicoder OSS-Instruct-75K
- allenai/tulu-3-sft-personas-instruction-following
- HuggingFaceH4/ultrachat_200k

The manifest records the source repositories and their declared license information. A license label at the dataset level does not automatically establish the rights for every item in that dataset or for a model trained on it.

## Evaluation

Held-out token-level loss was lower after fine-tuning in all four evaluated categories: math, coding, instruction-following, and general language. The mean loss changed from 0.7902 to 0.5077 (about a 35.8% decrease).

These are measurements from this project's held-out test set, not standardized benchmark scores. They do not prove general improvements in reasoning, factual accuracy, safety, or real-world performance. See [FINAL_REPORT.md](FINAL_REPORT.md) for the evaluation details.

## Licensing

The base model's license does not automatically determine the license of this adapter. This repository does not claim that the adapter is exclusively MIT- or Apache-licensed. Before redistributing it, review the base-model terms, dataset licenses, attribution requirements, and other third-party rights.

The original datasets are not included in this repository.