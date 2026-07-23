# RUNLOG

## Objective

Improve the provided GPT language model while satisfying all assignment constraints:

- Maximum 2,000 optimizer steps
- CPU-only training
- Fewer than 2 million trainable parameters
- Compatible with the provided evaluation pipeline

The objective was to minimize the development Bits Per Byte (BPB) within the fixed optimization budget by improving the training procedure rather than increasing model size.

---

# Run 1 - Baseline

## Hypothesis

Measure the performance of the provided implementation before making any modifications.

## What Changed

- No changes.

## Development BPB

| Before | After |
|--------:|------:|
| N/A | **2.3718** |

## Conclusion

Established the baseline used for comparison in all subsequent experiments.

---

# Run 2 - Optimizer Improvements

## Hypothesis

A better optimizer together with stronger regularization should improve convergence within only 2,000 optimization steps.

## What Changed

- Enabled embedding/output weight tying.
- Replaced Adam with AdamW.
- Added weight decay = **0.01**.
- Added gradient clipping (`max_norm = 1.0`).
- Increased learning rate from **3e-4** to **1e-3**.

## Development BPB

| Before | After |
|--------:|------:|
| 2.3718 | **2.2704** |

## Conclusion

The optimization changes produced a significant improvement and were retained for future experiments.

---

# Run 3 - Cosine Learning Rate Scheduler

## Hypothesis

Gradually decreasing the learning rate using cosine annealing may improve convergence near the end of training.

## What Changed

- Added `CosineAnnealingLR`.

## Development BPB

| Before | After |
|--------:|------:|
| 2.2704 | **2.3142** |

## Conclusion

Performance became worse than the previous run. The cosine scheduler was removed.

---

# Run 4 - Reduced Initialization Scale

## Hypothesis

Reducing the initialization standard deviation may stabilize optimization.

## What Changed

- Reduced initialization standard deviation from **0.05** to **0.02**.

## Development BPB

| Before | After |
|--------:|------:|
| 2.2704 | **2.3431** |

## Conclusion

The smaller initialization negatively affected performance and the change was reverted.

---

# Run 5 - Linear Warmup

## Hypothesis

A short warmup period may stabilize optimization during the first few training iterations.

## What Changed

- Added **100-step linear learning-rate warmup**.

## Development BPB

| Before | After |
|--------:|------:|
| 2.2704 | **2.2521** |

## Conclusion

Warmup improved convergence and was kept for all later experiments.

---

# Run 6 - Selective Weight Decay

## Hypothesis

Applying weight decay only to weight matrices while excluding biases and LayerNorm parameters should improve optimization.

## What Changed

- Split optimizer parameters into decay and no-decay groups.
- Applied weight decay only to weight matrices.

## Development BPB

| Before | After |
|--------:|------:|
| 2.2521 | **2.2438** |

## Conclusion

Produced another measurable improvement and became part of the final configuration.

---

# Run 7 - Increased Batch Size (16)

## Hypothesis

A larger batch size should provide more stable gradient estimates and better optimization.

## What Changed

- Increased batch size from **8** to **16**.

## Development BPB

| Before | After |
|--------:|------:|
| 2.2438 | **2.0863** |

## Conclusion

This produced the largest improvement so far and suggested that further batch-size experiments were worthwhile.

---

# Run 8 - Increased Batch Size (24)

## Hypothesis

Further increasing the batch size may continue improving optimization stability.

## What Changed

- Increased batch size from **16** to **24**.

## Development BPB

| Before | After |
|--------:|------:|
| 2.0863 | **1.9970** |

## Conclusion

Successfully reduced BPB below 2.0 while keeping the model unchanged.

---

# Run 9 - Increased Batch Size (32)

## Hypothesis

A slightly larger batch size may further improve convergence without violating any assignment constraints.

## What Changed

- Increased batch size from **24** to **32**.

## Development BPB

| Before | After |
|--------:|------:|
| 1.9970 | **1.9474** |

## Conclusion

This achieved the best development BPB across all experiments and was selected as the final submission checkpoint.

---

# Final Configuration

| Component | Final Choice |
|-----------|--------------|
| Architecture | Decoder-only GPT (starter architecture) |
| Parameters | **1,298,880** |
| Optimizer | AdamW |
| Learning Rate | **1e-3** |
| Warmup | **100 steps** |
| Weight Decay | **0.01** |
| Selective Weight Decay | Enabled |
| Gradient Clipping | **1.0** |
| Weight Tying | Enabled |
| Batch Size | **32** |
| Training Steps | **2000** |
| Final Development BPB | **1.9474** |

---

# Experiment Summary

| Run | Experiment | BPB |
|----:|------------|----:|
| 1 | Baseline | 2.3718 |
| 2 | AdamW + Weight Tying + Weight Decay + Gradient Clipping + Higher Learning Rate | 2.2704 |
| 3 | Cosine Learning Rate Scheduler | 2.3142 |
| 4 | Reduced Initialization Standard Deviation | 2.3431 |
| 5 | 100-Step Linear Warmup | 2.2521 |
| 6 | Selective Weight Decay | 2.2438 |
| 7 | Batch Size = 16 | 2.0863 |
| 8 | Batch Size = 24 | 1.9970 |
| 9 | Batch Size = 32 | **1.9474** |

---

# Final Remarks

The final model achieved a development BPB of **1.9474**, improving substantially over the original baseline of **2.3718** while remaining within all assignment constraints. The largest gains came from improvements to optimization and training strategy rather than architectural modifications, demonstrating that careful tuning of the training pipeline was sufficient to obtain significantly better performance within the limited training budget.