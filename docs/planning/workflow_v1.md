# 标定项目端到端工作流 v1 (workflow_v1.md)

本文档定义标定项目从 **静态初始 → 运动 / 在线 → 维护性重标定** 的端到端实施计划。**通过 6 轮对抗式审查迭代**(三方并行调研 CC + Codex,Gemini 不可用本轮;codex-plan-conflictor 在第 6 轮返回 `VERDICT: AGREED`)。

> **范围**:本计划针对硬件锁定后的 R0+ 实施;R0 阻断项见 §9,Phase 1 启动前必须 closure。
>
> **OSS-first 强约束**:本计划是开源工具的集成 + 封装 + 评估,**不**从零造轮子。所有工具选型必须通过 `oss-tool-vetter` 输出表(License / Copyleft-risk / Deployment surface / ROS coupling / Maintenance signal / Build complexity)的硬门禁。

---

## §1 顶级工具栈(覆盖全生命周期)

| # | 工具 | License | Bench (host x86) | On-vehicle (Jetson Orin) | 角色 |
|---|---|---|---|---|---|
| 1 | **OpenCV** | Apache-2.0 | ✓ | ✓ (aarch64 well-supported) | 工厂内参验证;ChArUco 采集;recal fallback;残差 schema 实现;Cam-W↔Cam-T extrinsic glue (with anti-stereo guard) |
| 2 | **Kalibr multi-cam** | BSD | ✓ | ⚠ Docker; bench primary | **Cam-W↔Cam-T projection-only extrinsic 主路径**;cam-IMU temporal alignment (if IMU 接入) |
| 3 | **`koide3/small_gicp` + Open3D** | MIT + MIT | small_gicp ✓; Open3D ⚠ | small_gicp ✓ source-build (JOSS 2024); Open3D ⚠ Orin source-build, no CUDA | M1P↔Helios-L/R registration;evidence/plots |

**Phase 2/3 advisory layer**: **`moravecj/OCaMo`** (MIT, IEEE 2024, 98% rotational drift accuracy) — **read-only monitoring only**, NEVER load-bearing for safety. 仅路由到 Tier 1-2 (operational),Tier 3+ 需人工或确定性触发。

**Cam ↔ LiDAR 主路径**: **target-based** custom OpenCV + retroreflective AprilTag(无 ROS/PCL/GTSAM 耦合;bench-friendly;完全 schema 控制)。`koide3/direct_visual_lidar_calibration` (MIT, ICRA 2023) 仅作 **target-less cross-check** + Phase 3 maintenance recheck。**SuperGlue init 路径禁用**(非商业许可证违反硬门禁)。

---

## §2 子问题 → 工具映射(含 anti-gaming 守卫)

| 子问题 | 主路径 | Cross-check / fallback | Anti-gaming guards |
|---|---|---|---|
| Factory intrinsic 验证 | OpenCV ChArUco + solvePnPRansac + 自研 fixed-intrinsic 重投影脚本 | — | Train/holdout split;per-corner heatmap;**freeze interface**: 发布的 intrinsic 显式带 `consumes: [factory_archive.matrix_id]`;archive 失效则下游 extrinsics 自动 flag stale |
| Cam-W intrinsic recal (fallback) | OpenCV `calibrateCamera` (radtan) | ROS `camera_calibration` (BSD);Kalibr if rolling shutter | Angular residual + normalized px residual + percentile tails (P50/P95/P99);**不接受单一 RMS** |
| Cam-T intrinsic recal (fallback) | OpenCV ChArUco (high-res 调参) | 同上 | 仅白天 / 连续光源(无 LFM);同上残差格式 |
| **Cam-W ↔ Cam-T projection-only extrinsic** | **Kalibr multi-cam** (per `baseline_id`) | OpenCV bundle-adjustment glue;camodocal | **Hard guard**: 残差仅在 Cam-T center cone 重叠区内评估;`matrix_kind: cam_cam_projection_extrinsic` (非 `cam_to_cam`);required field `usage_contract: projection_only`;publisher 拒绝缺失字段;§11 AST scanner 检测下游 stereo 用法 |
| Cam-W ↔ M1P extrinsic | **Target-based** OpenCV + retroreflective AprilTag + M1P plane fit | DVLC target-less mode (无 SuperGlue) | Near 2-5m / mid 8-15m / far 28-30m 各 ≥5 placements;per-distance-bin 残差 |
| **Cam-T ↔ M1P extrinsic** | **Target-based** (locked target spec §10) — target-less NOT primary | DVLC target-less 仅作 cross-check(每次发布**强制** held-out 场景 cross-check) | 详 §10 observability spec |
| Cam ↔ Helios extrinsic | **通过 rig tree 派生** (Cam → M1P → Helios),禁止直接标定 | 仅在 mount survey + side staging 允许时尝试直接 target-based | **闭环检查**: held-out 场景中已知 target 同时被 Cam 与 Helios 见到 → 链式变换的投影误差 ≤ threshold;失败 = 链有累积漂移 |
| M1P ↔ Helios-L, M1P ↔ Helios-R | `small_gicp` GICP/VGICP 在 ≥5 vehicle poses + plane-rich 场景 | Open3D ICP/NDT | 闭环: M1P→Helios-L→M1P round-trip 残差;ICP fitness threshold + correspondence rejection |
| Helios-L ↔ Helios-R | 通过 M1P chain 派生(不重估) | 直接 ICP 仅作闭环验证 | Round-trip 残差 |
| Time alignment | 自研 ROS 2 bag timestamp validator + OpenCV feature-track cross-correlation | Kalibr cam-IMU (仅 IMU 接入时) | 追踪 max + consecutive streaks + calibration-frame-specific offset(单靠 P99 漏 burst) |
| **Phase 2 在线监控 (advisory)** | **OCaMo + LTO** (read-only,flag for human review) | — | **非硬触发**;输出喂入 Phase 3 severity tiers |
| **Phase 3 维护性重标定** | Severity-tiered 触发器(§5) | — | 复合 OR 语义:任一触发器 → 至少 Tier 2 |

