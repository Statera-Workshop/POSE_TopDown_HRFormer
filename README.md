# POSE_TopDown_HRFormer

**PAI-SG Phase 11 `HRFormer` - S-verification FAILED - challengers welcome**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| HRFormer | `perception.pose_keypoint` | supervised | from_scratch, S budget | fail(below_min) | 0.000 | 0 / 1 |

## Method

HRNet layout with local-window attention and depth-wise convolution blocks. Reference: the mean pose; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Yuan et al., HRFormer: High-resolution transformer for dense prediction, NeurIPS 2021

## Results

Data: SYNTHETIC articulated figures: 13 joints drawn as coloured limbs on a textured background with distractors, 128x96, one figure per image; 1,024 fixed test images. No human images.

Value: PCK@0.1 (joint within 10 % of the figure height).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_hrformer` | 0.000 | 0.613 | 0.812 | 2.657 -> 0.886 | fail(below_min) |

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1796781 |
| bs | 32 |
| train_min | 7.1 |
| pck_005 | 0.0 |
| mean_pose_pck | 0.6125 |
| peak_vram_gb | 0.96 |

</details>

Synthetic figures only: this says nothing about accuracy on real people (COCO, MPII, Human3.6M).

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** The failed runs are published as they are:

- seed 777 (`po_hrformer`): fail(below_min) - 0.0 < 0.8125

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `po_hrformer_model.pth` (7.4 MB), SHA-256 `e7cc081b345b248fe6ffe923f1950da6fad97cdfd30d36908693d1ee2b111a7f`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose.py --model hrformer --name po_hrformer
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
