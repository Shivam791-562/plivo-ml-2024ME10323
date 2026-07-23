# NOTES

## Overview

The provided baseline already satisfied the parameter and training-budget constraints. Therefore, instead of modifying the architecture, the work focused on improving optimization efficiency so that the model could learn more effectively within the fixed limit of 2,000 optimization steps.

The experiments primarily targeted optimizer behavior, regularization, learning-rate scheduling, and batch size.

---

# Final Model Configuration

- GPT architecture provided in the starter code
- Trainable parameters: **1,298,880**
- Optimizer: **AdamW**
- Learning rate: **1e-3**
- Batch size: **32**
- Training steps: **2000**
- Weight decay: **0.01**
- Gradient clipping: **1.0**
- Linear warmup: **100 steps**
- Embedding/output weight tying enabled
- Selective weight decay (biases and LayerNorm parameters excluded)

---

# Successful Changes

The following modifications consistently improved validation performance:

- Switched from Adam to AdamW.
- Enabled embedding/output weight tying.
- Increased the learning rate to improve convergence.
- Added gradient clipping for training stability.
- Added 100-step linear warmup.
- Applied weight decay only to weight matrices.
- Increased batch size, with the final value of 32 giving the best performance.

---

# Unsuccessful Experiments

The following ideas were evaluated but ultimately discarded:

- Cosine learning-rate scheduler.
- Reduced initialization standard deviation.

Both experiments increased the final BPB and therefore were reverted.

---

# Final Result

The final checkpoint achieved:

| Metric | Value |
|--------|------:|
| Bits Per Byte (BPB) | **1.9474** |
| Parameters | **1,298,880** |
| Training Steps | **2000** |

This represents a substantial improvement over the original baseline while remaining fully within the assignment constraints.