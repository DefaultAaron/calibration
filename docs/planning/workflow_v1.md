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
| 3 | **`koide3/small_gicp` + Open3D** | MIT + MIT | small_gicp ✓; Open3D ⚠ | small_gicp ✓ source-build (JOSS 2024); Open3D ⚠ Orin source-build, no CUDA | `main_lidar ↔ sub_lidar_*` registration(scope-dependent);evidence/plots |

**Phase 2/3 advisory layer**: **`moravecj/OCaMo`** (MIT, IEEE 2024, 98% rotational drift accuracy) — **read-only monitoring only**, NEVER load-bearing for safety. 仅路由到 Tier 1-2 (operational),Tier 3+ 需人工或确定性触发。

**Cam ↔ LiDAR 主路径**: **target-based** custom OpenCV + retroreflective AprilTag(无 ROS/PCL/GTSAM 耦合;bench-friendly;完全 schema 控制)。`koide3/direct_visual_lidar_calibration` (MIT, ICRA 2023) 仅作 **target-less cross-check** + Phase 3 maintenance recheck。**SuperGlue init 路径禁用**(非商业许可证违反硬门禁)。

---

## §2 子问题 → 工具映射(含 anti-gaming 守卫)

| 子问题 | 主路径 | Cross-check / fallback | Anti-gaming guards |
|---|---|---|---|
| Factory intrinsic 验证 | OpenCV ChArUco + solvePnPRansac + 自研 fixed-intrinsic 重投影脚本 | — | Train/holdout split;per-corner heatmap;**freeze interface**: 发布的 intrinsic 显式带 `consumes: [factory_archive.matrix_id]`;archive 失效则下游 extrinsics 自动 flag stale |
| Cam-W intrinsic recal (fallback, H120 lens) | OpenCV `calibrateCamera` (`CALIB_RATIONAL_MODEL`) @ 3840×2160 | ROS `camera_calibration` (BSD);Kalibr if rolling shutter | Angular residual + normalized px residual + percentile tails (P50/P95/P99);**不接受单一 RMS**;**仅日光 / 连续光源**(AR0820 无 LFM) |
| Cam-T intrinsic recal (fallback, H60 lens) | OpenCV `CALIB_RATIONAL_MODEL` @ 3840×2160(high-res 调参) | 同上 | 同上残差格式;**仅日光 / 连续光源**(AR0820 无 LFM,两通道同 sensor) |
| **Cam-W ↔ Cam-T projection-only extrinsic** | **Kalibr multi-cam** (per `baseline_id`) | OpenCV bundle-adjustment glue;camodocal | **Hard guard**: 残差仅在 Cam-T center cone 重叠区内评估;`matrix_kind: cam_cam_projection_extrinsic` (非 `cam_to_cam`);required field `usage_contract: projection_only`;publisher 拒绝缺失字段;§11 AST scanner 检测下游 stereo 用法 |
| Cam-W ↔ M1P extrinsic | **Target-based** OpenCV + retroreflective AprilTag + M1P plane fit。**优化方向 = LiDAR → Camera**(优化 `T_cam←lidar`,残差在图像 px 域算)— 详本节脚注 † | DVLC target-less mode (无 SuperGlue) | Near 2-5m / mid 8-15m / far 28-30m 各 ≥5 placements;per-distance-bin 残差;图像域 `normalized_px_residual.p95 < 2 px` |
| **Cam-T ↔ M1P extrinsic** | **Target-based** (locked target spec §10)— 同上 LiDAR → Camera 方向;target-less NOT primary | DVLC target-less 仅作 cross-check(每次发布**强制** held-out 场景 cross-check) | 详 §10 observability spec;图像域残差判据同 Cam-W↔M1P |
| Cam ↔ `sub_lidar_*`(副 LiDAR)extrinsic | **通过 rig tree 链式派生**:`T_cam←sub_lidar_X = T_cam←main_lidar @ T_main_lidar←sub_lidar_X`,禁止直接标定 | 仅在 mount survey + side staging 允许时尝试直接 target-based | **闭环检查**:held-out 场景已知 target 同时被 Cam 与 sub_lidar 见到 → 链式变换投影误差(图像 px 域)≤ threshold;失败 = 链有累积漂移 |
| `main_lidar` ↔ 每个 `sub_lidar_*`(scope-dependent;R0.6(e) 决定纳入数) | `small_gicp` GICP/VGICP 在 ≥5 vehicle poses + plane-rich 场景;`sensor_family` 待 R0.7 确认 | Open3D ICP/NDT | 闭环:`main_lidar → sub_lidar_X → main_lidar` round-trip 残差;ICP fitness threshold + correspondence rejection |
| `sub_lidar_*` 互相之间 | 通过 `main_lidar` chain 派生(不重估) | 直接 ICP 仅作闭环验证 | Round-trip 残差 |
| Time alignment | 自研 ROS 2 bag timestamp validator + OpenCV feature-track cross-correlation | Kalibr cam-IMU (仅 IMU 接入时) | 追踪 max + consecutive streaks + calibration-frame-specific offset(单靠 P99 漏 burst) |
| **Phase 2 在线监控 (advisory)** | **OCaMo + LTO** (read-only,flag for human review) | — | **非硬触发**;输出喂入 Phase 3 severity tiers |
| **Phase 3 维护性重标定** | Severity-tiered 触发器(§5) | — | 复合 OR 语义:任一触发器 → 至少 Tier 2 |

