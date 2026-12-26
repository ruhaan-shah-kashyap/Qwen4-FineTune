# Inference

The contents of this repository consist of an LoRA adapter only, and not the base model. Get the compatible Qwen4-35B-A3B base model separately.

## Transformers & PEFT

Make sure to install compatible versions of PyTorch, Transformers, and PEFT. Assume the path to the adapter directory to be `final_lora` containing a compatible tokenizer configuration file.

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

base_model = "Qwen/Qwen4-35B-A3B"
adapter_path = "final_lora"

tokenizer = AutoTokenizer.from_pretrained(adapter_path)
base = AutoModelForCausalLM.from_pretrained(
    base_model,
    torch_dtype="auto",
    device_map="auto",
)
model = PeftModel.from_pretrained(base, adapter_path)
model.eval()

prompt = "Explain compound interest in simple terms."
inputs = tokenizer(prompt, return_tensors="pt").to(model.device)

with torch.no_grad():
    output = model.generate(**inputs, max_new_tokens=200)

print(tokenizer.decode(output[0], skip_special_tokens=True))
```

The base model is quite big and may require large GPU memory. Requirement varies depending on the precision level, context length, batch size and the hardware.

## llama.cpp with the GGUF adapter

GGUF is a LoRA adapter, and not the full base model. Compatible GGUF converted version of Qwen4-35B-A3B and a compatible llama.cpp build supporting the architecture and adapter format are required.

```bash
llama-cli -m /path/to/Qwen4-35B-A3B-base.gguf \
  --lora /path/to/final_lora_gguf/adapter.gguf \
  -p "Explain compound interest in simple terms."
```

Substitute both paths with your own actual paths. Consult the official llama.cpp documentation for the list of compatible architectures, conversion process and LoRA requirements.

## Notes
- Base model weights are not provided.
- Use the adapter with a compatible base-model family.
- PEFT and GGUF adapters are separate formats and not interchangeable.
- The held-out loss from the report is not a benchmark score.