---

## §3 三阶段无缝工作流

### Phase 1 — 静态初始标定

Phase 1 拆为 **1a(REQUIRED,门禁 Phase 2)** + **1b(BEST PRACTICE,并行,**不**门禁 Phase 2)**;详 [`task_breakdown.md`](task_breakdown.md) §1 gating rules + §3 + §4。

#### Phase 1a — REQUIRED(门禁 Phase 2 进入)

```
0.  R0 Gate A closure(详 [`task_breakdown.md`](task_breakdown.md) §2 — Gate A 5 项,Gate A' 2 项为 1b 专用,不阻断本节;Gate B/C 见 §9)
1.  Factory intrinsics 读取(Cam-W, Cam-T)→ factory_intrinsic_archive
2.  Factory intrinsics 验证(OpenCV ChArUco + 重投影)
       通过 → published_matrix intrinsic_source=vendor_factory
       失败 → fallback recalibration → intrinsic_source=project_recal
3.  Cam-W ↔ Cam-T projection-only extrinsic (per baseline 50mm + 250mm 各一份)
       Kalibr multi-cam,Cam-T center cone 评估
4a. M1P ↔ Helios-L, M1P ↔ Helios-R — small_gicp 多车位
5a. Helios-L ↔ Helios-R — 经 M1P chain 派生(闭环验证)
6a. Time-alignment validation(5 分钟跑动 target segment)
7a. 通过 §12 atomic publisher 发布 1a 矩阵到 traffic-light
```

**1a 完成 → Phase 2 可进入**(degraded mode 允许:无 fusion,无 OCaMo,仅 cam-only 与 LiDAR-only 路径活跃)。

#### Phase 1b — BEST PRACTICE(parallel,**不**门禁 Phase 2)

```
4b. Cam-W ↔ M1P extrinsic (per baseline) — target-based + retro AprilTag(§10 pilot gate)
5b. Cam-T ↔ M1P extrinsic (per baseline) — target-based,far/large tag (§10)
6b. Cam ↔ Helios — 经 rig tree 派生(闭环验证)
7b. 1b 矩阵通过 §12 atomic publisher 发布;每完成一组逐项启用 fusion / OCaMo / LiDAR-aided 距离 GT 能力
```

**1b 完成度逐级解锁** fusion 与 OCaMo monitoring(详 [`task_breakdown.md`](task_breakdown.md) §4)。**1b 不门禁任何下游阶段**;1a 发布的矩阵已足以让 cam-only / LiDAR-only 路径部署。

每步产出 `matrix YAML + residuals.json + provenance.yaml + 完整 consumes chain`。

### Phase 2 — 运动 / 在线 (前置条件)

- **Phase 1a 完成**(camera 标定 + LiDAR 标定 + 时序对齐 REQUIRED)→ 详 [`task_breakdown.md`](task_breakdown.md) §1 gating rules
- **Phase 1b cross-calibration 不门禁 Phase 2 进入**(degraded mode 允许);OCaMo 部署需 1b.X.M1P 至少一组完成,无 cross-cal baseline 时 OCaMo 不部署
- "基准行驶段"(basis driving segment)冻结:10-20 min,urban gantries/façades,变速 + 转弯,无雨 / dusk PWM
- OCaMo 部署读取 published matrix 作为 ground truth(仅 1b.X.M1P 完成后)

OCaMo + LTO 持续监控 LiDAR↔camera extrinsic。输出:残差时序 + rotational drift delta + monitoring certificate (valid / drift-detected / abrupt-decal)。

**关键设计**: 在线**不覆盖** published matrix。仅输出 drift estimates 供 review + 触发 Phase 3。验收准则:任何在线声明必须不降级 LiDAR→Cam-W projection on basis segment。

### Phase 3 — 维护性重标定 (复合触发)

完整 trigger coverage 见 §5。

新矩阵是 **atomic add** (new run_id, new timestamp);先前 traffic-light sessions 保留 session-frozen copies → 不回溯失效。

反向依赖通告(R2 SOP §2.4):extrinsics 变化 → 通告 traffic-light 是否需要 R2 session 距离 GT 重算;策略见 `docs/integration/extrinsic_change_protocol.md`(R0 deliverable)。

### 跨阶段共享 state ("seamless" 的实现)

所有阶段共享:
- Matrix YAML schema 定义于 [`calibration_scope.md`](calibration_scope.md) §二(factory_archive A 分支 + published_matrix B 分支,kind-conditional 必填字段,split freshness semantics)
- `residuals.json` schema(n_samples, RMS/median/P95, per-distance bins, per-target-pose, outlier policy, time-offset stats, pass/fail rule version)
- Sensor ID 约定(Cam-W, Cam-T, M1P, Helios-L, Helios-R + serials)
- Frame 约定(T_parent_child SE(3);covariance if available)
- `baseline_id` 纪律(50mm / 250mm;**禁止** 混用)
- Provenance 字段(calibration_repo_commit, vendored_tool_commit, factory_doc_ref where applicable)
- **`consumes` chain** in every matrix — 显式 provenance 链可追溯;stale archive 自动失效下游

---

## §4 Manifest resolver — Phase handoff freeze interface

任何工具读取 `matrix_id` 必须通过 resolver。Resolver 在 404 stale 的同时通过结构化 override 提供受控豁免路径:

