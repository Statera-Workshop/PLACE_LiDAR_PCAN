# PLACE_LiDAR_PCAN

**PAI-SG Phase 11 `PCAN` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| PCAN | `representation.feature_embedding` | supervised (place identity) | from_scratch, S budget | pass | 0.877 | 5 / 5 |

## Method

PointNetVLAD with a contextual attention weight per point. Common loss for all models: symmetric InfoNCE. Reference: 32-bin height histogram; minimum = reference + 0.05 (above 0.90: half of the remaining error).

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Zhang & Xiao, PCAN: 3D attention map learning using contextual information for point cloud based retrieval, CVPR 2019

## Results

Data: KITTI Object, training frames 0-2999, SYNTHETIC revisits: database = 600 test frames, queries = the same places seen by another random subset of the LiDAR points after a random full yaw, up to 2 m shift and 3 cm noise.

Value: recall@1.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pc_pcan` | 0.877 | 0.725 | 0.775 | 0.857 -> 0.090 | pass |
| 778 | `pc_pcan_s778` | 0.888 | 0.725 | 0.775 | 0.799 -> 0.086 | pass |
| 779 | `pc_pcan_s779` | 0.892 | 0.725 | 0.775 | 0.734 -> 0.089 | pass |
| 780 | `pc_pcan_s780` | 0.883 | 0.725 | 0.775 | 0.931 -> 0.091 | pass |
| 781 | `pc_pcan_s781` | 0.903 | 0.725 | 0.775 | 0.836 -> 0.102 | pass |

All 5 finished seeds: mean 0.889, range 0.877 - 0.903 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| database | 600 |
| params | 1120337 |
| recall5 | 0.9833 |
| simple_reference_recall1 | 0.725 |
| train_min | 8.3 |
| peak_vram_gb | 2.14 |

</details>

There is no second drive through the same place in these data, so this is not a localisation benchmark. Consecutive frames of one drive can be near duplicates in the database; a recall below 1 does not always mean a wrong place.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pc_pcan_model.pth` (4.5 MB), SHA-256 `d1e0eb86b71416c0d5b1c6519d1151b534f1a43a9b6a80281b64afc3657e4dbe`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_place.py --model pcan --name pc_pcan
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
