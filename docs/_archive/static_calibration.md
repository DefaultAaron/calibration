# Static Calibration for Camera, LiDAR, and Cross-Sensor Systems

> **ARCHIVED (2026-05-13)** — superseded by `docs/planning/workflow_v1.md` (end-to-end workflow, top-3 OSS stack, production hardening, AGREED through 6 rounds of plan-conflictor review) and `docs/planning/task_breakdown.md` (1a required / 1b best-practice gating). Kept only as historical context for the early GPT-derived survey; do **not** treat anything below as authoritative. Any conflict with the planning docs above is resolved in favor of the planning docs.

## Overview

Static calibration refers to estimating the spatial relationship (extrinsic parameters) between sensors while the sensor rig itself remains stationary. The process may still involve moving a calibration target, but does not require motion trajectories, SLAM, or hand-eye calibration sequences.

This document summarizes common approaches for:

- Camera ↔ Camera calibration
- LiDAR ↔ LiDAR calibration
- Camera ↔ LiDAR calibration
- Multi-sensor calibration
- Target-based and targetless methods
- Modern learning-based approaches

---

# 1. Calibration Fundamentals

## Extrinsic Calibration

Extrinsic calibration estimates the rigid transformation:

\[
T =
\begin{bmatrix}
R & t \\
0 & 1
\end{bmatrix}
\in SE(3)
\]

where:

- \(R \in SO(3)\): rotation matrix
- \(t \in \mathbb{R}^3\): translation vector

The goal is to align coordinate systems between sensors.

---

## Intrinsic Calibration

Intrinsic calibration estimates sensor-specific internal parameters.

Examples:

### Camera
- focal length
- principal point
- distortion coefficients

### LiDAR
Usually factory calibrated, but may include:
- beam angle correction
- timing offset
- intensity calibration

---

# 2. Camera ↔ LiDAR Static Calibration

This is one of the most important calibration tasks in autonomous driving and robotics.

---

## 2.1 Checkerboard-Based Calibration

### Workflow

1. Place checkerboard in shared FoV
2. Detect corners in camera image
3. Detect plane/edges in LiDAR
4. Solve geometric alignment

### Advantages

- Simple
- Accurate
- Widely supported

### Disadvantages

- LiDAR corner localization can be noisy
- Requires high point density

---

## 2.2 AprilTag / ArUco Board Calibration

### Workflow

1. Detect AprilTags in image
2. Estimate tag pose
3. Fit planar structure in LiDAR
4. Optimize extrinsic transform

### Advantages

- More robust than checkerboards
- Easier automation
- Better for large-scale systems

### Common Usage

- Autonomous vehicles
- Robotics
- Industrial inspection

---

## 2.3 Sphere-Based Calibration

### Principle

Spheres are invariant to viewpoint.

LiDAR:
- fit sphere center from point cloud

Camera:
- detect sphere contour

### Advantages

- Robust geometry
- High LiDAR accuracy

### Disadvantages

- Camera localization harder
- More expensive setup

---

## 2.4 Retroreflective Target Calibration

Uses highly reflective materials.

### Advantages

- Strong LiDAR return intensity
- Easy segmentation

### Common Usage

- Automotive-grade calibration
- Long-range LiDAR systems

---

# 3. Targetless Camera ↔ LiDAR Calibration

No dedicated calibration target required.

---

## 3.1 Edge Alignment

### Idea

Align:

- image gradients
- projected LiDAR depth edges

### Optimization Objective

Minimize edge mismatch between modalities.

### Advantages

- No target required
- Can work in urban scenes

### Limitations

- Sensitive to initialization
- Lower precision

---

## 3.2 Mutual Information (MI)

### Principle

Maximize statistical dependency between:

- image intensity
- LiDAR reflectance/depth

### Advantages

- No explicit correspondences needed
- Robust to texture variation

### Applications

- Robotics
- Medical image registration

---

## 3.3 Semantic Alignment

### Workflow

1. Perform semantic segmentation
2. Extract semantic objects:
   - poles
   - lanes
   - vehicles
   - buildings
3. Align semantic structures

### Advantages

- Robust in structured urban environments

### Disadvantages

- Depends on segmentation quality

---

# 4. LiDAR ↔ LiDAR Calibration

Generally easier because both sensors provide geometric data.

---

## 4.1 ICP (Iterative Closest Point)

### Variants

- Point-to-point ICP
- Point-to-plane ICP
- Generalized ICP (GICP)
- NDT (Normal Distribution Transform)

### Workflow

1. Capture overlapping scans
2. Find correspondences
3. Optimize rigid transform

---

## 4.2 Plane-Based Calibration

### Principle

Use planar structures:
- walls
- floor
- calibration boards

### Advantages

- Fast optimization
- Stable in indoor environments

---

# 5. Multi-Camera Static Calibration