```yaml
override:
  reviewer: {id: <email>, role: maintainer | operator | one-time-exception}
  cosigner:                                # 必填 for safety-critical reason_codes
    id: <email, DISTINCT from reviewer.id>
    role: maintainer
  reason_code: stale_accepted_for_replay
              | emergency_no_recal_window
              | known_safe_baseline_unchanged
              | bench_test_only_not_for_publication
              | accept_drift_with_log
  affected_matrix_ids: [...]
  scope: one_run | session_id_<X> | until_<ISO8601>   # max +30d
  evidence_artifact:
    path: <must exist at resolver-check time>
    content_hash: <SHA256 verified at resolver-check time>
    asserts_matrix_ids: <must equal affected_matrix_ids set>
  downstream_disposition: recompute_required | defer_with_log | accept_drift_with_log
  expiry: <ISO8601, max +30d>
```

Resolver 7-step 检查:
1. 所有必填字段 present → else 404
2. `evidence_artifact.path` exists on filesystem → else 404
3. `evidence_artifact.content_hash` 验证(防修改后篡改)
4. `evidence_artifact.asserts_matrix_ids == affected_matrix_ids` 精确集合匹配
5. `cosigner.id != reviewer.id` for `reason_code ∈ {emergency_no_recal_window, accept_drift_with_log}`
6. 配额检查(via `runs/_review/override_audit.csv`):
   - ≤3 uses per reviewer per `reason_code` per year
   - ≤5 global `accept_drift_with_log` per month
   - 配额超限 → 需 `cosigner_2` 字段(3-of-N approval)
7. `expiry ≤ +30d` from `override_created_at`

Reviewer 流程指引: `docs/ops/override_review_checklist.md` (R0 deliverable,待创建)。Evidence 必须 (1) 引用具体 matrix_ids, (2) 文档失效模式, (3) 论证为何 defer 优于 recalibration, (4) 由先前未参与该矩阵的第二审阅者批准。

---

## §5 Phase 3 Severity Tiers + Trigger Coverage + 发布阻断

### Severity Tiers(machine-evaluable predicates)

| Tier | 触发 | 响应 | 操作员负担 |
|---|---|---|---|
| **0** (none) | 所有确定性 check pass + OCaMo 在 nominal band | 正常运营 | 无 |
| **1** (monitor-only) | OCaMo 信号 present BUT below `drift_hard_threshold` AND 无其他触发器活跃 | 记录 + 周末复核 | review notes |
| **2** (abbreviated recheck) | Pre-drive RMS >2 px (angular-normalized) OR OCaMo `drift_consecutive ≥3` (≥3 连续 drives within 14 days; clean_drive 清零) OR PTP `≥10 single-frame violations in one drive` OR PTP P99 >1ms over drive | DVLC target-less recheck on next bench day;通过 → 更新 `validation_freshness_until`;失败 → 升级 Tier 3 | 1 bench session |
| **3** (full recalibration) | Tier-2 失败 OR matrix age >30d (freshness lapse) OR scheduled monthly | Phase-1 abbreviated capture(§6);新 matrix_id 发布 | 1 bench day |
| **4** (GT recompute) | Tier-3 + extrinsic delta >threshold (angular >0.5° on any cam-LiDAR rotation OR translation >2cm cam-cam / >5cm cam-LiDAR) OR mechanical event logged (collision / lens reseat / baseline-mount change) | Tier-3 PLUS 通告 traffic-light:R2 session 距离 GT 重算 | full Phase 1 capture + 下游协调 |

**OCaMo routing 边界**: OCaMo 可以路由到 Tier 1-2(operational recheck);**不能** autonomously 路由到 Tier 3-4(publication / GT recompute)—— 那需要人工或确定性触发器(RMS / PTP / 机械事件 / 日历)。

### Drive / Session Predicates(canonical definitions)

```yaml
drive_id          = session_id   # from R2 SOP session_meta.yaml
min_valid_drive   = duration ≥10 min AND ≥1000 valid frames (sync_warn=0)
ptp_sample_source = sync_log.csv   # 1 Hz minimum
ptp_p99_window    = full drive_id   # NOT rolling
clean_drive       = drive_id with:
                      - no OCaMo drift signal above drift_soft_threshold
                        (TRIVIALLY TRUE if OCaMo not deployed — i.e., 1b.X.M1P not yet completed)
                      - no PTP trigger
                      - no pre-drive RMS violation (≤2px angular-normalized)
                      - drive ≥ min_valid_drive
```

**Degraded mode predicates**(无 1b cross-cal): `ocamo_drift_consecutive` trigger marked **not-applicable** in `trigger_audit.csv`; remaining triggers (`pre_drive_rms` / `ptp_persistent` / `mechanical_intervention` / `scheduled_monthly`) 单独可工作。`clean_drive` 的 OCaMo 子句 trivially true。Phase 3 reduced capability:仅 Tier 3 (recalibration) + Tier 4 (GT recompute) 触发器活跃;Tier 1-2 (OCaMo-driven monitor + DVLC target-less recheck) 不可用直至 1b.X.M1P 至少一组完成。

### Recalibration Trigger Coverage Guarantee

```yaml
recalibration_trigger_coverage:
  scheduled_monthly:
    cron: <baseline>/<vehicle_id>/monthly
    guarantee_window: 35 days
    miss_consequence: block_new_publication_for_baseline + block_new_sessions_referencing_this_baseline
  pre_drive_rms_violation:
    detected_by: capture_pipeline flag
    guarantee: tier_3 request emitted within 24h; tier_3 must produce run_id within 14d
    miss_consequence: hard publication block for baseline
  ptp_persistent_violation:
    detected_by: sync_log.csv analyzer (P99 >1ms OR sync_warn ratio >5%)
    guarantee: session flagged unusable; block new publications for baseline until 3 clean_drives
    miss_consequence: hard publication block
  mechanical_intervention_logged:
    detected_by: docs/ops/maintenance_log.csv entry
    guarantee: tier_4 invocation within 24h; new run_id within 7d; extrinsic_change_protocol fires
    miss_consequence: traffic-light session-freeze blocked for affected baseline
  ocamo_drift_consecutive:
    detected_by: OCaMo runtime monitor
    guarantee: tier_2 recheck within 7d; if fail → tier_3 within 14d
    miss_consequence: ocamo soft publication-block warning

audit_script: scripts/audit_trigger_coverage.py   # cron daily
output:       runs/_review/trigger_audit.csv      # tracked
heartbeat:    runs/_review/cron_heartbeat.csv     # appended each cron run; tracked
```

