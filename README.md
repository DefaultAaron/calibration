# Calibration

Multi-sensor calibration pipeline for the autonomous-driving stack whose perception component lives at `../traffic-light/`. Outputs feed directly into the detector's inference path (Cam-W / Cam-T intrinsics for undistortion, camera↔LiDAR extrinsics for LiDAR-aided distance GT, fusion ROI masks). Sync protocol, capture cadence, freshness, and the calibration archive contract are mirrored from [`../traffic-light/docs/data/r2_data_collection_sop.md`](../traffic-light/docs/data/r2_data_collection_sop.md) (R2 SOP) — that document is the single source of truth **except for camera identity**: as of 2026-05-14, R2 SOP §2.1 is known wrong (it lists Cam-W as SG3S-ISX031C at 1920×1536 / 38°; the production rig is two SG8S-AR0820C cameras with H120/H60 lenses). Until R2 SOP §2.1 is corrected, this README + `CLAUDE.md` + `docs/hardware/camera/README.md` are authoritative on camera identity; everything else in R2 SOP still wins on conflict.

## Sensor rig

> ⚠ **Stale, 2026-05-15 update**: the "2 per vehicle" claim below describes the **Phase 1a calibration scope** (front SG8S pair), not the full per-vehicle camera count. Post-2026-05-15 deployment update: **5 cameras / vehicle** — front pair Cam-W (SG8S H120YA) + Cam-T (SG8S H60SA) **in calibration scope**, plus out-of-scope `camera_rear` (SG8S H120YA, single-wide rear), `camera_left` (SG3S H120UA), `camera_right` (SG3S H120UA). Authoritative current spec is in `CLAUDE.md` "Authoritative hardware spec" + `docs/planning/calibration_scope.md` §一 "已登记相机型号" + `docs/hardware/camera/README.md`. This README will be rewritten in the same batch sweep that closes R0.7 (LiDAR sweep) — the changes are landed in the doc tree first, README last to minimize churn.

