# Dataset Survey and LiDAR Variability

*Contributor: Narreddy Nishwanth Reddy*

Several public multi-modal LiDAR datasets were reviewed before choosing the
offline evaluation data. This document compares them with the live UAV
dataset recorded for this repo, and explains why the TIERS LiDAR Variability
dataset was chosen.

## Datasets reviewed

| Dataset | Year | Platform | Environment | Ground truth |
|---|:---:|---|---|---|
| TIERS Multi-Modal LiDAR [1] | 2022 | Sensor rig | Indoor / outdoor | Motion capture |
| Multi-LiDAR Multi-UAV [2] | 2023 | UAV | Indoor / outdoor | Motion capture, GNSS |
| UniPilot [3] | 2025 | Multiple | Mixed | Varies |
| **TIERS LiDAR Variability [4]** (used here, called "TIERS") | 2025 | Quadruped | Indoor / outdoor | Motion capture, GNSS-RTK |
| Live UAV dataset (this repo) | 2026 | UAV | Indoor arena | Motion capture (VICON) |

### Notes on each

- **TIERS Multi-Modal LiDAR** combines five LiDARs (Velodyne VLP-16,
  Ouster OS0 and OS1, Livox Horizon and Avia) and a lidar camera across
  indoor, road and forest sequences with motion-capture ground truth. It
  predates the Mid-360 and contains no data from it.
- **Multi-LiDAR Multi-UAV** also mixes spinning and solid-state units with
  motion-capture and GNSS ground truth, but its sensors observe a UAV *from
  the ground*. It is built for UAV detection and tracking by an external
  observer, so its ground truth describes a tracked target, not the
  trajectory of the sensing platform. Not suitable for onboard odometry.
- **UniPilot** spans several robot embodiments and was collected on the same
  class of embedded computer used here (Jetson Orin NX).
- **TIERS LiDAR Variability** records a Livox Avia, a Livox Mid-360, an
  Ouster OS0-128 and a RealSense L515 synchronously on a walking quadruped
  (Unitree B1), with OptiTrack motion capture indoors and GNSS-RTK outdoors.

## Why TIERS LiDAR Variability was chosen

1. **Right sensor, right viewpoint**: it is recorded from the moving
   platform's own perspective and includes Mid-360 sequences with both indoor
   motion-capture and outdoor GNSS-RTK ground truth, so one dataset covers
   both target conditions in the form odometry evaluation needs.
2. **Revisitation**: its indoor sequences revisit the same places, which is
   needed to exercise loop closure (GLIM).
3. **Short sequences**: short enough to re-run all four methods many times
   during integration and parameter tuning.

All three of its Mid-360 sequences are used: IndoorOffice1, IndoorOffice2 and
the first segment of OutdoorRoad, 227 s in total. See
[`TIERS_DATASET.md`](../TIERS_DATASET.md) for results.

## Limitation and the live UAV dataset

TIERS was recorded on a walking quadruped, whose slow, smooth motion differs
from UAV flight. That limitation is what motivates the live UAV dataset in
the main [`README.md`](../README.md): seven sequences flown in a VICON arena
across two deliberately different scene configurations (bare arena vs.
progressively denser obstacle course).

## References

1. Q. Li, X. Yu, J. Peña Queralta, T. Westerlund, "Multi-Modal Lidar Dataset
   for Benchmarking General-Purpose Localization and Mapping Algorithms,"
   arXiv:2203.03454, 2022.
2. I. Catalano, X. Yu, J. Peña Queralta, "Towards Robust UAV Tracking in
   GNSS-Denied Environments: A Multi-LiDAR Multi-UAV Dataset," IEEE ROBIO, 2023.
3. M. Kulkarni et al., "UniPilot: Enabling GPS-Denied Autonomy Across
   Embodiments," arXiv:2509.11793, 2025.
4. D. M. K. Felix et al., "Lidar Variability: A Novel Dataset and Comparative
   Study of Solid-State and Spinning Lidars," arXiv:2507.04321, 2025.