### Publication Block Conditions(publisher 强制实施 — §12)

```yaml
publication_block_conditions:
  - any session in baseline's last 30 days has unusable_for_training=true
    → block new publication for baseline until 3 consecutive clean_drives
  - any PTP P99 >1ms in the calibration session data itself
    → publication rejected by publisher
  - sync_warn ratio in calibration session >5%
    → publication rejected by publisher
  - any consumed matrix_id in `consumes` chain is stale without valid override
    → publication rejected by resolver freshness check
```

Publisher 读取 `runs/_review/session_health.csv` 与 `sync_log.csv` 验证;任一 flag → abort。

---

## §6 Abbreviated Capture Protocol(Tier 2 vs Tier 3 区分)

**Tier 2 (recheck only,**不**发布)**: DVLC target-less recheck on next bench day。无新 published matrix。验证 published matrix 是否仍有效。

**Tier 3 (abbreviated full,**会**发布)**: Phase-1 capture 浓缩版,产出新 published matrix_id。强制 diversity:

- ≥3 target placements at distinct depths (near 2-5m / mid 8-15m / far 28-30m)
- ≥3 lateral positions (left / center / right within Cam-W FoV)
- ≥1 daylight + ≥1 controlled continuous-light (no LFM-dependent for Cam-T)
- ≥1 moving-target sync segment (5 min)
- 任一 category 缺失 → reject pass

每 depth bin ≥4 successful detections after 3σ outlier rejection。

---

## §7 残差指标(具体阈值)

所有 published 矩阵的 `residuals.json` 必填:

```yaml
n_samples: <int>
metrics:
  angular_residual:        {p50, p95, p99, max}     # 角度残差,不是 px
  normalized_px_residual:  {p50, p95, p99, max}     # 归一化 px 残差(per resolution)
  rms_px:                  <float>                  # 兼容旧表述,但**不接受**单一 mean/RMS
per_corner:                <distribution>
per_image:                 <list>
per_distance_bin:          {<bin_name>: <metrics>}
per_target_pose:           <list>
outlier_policy:            "3sigma_per_corner"       # **fixed at publication**
outliers_removed:          <int>
outliers_threshold:        <fraction; should be <5% else investigation>
time_offset_stats:         {p50, p95, p99, max, consecutive_violations}
```

`outlier_policy = 3sigma_per_corner` is fixed; alternate policies require maintainer + cosigner approval + new policy ID。

Pre-drive RMS 触发器在 angular space ≤2 px 等价 — 跨相机分辨率 normalized,Cam-W 1920×1536 与 Cam-T 3840×2160 用统一 angular threshold,不再混用 px RMS。

---

## §8 License + Deployment 矩阵

| Tool | License | Hard-gate pass | Bench (host) | On-vehicle (Orin) | 特殊约束 |
|---|---|---|---|---|---|
| OpenCV | Apache-2.0 | ✓ | ✓ | ✓ | None |
| Kalibr | BSD | ✓ | ✓ | ⚠ (Docker; bench primary) | **on-vehicle 禁用 absent validation** |
| small_gicp | MIT | ✓ | ✓ | ✓ (source-build verified per JOSS 2024) | None |
| Open3D | MIT | ✓ | ✓ | ⚠ Orin source-build, no CUDA features | 避免 CUDA-only path |
| DVLC core | MIT | ✓ | ✓ | ⚠ (ROS+PCL+GTSAM+Ceres deps; bench primary) | **SuperGlue init FORBIDDEN**(非商业许可证) |
| OCaMo | MIT | ✓ | ✓ | ⚠ (verify Orin build) | **Advisory only**;不能 load-bearing for safety;只路由 Tier 1-2 |
| **TIER IV CalibrationTools** | **GPL-3.0** | ✗ (copyleft) | reference architecture only | ✗ | **采纳 sensor-kit/frame 纪律 + manager UI pattern**;拒绝作为主栈 |
| OpenCalib/PJLab | Apache-2.0 | ⚠ (maintenance stale >1yr) | taxonomy reference only | ✗ | 关注 revival;不接入 |

Maintenance gate 多维评估: commit volume + open-issue pattern + ROS distro compat + dependency rot — 不止 "last commit date alone"。

---

## §9 R0 阻断项(Phase 1 启动前 hard prerequisites)

**R0 closure 单一权威清单在 [`task_breakdown.md`](task_breakdown.md) §2**(11 项 + Gate A/B/C 分类)。本节不重复 R0 项,以免漂移。Gate 语义概述:

- **Gate A**(5 项,R0.1 / R0.2 / R0.3 / R0.6 / R0.7)阻断 **Phase 1a** execution 启动 — 因此实际阻断 Phase 2 进入。
- **Gate A'**(2 项,R0.4 / R0.5)仅阻断 **Phase 1b** execution(cross-cal best-practice 路径)— 不阻断 Phase 2 进入,只让 1b 起不来,系统进 camera-only + LiDAR-only degraded mode。
- **Gate B**(2 项,R0.8 / R0.9)阻断**首次** published_matrix 流转 — 跑标定 OK,但 atomic publisher(§12)与集成契约(`docs/integration/v0_protocol.md`)未就绪时不能发布。本文档 §12 publisher 与 §4 resolver 在 R0.8 中以最小可行版本(skeleton + fail-closed)交付。
- **Gate C**(2 项,R0.10 / R0.11)阻断首份 R1 phase report closure — 决策规则未定稿 / 回流策略未对齐时 evidence review 没有判 pass/fail 的依据。

