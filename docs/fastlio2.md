# FAST-LIO2: Method, Configuration and Results

*Contributor: Narreddy Nishwanth Reddy*

## How it works

FAST-LIO2 [1] tightly couples LiDAR and IMU measurements using an
**iterated error-state extended Kalman filter (iEKF)**:

1. **Predict**: the IMU propagates the state estimate at high rate (~200 Hz).
2. **Deskew**: each point is motion-corrected using its per-point timestamp
   and the IMU-integrated motion between scan start and end.
3. **Update**: each LiDAR scan (10 Hz) corrects the state through
   point-to-plane residuals against a global incremental k-d tree
   (ikd-tree) map, directly inside the iEKF update rather than in a
   separate ICP loop.

Because the IMU supplies a motion prior between scans, FAST-LIO2 tolerates
faster motion than LiDAR-only KISS-ICP and needs no stationary calibration
period. The cost is a dependence on an accurate LiDAR-to-IMU extrinsic, which
it can refine online. It performs **odometry only**: there is no loop
closure, so drift accumulates over long trajectories.

## Configuration used

Configs: [`configs/fastlio2/mid360.yaml`](../configs/fastlio2/mid360.yaml)
(TIERS) and [`configs/fastlio2/drone.yaml`](../configs/fastlio2/drone.yaml)
(live drone topics `/livox/lidar`, `/livox/imu`).

| Setting | Value | Purpose |
|---|---|---|
| `filter_size_surf`, `filter_size_map` | 0.5 m | Voxel downsampling: trades matching precision for compute on the Jetson |
| `blind` | 0.5 m | Drops returns from the platform's own body |
| `extrinsic_est_en` | true | Online LiDAR-IMU extrinsic refinement |
| Extrinsic | Mid-360 factory value | 11–44 mm translation, near-identity rotation |

Run with:

```bash
bash scripts/run_fastlio2.sh <bag> mid360.yaml   # TIERS
bash scripts/run_fastlio2.sh <bag> drone.yaml    # live drone
```

Implementation used: the [Ericsii FAST_LIO_ROS2](https://github.com/Ericsii/FAST_LIO_ROS2)
port. Its per-scan PCD accumulation is commented out upstream, so
`pcd_save_en` never writes a map; maps in this repo are instead rebuilt by
reprojecting raw scans along the estimated trajectory.

## Results

APE RMSE (m), SE(3) Umeyama alignment, no scale correction.

**TIERS (Mid-360)**: FAST-LIO2 is the most consistent method across the
three sequences.

| | IndoorOffice1 | IndoorOffice2 | OutdoorRoad | Average |
|---|:---:|:---:|:---:|:---:|
| FAST-LIO2 | 0.060 | 0.049 | 0.091 | 0.067 (best) |

**Live drone (Jetson Orin NX)**:

| | b1_00 | b1_07 | b2_01 | b2_02 | b2_03 | b2_04 | b2_05 | Avg |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| APE | 0.084 | 0.180 | 0.095 | 0.085 | 0.078 | 0.134 | 0.127 | 0.112 |
| RPE (1 m segments) | 0.100 | 0.178 | 0.152 | 0.115 | 0.075 | 0.149 | 0.147 | 0.131 |

## Observations

- **Fast rotation in a bare scene** is FAST-LIO2's weak spot: 0.180 m on
  batch1_07 (bare arena, fast flight) against 0.078–0.134 m elsewhere. The
  inertial prior survives the poor geometry, but the iEKF linearizes around
  the current estimate, which is only valid while motion between updates is
  small, so fast rotation grows the linearization error.
- It is still far more consistent than KISS-ICP, whose error on the same
  sequence is 0.426 m.
- On the faster live flights DLIO stays ahead of FAST-LIO2 on both APE and
  RPE, consistent with DLIO's continuous-time IMU integration.
- Gradual IMU bias drift or mechanical shifts in the LiDAR-IMU extrinsic
  would hurt FAST-LIO2 more than the IMU-free KISS-ICP; online extrinsic
  refinement partially mitigates this.

## Reference

1. W. Xu et al., "FAST-LIO2: Fast Direct LiDAR-Inertial Odometry," IEEE
   Transactions on Robotics, 2022.
