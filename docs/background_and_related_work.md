# Background and Related Work

## LiDAR working principle

A LiDAR measures distance by **time of flight**: it emits a laser pulse and
times the round trip to the surface and back.

```
d = c · t / 2
```

where *d* is the range, *c* the speed of light and *t* the round-trip time
(halved because the pulse travels out and back). Sweeping the beam across
the field of view yields a 3D point cloud each scan.

Because range is measured directly, LiDAR odometry is **metric**: unlike
monocular visual odometry it has no scale ambiguity. That is why every
trajectory in this repo is aligned to ground truth with a rigid SE(3)
transform (rotation and translation) and **no scale correction**.

Matching consecutive point clouds lets a vehicle estimate its own motion
without GNSS or any external infrastructure, which is what makes LiDAR
attractive for UAVs indoors, under canopy or in urban canyons.

The sensor used throughout is the **Livox Mid-360**: solid-state,
non-repetitive scanning, 360° horizontal field of view, integrated 6-axis
IMU. See [`lidar_sensing_and_materials.md`](lidar_sensing_and_materials.md)
for how it compares with spinning LiDARs.

## How the field has developed

Surveys of LiDAR odometry [1] trace a progression:

1. **LiDAR-only scan matching** (e.g. KISS-ICP [2])
2. **Tightly-coupled LiDAR-inertial filtering** (e.g. FAST-LIO2 [3])
3. **Continuous-time formulations** (e.g. DLIO [4])
4. **Factor-graph SLAM with loop closure** (e.g. GLIM [5], LIO-SAM [6])

Each step buys robustness at the cost of more implementation effort and
compute.

## Prior benchmark studies

| Study | What it compares | Platform | Processing |
|---|---|---|---|
| Huang et al. [7] | Point-wise vs feature-wise LiDAR odometry in urban canyons | Ground vehicle | Offline |
| Li et al. [8] | General-purpose localization and mapping across LiDAR types (TIERS Multi-Modal) | Sensor rig | Offline |
| Fortuna et al. [9] | Spinning optomechanical vs MEMS solid-state LiDAR, one SLAM algorithm | Ground rover | Offline |
| Felix et al. [10] | Solid-state vs spinning LiDARs incl. Mid-360, several SLAM methods incl. FAST-LIO2 and GLIM | Walking quadruped | Offline |
| Potokar and Kaess [11] | Ablation of individual odometry pipeline building blocks | Multiple datasets | Offline |

These studies agree that **no single method wins across all platforms and
environments**, but they are run on ground vehicles or quadrupeds and
processed offline.

**What this repo adds**:

1. **Platform**: an indoor UAV, whose flight produces faster and more
   rotational scan-to-scan motion than ground vehicles or quadrupeds.
2. **Sensor**: a low-cost solid-state LiDAR with integrated 6-axis IMU
   throughout, rather than a spinning sensor or a multi-sensor comparison.
3. **Compute**: all methods run on the embedded computer the vehicle
   carries (Jetson Orin NX), so whether a method keeps pace with the sensor
   is part of the result.

## Algorithm selection

Four methods were chosen to **span the design space**, not to enumerate the
literature. All four support ROS 2 natively and read the Mid-360's point
cloud format directly.

| Method | Approach | Compute | Loop closure | Integration effort |
|---|---|---|:---:|---|
| KISS-ICP | Point-to-point ICP + constant velocity | CPU | No | None |
| DLIO | Continuous-time + GICP | CPU | No | Extrinsic, static start |
| FAST-LIO2 | Iterated EKF | CPU | No | LiDAR-IMU extrinsic |
| GLIM | GICP + factor graph | GPU | Yes | Extrinsic, CUDA build |

| Method | Map scope | Drift correction |
|---|---|:---:|
| KISS-ICP | Local (voxel map) | No |
| DLIO | Local (keyframes) | No |
| FAST-LIO2 | Global (ikd-tree) | No |
| GLIM | Global (factor graph) | Yes |

The decisive difference is drift correction: KISS-ICP, DLIO and FAST-LIO2
are pure odometry, so error only accumulates. GLIM alone can detect a
revisit and re-optimize the whole trajectory.

**Scan-matching formulations**: KISS-ICP uses point-to-point ICP; GLIM uses
voxelized GICP, which models each point's neighbourhood as a surface
covariance and is more robust to noise and partial overlap; FAST-LIO2 uses
point-to-plane residuals inside its filter update. All of them need
geometric variety in the scene to constrain motion along every axis.

**Excluded**: LIO-SAM [6] was attempted but diverged completely (APE about
328 m) with the Mid-360's 6-axis IMU; see
[`../TIERS_DATASET.md`](../TIERS_DATASET.md).

## References

1. D. Lee, M. Jung, W. Yang, A. Kim, "LiDAR Odometry Survey: Recent
   Advancements and Remaining Challenges," arXiv:2312.17487, 2023.
2. I. Vizzo et al., "KISS-ICP: In Defense of Point-to-Point ICP," RA-L, 2023.
3. W. Xu et al., "FAST-LIO2: Fast Direct LiDAR-Inertial Odometry," T-RO, 2022.
4. K. Chen, B. T. Lopez, A. Agha-mohammadi, A. Mehta, "Direct LiDAR-Inertial
   Odometry: Lightweight LIO with Continuous-Time Motion Correction," ICRA, 2023.
5. K. Koide et al., "GLIM: 3D Range-Inertial Localization and Mapping," 2024.
   https://github.com/koide3/glim
6. T. Shan et al., "LIO-SAM: Tightly-coupled Lidar Inertial Odometry via
   Smoothing and Mapping," IROS, 2020.
7. F. Huang, W. Wen, J. Zhang, L.-T. Hsu, "Point Wise or Feature Wise?
   Benchmark Comparison of Public Available LiDAR Odometry Algorithms in
   Urban Canyons," arXiv:2104.05203, 2021.
8. Q. Li, X. Yu, J. Peña Queralta, T. Westerlund, "Multi-Modal Lidar Dataset
   for Benchmarking General-Purpose Localization and Mapping Algorithms,"
   arXiv:2203.03454, 2022.
9. S. Fortuna et al., "Comparative Analysis of LiDAR-SLAM Systems: A Study of
   a Motorized Optomechanical LiDAR and an MEMS Scanner LiDAR," Sensors 25(17),
   2025.
10. D. M. K. Felix et al., "Lidar Variability: A Novel Dataset and Comparative
    Study of Solid-State and Spinning Lidars," arXiv:2507.04321, 2025.
11. E. Potokar, M. Kaess, "A Comprehensive Evaluation of LiDAR Odometry
    Techniques," arXiv:2507.16000, 2025.
