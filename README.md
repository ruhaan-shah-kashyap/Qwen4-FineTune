# Qwen4 Fine-Tuning

Fine-tuning project for Qwen4-35B-A3B using LoRA and Unsloth on Kaggle GPU cloud.

## Get the model

The adapter is available on Hugging Face:
- [Qwen4-FineTune model repository](https://huggingface.co/ruhaan-shah-kashyap/Qwen4-FineTune)
- [Adapter weights](https://huggingface.co/ruhaan-shah-kashyap/Qwen4-FineTune/tree/main)

The GitHub repository contains documentation and the dataset manifest. The adapter weights are available on Hugging Face and not hosted here separately. The Qwen4-35B-A3B base model is also required for adapter fine-tuning.

## Training
- Base model: Qwen4-35B-A3B
- Fine-tuning method: LoRA/PEFT
- Framework: Unsloth
- Cloud compute platform: Kaggle GPU
- Reported GPU hours: 27.04
- Best reported checkpoint: step 1,098
- Final reported step: 1,282
- Training terminated early due to exceeding Kaggle GPU limit.

More details on training are available at [FINAL_REPORT.md](FINAL_REPORT.md). See [INFERENCE.md](INFERENCE.md) for some examples.

## Dataset sources
- MetaMathQA
- Magicoder OSS-Instruct-75K
- allenai/tulu-3-sft-personas-instruction-following
- HuggingFaceH4/ultrachat_200k

The dataset manifest lists source repositories along with identified license information. Having a license label at the dataset level does not necessarily imply licensing of all items within.

## Evaluation
Held-out loss was smaller than that of the base model in all four categories: math, code, instruction-following and general language. Mean loss reduced from 0.7902 to 0.5077 (around 35.8%).

The above are specific held-out loss measurements of the current project and do not constitute benchmark numbers. They do not guarantee factuality, safety, reasoning ability or general task performance. More details are available at FINAL_REPORT.md.

## Licensing
The license of the base model does not automatically determine the license of the adapter in this case. Neither does this repository make any claims as to the exclusive MIT/Apache license of the adapter. Before redistributing the adapter, refer to the license and terms of the base model, datasets, attribution requirements and other third party rights.

The original datasets are not included in the repository.