**† Cam ↔ LiDAR 优化方向决策(2026-05-14 锁定)**:

所有 Cam ↔ LiDAR 子问题(`cam_to_lidar` matrix_kind)统一**LiDAR → Camera 方向**:
- **优化变量**:`T_cam←lidar`(把 LiDAR frame 点变换到相机 frame)。
- **残差度量**:**图像 px 域**。把 LiDAR 检测到的靶点(AprilTag 角 + plane fit corners)按 `K · T_cam←lidar · p_lidar` 投影到图像,与图像 ChArUco / AprilTag 检测出的 2D 角点比较,残差是 `normalized_px_residual`(canonical §7)。
- **选择理由**:
  1. **前向投影(3D → 2D)是良态、唯一映射**;反方向(2D → 3D)需要深度消歧 —— 而深度正是 LiDAR 提供的信息,反方向会丢掉这个非对称的信息优势。
  2. **图像 px 误差有清晰物理含义**(px),直接对应下游消费者关心的量(fusion ROI 在图像上;LiDAR-aided 距离 GT 是 per-detection)。LiDAR-frame 残差(camera→LiDAR 方向)各向异性 + 随距离指数变化,gate 难定。
  3. **OSS 工具共识**:DVLC(koide3)、Autoware `extrinsic_calibration_manager`、`lidar_camera_calibrator` 一致使用 LiDAR → Camera 优化方向 + 图像 px 残差(§A.3 / §A.4 决策表共同选择此方向)。
- **下游 transform 表达**:存 `T_cam←lidar` 进 published_matrix;若 traffic-light 消费侧需要 `T_lidar←cam` 取逆即可,可逆但保留单一权威方向。
- **anti-pattern(禁止)**:把相机像素反投影到 LiDAR space + ICP 到 LiDAR 点云 → 反方向、丢深度信息、残差度量难统一。
- **与车端 TF tree 的关系**:车端 ROS TF 约定 `base_link → main_lidar → <sensor>`(详 [`calibration_scope.md`](calibration_scope.md) §一 "Frame tree 约定")。Published_matrix schema(scope §二 `cam_to_lidar` 行)将 "TF 字段" 与 "math 字段" 显式分离:`tf_parent_frame` / `tf_child_frame` 与 TF 拓扑一致(broadcaster 直接广播 `T_main_lidar ← cam_optical`);`transform_direction` + matrix 主键名记录 math 优化方向(`T_cam←lidar`)。二者同一刚体可逆,broadcaster 发布到 TF 时取逆,published_matrix 只存优化口径单份避免双向漂移。`lidar.frame_id` 主路径固定 `main_lidar`(M1P);Cam ↔ 副 LiDAR(`sub_lidar_*`)走 rig tree 链式派生(详 [`task_breakdown.md`](task_breakdown.md) §4 1b.X.SubLidar)。

---

## §3 三阶段无缝工作流

### Phase 1 — 静态初始标定

Phase 1 拆为 **1a(REQUIRED,门禁 Phase 2)** + **1b(BEST PRACTICE,并行,**不**门禁 Phase 2)**;详 [`task_breakdown.md`](task_breakdown.md) §1 gating rules + §3 + §4。

#### Phase 1a — REQUIRED(门禁 Phase 2 进入)

```
0.  R0 Gate A closure(详 [`task_breakdown.md`](task_breakdown.md) §2 — Gate A 5 项,Gate A' 2 项为 1b 专用,不阻断本节;R0.12 已 closed (Watchlist);R0.12.1 = Watchlist Gate-conditional(Gate A iff R0.6(e)=`full_11_sensor_rig`,SG3S 标定 readiness);Gate B/C 见 §9)
1.  Factory intrinsics 读取(Cam-W, Cam-T)→ factory_intrinsic_archive
2.  Factory intrinsics 验证(OpenCV ChArUco + 重投影)
       通过 → published_matrix intrinsic_source=vendor_factory
       失败 → fallback recalibration → intrinsic_source=project_recal
3.  Cam-W ↔ Cam-T projection-only extrinsic (per baseline 50mm + 250mm 各一份)
       Kalibr multi-cam,Cam-T center cone 评估
4a. `main_lidar ↔ sub_lidar_*` registration(scope-dependent;`TL_subset` 仅 1a.L.0 self-check,`full_11_sensor_rig` 5 个 sub_lidar 配对;详 [`task_breakdown.md`](task_breakdown.md) §3 1a.L)— small_gicp 多车位
5a. `sub_lidar_*` 互相之间 — 经 main_lidar chain 派生(闭环验证,`full_11_sensor_rig` 时执行)
6a. Time-alignment validation(5 分钟跑动 target segment)
7a. 通过 §12 atomic publisher 发布 1a 矩阵到 traffic-light
```

