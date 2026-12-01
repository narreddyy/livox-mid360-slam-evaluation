# LiDAR Sensing: Material and Incidence-Angle Effects

*Contributor: Narreddy Nishwanth Reddy*

Scan matching can only use the points a surface actually returns, so the
materials in a scene set an upper bound on what any odometry or SLAM method
in this repo can achieve. This document summarizes how surface material and
viewing angle affect the Livox Mid-360's measurements, and what that means
for indoor UAV navigation.

## Sensor comparison

The Mid-360 is a solid-state, non-repetitive scanning LiDAR with an
integrated 6-axis IMU. Values below are from the manufacturers' datasheets.

| | Livox Mid-360 | Ouster OS1-32 | Velodyne VLP-16 |
|---|:---:|:---:|:---:|
| Type | Solid-state | Spinning | Spinning |
| Horizontal FOV | 360° | 360° | 360° |
| Vertical FOV | −7° to 52° (59°) | 45° | 30° |
| Range | 40–70 m | 120 m | 100 m |
| Rate (pts/s) | 200,000 | 655,000 | 300,000 |
| Power | 6.5 W | 16 W | 8 W |
| Integrated IMU | Yes | Yes | No |

Why these differences matter on a small UAV:

- **Power**: at 6.5 W the Mid-360 draws roughly 40% of the OS1-32's budget.
  Every watt spent on sensing is unavailable to propulsion, so this maps
  directly to flight time.
- **Integrated IMU**: fixes the LiDAR-to-IMU extrinsic at manufacture,
  removing a calibration step that every LiDAR-inertial method depends on.
- **360° horizontal FOV**: scan matching is constrained in every azimuthal
  direction regardless of yaw, which matters for a UAV that rotates freely.
- **Range** is the trade-off (40–70 m vs 100–120 m), but indoor walls are
  well within that limit.

## Key quantities

- **Reflectivity**: the per-point intensity the sensor reports with each
  range measurement. On the Mid-360 this is an 8-bit value; higher means
  more of the emitted pulse energy came back to the detector.
- **Return density**: the number of valid points a surface yields per scan
  relative to its angular size. A weakly reflecting surface produces returns
  below the detection threshold, so points go *missing* rather than merely
  appearing dim.

Both matter because scan matching needs many well-distributed
correspondences. A surface that returns few points, or returns them
inconsistently between consecutive scans, contributes little to constraining
the pose, and can bias it if the returns it does produce are spurious.

## Material experiment

**Setup**: the sensor was mounted on a fixed stand. Each of five test boards
was presented normal to the beam at four measured standoffs (0.5, 1, 3 and
5 m). The live point cloud was inspected to record the intensity range and
whether the board appeared as a complete surface.

**Return-density categories** (qualitative):

- **Dense**: continuous surface, no visible gaps at all four ranges
- **Sparse**: recognisable but perforated surface
- **Very sparse**: scattered points that do not form a coherent surface
- **Ghost / none**: isolated spurious returns with no surface present

**Results**:

| Material | Reflectivity range | Return density |
|---|:---:|:---:|
| White board | 130–180 | Dense |
| Metal sheet | 140–190 | Dense |
| Semi-transparent fibre | 60–120 | Sparse |
| Black board | 10–50 | Very sparse |
| Transparent fibre | 0–10 | Ghost / none |

**Takeaway**: white and metal surfaces return densely across the full range,
transparent fibre is effectively invisible, and black and semi-transparent
surfaces fall in between. In practice, glass partitions and dark matte
surfaces, both common indoors, are under-represented in the point cloud and
cannot be relied on as geometric anchors.

## Incidence angle and mounting orientation

Return strength falls as the angle of incidence moves away from normal,
because less reflected energy is directed back toward the detector. At
grazing angles the return can drop below the detection threshold entirely,
so a surface seen edge-on contributes few usable points regardless of its
reflectivity.

On a UAV this creates a mounting trade-off:

- **Flat mount**: better downward and lateral coverage of floor and walls,
  which helps constrain vertical motion.
- **Forward tilt**: better incidence angles on obstacles ahead, at the cost
  of that downward view.

On the drone used in this repo the Mid-360 is mounted pitched by about 13°
and rolled by about 5° relative to the Pixhawk.

## Environmental effects (outdoor deployment)

- **Rain and snow** attenuate and scatter emitted pulses.
- **Fog and haze** diffuse the beam and reduce effective range.
- **Direct sunlight** raises the ambient noise floor and lowers signal-to-noise ratio.
- **Dust and particulates** partially block returns.

None of the four evaluated methods handles these explicitly, so they must be
accounted for when deploying a LiDAR-based navigation system outdoors.