Cameras (2 in Phase 1a calibration scope; full deployment = 5 per vehicle — see banner above):
- **Cam-W** (wide) — 森云 SG8S-AR0820C-5300-G2A (OnSemi AR0820), 3840×2160 (~8.3 MP), 2.1 µm, HDR only (no LFM), **H120 lens variant (~90° H-FOV measured from factory FX≈1906; nominal 120°)**. Main perception channel; receives the `Cam-N → Cam-W` legacy alias.
- **Cam-T** (tele) — 森云 SG8S-AR0820C-5300-G2A (OnSemi AR0820), 3840×2160 (~8.3 MP), 2.1 µm, HDR only (no LFM), **H60 lens variant (~54° H-FOV measured from factory FX≈3780; nominal 60°)**. Far-distance channel; FOV is a strict subset of Cam-W's center cone.
- **Factory intrinsics**: both cameras store on-board intrinsics (SG8S datasheet p.3) readable via I2C from an EEPROM at slave address `0x51` (separate from the sensor's main I2C address). Distortion model is OpenCV `CALIB_RATIONAL_MODEL` (rational radtan). Phase 1 primary path is **read-and-validate factory values**, with OSS recalibration only on validation failure. Details in `docs/planning/calibration_scope.md` §三.

**Note on R2 SOP §2.1** — the legacy SOP listed Cam-W as SG3S-ISX031C-GMSL2F at 1920×1536 / 38° and Cam-T at 10°. The production rig instead has **two identical SG8S-AR0820C cameras** distinguished only by lens variant (H120 / H60). The SOP needs follow-up correction; until then, this README and `CLAUDE.md` are authoritative on sensor identity.

> ⚠ **Stale, queued for R0.7 sweep** (2026-05-15): the LiDAR + baseline-position + sync descriptions below predate the 2026-05-15 CAD mount survey ([`docs/hardware/vehicle_mount.md`](docs/hardware/vehicle_mount.md)). Per CAD: M1P is at cab front-low (z ≈ 1182 mm), not roof; `baseline_id=250mm` is also at cab front-low (z ≈ 1173 mm), not roof; full rig has 1 M1P + **5 sub-LiDARs** (Hypothesis C working assumption: 2 Bpearl roof corners + 2 Helios 32 under-mirror + 1 Bpearl rear), not just 2 Helios 32. Treat [`docs/hardware/vehicle_mount.md`](docs/hardware/vehicle_mount.md) + [`docs/planning/calibration_scope.md`](docs/planning/calibration_scope.md) §一 "Frame tree 约定" as authoritative; this README will be rewritten in one batch when R0.7 closes (same protocol as the 2026-05-14 SG3S→SG8S sensor sweep).

LiDAR (3 per vehicle):
- **M1P** — RoboSense RS-LiDAR-M1P, roof-forward mount, MEMS solid-state, 120° H × 25° V FOV, 0.5–200 m range, 0.2° angular resolution, 10 Hz, PTP+GPS sync. Forward 3D ground-truth channel for distance proxy + depth fusion.
- **Helios-L / Helios-R** — RoboSense Helios 32 (×2), under left/right mirrors for blind-spot coverage. 32-beam spinning, 360° H, 10 Hz, PTP sync. Geometry-only role for future R3 lateral fusion — not on the critical TL detection path.

Baselines + mounts:
- `baseline_id = 50mm` — under license plate (low/front mount; one vehicle type).
- `baseline_id = 250mm` — at roof (high/front mount, co-located with M1P; the other vehicle type).
- Every **published** matrix carries `baseline_id ∈ {50mm, 250mm}` (factory-intrinsic archive is vehicle-independent and is the one exception — `docs/planning/calibration_scope.md` §二).

Sync: PTP (IEEE 1588), shared domain with all 3 LiDARs and both cameras. Drift target <1 ms; single-frame >5 ms emits `sync_warn`; sustained >100 ms marks the session unusable.

Authoritative per-sensor product manuals live in [`docs/hardware/`](docs/hardware/) (committed to git as binary reference).

**Anti-stereo rule (R2 SOP §339):** Cam-W + Cam-T share the same sensor (SG8S-AR0820C) but have asymmetric lenses (H120 / H60 → FX≈1906 vs ≈3780) and ≤25 cm baseline. Even with identical sensors, the pair must NOT be calibrated as a stereo ranging pair: at TL distances (10-100 m) the short baseline gives poor depth resolution, and the lens asymmetry constrains useful matching to the narrow tele cone where Cam-W is sampled at a different angular resolution. Their joint extrinsic exists for pixel projection alignment, fusion ROI, and co-labeling QA; LiDAR is the 3D ground truth source.

## Scope — three phases

1. **Static / initial calibration** — per-camera intrinsics, per-baseline Cam-W ↔ Cam-T extrinsic (projection use only), camera↔LiDAR extrinsics, time-alignment validation. Target-based on bench / parking lot.
2. **Motion / online calibration** — drive-time refinement on natural scene features. Only entered once Phase 1 ships per-baseline baselines and a frozen "basis driving segment" exists for regression-checking online improvements against static performance.
3. **Maintenance recalibration** — drift detection, scheduled re-runs (R2 SOP: monthly + post-intervention), `stale=true` triggers, and the reverse-dependency protocol when extrinsics change (downstream GT may need recompute).

## Principle: integrate, don't reinvent

This project wraps and evaluates **mature open-source calibration tools** rather than writing algorithms from scratch. Candidate stack (final selection per sub-problem is decided by the `oss-tool-vetter` agent using three-way parallel research; see [`docs/planning/calibration_scope.md`](docs/planning/calibration_scope.md) §三):

| Sub-problem | Candidate tools |
|---|---|
| Camera intrinsics (per camera) | **Primary:** read + validate vendor-stored factory intrinsics. **Validation / recalibration fallback:** OpenCV `calibrateCamera` (checkerboard / ChArUco), ROS `camera_calibration` / `image_pipeline`, Kalibr `kalibr_calibrate_cameras`, `camodocal` |
| Cam-W ↔ Cam-T extrinsic (projection only — **not** stereo ranging) | Kalibr multi-cam, `camodocal`. Evaluated inside the Cam-T ⊂ Cam-W center overlap, not the edges |
| Camera ↔ LiDAR | [`direct_visual_lidar_calibration`](https://github.com/koide3/direct_visual_lidar_calibration) (target-less, NID), Autoware `extrinsic_calibration_manager`, `lidar_camera_calibrator`, `apriltag_ros` (target plumbing) |
| LiDAR ↔ IMU | Kalibr `imu-camera`, `lidar_align` |
| LiDAR ↔ LiDAR / point-cloud registration | Open3D, `small_gicp` |
| Time alignment | Cross-correlation on moving-target frames (R2 SOP §2.4); Kalibr IMU-camera time offset |
| Online / drift | Autoware online calibrators, `direct_visual_lidar_calibration` online mode |

**License + deployment are hard pre-selection gates** — handled by `oss-tool-vetter` before any tool is selected. AGPL-network-clause and unsupported deployment surfaces disqualify candidates up front; license clearance is not a deferred audit.

Vendored OSS tools land at the top level (gitignored), with the upstream commit + local changes tracked in `THIRD_PARTY_LICENSES.md` — same pattern as traffic-light's `DEIM/`, `yolov13/`, `ByteTrack/`. Acceptable local changes are build glue, format converters, wrappers, seed plumbing, residual-emission hooks; replacing the core algorithm is **not** acceptable (would violate the OSS-first principle — switch tools instead).

## Layout (planned)

```
calibration/
├── configs/                     # target boards, sensor profiles, decision rules        [planned]
├── scripts/                     # wrappers around OSS calibration tools                 [planned — publisher/resolver skeletons are R0.8 deliverable]
├── components/                  # any first-party glue / format converters              [planned]
├── data/                        # raw captures (gitignored)                             [created on first capture]
├── runs/                        # outputs: matrices + residuals + evidence (gitignored, with runs/_review/ carve-out for audit trail)
├── docs/
│   ├── planning/                # round plans (Chinese)                                 [present]
│   ├── reports/                 # round reports (Chinese, append-only)                  [planned — first artifact in R1]
│   ├── hardware/                # vendor PDFs, mount surveys                            [present]
│   ├── integration/             # how matrices flow to ../traffic-light/                [planned — v0_protocol.md is R0.9 deliverable, extrinsic_change_protocol.md is R0.10]
│   ├── ops/                     # per-tool setup runbooks + agent_design.md             [present, grows per tool]
│   └── _archive/                # superseded docs, kept for historical context only
├── tests/                       # AST anti-stereo scanner, contract tests               [planned — R0.8 brings test skeletons]
├── THIRD_PARTY_LICENSES.md      # upstream commit + local changes per vendored tool    [planned — first entry on first vendoring]
└── runs/_review/                # tracked audit trail (ledger, bypass log, publish log, task ledger, override audit)
```

Only `[present]` entries currently exist. `[planned]` items are tracked as R0 deliverables in `docs/planning/task_breakdown.md` §2 — they are commitments, not aspirations, and the gate rules in that table tell you which planned artifacts must exist before which kind of work can proceed.

## Environment

```bash
uv sync                                    # base (numpy / scipy / opencv / open3d)
uv sync --extra camlidar --extra lidar     # + small-gicp (camera↔LiDAR helpers) + laspy (LAS/LAZ reader)
# OR: uv sync --all-extras
```

`uv sync` removes any extras not listed in the current invocation — pass both `--extra` flags in the same command (or use `--all-extras`), not back-to-back. See [`docs/ops/dependencies.md`](docs/ops/dependencies.md) §1 for the full inventory and acquisition checklist.

System-level tools (Kalibr via ROS, Autoware modules, `direct_visual_lidar_calibration` C++ build) install per their own routes — runbooks under `docs/ops/` once each is exercised.

## Relationship to traffic-light

Calibration outputs publish to a **strict contract** mirroring R2 SOP §2.4:

- Authoritative matrix file: `runs/_camera_calib_<baseline>mm.yaml` inside the traffic-light repo (per baseline).
- Each traffic-light session, at its start, writes `calib/<session_id>.yaml` — a **frozen copy** pointing at the baseline matrix valid at that moment.
- Reprocessing always references the session-frozen file, **never** the "latest" matrix. This is non-negotiable.
- Freshness: a published matrix expires when either of the kind-appropriate windows lapses — `freshness_until` (`project_recal` intrinsics + all extrinsics) or `validation_freshness_until` (`vendor_factory` intrinsics, which require monthly re-validation, not re-estimation). Pre-drive RMS >2 px also marks the session's calib `stale=true`. Factory intrinsic archive itself does not expire — only its in-project validation does. Full semantics in [`docs/planning/calibration_scope.md`](docs/planning/calibration_scope.md) §二.
- Matrix files come in two artifact types with different schemas — **factory intrinsic archive** (immutable vendor snapshot; no `baseline_id` / `freshness_until`) vs **published matrix** (per-baseline; with kind-conditional required fields and a freshness model that differs between `vendor_factory` and `project_recal` intrinsic sources). Full schema and conditional-required tables in [`docs/planning/calibration_scope.md`](docs/planning/calibration_scope.md) §二; README does not duplicate field lists to avoid drift.
- **Reverse dependency:** when calibration publishes new extrinsics, traffic-light's existing LiDAR-aided distance GT may go stale. The decision on which sessions / labels / evaluations to recompute lives in `docs/integration/extrinsic_change_protocol.md` (to be drafted in R0); changes are surfaced in any report that publishes new extrinsics.

## Documentation

- [`docs/planning/calibration_scope.md`](docs/planning/calibration_scope.md) — initial scope, phase breakdown, candidate-tool table, round-zero questions.
- Round plans + reports land under `docs/planning/` and `docs/reports/` as work proceeds.