**1a 完成 → Phase 2 可进入**(degraded mode 允许:无 fusion,无 OCaMo,仅 cam-only 与 LiDAR-only 路径活跃)。

#### Phase 1b — BEST PRACTICE(parallel,**不**门禁 Phase 2)

```
4b. Cam-W ↔ M1P extrinsic (per baseline) — target-based + retro AprilTag(§10 pilot gate)
5b. Cam-T ↔ M1P extrinsic (per baseline) — target-based,far/large tag (§10)
6b. Cam ↔ `sub_lidar_*` — 经 main_lidar chain 派生(闭环验证,`full_11_sensor_rig` 时执行)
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
- Sensor ID + frame_id 约定(Cam-W, Cam-T, `main_lidar` = M1P, `sub_lidar_*` × 5 + serials;frame_id 优先,`sensor_family` 独立字段 — 详 [`calibration_scope.md`](calibration_scope.md) §二 schema)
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

## §5 Phase 3 严重度分级 + 触发器覆盖 + 发布阻断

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

## §6 简化采集协议(Tier 2 vs Tier 3 区分)

**Tier 2(仅 recheck,**不**发布)**:下一个 bench 日跑 DVLC target-less recheck;**不产生**新的 published matrix。目的是验证现行 published matrix 是否仍然有效。

**Tier 3(简化全量,**会**发布)**:Phase 1 采集的浓缩版,产出新 published `matrix_id`。**多样性强制**:

- ≥3 个不同距离的靶位放置(近 2-5 m / 中 8-15 m / 远 28-30 m)
- ≥3 个横向位置(Cam-W FoV 内的 左 / 中 / 右)
- ≥1 段日光 + ≥1 段受控连续光源(**两路相机均无 LFM** —— AR0820;**禁用 PWM 调制光源**)
- ≥1 段跑动目标同步片段(5 min)
- 任一类别缺失 → reject,该采集集不予通过

每个 depth bin 在 3σ 离群剔除后 ≥4 次成功检测才视为有效。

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

Pre-drive RMS 触发器在 angular space ≤2 px 等价 — 两通道均为 3840×2160 (SG8S-AR0820C),但镜头不同(H120 vs H60 → FX 差 ~2×)→ 同一 px RMS 在两路对应不同 angular residual。统一 angular threshold,不再混用 px RMS。

---

## §8 License + 部署矩阵

| 工具 | License | 硬门禁通过 | Bench(host) | On-vehicle(Orin) | 特殊约束 |
|---|---|---|---|---|---|
| OpenCV | Apache-2.0 | ✓ | ✓ | ✓ | 无 |
| Kalibr | BSD | ✓ | ✓ | ⚠(Docker;bench 主用)| **未验证前禁用 on-vehicle** |
| small_gicp | MIT | ✓ | ✓ | ✓(JOSS 2024 实测源码构建可行)| 无 |
| Open3D | MIT | ✓ | ✓ | ⚠ Orin 源码构建,无 CUDA 特性 | 避免 CUDA-only path |
| DVLC core | MIT | ✓ | ✓ | ⚠(ROS+PCL+GTSAM+Ceres 依赖;bench 主用)| **禁用 SuperGlue init**(非商业许可证)|
| OCaMo | MIT | ✓ | ✓ | ⚠(待验证 Orin 构建)| **仅 advisory**;不可承担安全关键决策;只路由 Tier 1-2 |
| **TIER IV CalibrationTools** | **GPL-3.0** | ✗(copyleft)| 仅参考架构 | ✗ | **采纳 sensor-kit/frame 纪律 + manager UI pattern**;拒绝作为主栈 |
| OpenCalib / PJLab | Apache-2.0 | ✓(last commit 2024-06 ≈ Kalibr 时间窗)| 仅 taxonomy 参考 | ✗ | **不接入主栈**:理由是算法适配 + 凝聚度 + 生态,**非**维护停滞(见下方注 †)|

† **OpenCalib defer 真实理由**(2026-05-15 更正,原 "维护停滞 >1 年" 措辞与事实不符 —— OpenCalib 最近 commit 2024-06-17 / 11 mo,Kalibr 是 2024-03-08 / 14 mo,**OpenCalib 反而更新**):
- **算法适配**:Cam-W ↔ Cam-T 是非对称 pinhole(H120 + H60,焦距比 ~2×)。Kalibr `kalibr_calibrate_cameras` 是为异焦多相机 rig 设计的联合 BA 优化器;OpenCalib `camera2camera` 是 stereo 风格成对外参,不针对该 use case 优化。
- **凝聚度**:Kalibr 是单一优化器、单一 config 表面;OpenCalib 是 `camera2camera` / `lidar2camera` / `surround_camera` / `lidar2lidar` 多工具集合,质量参差,逐一 vet 成本高。
- **生态**:Kalibr 引用 >5000,Docker 镜像稳定,异焦多相机参考 rig 文档丰富(Skybotix / Realsense);OpenCalib 2022 发布,PJLab 外采用稀薄。
- License 两边都不卡(BSD vs Apache-2.0)—— 不是差异点。

Maintenance gate 是多维评估:commit volume + open-issue 模式 + ROS distro 兼容 + 依赖腐烂程度 —— **不**靠 "last commit date 一项指标",更不能用 "停滞" 作为单一 defer 借口。

---

## §9 R0 阻断项(Phase 1 启动前 hard prerequisites)

**R0 closure 单一权威清单在 [`task_breakdown.md`](task_breakdown.md) §2**(11 个阻断项 + Gate A/A'/B/C 分类;外加 R0.12 = SG3S H120UA 登记 spec sweep + 部署决策记录,2026-05-15 新增并同日 closure(Watchlist);R0.12.1 = SG3S calibration readiness,2026-05-15 衍生,Watchlist Gate-conditional)。本节不重复 R0 项,以免漂移。Gate 语义概述:

- **Gate A**(5 项,R0.1 / R0.2 / R0.3 / R0.6 / R0.7)阻断 **Phase 1a** execution 启动 — 因此实际阻断 Phase 2 进入。**R0.12 已 closed**(Watchlist,SG3S H120UA 登记 + 部署:`camera_left`/`camera_right` = SG3S H120UA、`camera_rear` = SG8S H120YA、前对 Cam-W/Cam-T = SG8S 未变)。**R0.12.1 = Watchlist Gate-conditional**(SG3S calibration readiness:ISP eWARP / EEPROM protocol / distortion model class / `sensor.channel` enum 扩展 / 拓扑 sweep);默认非阻断(SG3S 通道不在 Phase 1a 标定 scope,因为当前 scope = `TL_subset` = SG8S 前对);若 R0.6(e) 选 `full_11_sensor_rig` → R0.12.1 自动升 Gate A,Gate A 变 6 项,SG3S 通道 1a/1b 任务必须 R0.12.1 closed 才允许启动。详 task_breakdown §2。
- **Gate A'**(2 项,R0.4 / R0.5)仅阻断 **Phase 1b** execution(cross-cal best-practice 路径)— 不阻断 Phase 2 进入,只让 1b 起不来,系统进 camera-only + LiDAR-only degraded mode。
- **Gate B**(2 项,R0.8 / R0.9)阻断**首次** published_matrix 流转 — 跑标定 OK,但 atomic publisher(§12)与集成契约(`docs/integration/v0_protocol.md`)未就绪时不能发布。本文档 §12 publisher 与 §4 resolver 在 R0.8 中以最小可行版本(skeleton + fail-closed)交付。
- **Gate C**(2 项,R0.10 / R0.11)阻断首份 R1 phase report closure — 决策规则未定稿 / 回流策略未对齐时 evidence review 没有判 pass/fail 的依据。

部分 Gate closure 时:Gate A done → 允许跑 1a 写工件不发布;Gate A' done → 允许跑 1b;Gate B done → 允许发布;Gate C done → 允许 R1 报告闭环。详细判定与跨 Gate 借用禁令见 task_breakdown §2。

---

## §10 Cam-T ↔ M1P 可观测性规范(避免远距 + 较窄 FoV 下的可观测性失败)

(2026-05-14 R0.1 closure 后:Cam-T 是 H60 镜头实测 ~54° H-FOV — 比 Cam-W H120 ~90° 窄但不是"窄 FoV";本节的目标尺寸约束由**远距 target observability** 驱动,即 30 m 处需要足够 M1P returns + 足够像素覆盖 Cam-T 中心区,与镜头绝对 FoV 无关。)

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

## §11 Anti-stereo 封装契约(防止 Cam-W↔Cam-T 被误用为 stereo 测距)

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

### AST 扫描器(本仓 Python 代码强制)

`tests/test_anti_stereo_ast.py` 使用 `CamPairUsageVisitor(ast.NodeVisitor)`,规则:

- **种子别名集**:`{camw_camt, cam_pair, cam_w_cam_t, T_wt, T_camw_camt}` —— 任一变量名或属性名匹配则标记 tainted。
- **禁用操作**(tainted 参数禁止传入):`{norm, stereoRectify, reprojectImageTo3D, computeStereoDisparity}`。
- **禁用动态分发**(tainted 参数禁止传入):`{partial, getattr, eval, exec, ctypes, cffi, setattr}` —— 防止运行时绕过静态扫描。
- **别名传播**:跟踪赋值重命名 + 属性访问,确保 tainted 标记沿调用链传递。
- **容器污染**:`visit_Dict / visit_List / visit_Tuple / visit_Subscript / visit_Starred` —— tainted 元素 → 容器整体 tainted → 取下标产物 tainted → `*unpack` 解包后所有目标 tainted。
- **减法模式**:`camw_pos - camt_pos` 检测(computed baseline,几何上等价于 stereo 推距,禁止)。
- **`getattr(tainted, "translation")`**:显式把结果标 tainted(取出 translation 字段也算 stereo 用法泄漏)。

Lint 层(warning,不阻断 CI):`tests/test_anti_stereo_lint.py` —— 检测 calibration 矩阵附近的可疑模式(`functools.partial`、动态 `getattr`、`eval` / `exec`),提示作者别走那条路。

### 跨仓 CI

`tests/contract/test_anti_stereo_cross_repo.py` 同时扫描本仓与 traffic-light 仓的 Python 代码。任一仓违规 → **两仓 CI 同时 red**。规范文件路径与 §14 的 `cross_repo_smoke.yml` 调用一致。

### 强制边界

明确仅限**本仓 Python 代码**。仓外消费者 + 非 Python 消费者通过 `usage_contract: projection_only` schema 字段契约约束,**不经本扫描器**(详 `docs/integration/anti_stereo_contract.md`)。

---

## §12 原子发布器(单一受控写入路径)

`scripts/publish_matrix.py` 是写入 traffic-light `runs/_camera_calib_<baseline>mm.yaml` 的**唯一**通路。

### 内部序列

```
Step 0 (FIRST, before all others):
  - Check runs/_review/trigger_audit.csv exists AND age <26h → else fail closed
  - Check runs/_review/cron_heartbeat.csv exists AND age <26h → else fail closed

