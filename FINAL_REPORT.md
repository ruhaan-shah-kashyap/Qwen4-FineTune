# Final Training Report

## Training Summary

- GPU time used: 27.04 hours
- Best checkpoint reported: step 1,098
- Final training step recorded: 1,282
- Maximum configured steps: 1,947
- Training stopped due to exhaustion of the available Kaggle GPU quota.

The training was interrupted before completing the configured maximum number of steps.

## Held-out test results

Test loss per token (lower is better):

| Category | Original model | Fine-tuned model |
|---|---:|---:|
| Math | 0.5123 | 0.1654 |
| Coding | 0.4880 | 0.2403 |
| Instruction following | 1.1654 | 0.8100 |
| General language | 0.9949 | 0.8153 |
| **Mean** | **0.7902** | **0.5077** |

## Results

The fine-tuned adapter scored lower held-out test loss than the original model in all four reported categories. The mean held-out loss decreased by about 35.8%.

## Limitations

- These numbers correspond to held-out next-token prediction losses and are not standardized benchmarks.
- These results do not demonstrate any improvements in factual accuracy, safety, reasoning capabilities, or performance on any tasks.
- Results are dependent on the held-out dataset, preprocessing, tokenization, and evaluation configuration.
- This report is insufficient to claim independence of the test dataset from any training data or independent verification of the evaluation.
- Further evaluations on independently sampled test data are required.

**Conclusion:** In the held-out evaluation of this project, the adapter scored lower loss than the original model in each category.