部分 Gate closure 时:Gate A done → 允许跑 1a 写工件不发布;Gate A' done → 允许跑 1b;Gate B done → 允许发布;Gate C done → 允许 R1 报告闭环。详细判定与跨 Gate 借用禁令见 task_breakdown §2。

---

## §10 Cam-T ↔ M1P Observability Spec(避免 narrow-FoV 失败模式)

锁定 target spec(committed,immutable):

```yaml
# configs/targets/apriltag_v1.yaml
target_id: apriltag36h11_500mm_retro_v1
family: tag36h11
physical_size_mm: 500
backing_material: retroreflective_3M_DG3
manufactured_date: <ISO>
serial_number: <printed_on_back>
spec_artifact_hash: <SHA256 of this YAML>
```

每次 capture 必须 log 该 hash 以验证目标版本。

Pilot gate(Phase 1 启动前必须 pass):

```yaml
# configs/pilot/cam_t_m1p_pilot.yaml
required_pilot_placements:
  near:  {range_m: [2, 5],    n: 1}
  mid:   {range_m: [8, 15],   n: 1}
  far:   {range_m: [28, 30],  n: 1, hard: true}   # 必须 28-30m,不允许 cap 到 20m
required_incidence_bins:
  - {bin_deg: [0, 15],   n: 1}
  - {bin_deg: [15, 30],  n: 1}
  - {bin_deg: [30, 45],  n: 1}
pass_criteria:
  return_formula_tolerance_pct: 25
  min_30m_placement: 1                # non-negotiable
  target_spec_hash_verified: true
```

Return formula(M1P at far bin):

```
N_returns ≈ (tag_area_m² / (r_m × tan(0.2°))²) × hit_rate(material, angle)
hit_rate ≈ 0.7   for retro 3M DG3 at <30° incidence
min N_returns at 30m: 40
```

若 30m 时公式预测 <40 → 目标 undersized → 重新 spec 至 1m × 1m,**不**降级 far bin。LiDAR 入射角 ≤45° from M1P 光学轴到 tag 法向。Segmentation: M1P intensity threshold > retroreflective baseline + RANSAC plane fit。

每次 Cam-T↔M1P 发布 **强制** held-out 场景 DVLC target-less cross-check。

---

## §11 Anti-stereo Wrapper Contract(防止 Cam-W↔Cam-T 误用为 stereo 测距)

### Schema 字段(每个 `cam_cam_projection_extrinsic` 矩阵 YAML)

```yaml
matrix_kind: cam_cam_projection_extrinsic    # NOT 通用 cam_to_cam
usage_contract: projection_only              # required;缺失 → publish 拒绝
forbidden_downstream:
  - disparity_computation
  - depth_from_stereo
  - rectified_pair_baseline
translation_serializable: false              # serializer 看到此 flag 后输出空 translation 字段
```

### AST Scanner(in-repo Python enforcement)

`tests/test_anti_stereo_ast.py` 使用 `CamPairUsageVisitor(ast.NodeVisitor)`:

- **Seed aliases**: `{camw_camt, cam_pair, cam_w_cam_t, T_wt, T_camw_camt}`
- **Forbidden ops**(tainted args)**: `{norm, stereoRectify, reprojectImageTo3D, computeStereoDisparity}`
- **Forbidden dynamic dispatch**(tainted args)**: `{partial, getattr, eval, exec, ctypes, cffi, setattr}`
- **Alias propagation**: 跟踪 reassignment + attribute access
- **Container taint**: `visit_Dict / visit_List / visit_Tuple / visit_Subscript / visit_Starred` — tainted element → container tainted → subscript yields tainted → `*unpack` taints all
- **Subtract pattern**: `camw_pos - camt_pos` 检测(computed baseline)
- **`getattr(tainted, "translation")`** 显式 taint 结果

Lint(warnings,not blocks): `tests/test_anti_stereo_lint.py` — discouraged 模式 near calibration matrices(`functools.partial`, dynamic `getattr`, `eval`/`exec`)。

### Cross-repo CI

`tests/contract/test_anti_stereo_cross_repo.py` 扫描 calibration AND traffic-light 仓 Python 代码。失败 → 两仓 CI red。规范文件路径与 §14 `cross_repo_smoke.yml` 调用一致。

### Enforcement 边界

明确 in-repo Python only。Off-repo + 非 Python consumers 通过 `usage_contract: projection_only` 字段契约,**不**通过本扫描器强制(documented in `docs/integration/anti_stereo_contract.md`)。

---

## §12 Atomic Publisher(单一受控写入路径)

`scripts/publish_matrix.py` 是 **唯一** 写入 traffic-light `runs/_camera_calib_<baseline>mm.yaml` 的路径。

### 内部序列

```
Step 0 (FIRST, before all others):
  - Check runs/_review/trigger_audit.csv exists AND age <26h → else fail closed
  - Check runs/_review/cron_heartbeat.csv exists AND age <26h → else fail closed

Step 1 Schema validate (kind-conditional required fields per scope §二)
Step 2 Anti-stereo guard (§11 schema check + AST scan)
Step 3 Resolver freshness check (no stale consumes chain;
       querying runs/_review/session_health.csv + sync_log.csv)
Step 4 Residual gate (§7 thresholds met)
Step 5 Audit log append (runs/_review/publish_log.csv — tracked)
Step 6 Schema version compatibility check (§13)
Step 7 HMAC-SHA256 sign + emit header
Step 8 Atomic write to traffic-light artifact path
```