Step 1 Schema validate (kind-conditional required fields per scope §二)
       — includes sensor.channel enum check: must be in {Cam-W, Cam-T}
         (locked enum until R0.12.1(d) extends to admit
          camera_rear/camera_left/camera_right);
       any matrix with channel outside the locked enum → fail closed
       (R0.8 publisher MVP must enforce; documented in scope §二
        matrix_kind sensor-ID table)
Step 2 Anti-stereo guard (§11 schema check + AST scan)
Step 3 Resolver freshness check (no stale consumes chain;
       querying runs/_review/session_health.csv + sync_log.csv)
Step 4 Residual gate (§7 thresholds met)
Step 5 Audit log append (runs/_review/publish_log.csv — tracked)
Step 6 Schema version compatibility check (§13)
Step 7 HMAC-SHA256 sign + emit header
Step 8 Atomic write to traffic-light artifact path
```

### HMAC-SHA256 签名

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

### Pre-receive 验签器(traffic-light 仓侧)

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

### 密钥托管(`docs/ops/publication_key_runbook.md` —— R0 deliverable)

- **Dev**:1Password vault `calibration/publish-key`。
- **Prod CI**:GitHub Actions encrypted env var(或等价机制)。
- **算法**:HMAC-SHA256(FIPS-approved)。
- **轮换节奏**:每 6 个月一次,maintainer + cosigner 联合签字记录到 `docs/ops/key_rotation_history.md`。
- **失密应急**:立即 rotate;通过缩短 pre-receive hook 的 expiry cutoff 让所有现存未过期 token 失效;并写 postmortem。

### 测试

- `test_publisher_signs_valid.py` —— 正常 round-trip ✓
- `test_publisher_rejects_forged.py` —— 签名错误 → 拒绝
- `test_publisher_rejects_expired.py` —— `exp` 过期 → 拒绝
- `test_publisher_rejects_wrong_file.py` —— 签后文件被改 → digest mismatch → 拒绝
- `test_publisher_rejects_no_secret.py` —— `CALIB_PUBLISH_SECRET` 缺失 → 非零退出(fail closed)
- `test_publisher_rejects_weak_secret.py` —— secret < 32 字节 → 非零退出
- `test_publisher_blocks_on_missing_audit.py` —— `trigger_audit.csv` 缺失 → 阻断
- `test_publisher_blocks_on_stale_audit.py` —— `trigger_audit.csv` 超 26h → 阻断
- `test_publisher_blocks_on_missing_heartbeat.py` —— heartbeat 缺失 → 阻断

### 威胁模型(已接受风险,记入 `docs/ops/threat_model.md`)

- **Expiry 内 replay**:1h expiry + commit 绑定 + per-file digest 共同导致 solo-dev 规模下不切实际。fleet 规模上线时再补充 monotonic `run_id` 检查。
- **协同 / 共享 manager 对 override 的施压**:不能纯机械防御;依赖 override audit + dual approval + reviewer guidance 三层弱约束。

---

## §13 Schema 版本(single-active 模型)

每份 matrix YAML 携带:

```yaml
schema_version: 2.0   # 同一时刻仅一个 active 版本
```

规则:
- Publisher **只**发射 `CURRENT_ACTIVE` 版本。
- Consumer **只**按 `CURRENT_ACTIVE` 解析。
- **60 天只读 legacy 窗口**:专供历史归档矩阵 ——
  - 窗口内:consumer 允许读旧 `schema_version`(仅历史矩阵)。
  - 窗口后:所有 legacy 读路径移除;`test_no_legacy_schema_handling.py` 扫描全仓代码,拒绝 `scripts/migrate_schema.py` 之外的任何 legacy 处理。
- **迁移仪式**:`scripts/migrate_schema.py <from> <to>` 一次性 in-place 迁移 + 输出 diff 报告到 `runs/_review/schema_migration_<timestamp>.diff`(tracked)。
- 迁移需 maintainer + cosigner 双签,并写入 `docs/ops/schema_migration_history.md` 的 history log。
- **目标节奏**:每季度 ≤1 次 schema 升版。

初始版本:**2.0**(新增 `cam_cam_projection_extrinsic` kind + `usage_contract` 字段;1.0 是 round-3 baseline)。

详见 `docs/integration/schema_versioning.md`(R0 deliverable)。

---

## §14 跨仓契约测试

`.github/workflows/cross_repo_smoke.yml` 在本仓与 traffic-light 仓同时运行,nightly:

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

契约测试覆盖:
- Publisher 发的 matrix → traffic-light session-freeze 能正确读取(`schema_version` 兼容)。
- Anti-stereo 跨仓守卫(traffic-light `inference/` 不出现 `norm(camw_camt)` 等违规)。
- Pre-receive 拒绝未签名 / 伪造 push(模拟用例)。
- 本仓标 stale 的矩阵 → traffic-light consumer 也按 stale 处理。

任一仓的 contract test 失败 → **两仓 CI 同时 red**,直至修复。

---

## §15 范围外 / 已 REJECTED(决策清单)

- **OpenCV `stereoCalibrate`(用于 Cam-W↔Cam-T)** —— REJECTED(违反 anti-stereo 契约;会发射 stereo 字段)
- **Cam-T↔M1P target-less 作主路径** —— REJECTED(远距 + Cam-W 异镜头下 target-less 特征匹配不稳;target-based 主路径强制,target-less 仅作 held-out cross-check)
- **DVLC SuperGlue 初始化路径** —— FORBIDDEN(非商业许可证)
- **OCaMo as hard safety trigger** — REJECTED(advisory only;只能路由 Tier 1-2)
- **直接 Cam↔Helios calibration** — REJECTED(rig tree only)
- **ACSC** — NOT APPLICABLE(M1P MEMS micromirror 是重复扫描,不是 non-repetitive Livox)
- **TIER IV CalibrationTools as primary** — REJECTED(GPL-3.0 硬门禁失败)
- **Multi-LiCa / CalibRefine / EdO-LCEC / NeRF / Gaussian splatting** — WATCH LIST(R3)
- **IMU-based calibration tools** — WATCH LIST(若 IMU 接入)

---

## 附录 A —— 可选方案与决策清单

涵盖 A.1 相机内参 / A.2 多相机外参 / A.3 Cam↔LiDAR target-based / A.4 Cam↔LiDAR target-less / A.5 多 LiDAR 注册 / A.6 时序对齐 / A.7 在线监控 / 漂移 / A.8 参考架构 / A.9 学习类 R3 观察 / A.10 决策准则总结 / A.11 生产加固依赖。

每个候选标记:`主路径 / 备路径 / 条件触发 / 参考(不接入)/ 观察(R3)/ 拒绝 / 工具`。

### A.1 相机内参标定

| 工具 | License | 决策 | 理由 |
|---|---|---|---|
| OpenCV `calibrateCamera` w/ `CALIB_RATIONAL_MODEL` | Apache-2.0 | **主路径**(验证 + recal fallback)| 通用基底;aarch64 ✓;ChArUco + 12-param rational radtan —— **匹配厂家 dump 模型**(2026-05-14 R0.1 closure:H120 + H60 SG8S 均使用此模型,工厂 RMS ≤ 0.012 px) |
| ROS `camera_calibration` | BSD | 备路径 | ROS-native;残差报告不如 OpenCV 灵活 |
| Kalibr | BSD | 备路径 | rolling shutter 或 non-radtan 模型类时启用 |
| camodocal | BSD-ish(待核验)| 条件触发(暂不启用)| 原触发条件 "镜头 fisheye/omni 时晋升" 已于 R0.1 closure(2026-05-14)淘汰:H120 最大光学畸变 -57.9% 但工厂 rational radtan dump RMS ≤ 0.012 px —— pinhole+rational 模型足够,无需 fisheye/omni 升级。仅在重标定时 rational radtan 残差不收敛才考虑启用 |
| 森云 factory intrinsic I2C read | Proprietary(EEPROM `0x51`,命令模式见 `calibration_scope.md` §一)| 工具(Phase 1 输入)| 不可变工厂归档;R0.2 部分 closure(2026-05-14);若读取不可用 → 上行 OpenCV recal 接管(`intrinsic_source: project_recal`,详 `calibration_scope.md` §一 重标定 Path A) |

### A.2 多相机外参(projection-only)

| 工具 | License | 决策 | 理由 |
|---|---|---|---|
| Kalibr multi-cam | BSD | **主路径** | 异镜头(H120 ↔ H60,FX 差 ~2×)+ 部分重叠(Cam-T cone ⊂ Cam-W);emit `T_cn_cnm1`(非 stereo);wrapper 剥离 stereo 残留字段 |
| OpenCV board-pose chaining + BA | Apache-2.0 | 备路径 | Kalibr 不可用时 |
| camodocal | BSD-ish | 备路径 | rational radtan 在多机交叉残差不收敛时启用(R0.1 后默认不启用) |
| OpenCV `stereoCalibrate` | Apache-2.0 | **拒绝** | 违反 anti-stereo 契约;会发射 stereo 字段;且 ≤25 cm 基线 + 异镜头使其几何无意义 |

### A.3 Cam ↔ LiDAR target-based(发布主路径)

| 工具 | License | 决策 | 理由 |
|---|---|---|---|
| 自研 OpenCV + 反光 AprilTag + M1P 平面拟合 | Apache-2.0 | **主路径**(Cam↔M1P)| 避免 ROS/PCL/GTSAM 耦合;bench-friendly;完整 schema 可控 |
| Autoware `extrinsic_calibration_manager` | Apache-2.0 | 备路径 | ROS 2 原生;若采纳 Autoware sensor-kit 时启用 |
| TIER IV `CalibrationTools` | **GPL-3.0** | 拒绝 —— 仅参考 | 硬门禁不通过;法律放行时可 bench-only;采纳 sensor-kit/frame 纪律 |
| heethesh/lidar_camera_calibration | MIT-like | 拒绝 | 维护薄弱 |
| apriltag_ros | BSD | 工具 | 主路径内 tag 检测 |
| Apollo Calibration | Apache-2.0 | 拒绝 —— 仅参考 | 与 Apollo Cyber 耦合 |
| Livox tool | MIT | 拒绝 | 给 Livox 用;M1P 不是 Livox |
| ACSC | BSD-ish | 拒绝 | 给非重复扫描 Livox 用;M1P 是 MEMS 重复扫描 |

### A.4 Cam ↔ LiDAR target-less(cross-check + 维护)

| 工具 | License | 决策 | 理由 |
|---|---|---|---|
| koide3/direct_visual_lidar_calibration | MIT | **主路径**(cross-check + Phase 3 recheck)| 基于 NID;支持 ROS1/2;spinning + 非重复扫描 LiDAR 均可;ICRA 2023;**禁用 SuperGlue init**(非商业)|
| OpenCalib/PJLab SensorsCalibration | Apache-2.0 | 拒绝 —— 仅 taxonomy 参考 | 本表是 **Cam↔LiDAR target-less**:OpenCalib `lidar2camera` 是 target-based + intensity-edge 流程,不提供 NID / mutual-information 目标函数,**不能**做 target-less cross-check;DVLC 基于 NID,直接落 Phase 3 maintenance recheck use case。凝聚度(多工具集合)+ 生态(引用稀薄)继续不利。**不是**维护停滞(2026-05-15 更正:OpenCalib last commit 比 Kalibr 还新 —— 见 §8 注 †)|
| CalibRefine | research code | 观察(R3)| 学习类;未验证 |
| EdO-LCEC | research code | 观察(R3)| 环境驱动;未验证 |
| Edge-alignment / MI 自研 | —— | 工具 | DVLC 内部 |
| Semantic alignment | —— | 观察 | 依赖 semantic seg(R0/R1 不可用)|

### A.5 多 LiDAR 注册

| 工具 | License | 决策 | 理由 |
|---|---|---|---|
| koide3/small_gicp | MIT | **主路径** | JOSS 2024;轻量 GICP/VGICP;异构点密度;aarch64 源码构建 |
| Open3D | MIT | **共同主路径**(用作 evidence)| ICP/NDT + Python 可视化;Orin 源码构建(无 CUDA)|
| TIER IV CalibrationTools lidar-lidar | GPL-3.0 | 拒绝 —— 仅参考 | 硬门禁不通过 |
| Multi-LiCa | research code | 观察(R3)| Jan 2025;未验证 |
| lidar_align | BSD | 观察 | LiDAR-IMU;仅 IMU 接入时考虑 |
| Apollo lidar-lidar | Apache-2.0 | 拒绝 | 与 Apollo Cyber 耦合 |
| 平面 / 球面靶自研 | —— | 工具 | small_gicp 预处理内部 |

### A.6 时序对齐

| 工具 | License | 决策 | 理由 |
|---|---|---|---|
| 自研 ROS 2 bag timestamp validator + OpenCV feature-track xcorr | Apache-2.0(OpenCV)| **主路径** | 无现成 OSS 完全匹配;构建复杂度最小 |
| Kalibr cam-IMU | BSD | 条件触发 | 仅 IMU 接入时启用 |
| Autoware diagnostics | Apache-2.0 | 观察 | 模式参考 |

### A.7 在线监控 / 漂移(Phase 2/3 advisory)

| 工具 | License | 决策 | 理由 |
|---|---|---|---|
| **OCaMo(moravecj)** | MIT | **主路径**(advisory)| IEEE 2024;旋转漂移检测率 98%;small-decal 监控 |
| **LTO**(配合 OCaMo)| MIT | **共同主路径**(advisory)| 突发去标定检测更快 |
| EdO-LCEC | research code | 观察(R3)| 环境驱动 |
| CalibRefine | research code | 观察(R3)| 学习类 |
| Autoware online calibrators | Apache-2.0 | 观察 | 若采纳 Autoware sensor-kit 时启用 |

### A.8 参考架构

| Stack | License | 决策 | 采纳 vs 拒绝 |
|---|---|---|---|
| **Autoware Calibration Tools** | Apache-2.0(core);TIER IV 部分 GPL-3.0 | 仅参考 | 采纳:sensor-kit / frame 约定 + manager UI 模式。拒绝:作为主栈使用 GPL-3.0 TIER IV |
| **Apollo Cyber + calibration** | Apache-2.0 | 仅参考 | 采纳:"calibration service + validation report" 概念。拒绝:Apollo Cyber 中间件耦合 |
| **NVIDIA DriveWorks** | Proprietary | 拒绝 | 闭源;只参考公开文档 |
| **OpenCalib/PJLab** | Apache-2.0 | 仅参考 taxonomy | 采纳:子问题分类。拒绝主栈使用:算法适配 + 凝聚度 + 生态(详 §8 注 †)。**非**维护停滞 |
| **RoboSense vendor SDK** | Proprietary | 工具 | 用于健全性检查 |
| **Livox vendor SDK** | Vendor | 不适用 | M1P/Helios 是 RoboSense |

### A.9 学习类 / 神经网络(R3 观察清单)

| 方法 | 状态 | 决策 |
|---|---|---|
| CNN regression | 研究 | 观察(R3)|
| Differentiable projection | 研究 | 观察(R3)|
| Cross-modal transformers | 研究 | 观察(R3)|
| NeRF-based | 新兴 | 观察(R3)|
| Gaussian splatting | 新兴 | 观察(R3)|

### A.10 决策准则总结

```
主路径(PRIMARY)    = license 合格 + 维护活跃 + aarch64 路径(on-vehicle)或 bench 可用 + 满足子问题硬约束
备路径(FALLBACK)   = 同样过门禁,但集成 / 覆盖 / 残差报告稍弱
条件触发(COND.)    = R0 事实(镜头型号、IMU 接入等)变化时才升为主路径
参考(REFERENCE)    = 采纳模式,不接入工具本身(license 或耦合不允许)
观察(WATCH R3)     = 研究级;待更多验证再回头看
拒绝(REJECTED)     = 硬 license 门禁失败 / 与 rig 不匹配 / 已被取代
工具(UTILITY)      = 在主路径工具内部使用的库 / 厂家读取 API;不单独排名
```

### A.11 生产加固依赖

| 依赖 | 用于 | 备注 |
|---|---|---|
| `hmac`(stdlib)| §12 签名 | FIPS-approved;SHA-256 |
| `hashlib`(stdlib)| §12 + §4 内容 hash | 同 |
| 1Password / git-crypt / k8s secrets | §12 密钥托管 | R0 选定一种 |
| GitHub Actions 加密环境变量 | §12 生产 CI 密钥 | 或等价 CI |
| `ast`(stdlib)| §11 anti-stereo 扫描器 | 无外部依赖 |
| GitHub branch protection / pre-receive hook | §12 traffic-light 端强制 | 按平台 |
| YAML schema validator(jsonschema 或 pydantic)| §11 + §13 schema 检查 | jsonschema 已在 pyproject |
| Cron 调度器 | §5 触发审计 + §14 nightly contract test | 项目 CI |

---

## 历史:迭代对抗循环轨迹

| 轮次 | 发现 | 走向 |
|---|---|---|
| 1 | 2 BLOCKER + 5 MAJOR + 1 MINOR + 漏掉的备选 + 漏洞 | 真实的标定领域 bug(硬件 spec 错误、anti-stereo 契约缺失,等)|
| 2 | 1 BLOCKER + 4 MAJOR + 1 MINOR + 漏掉的备选 + 漏洞 | 收敛中 —— 真实 bug 已修 |
| 3 | 0 BLOCKER + 5 MAJOR + 2 MINOR | 仍在真实问题域 |
| 4 | 2 BLOCKER + 12 MAJOR + 4 MINOR | 发散 —— 进入生产加固领域(用户通过 option C 选入)|
| 5 | 3 MAJOR + 2 MINOR | 生产加固收敛中 |
| 6 | **AGREED** —— 仅剩 MINOR(流程 / 集成 / "下一层" 风险)| 循环终止 |

接受的 MINOR(在 v6 备案):
- HMAC replay-before-expiry —— 运营缓解:1h expiry + commit 绑定
- override evidence 语义相关性 —— 走流程清单,非纯机械检查
- AST scanner 极端边界(repo 外 + 非 Python 消费者)—— 设计上 out of scope
- 迁移仪式排期摩擦 —— 限速到 ≤1 次/季度
