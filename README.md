# POSE_TopDown_HRFormer

**PAI-SG Phase 11 `HRFormer` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| HRFormer | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 1.000 | 5 / 5 |

## Method

HRNet layout with local-window attention and depth-wise convolution blocks. Reference: the mean pose; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Yuan et al., HRFormer: High-resolution transformer for dense prediction, NeurIPS 2021

## Results

Data: SYNTHETIC articulated figures: 13 joints drawn as coloured limbs on a textured background with distractors, 128x96, one figure per image; 1,024 fixed test images. No human images.

Value: PCK@0.1 (joint within 10 % of the figure height).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_hrformer_v2` | 1.000 | 0.613 | 0.812 | 0.282 -> 0.007 | pass |
| 778 | `po_hrformer_v2_s778` | 1.000 | 0.612 | 0.812 | 0.254 -> 0.007 | pass |
| 779 | `po_hrformer_v2_s779` | 1.000 | 0.613 | 0.813 | 0.289 -> 0.007 | pass |
| 780 | `po_hrformer_v2_s780` | 1.000 | 0.612 | 0.812 | 0.271 -> 0.006 | pass |
| 781 | `po_hrformer_v2_s781` | 1.000 | 0.614 | 0.814 | 0.231 -> 0.006 | pass |

All 5 finished seeds: mean 1.000, range 1.000 - 1.000 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1798125 |
| bs | 32 |
| train_min | 7.3 |
| pck_005 | 0.9993 |
| mean_pose_pck | 0.6125 |
| peak_vram_gb | 0.98 |

</details>

Synthetic figures only: this says nothing about accuracy on real people (COCO, MPII, Human3.6M).

## Earlier version (kept)

First version: an error of this re-implementation, not of HRFormer: without normalisation after the branch fusion the network collapsed to empty heat maps (PCK 0); v2 adds BatchNorm after every fusion, and GELU there.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_hrformer` | 0.000 | 0.613 | 0.812 | 2.657 -> 0.886 | fail(below_min) |

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `po_hrformer_v2_model.pth` (7.4 MB), SHA-256 `a2258599cf0a742eea9fd25d012f532aa527bb65bba92970b110252ab251c23e`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose.py --model hrformer --name po_hrformer_v2
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
