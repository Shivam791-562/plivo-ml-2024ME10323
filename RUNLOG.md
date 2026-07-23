# RUNLOG

## Objective

Improve the provided GPT language model while satisfying all assignment constraints:

- Maximum 2,000 optimizer steps
- CPU-only training
- Fewer than 2 million trainable parameters
- Compatible with the provided evaluation pipeline

The primary objective was to reduce Bits Per Byte (BPB) within the fixed training budget by improving optimization and training efficiency instead of increasing model size.

---

# Run 1 - Baseline

## Hypothesis

Measure the provided implementation before making any modifications.

## Changes

- No changes.

## Result

| Metric | Value |
|--------|------:|
| BPB | **2.3718** |

## Conclusion

Established the baseline for all subsequent experiments.

---

# Run 2 - Optimizer Improvements

## Hypothesis

Improving the optimizer and regularization should allow the model to converge faster within only 2,000 optimization steps.

## Changes

- Enabled embedding/output weight tying.
- Replaced Adam with AdamW.
- Added weight decay = 0.01.
- Added gradient clipping (`max_norm = 1.0`).
- Increased learning rate from `3e-4` to `1e-3`.

## Result

| Metric | Value |
|--------|------:|
| BPB | **2.2704** |

## Conclusion

Large improvement over the baseline. All changes were retained.

---

# Run 3 - Cosine Learning Rate Scheduler

## Hypothesis

A cosine learning rate schedule may improve convergence.

## Changes

- Added CosineAnnealingLR scheduler.

## Result

| Metric | Value |
|--------|------:|
| BPB | **2.3142** |

## Conclusion

Performance degraded. Scheduler removed.

---

# Run 4 - Reduced Initialization Scale

## Hypothesis

Smaller parameter initialization may improve optimization stability.

## Changes

- Reduced initialization standard deviation from `0.05` to `0.02`.

## Result

| Metric | Value |
|--------|------:|
| BPB | **2.3431** |

## Conclusion

Initialization change hurt performance and was reverted.

---

# Run 5 - Linear Warmup

## Hypothesis

A short warmup period should stabilize optimization during the early training steps.

## Changes

- Added 100-step linear learning-rate warmup.

## Result

| Metric | Value |
|--------|------:|
| BPB | **2.2521** |

## Conclusion

Warmup improved convergence and was retained.

---

# Run 6 - Selective Weight Decay

## Hypothesis

Weight decay should not be applied to bias terms and LayerNorm parameters.

## Changes

- Split optimizer parameters into decay and no-decay groups.
- Applied weight decay only to weight matrices.

## Result

| Metric | Value |
|--------|------:|
| BPB | **2.2438** |

## Conclusion

Produced another measurable improvement and became part of the final configuration.

---

# Run 7 - Larger Batch Size (16)

## Hypothesis

Increasing the batch size may produce more stable gradient estimates while remaining within the optimization budget.

## Changes

- Increased batch size from **8** to **16**.

## Result

| Metric | Value |
|--------|------:|
| BPB | **2.0863** |

## Conclusion

Significant improvement. Batch size became the primary direction for further experiments.

---

# Run 8 - Larger Batch Size (24)

## Hypothesis

Further increasing the batch size may continue improving optimization.

## Changes

- Increased batch size from **16** to **24**.

## Result

| Metric | Value |
|--------|------:|
| BPB | **1.9970** |

## Conclusion

Successfully reduced BPB below 2.0.

---

# Run 9 - Final Batch Size (32)

## Hypothesis

A slightly larger batch size may further stabilize optimization without changing the architecture.

## Changes

- Increased batch size from **24** to **32**.

## Result

| Metric | Value |
|--------|------:|
| BPB | **1.9474** |

## Conclusion

This produced the best evaluation score across all experiments and was selected as the final submission checkpoint.

---

# Final Configuration

| Component | Final Choice |
|-----------|--------------|
| Architecture | Baseline GPT |
| Parameters | 1,298,880 |
| Optimizer | AdamW |
| Learning Rate | 1e-3 |
| Warmup | 100 steps |
| Weight Decay | 0.01 |
| Gradient Clipping | 1.0 |
| Weight Tying | Enabled |
| Batch Size | 32 |
| Training Steps | 2000 |

---

# Experiment Summary

| Run | Description | BPB |
|----:|-------------|----:|
| 1 | Baseline | 2.3718 |
| 2 | AdamW + Weight Tying + WD + Grad Clip + LR | 2.2704 |
| 3 | Cosine Scheduler | 2.3142 |
| 4 | Smaller Initialization Std | 2.3431 |
| 5 | Linear Warmup | 2.2521 |
| 6 | Selective Weight Decay | 2.2438 |
| 7 | Batch Size = 16 | 2.0863 |
| 8 | Batch Size = 24 | 1.9970 |
| 9 | Batch Size = 32 | **1.9474** |