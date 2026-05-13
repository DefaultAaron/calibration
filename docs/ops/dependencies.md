# Dependency Inventory & Acquisition Plan

Tracking doc for every third-party source code repository, library, application, vendor SDK, and reference resource the project depends on. Each line carries a checkbox — tick when acquired locally. The list mirrors the OSS-first stack defined in [`../planning/workflow_v1.md`](../planning/workflow_v1.md) §1 + §8 (license + deployment matrix), the R0 closure items in [`../planning/task_breakdown.md`](../planning/task_breakdown.md) §2 (especially Gate A toolchain entries + Gate A' 1b cross-cal entries + Gate B publisher plumbing).

Conventions:

- `uv add <pkg>` / `uv sync --extra <name>` — for Python packages already declared in `pyproject.toml`.
- `git clone <url> <calibration-repo>/<dir>` — for vendored OSS calibration repos. Top-level dirs are gitignored; track upstream commit + local changes in `THIRD_PARTY_LICENSES.md` (per [`../../CLAUDE.md`](../../CLAUDE.md) "Vendoring policy"). Also add to `.gitignore` + `.graphifyignore` in the same change.
- "Verify URL" markers (⚠ verify) flag entries where the upstream repo URL must be confirmed before clone — do not run blind.
- License + deployment cell mirrors `workflow_v1.md` §8 once the candidate is selected per sub-problem.

## §1 Python packages (uv-managed)

Already declared in `pyproject.toml`; run from `<calibration-repo>`.

**Important:** `uv sync` is destructive on extras — running it with one `--extra` removes any extras you previously installed but didn't repeat. To install both `camlidar` and `lidar` together, pass both flags in the same command (or use `--all-extras`). Running them sequentially will leave you with only the most recent extra active.

```bash
uv sync                                    # base only
uv sync --extra camlidar --extra lidar     # base + small-gicp + laspy (recommended)
# OR
uv sync --all-extras                       # base + every optional extra
```

Use a single-extra form only when you intentionally want to drop the others:

```bash
uv sync --extra camlidar   # base + small-gicp (removes laspy if previously installed)
uv sync --extra lidar      # base + laspy        (removes small-gicp if previously installed)
```

- [ ] **numpy** — base
- [ ] **scipy** — base
- [ ] **opencv-python** — base; intrinsic recalibration fallback + Cam-W ↔ Cam-T glue
- [ ] **open3d** — base; LiDAR ↔ LiDAR + cross-cal helpers
- [ ] **pyyaml** — base; matrix YAML I/O
- [ ] **tqdm** — base
- [ ] **matplotlib** — base; residual plots
- [ ] **jsonschema** — base; matrix schema validator (R0.8 Gate B)
- [ ] **small-gicp** — `--extra camlidar`; LiDAR ↔ LiDAR primary tool (workflow §1 top-3)
- [ ] **laspy** — `--extra lidar`; LAS/LAZ point cloud reader

## §2 Vendored OSS calibration repositories

Clone at top level (`<calibration-repo>/<dir>/`); gitignored. Each clone must pin a specific upstream commit and add an entry to `THIRD_PARTY_LICENSES.md` (upstream URL + commit + license + local-changes summary).

### §2.1 Primary stack (top-3 from workflow §1, license-cleared per §8)

- [ ] **Kalibr** — BSD. Multi-camera extrinsic (Cam-W ↔ Cam-T projection only; 1a.C.extrinsic). Bench primary; on-vehicle ⚠ Docker.

  ```bash
  cd <calibration-repo>
  git clone https://github.com/ethz-asl/kalibr.git
  # Build via the upstream Dockerfile; bench-only primary use until on-vehicle validation completes.
  ```

- [ ] **direct_visual_lidar_calibration (DVLC, koide3)** — MIT. Cam ↔ LiDAR (1b.X.M1P held-out cross-check + online drift advisory). Bench primary; on-vehicle ⚠ ROS+PCL+GTSAM+Ceres deps.

  ```bash
  cd <calibration-repo>
  git clone https://github.com/koide3/direct_visual_lidar_calibration.git
  ```

  **FORBIDDEN — do NOT enable** the SuperGlue feature-matching init path; SuperGlue is non-commercial-licensed (workflow §8 hard rule).

- [ ] **OCaMo** — MIT (verify on clone). Advisory-only online drift monitor; Tier 1-2 routing only (workflow §8). Bench primary; on-vehicle ⚠ verify Orin build. ⚠ **Verify URL** — confirm upstream repo before clone.

  ```bash
  # Upstream URL TBD — confirm in R0 alongside ROS distro decision (R0.3).
  ```

### §2.2 Adjuncts / fallback paths

- [ ] **camodocal** — fisheye / omnidirectional recalibration path if R0.1 lens variant resolves to a non-pinhole model.

  ```bash
  cd <calibration-repo>
  git clone https://github.com/hengli/camodocal.git
  ```

- [ ] **apriltag_ros** — ROS-coupled AprilTag detection plumbing for 1b cam ↔ LiDAR target capture.

  ```bash
  cd <calibration-repo>
  git clone https://github.com/AprilRobotics/apriltag_ros.git
  ```

- [ ] **lidar_camera_calibration** — alternate target-based Cam ↔ LiDAR pipeline. ⚠ **Verify URL** (multiple repos with similar names).

  ```bash
  # Confirm upstream identity (Autoware? ankitdhall? Livox?) before clone.
  ```

### §2.3 Reference architecture (NOT cloned by default — gate-dependent)

- [ ] **TIER IV CalibrationTools** — **GPL-3.0** (copyleft). Reference architecture only (sensor-kit pattern, manager UI). Bench-only clone permitted **iff R0.4 legal stance clears** (Gate A'); never bundled into on-vehicle runtime; never redistributed.

  ```bash
  # After R0.4 closure with bench-only constraint documented:
  cd <calibration-repo>
  git clone https://github.com/tier4/CalibrationTools.git
  ```

- [ ] **Apollo calibration** — Apache-2.0 but tightly coupled to Apollo runtime; **reference only** (do not bundle).

  ```bash
  # Read-only; clone elsewhere if studying:
  git clone https://github.com/ApolloAuto/apollo.git
  ```

- [ ] **OpenCalib (PJLab SensorsCalibration)** — Apache-2.0 but maintenance stale >1yr (workflow §8 maintenance gate fails); taxonomy reference only.

  ```bash
  # Read-only:
  git clone https://github.com/PJLab-ADG/SensorsCalibration.git
  ```

## §3 ROS / system-level toolchains

- [ ] **ROS 2 distro** — Humble / Jazzy decision **pending R0.3**. Required transitively by Kalibr (Docker), DVLC, apriltag_ros, Autoware calibration tools.

  ```bash
  # After R0.3 closure picks a distro, follow official ROS docs.
  ```

- [ ] **Autoware `extrinsic_calibration_manager`** — pulled with Autoware install, not a standalone repo. Use as multi-LiDAR registration scaffold once R0.3 closes.

- [ ] **GTSAM** — DVLC build dep. Install via apt (ROS 2 distro PPA) or source.
- [ ] **Ceres Solver** — DVLC build dep. Install via apt or source.
- [ ] **PCL** — DVLC build dep. Install via apt (ROS 2 distro PPA).

Per-tool install runbooks land under `docs/ops/<tool>_install.md` as each is exercised.

## §4 Vendor SDK & drivers (proprietary / portal-gated)

- [ ] **Senyun (森云) Camera SDK** — vendor-supplied API for reading factory intrinsics from Cam-W (SG3S-ISX031C-GMSL2F) + Cam-T (SG8S-AR0820C). R0.2 (Gate A) closure depends on obtaining this and confirming I2C / SDK / CLI flavor + whether ISP applies stored intrinsics to YUV output in-flight.

  ```
  Acquisition: Senyun customer portal / sales contact (no public mirror).
  ```

- [ ] **RoboSense rslidar_sdk** — capture pipeline driver for M1P + Helios 32. Same SDK family covers all three LiDAR units.

  ```bash
  cd <capture-host-or-vehicle>
  git clone https://github.com/RoboSense-LiDAR/rslidar_sdk.git
  ```

## §5 Hardware (physical targets — not source code, listed for completeness)

- [ ] **ChArUco / AprilTag36h11 印刷靶** — 1a 相机内参 / 多相机标定。Printable; A0-A1 stiff backing. Not an R0 item.

  ```
  Generate via OpenCV / apriltag-generation utility; print at calibrated DPI on rigid foam-core.
  ```

- [ ] **0.5m × 0.5m retroreflective AprilTag (3M DG3 backing)** — 1b far-distance Cam-T ↔ M1P target. **R0.5 (Gate A')** closure depends on manufacturing this with spec_artifact_hash logged per workflow_v1.md §10.

  ```
  Acquisition: print AprilTag36h11 pattern on 3M Diamond Grade DG3 retroreflective film;
  laminate onto rigid backing; serial-number on back; log SHA-256 of the spec YAML.
  ```

## §6 Coordinated sibling repository

- [ ] **traffic-light** — sibling repo at `../traffic-light/`. Calibration matrices publish to its `runs/_camera_calib_<baseline>mm.yaml`. Already cloned by user (per CLAUDE.md "Relationship to traffic-light").

  ```bash
  # If not present:
  cd /Users/aaron/Documents/Projects/mingtai/
  # git clone <traffic-light-upstream> traffic-light  # confirm URL with project owner.
  ```

## §7 Acquisition checklist by R0 Gate

Minimum needed to close each Gate. Each item below is a *summary* checkbox — drill into the §1-§5 lists above for the actual commands.

**Gate A (5 items, blocks Phase 1a / Phase 2 entry):**

- [ ] §1 Python deps installed (`uv sync --extra camlidar --extra lidar` succeeds; or `uv sync --all-extras`)
- [ ] §2.1 Kalibr cloned + bench Docker build verified
- [ ] §4 Senyun SDK obtained (closes R0.2)
- [ ] §4 RoboSense rslidar_sdk cloned (for capture pipeline)
- [ ] §3 ROS 2 distro chosen (R0.3) + bench install complete

**Gate A' (2 items, blocks Phase 1b cross-cal):**

- [ ] §2.1 DVLC cloned + bench build verified (SuperGlue path disabled)
- [ ] §2.2 apriltag_ros cloned
- [ ] §5 retroreflective target manufactured + spec hash logged (closes R0.5)
- [ ] R0.4 GPL legal review documented (decides §2.3 TIER IV CalibrationTools clone eligibility)

**Gate B (2 items, blocks first published_matrix flow):**

- [ ] §1 jsonschema present (already in base — auto-checked)
- [ ] Skeleton scripts implemented in `<calibration-repo>/scripts/` (NOT a clone — first-party deliverable for R0.8):
  - [ ] `scripts/publish_matrix.py` (workflow §12)
  - [ ] `scripts/manifest_resolver.py` (workflow §4)
  - [ ] `scripts/validate_matrix_schema.py` (workflow §13)
  - [ ] `tests/test_anti_stereo_ast.py` (workflow §11)

**Gate C (2 items, blocks first R1 phase report):**

- (No download / clone — these are doc deliverables: `docs/integration/v0_protocol.md` (R0.9), `docs/integration/extrinsic_change_protocol.md` (R0.10), Phase 1 decision-rule quantification (R0.11). See task_breakdown.md §2.)

## §8 Tracking

When an item is acquired locally:

1. Tick its checkbox in this doc.
2. If it's a vendored clone (§2): add an entry to `THIRD_PARTY_LICENSES.md` (upstream URL + commit hash + license + local-changes summary), and add the top-level dir to `.gitignore` + `.graphifyignore` in the same change.
3. If it's a vendor SDK with restricted distribution (§4): note the access source (portal account, sales contact, internal mirror) in a private note — never commit credentials.
4. If it's a hardware target (§5): record the manufacturing spec + serial number + `spec_artifact_hash` per workflow_v1.md §10.