### HMAC-SHA256 Signing

```python
# Publisher
def sign_publication(matrix_path, commit_hash):
    secret = os.environ["CALIB_PUBLISH_SECRET"]
    if not secret or len(secret) < 32:
        raise RuntimeError("CALIB_PUBLISH_SECRET unset/weak; fail closed")
    matrix_yaml = open(matrix_path).read()
    file_digest = hashlib.sha256(matrix_yaml.encode()).hexdigest()
    matrix_id = yaml.safe_load(matrix_yaml)["matrix_id"]
    expiry = int(time.time()) + 3600    # 1h validity
    payload = f"{commit_hash}|{matrix_id}|{file_digest}|{expiry}"
    sig = hmac.new(secret.encode(), payload.encode(), hashlib.sha256).hexdigest()
    return f"# published_by: scripts/publish_matrix.py@{commit_hash} matrix_id={matrix_id} sig={sig} exp={expiry}\n"
```

### Pre-receive Verifier(traffic-light repo)

```python
def verify(file_path, file_contents, header_line):
    secret = os.environ["CALIB_PUBLISH_SECRET"]
    if not secret: reject("secret unset; fail closed")
    sig, exp, commit_hash, matrix_id = parse_header(header_line)
    if time.time() > exp: reject("token expired")
    actual_digest = hashlib.sha256(file_contents.encode()).hexdigest()
    expected_payload = f"{commit_hash}|{matrix_id}|{actual_digest}|{exp}"
    expected_sig = hmac.new(secret.encode(), expected_payload.encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(sig, expected_sig): reject("forged/mutated")
```

### Key Custody(`docs/ops/publication_key_runbook.md` — R0 deliverable)

- Dev: 1Password vault `calibration/publish-key`
- Prod CI: GitHub Actions encrypted env var (or equivalent)
- Algorithm: HMAC-SHA256(FIPS-approved)
- Rotation: 每 6 个月,joint maintainer + cosigner 签署 rotation event in `docs/ops/key_rotation_history.md`
- 失密程序: 立即 rotate + 通过缩短 expiry cutoff in pre-receive hook 让现有 unexpired tokens 失效 + 写 postmortem

### Tests

- `test_publisher_signs_valid.py` — round-trip ✓
- `test_publisher_rejects_forged.py` — wrong sig → reject
- `test_publisher_rejects_expired.py` — exp 过期 → reject
- `test_publisher_rejects_wrong_file.py` — file 修改 post-sign → digest mismatch → reject
- `test_publisher_rejects_no_secret.py` — env var missing → 非零退出(fail closed)
- `test_publisher_rejects_weak_secret.py` — secret <32 bytes → 非零退出
- `test_publisher_blocks_on_missing_audit.py` — trigger_audit.csv missing → block
- `test_publisher_blocks_on_stale_audit.py` — trigger_audit.csv 26h+ old → block
- `test_publisher_blocks_on_missing_heartbeat.py` — heartbeat missing → block

### Threat Model(accepted risks,documented in `docs/ops/threat_model.md`)

- **Replay-before-expiry**: 1h expiry + commit binding + per-file digest 使得在 solo-dev 规模下不切实际。Fleet scale 时增加 monotonic `run_id` 检查。
- Collusion / shared-manager pressure on overrides: 不能纯机械防御;依赖 override audit + dual approval + reviewer guidance。

---

## §13 Schema Versioning(single-active 模型)

每个 matrix YAML 携带:

```yaml
schema_version: 2.0   # only ONE active version at a time
```

规则:
- Publisher emits **ONLY** `CURRENT_ACTIVE`
- Consumers read **CURRENT_ACTIVE**
- **60-day read-only legacy window**: 仅历史归档矩阵
  - 窗口内:consumers 可读旧 `schema_version` for 历史矩阵
  - 窗口后:legacy reading paths 移除;`test_no_legacy_schema_handling.py` 扫描 codebase 拒绝 legacy 处理 outside `scripts/migrate_schema.py`
- Migration 仪式: `scripts/migrate_schema.py <from> <to>` 一次性 in-place + diff report → `runs/_review/schema_migration_<timestamp>.diff`(tracked)
- Migration 需 maintainer + cosigner approval + history log in `docs/ops/schema_migration_history.md`
- 目标节奏: ≤1 schema bump per quarter

初始版本: **2.0**(`cam_cam_projection_extrinsic` kind + `usage_contract` 字段是新增;1.0 是 round-3 baseline)。

详见 `docs/integration/schema_versioning.md`(R0 deliverable)。

---

## §14 Cross-repo Contract Tests

`.github/workflows/cross_repo_smoke.yml` 在 calibration AND traffic-light 仓,nightly:

```yaml
- name: Verify cross-repo contract
  run: |
    git clone <calibration-repo> /tmp/cal
    git clone <traffic-light-repo> /tmp/tl
    cd /tmp/cal && uv run python tests/contract/test_publish_matrix.py --target /tmp/tl
    cd /tmp/tl && uv run python tests/contract/test_consume_matrix.py --source /tmp/cal
    cd /tmp/cal && uv run python tests/contract/test_anti_stereo_cross_repo.py /tmp/tl
    cd /tmp/cal && uv run python tests/contract/test_pre_receive_rejects_forged.py /tmp/tl
    cd /tmp/cal && uv run python tests/contract/test_stale_in_calibration_blocked_in_tl.py /tmp/tl
```

Contract 测试:
- Publisher emits matrix → traffic-light session-freeze 可读取(schema_version compat)
- Anti-stereo guard cross-repo(traffic-light `inference/` 无 `norm(camw_camt)`)
- Pre-receive 拒绝 unsigned/forged push(simulated)
- Stale-in-calibration matrices 被 traffic-light consumer treated as stale

