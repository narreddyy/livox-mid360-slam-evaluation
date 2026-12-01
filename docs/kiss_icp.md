# KISS-ICP: Method, Configuration and Results

KISS-ICP [1] is the LiDAR-only baseline in this benchmark: it needs no IMU
and no calibration, which makes it the simplest of the four methods to
deploy, and the most exposed to fast motion.

## How it works

1. **Deskew**: with no IMU, motion distortion within a scan is approximated
   with a **constant-velocity model** (the previous scan-to-scan motion).
2. **Downsample**: a voxel grid reduces point density while keeping
   geometric structure.
3. **Register**: **point-to-point ICP** against a local voxel map. Each
   source point is matched to its nearest neighbour in the map, and the
   rigid transform minimizing the sum of squared point-to-point distances
   is solved iteratively. An **adaptive correspondence threshold** rejects
   outliers, and the constant-velocity model provides the initial guess.
4. **Output**: a pose per scan (10 Hz). There is no loop closure and no
   global map, so drift is never corrected.

**Strength**: works from a point cloud stream alone, with no extrinsic
calibration and no stationary start.

**Weakness**: its only motion prior is the previous velocity. Under fast or
highly rotational motion the initial guess is poor, and with no inertial
backstop it has nothing to recover with.

## Running it

```bash
pip install kiss-icp
bash scripts/run_kiss_icp.sh <bag> /livox/lidar         # live drone
bash scripts/run_kiss_icp.sh <bag>                      # TIERS
```

The script sets `max_range` to 60 m (via the `kiss_icp_data` environment
variable, since kiss-icp 1.3.x dropped the CLI flag), removing low-confidence
returns near the Mid-360's operating limit. Deskewing is on by default.

## Results

APE RMSE (m), SE(3) Umeyama alignment, no scale correction.

**TIERS (Mid-360)**

| | IndoorOffice1 | IndoorOffice2 | OutdoorRoad | Average |
|---|:---:|:---:|:---:|:---:|
| KISS-ICP | 0.124 | 0.079 | 0.089 | 0.097 |

Outdoors, the rich road-side geometry makes plain LiDAR-only ICP competitive
with LiDAR-inertial fusion (0.089 m vs 0.087–0.091 m for the others). Its
worst TIERS result comes indoors, on IndoorOffice1.

**Live drone (Jetson Orin NX)**

| | b1_00 | b1_07 | b2_01 | b2_02 | b2_03 | b2_04 | b2_05 | Avg |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| APE | 0.046 | **0.426** | 0.086 | 0.067 | 0.043 | 0.094 | 0.098 | 0.123 |
| RPE (1 m segments) | 0.064 | **0.516** | 0.143 | 0.114 | 0.062 | 0.138 | 0.223 | 0.180 |

## Failure analysis: speed and geometry together

The live sequences separate two stressors:

| | Slow (0.48–0.65 m/s) | Fast (1.04–1.23 m/s) |
|---|---|---|
| **Bare arena** (flat parallel walls) | batch1_00: **0.046 m** | batch1_07: **0.426 m** |
| **Cluttered arena** (gates, panels, boxes) | batch2_01–03: 0.043–0.086 m | batch2_04–05: 0.094–0.098 m |

- Slow flight in the bare arena: among its best results.
- Fast flight in clutter: moderate degradation.
- Fast flight in the bare arena: outright failure, about four times its
  next-worst result.

Neither sparse geometry nor fast motion alone explains the failure; it is
their combination. In a bare rectangular room almost all correspondences lie
on large parallel planes. These constrain motion normal to each wall but
barely constrain sliding along it, and give little near-field structure to
anchor rotation. Fast rotation breaks the constant-velocity prior at exactly
the moment the scene offers the fewest well-conditioned correspondences to
recover from a poor initial guess. The RPE spike on the same sequence
(0.516 m) shows this is a local tracking breakdown, not slow accumulated
drift.

## Limitations

- No IMU, so no motion prior beyond constant velocity: the least suitable of
  the four methods for aggressive UAV motion.
- No loop closure: drift accumulates on long trajectories.
- On the positive side, being IMU-free it is immune to IMU bias drift or
  shifts in the LiDAR-IMU extrinsic, which affect FAST-LIO2 and GLIM.

## Reference

1. I. Vizzo et al., "KISS-ICP: In Defense of Point-to-Point ICP: Simple,
   Accurate, and Robust Registration If Done the Right Way," IEEE Robotics
   and Automation Letters, 2023.