Standard computer vision problem.

---

## Common Targets

- Checkerboard
- ChArUco board
- AprilTag grid

---

## Typical Pipeline

1. Intrinsic calibration
2. Stereo matching
3. Bundle adjustment
4. Multi-view optimization

---

# 6. Joint Camera + LiDAR + IMU Calibration

Used in robotics and autonomous systems.

---

## Common Toolchains

### Kalibr

GitHub:
https://github.com/ethz-asl/kalibr

Features:
- camera calibration
- IMU calibration
- temporal calibration

---

### Autoware Calibration Tools

Documentation:
https://autowarefoundation.github.io/autoware-documentation/main/how-to-guides/integrating-autoware/creating-vehicle-and-sensor-model/calibrating-sensors/

---

### Apollo Calibration

GitHub:
https://github.com/ApolloAuto/apollo/tree/master/modules/calibration

---

### Livox Calibration Tool

GitHub:
https://github.com/Livox-SDK/livox_camera_lidar_calibration

---

# 7. Learning-Based Calibration

Modern approaches use neural networks to estimate calibration directly.

---

## Typical Inputs

- RGB image
- Point cloud
- depth projection

---

## Typical Outputs

Predicted extrinsic parameters:
- rotation
- translation

---

## Methods

### CNN-Based Regression

Directly regress calibration parameters.

---

### Differentiable Projection

Optimize projection consistency through differentiable rendering.

---

### Cross-Modal Transformers

Learn correspondences between:
- image features
- point cloud features

---

## Advantages

- Online recalibration
- Drift correction
- Reduced manual effort

---

## Limitations

- Requires training data
- Lower precision than geometry-based methods
- Harder verification for safety-critical systems

---

# 8. Neural Implicit Calibration

Emerging research direction.

---

## Approaches

### NeRF-Based Calibration

Jointly optimize:
- scene representation
- camera poses
- sensor extrinsics

---

### Gaussian Splatting-Based Calibration

Use differentiable rendering for:
- geometry alignment
- photometric alignment

---

## Potential Advantages

- Online calibration
- Large-scale fleet optimization
- Continuous refinement

---

## Current Limitations

- Computationally expensive
- Not yet industry standard
- Sensitive to scene quality

---

# 9. Recommended Practical Setup

## Autonomous Driving Systems

### Camera ↔ LiDAR

Recommended:
- AprilTag board
- ChArUco board
- multiple viewpoints
- bundle adjustment refinement

---

### LiDAR ↔ LiDAR

Recommended:
- GICP
- plane-rich environments

---

### Full Sensor Rig

Typical industrial workflow:

1. Intrinsic calibration
2. Camera-camera calibration
3. LiDAR-camera calibration
4. Global optimization
5. Temporal synchronization

---

# 10. Comparison Summary

| Method | Target Required | Accuracy | Automation | Complexity |
|---|---|---|---|---|
| Checkerboard | Yes | High | Medium | Low |
| AprilTag | Yes | High | High | Low |
| Sphere | Yes | Very High | Medium | Medium |
| ICP | No | Medium-High | High | Medium |
| Edge Alignment | No | Medium | High | Medium |
| Mutual Information | No | Medium | High | High |
| Semantic Alignment | No | Medium | High | High |
| Learning-Based | Optional | Medium | Very High | High |
| Neural Implicit | Optional | Experimental | Medium | Very High |

---

# 11. Key Research Directions

## Current Trends

### Online Calibration
Continuous correction during deployment.

### Self-Supervised Calibration
Reducing need for calibration targets.

### Multi-Modal Fusion
Joint optimization across:
- camera
- LiDAR
- radar
- IMU

### Neural Scene Representation
Using:
- NeRF
- Gaussian Splatting
- implicit geometry

for calibration and perception jointly.

---

# 12. Useful Open-Source Projects

## Kalibr
https://github.com/ethz-asl/kalibr

## OpenCalib
https://github.com/PJLab-ADG/SensorsCalibration

## Apollo Calibration
https://github.com/ApolloAuto/apollo/tree/master/modules/calibration

## Autoware Calibration
https://autowarefoundation.github.io/autoware-documentation/main/how-to-guides/integrating-autoware/creating-vehicle-and-sensor-model/calibrating-sensors/

## Livox Camera-LiDAR Calibration
https://github.com/Livox-SDK/livox_camera_lidar_calibration

---

# 13. Recommended Strategy for Research Projects

## Small-Scale Research

Recommended:
- AprilTag or ChArUco boards
- OpenCV + PnP
- GICP refinement

---

## Autonomous Driving Research

Recommended:
- multi-target calibration
- bundle adjustment
- temporal synchronization
- semantic consistency validation

---

## Online Fleet Calibration

Recommended exploration:
- self-supervised optimization
- neural implicit methods
- semantic alignment
- differentiable rendering

---