任一 repo contract test fail → 两仓 CI red 直至 fix。

---

## §15 Out-of-scope / Rejected(决策清单)

- **OpenCV `stereoCalibrate` for Cam-W↔Cam-T** — REJECTED(违反 anti-stereo;emit stereo fields)
- **Cam-T↔M1P target-less as primary** — REJECTED(narrow FoV 风险;target-based primary 强制)
- **DVLC SuperGlue init** — FORBIDDEN(非商业许可证)
- **OCaMo as hard safety trigger** — REJECTED(advisory only;只能路由 Tier 1-2)
- **直接 Cam↔Helios calibration** — REJECTED(rig tree only)
- **ACSC** — NOT APPLICABLE(M1P MEMS micromirror 是重复扫描,不是 non-repetitive Livox)
- **TIER IV CalibrationTools as primary** — REJECTED(GPL-3.0 硬门禁失败)
- **Multi-LiCa / CalibRefine / EdO-LCEC / NeRF / Gaussian splatting** — WATCH LIST(R3)
- **IMU-based calibration tools** — WATCH LIST(若 IMU 接入)

---

## Appendix A — Available alternatives with decisions

详 [§Appendix A 完整决策表](#appendix-a-完整决策表-备忘),包括 A.1 camera intrinsics / A.2 multi-camera / A.3 cam-LiDAR target-based / A.4 cam-LiDAR target-less / A.5 multi-LiDAR / A.6 time alignment / A.7 online/drift / A.8 reference architectures / A.9 learning-based R3 watch list / A.10 decision-criteria / A.11 production hardening dependencies。

每个候选标记: `PRIMARY / FALLBACK / CONDITIONAL / REFERENCE / WATCH(R3) / REJECTED / UTILITY`。

### Appendix A 完整决策表(备忘)

#### A.1 Camera intrinsic calibration

| Tool | License | Decision | Rationale |
|---|---|---|---|
| OpenCV `calibrateCamera` | Apache-2.0 | PRIMARY(validation + recal fallback)| 通用基底;aarch64 ✓;ChArUco + radtan |
| ROS `camera_calibration` | BSD | FALLBACK | ROS-native;less flexible reporting |
| Kalibr | BSD | FALLBACK | rolling shutter 或 non-radtan 时启用 |
| camodocal | BSD-ish (verify) | CONDITIONAL PRIMARY | 镜头后缀 → fisheye/omni(>50% distortion)时晋升 |
| Sensing(森云)factory intrinsic read API | Proprietary | UTILITY(Phase 1 input)| Immutable factory archive;R0 阻断 #2 锁定;不可用时 → A.1 OpenCV recal 接管 |

#### A.2 Multi-camera extrinsic(projection-only)

| Tool | License | Decision | Rationale |
|---|---|---|---|
| Kalibr multi-cam | BSD | **PRIMARY** | Heterogeneous + non-global overlap;emit `T_cn_cnm1`(非 stereo);wrapper strip stereo artifacts |
| OpenCV board-pose chaining + BA | Apache-2.0 | FALLBACK | Kalibr 不可用时 |
| camodocal | BSD-ish | FALLBACK | 镜头模型 fisheye-class |
| OpenCV `stereoCalibrate` | Apache-2.0 | REJECTED | 违反 anti-stereo;emit stereo fields |

#### A.3 Cam ↔ LiDAR target-based(publication primary)

| Tool | License | Decision | Rationale |
|---|---|---|---|
| Custom OpenCV + retroreflective AprilTag + M1P plane fit | Apache-2.0 | **PRIMARY**(Cam↔M1P)| 避免 ROS/PCL/GTSAM 耦合;bench-friendly;完整 schema 控制 |
| Autoware `extrinsic_calibration_manager` | Apache-2.0 | FALLBACK | ROS 2 native;若我们采纳 Autoware sensor-kit |
| TIER IV `CalibrationTools` | **GPL-3.0** | REJECTED — REFERENCE ONLY | 硬门禁失败;bench-only if 法律放行;采纳 sensor-kit/frame 纪律 |
| heethesh/lidar_camera_calibration | MIT-like | REJECTED | maintenance weak |
| apriltag_ros | BSD | UTILITY | tag detection inside primary path |
| Apollo Calibration | Apache-2.0 | REJECTED — REFERENCE | Apollo Cyber 耦合 |
| Livox tool | MIT | REJECTED | for Livox;M1P 不是 Livox |
| ACSC | BSD-ish | REJECTED | for non-repetitive Livox;M1P 是 MEMS 重复扫描 |

#### A.4 Cam ↔ LiDAR target-less(cross-check + maintenance)

| Tool | License | Decision | Rationale |
|---|---|---|---|
| koide3/direct_visual_lidar_calibration | MIT | **PRIMARY (cross-check + Phase 3 recheck)** | NID-based;ROS1/2;spinning+non-repetitive LiDARs;ICRA 2023;**SuperGlue init FORBIDDEN**(非商业) |
| OpenCalib/PJLab SensorsCalibration | Apache-2.0 | REJECTED — TAXONOMY REF | maintenance stale >1yr |
| CalibRefine | research code | WATCH(R3)| learning-based;未验证 |
| EdO-LCEC | research code | WATCH(R3)| environment-driven;未验证 |
| Edge-alignment / MI 自研 | — | UTILITY | inside DVLC |
| Semantic alignment | — | WATCH | 需 semantic seg(R0/R1 不可用) |

#### A.5 Multi-LiDAR registration

| Tool | License | Decision | Rationale |
|---|---|---|---|
| koide3/small_gicp | MIT | **PRIMARY** | JOSS 2024;lightweight GICP/VGICP;异构点密度;aarch64 source-build |
| Open3D | MIT | **CO-PRIMARY (evidence)** | ICP/NDT + Python viz;Orin source-build(no CUDA) |
| TIER IV CalibrationTools lidar-lidar | GPL-3.0 | REJECTED — REFERENCE | 硬门禁失败 |
| Multi-LiCa | research code | WATCH(R3)| Jan 2025;未验证 |
| lidar_align | BSD | WATCH | LiDAR-IMU;仅 IMU 接入时 |
| Apollo lidar-lidar | Apache-2.0 | REJECTED — Apollo 耦合 |
| Plane/Sphere-based 自研 | — | UTILITY | inside small_gicp 预处理 |

#### A.6 Time alignment

| Tool | License | Decision | Rationale |
|---|---|---|---|
| 自研 ROS 2 bag timestamp validator + OpenCV feature-track xcorr | Apache-2.0 (OpenCV) | **PRIMARY** | 无现成 OSS 完全匹配;构建最小 |
| Kalibr cam-IMU | BSD | CONDITIONAL | 仅 IMU 接入时 |
| Autoware diagnostics | Apache-2.0 | WATCH | 模式参考 |

#### A.7 Online monitoring / drift(Phase 2/3 advisory)

| Tool | License | Decision | Rationale |
|---|---|---|---|
| **OCaMo (moravecj)** | MIT | **PRIMARY (advisory)** | IEEE 2024;98% rotational drift accuracy;small-decal monitor |
| **LTO (with OCaMo)** | MIT | **CO-PRIMARY (advisory)** | abrupt decalibration faster |
| EdO-LCEC | research code | WATCH(R3)| environment-driven |
| CalibRefine | research code | WATCH(R3)| learning-based |
| Autoware online calibrators | Apache-2.0 | WATCH | 若采纳 Autoware sensor-kit |

#### A.8 Reference architectures

| Stack | License | Decision | What we adopt vs reject |
|---|---|---|---|
| **Autoware Calibration Tools** | Apache-2.0 (core);TIER IV is GPL-3.0 | REFERENCE ONLY | Adopt: sensor-kit/frame 约定 + manager UI pattern. Reject: GPL-3.0 TIER IV 作为 primary |
| **Apollo Cyber + calibration** | Apache-2.0 | REFERENCE ONLY | Adopt: "calibration service + validation report" 概念. Reject: Apollo Cyber 中间件耦合 |
| **NVIDIA DriveWorks** | Proprietary | REJECTED | 闭源;仅公开文档 reference |
| **OpenCalib/PJLab** | Apache-2.0 | REFERENCE TAXONOMY ONLY | Adopt: 子问题分类. Reject: maintenance stale |
| **RoboSense vendor SDK** | Proprietary | UTILITY | 健全性 check 用 |
| **Livox vendor SDK** | Vendor | N/A | M1P/Helios 是 RoboSense |

#### A.9 Learning-based / neural(R3 watch list)

| Method | Status | Decision |
|---|---|---|
| CNN regression | Research | WATCH(R3) |
| Differentiable projection | Research | WATCH(R3) |
| Cross-modal transformers | Research | WATCH(R3) |
| NeRF-based | Emerging | WATCH(R3) |
| Gaussian splatting | Emerging | WATCH(R3) |

#### A.10 Decision-criteria summary

```
PRIMARY      = license ok + maintained + aarch64 path (on-vehicle) or bench-ok + fits hard 子问题约束
FALLBACK     = same gates pass but worse integration/coverage/reporting
CONDITIONAL  = becomes PRIMARY iff R0 fact (lens suffix, IMU adoption) changes
REFERENCE    = adopt patterns, not the tool (license or coupling forbids)
WATCH(R3)    = research-grade; revisit when more validation exists
REJECTED     = hard license-gate fail OR rig-mismatch OR superseded
UTILITY      = library used inside primary tool; or vendor read API; not separately ranked
```

#### A.11 Production hardening dependencies

| Dependency | Used for | Notes |
|---|---|---|
| `hmac` (stdlib) | §12 signing | FIPS-approved;SHA-256 |
| `hashlib` (stdlib) | §12 + §4 content hashing | Same |
| 1Password / git-crypt / k8s secrets | §12 key custody | 选一 in R0 |
| GitHub Actions encrypted env vars | §12 production CI key | 或等价 CI |
| `ast` (stdlib) | §11 anti-stereo scanner | 无外部 dep |
| GitHub branch protection / pre-receive hook | §12 traffic-light 强制 | per-platform |
| YAML schema validator(jsonschema or pydantic) | §11 + §13 schema checks | jsonschema 已在 pyproject |
| Cron scheduler | §5 trigger audit + §14 nightly contract tests | project CI |

---

## 历史:迭代对抗循环轨迹

| Round | Findings | Trajectory |
|---|---|---|
| 1 | 2 BLOCKER + 5 MAJOR + 1 MINOR + missed alts + loopholes | Real calibration-domain bugs(hardware spec wrong, anti-stereo missing, …) |
| 2 | 1 BLOCKER + 4 MAJOR + 1 MINOR + missed alts + loopholes | Convergence — real bugs fixed |
| 3 | 0 BLOCKER + 5 MAJOR + 2 MINOR | Still on real concerns |
| 4 | 2 BLOCKER + 12 MAJOR + 4 MINOR | Diverged — entered production-hardening territory (user opted in via option C) |
| 5 | 3 MAJOR + 2 MINOR | Production hardening converging |
| 6 | **AGREED** — only MINORs remain(process / integration / "next layer" risks) | Loop terminates |

接受的 MINOR(documented in v6):
- HMAC replay-before-expiry(operational mitigation:1h + commit binding)
- Override evidence semantic relevance(process checklist,not mechanical)
- AST scanner cosmic-edge gaps(off-repo + 非 Python out of scope by design)
- Migration ceremony schedule friction(rate-limited to ≤1/quarter)
