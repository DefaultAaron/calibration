# 标定项目任务分解 (task_breakdown.md)

将 [`workflow_v1.md`](workflow_v1.md) 的 AGREED 计划分解为可独立推进的任务,明确**门禁规则**:

> **核心范围决策**:
> - **相机标定**(intrinsics + Cam-W↔Cam-T projection extrinsic)= **REQUIRED**,门禁进入下一阶段
> - **LiDAR 标定**(`main_lidar` 自检 + scope-dependent `sub_lidar_*` 注册;详 §3)= **REQUIRED**,门禁进入下一阶段
> - **跨模态标定**(Cam ↔ LiDAR)= **BEST PRACTICE**,**不**门禁下一阶段;并行推进,完成后启用 fusion / OCaMo / 距离 GT 等增强能力

## §1 门禁规则总览

```
R0(11 个阻断项,分 Gate A/A'/B/C —— 详 §2;**外加 R0.12 = SG3S 登记 spec sweep + 部署决策记录(2026-05-15 新增,同日 closure;Watchlist 非阻断)+ R0.12.1 = SG3S calibration readiness(2026-05-15 由 R0.12(b) ≠ catalog-only 衍生;Watchlist Gate-conditional,Gate A iff R0.6(e)=`full_11_sensor_rig`)**)
   ↓
Phase 1a(REQUIRED,门禁 Phase 2 进入)
   ├── 1a.C  相机标定(内参 + Cam-W↔Cam-T projection 外参)
   ├── 1a.L  LiDAR 标定(`main_lidar` 自检 + scope-dependent `sub_lidar_*` 注册;详 §3)
   └── 1a.T  时序对齐验证
   ↓                                              ↘
Phase 2(1a 完成后进入)                            Phase 1b(BEST PRACTICE,并行,不门禁)
   ├── 仅相机 / 仅 LiDAR 监控                       ├── 1b.X  Cam ↔ LiDAR 外参
   └── 退化模式:fusion 关闭                         └── 1b.Y  Rig tree 闭环验证
   ↓                                              ↙
Phase 3(1a + Phase 2 baseline 后)             1b 完成 → Phase 2 fusion-aware 监控(OCaMo)启用
   └── 触发驱动的维护性重标定
```

**关键含义**:Phase 2 / Phase 3 / 部署可以在**没有** cross-calibration 的情况下推进,代价是 fusion / LiDAR-aided 距离 GT / OCaMo 监控暂不可用。Cross-calibration 完成后,这些能力**逐项**启用,**无需**重新进入 Phase 1。

## §2 R0 阻断项 — 单一权威清单(必须 closure)

**本节是全项目 R0 closure 的 single source of truth**;`calibration_scope.md` §六 与 `workflow_v1.md` §9 已收敛为本节的引用。每项有明确 gate 类别:

- **Gate A(5 项)— 阻断 Phase 1a execution(因此阻断 Phase 2 进入)**:物理 / 工具链 / 信息前置不到位时,1a(required 路径)起不来。
- **Gate A'(2 项)— 仅阻断 Phase 1b execution(best-practice;不阻断 Phase 2 进入)**:1a 可独立跑,但 A' 缺失时 1b cross-cal 无法启动,系统留在 camera-only + LiDAR-only(§4 degraded mode)。
- **Gate B(2 项)— 阻断首次 published_matrix 流转**:1a/1b 跑得动,但矩阵不能进 atomic publisher(plumbing 与契约前置)。
- **Gate C(2 项)— 阻断首份 R1 phase report**:可以跑、可以发,但报告无法 closure(规则量化 / 回流策略前置)。

| # | 阻断项 | Gate | 影响范围 | 状态 |
|---|---|---|---|---|
| R0.1 | 镜头变体 / FOV 实物确认 | A | 1a.C, 1b.X(锁定畸变模型类) | **部分 closure (2026-05-14)** — 两通道均 SG8S-AR0820C-5300-G2A(同 sensor 异镜头);镜头变体 = H120(Cam-W,实测 ~90°)+ H60(Cam-T,实测 ~54°);畸变模型 = OpenCV `CALIB_RATIONAL_MODEL`(rational radtan)。**剩余**:R2 SOP §2.1 修订;实物 4 只相机 SN ↔ baseline(50mm/250mm)+ vehicle 映射登记。 |
| R0.2 | Vendor intrinsic 读取方法 + ISP-in-flight 澄清 | A | 1a.C(factory-intrinsic 主路径) | **部分 closure (2026-05-14)** — I2C 读取已 demonstrate(slave `0x51` EEPROM, 8-bit addr `0xA2` per SG8S 数据手册 + 2-byte 内部地址 + 顺序读;`i2ctransfer -y -f <bus> w2@0x51 <hi> <lo> r<n>`);4 只生产相机工厂内参已下载到 `calibrations/camera_intrinsic/`,RMS ≤ 0.012 px。重标定可行性已确认(详 `calibration_scope.md` §一 "重标定 / Distortion correction 可行性"):**Path A 外部重标定**(OpenCV `CALIB_RATIONAL_MODEL` → `intrinsic_source: project_recal`,不写回相机)= 推荐 fallback;**Path B EEPROM 写回**= 厂家服务(`Sales@sensing-world.com`),自研写回风险高,不在本期立项。**剩余**:(a) ISP eWARP-in-flight apply 状态(GW5300 ISP 有此能力但 SG8S 默认是否启用未声明 → 测试场拍直线特征验证);(b) `scripts/import_factory_intrinsic.py` 将 raw `.txt` 转 §二 §A YAML schema 并归档到 `runs/intrinsic/factory_intrinsics/`(即 1a.C.W1 / T1 的实施)。 |
| R0.3 | ROS 发行版 + bench vs on-vehicle 部署拆分 | A | 1a.L(distro 锁定);bench 容器化 | **closed(2026-05-15)** —— **(a) ROS 2 distro = ROS 2 Humble + Ubuntu 22.04**,项目全局 distro(2026-05-15 用户锁定,no doubt)。落地:bench Kalibr 容器 = ROS 1 Noetic(Kalibr upstream 未迁 ROS 2,与本 distro 决策解耦;Kalibr base `osrf/ros:noetic-desktop-full` 2026-05-15 实测**亦仅 `linux/amd64`**,Apple Silicon 上同走 amd64 仿真 —— 详 `docker_setup.md` §0/§3;仿真路径可构建,smoke/运行按 `docker_setup.md` §3.2 验证,负载轻);bench DVLC 容器 = `koide3/gtsam_docker:humble`;Orin 车端 native = ROS 2 Humble(需 JetPack 6 / L4T r36 提供 Ubuntu 22.04 —— 该兼容性是 A.5.1 待确认项,见 phase_1_checklist §A.5)。容器运行时 = **OrbStack**(本项目选定,Docker Desktop 备选;详 [`../ops/docker_setup.md`](../ops/docker_setup.md) §0;OrbStack 商业 license 由项目负责人确认/激活为前置,docker_setup §8 有核验项,非 Gate A 阻断)。 **(b) bench vs on-vehicle 拆分**:**Phase 1 标定计算全部在 bench,无任何 Phase 1a/1b 步骤需要 Orin 计算**。工厂内参 I2C/EEPROM 读取是 **R0.2**(独立 R0 项,2026-05-15 已 demonstrate 且 4 只相机 dump 已下载),在"接了相机 GMSL 链路的主机"上跑 —— 该主机按 [`phase_1_checklist.md`](phase_1_checklist.md) §A.5 表为 **bench(配 GMSL 采集卡 / USB converter)主路径**,Orin 侧可选;属采集 rig 拓扑细节,由 R0.2 覆盖,**不是** Orin 部署矩阵的待决项。Phase 2/3 完整 Orin 组件 placement(在线优化 / OCaMo / drift 监控)+ 详细 `docs/ops/orin_deployment.md`(JetPack 版本、aarch64 wheel 验证、L4T 单元)**deferred** —— 非 Gate A / 非 Gate A',Phase 1 closure 后随 Phase 2 规划再写。 **R0.3 因此 Gate A 全闭**:Phase 1a 所需(distro 锁定 + Kalibr bench 容器)无遗留阻断 —— Kalibr base 虽 amd64-only、Apple Silicon 走 amd64 仿真,但构建 + multi-cam BA 在仿真下可用且负载轻,不构成 Gate A 阻断(无单独 perf 关卡,详 `docker_setup.md` §0)。 **DVLC bench Docker readiness ≠ R0.3**:`koide3/gtsam_docker:humble` 仅 `linux/amd64` manifest → Apple Silicon 走 `--platform linux/amd64` 仿真(详 `docker_setup.md` §0 + 上一轮 `codex-cycle-2026-05-15-arm64-amd64-emulation`);该路径策略已记录、首次 §4.1/§4.2/§4.3 跑通后经验性 closure;**DVLC 是 Phase 1b cross-check + Phase 3,属 Gate A'** —— 由 R0.4/R0.5 同级的 Gate A' 关卡与 `dependencies.md` §7 Gate A' "DVLC bench 构建通过" 项 + `docker_setup.md` §8 checklist 跟踪,**不阻断 Phase 1a**。 |
| R0.4 | GPL-3.0 工具法律立场 | A' | 仅 1b.X(TIER IV CalibrationTools bench 使用?1a 主栈不含 GPL 工具) | 待办 |
| R0.5 | 1b 远距 retroreflective AprilTag 靶硬件 | A' | 仅 1b.X.M1P Cam-T↔M1P(0.5m×0.5m retroreflective 3M DG3;详 [`workflow_v1.md`](workflow_v1.md) §10)。1a 相机标定使用普通 ChArUco / AprilTag(打印件即可,不计 R0) | 待办 |
| R0.6 | 车辆 CAD / mount survey + Frame tree 约定 | A | 1a.L, 1b.X(初始 extrinsic priors + TF 字段) | **进展(2026-05-15,详 [`docs/hardware/vehicle_mount.md`](../hardware/vehicle_mount.md) §七)** — Frame tree 约定 + 11 sensor 平移数值 + reference-point 约定均锁定;**剩余阻断 Gate A**:(a) `base_link` 纵向参考点几何定义 / (d) +y 方向 REP-105 校核 / (e) 全 rig 范围决策(`TL_subset` vs `full_11_sensor_rig`)/ (f) Hypothesis C 拍照+PDF confirm(与 R0.7 同步)/ (g) 旋转分量 / (h) SN↔frame_id↔baseline_id 映射。完整 closure 前 1a execution 走 Gate A bypass 流程。 |
| R0.7 | LiDAR family identity 重确认 + 详细规格 + `serial` 模式 | A | 1a.L(`sensor_family` 字段确定;tool 调参) | **进展(2026-05-15,详 [`docs/hardware/vehicle_mount.md`](../hardware/vehicle_mount.md) §四 Hypothesis C)** — 工作假设 = 混合 Bpearl + Helios 32(2 上 Bpearl + 2 Helios32 + 1 后 Bpearl),confirm 前仅 dry-run。**剩余**:(a) 拍照对照 / (b) PDF 手册比对 / (c) SN↔frame_id 映射 / (d) confirm 后批量 sweep CLAUDE.md + scope §一 + README.md(同 SG3S→SG8S)。 |
| R0.8 | **Publisher / resolver / schema validator MVP skeleton** | B | 任何 1a/1b 矩阵发布 | 待办 — `scripts/publish_matrix.py` + `scripts/manifest_resolver.py` + `scripts/validate_matrix_schema.py` fail-closed 骨架;CI smoke test green;HMAC 钥匙托管按 PH.7 runbook;详 `workflow_v1.md` §12 + §13(本仓 §7 PH.1/PH.3/PH.5 的最小可行版本) |
| R0.9 | **集成契约 v0(`docs/integration/v0_protocol.md`)** | B | 1a 任何矩阵发布到 traffic-light | 待办 — 与 traffic-light `inference/` 维护者(本人)对齐 `calibration_scope.md` §五 两条权威路径的具体执行 |
| R0.10 | **Extrinsic change protocol(`docs/integration/extrinsic_change_protocol.md`)** | C | R1 phase report closure(任何外参变更回流) | 待办 — 1b 完成时何时触发 traffic-light R2 dataset LiDAR-aided 距离 GT 重算 |
| R0.11 | **Phase 1 决策规则量化** | C | R1 phase report closure | 待办 — `calibration_scope.md` §三 决策规则草案中所有 "TBD / 草案" 由文献 + OSS 默认 + R0 试跑校准定稿;**Phase 2/3 在 Phase 1 完成前禁止定稿** |
| R0.12 | **SG3S-ISX031C-GMSL2F(H120UA)登记 spec sweep + 部署决策记录** | **— (Watchlist,非阻断)** | 仅 SG3S 自身;不阻断 1a / 1b / Phase 2 | **新增 2026-05-15 → 同日 closure**。 **(a) PDF basic spec sweep ✅ closed**:`docs/hardware/camera/SG3S-ISX031C-GMSL2F-Hxxx_cn.pdf` (Oct 2024 Rev.4) 镜头变体表(H30X / H60FA / H100F1A / **H120UA**(118°/92°/f/2/3mm/-92%/IP67/AA) / H190XA)+ 硬件配置(ISP = built-in ISX031,I2C 0x34;Serializer = MAX96717F,I2C 0x80,GMSL2 3 Gbps;**PDF page 2 未列 EEPROM I2C 地址**)+ 模组规格(W 25 × L 25 × H 18.6 mm,<50 g,1/2.42" CMOS,3.0 µm,1920×1536@30 fps,HDR+LFM,YUV422@8bit)+ 工厂内参订货服务存在性 已完整填入 `docs/hardware/camera/README.md` SG3S 节 + `CLAUDE.md` Registered camera models 表 + `calibration_scope.md` §一 已登记相机型号表 + memory `hardware_rig_state.md`。 **(b) 部署决策 ✅ closed(2026-05-15 用户告知)**:`camera_left` = SG3S H120UA;`camera_right` = SG3S H120UA;`camera_rear` = SG8S H120YA(独立 fact,与 SG3S 部署同时记录);前对 Cam-W + Cam-T = SG8S(未变)。 **(b) ≠ `catalog-only` → 衍生 R0.12.1**(SG3S calibration readiness,见下行)。 **R0.12 关闭状态**:本身已 closed(Watchlist 终结);下游 calibration readiness 由 R0.12.1 跟踪。 |
| R0.12.1 | **SG3S calibration readiness**(ISP / EEPROM / distortion model / channel enum 扩展 / 拓扑 sweep) | **— (Watchlist,Gate-conditional)** — Gate A iff `R0.6(e) = full_11_sensor_rig`(标定 scope 扩展含 SG3S 通道);否则仍 Watchlist | **不影响** 前 SG8S 对(Cam-W + Cam-T)1a / 1b execution —— 前对走既有 SG8S 流程,不依赖 R0.12.1 任一 sub-item;**SG3S `camera_left` + `camera_right` 进 1a/1b 的全部前置**(a/b/c/d/e 都需要);**`camera_rear`(SG8S H120YA)的 publishing 单独受 sub-item (d) channel enum 扩展门控** —— 即 `camera_rear` 矩阵的 SG8S 工厂内参 / 协议 / 模型类继承 R0.1 / R0.2(不重做 (a)/(b)/(c)),但 publisher schema validator 在 R0.12.1(d) closure 前仍拒绝 `sensor.channel = camera_rear` 的发布。R0.12.1(d) 因此具有"双产出"语义:同时 unblock SG3S 侧相机(配合 a/b/c)与 SG8S 后相机(单独靠 d)的 publishing | **新增 2026-05-15**(R0.12(b) ≠ catalog-only 触发)。Sub-items:**(a) SG3S ISP eWARP / in-flight dewarp 状态独立验证** —— SG3S ISP = ISX031 sensor-integrated,**不**用 GW5300,所以 R0.2(a) 的 raw_distorted vs isp_dewarped 验证流程对 SG3S 需独立重跑;输出 SG3S 专属 `runs/intrinsic/<sg3s_run_id>/isp_domain.txt`。 **(b) SG3S EEPROM factory intrinsic protocol 验证** —— SG8S `i2ctransfer w2@0x51` 不可假设搬用(PDF page 2 硬件配置表未列 EEPROM 地址);联系 `Sales@sensing-world.com` 取读协议,或 `i2ctransfer` bench dry-run 扫地址。 **(c) SG3S distortion model class 确认** —— 工厂 dump 拿到后核 OpenCV `CALIB_RATIONAL_MODEL`(12-param rational radtan)模型类是否覆盖;若不是(更多参数 / fisheye / EUCM / DS / vendor-custom),`calibration_scope.md` §二 §A `factory_intrinsic_archive` schema 必须加 `model_class` 字段,下游 consumers 必须按 `model_class` dispatch。 **(d) schema channel enum 扩展**(双产出:同时门控 SG8S `camera_rear` 与 SG3S `camera_left` / `camera_right` publishing)—— `calibration_scope.md` §二 `sensor.channel` 当前枚举 `{Cam-W, Cam-T}`,需扩展为 `{Cam-W, Cam-T, camera_rear, camera_left, camera_right}`;publisher(`workflow_v1.md` §12 Step 1)的 schema validator 跟随更新;CI smoke test 覆盖新枚举值。 **(e) 同步 sweep**:CLAUDE.md / `calibration_scope.md` §一 / `hardware_rig_state.md` / frame tree / `baseline_id` 表 / `docs/hardware/vehicle_mount.md`(若 R0.6(h) SN ↔ frame_id 映射出 SG3S 侧相机的 baseline 归属)按新拓扑回写。 **closure 规则**:(a)+(b)+(c)+(d)+(e) 全部完成 → R0.12.1 closure。**Gate 升级触发**:若 R0.6(e) 决定 `full_11_sensor_rig` 之前,R0.12.1 是 Watchlist(SG3S 不在标定 scope,不阻断 1a);若 R0.6(e) 选 `full_11_sensor_rig`,R0.12.1 自动升级到 Gate A,自该刻起 Gate A 变 6 项,SG3S 通道任何 1a/1b 任务必须 R0.12.1 closed 后才允许启动(其余通道按既有规则进行)。 |

**R0 closure judgement**:

- **Gate A 全部 closure**(R0.1, R0.2, R0.3, R0.6, R0.7,共 5 项)→ 允许 R1 启动 **1a** 任务实跑(矩阵可写到 `runs/<sub_problem>/<run_id>/` 但**未必能发布**)。Phase 2 进入仍要求 1a 完成。**R0.12 / R0.12.1 与 Gate A 的关系**:R0.12 已 closed(Watchlist)— 不计入 Gate A;R0.12.1 当前 = Watchlist(SG3S `camera_left`/`camera_right` 部署但未进标定 scope,因为 Phase 1a scope = SG8S 前对);若 R0.6(e) 选 `full_11_sensor_rig`(标定 scope 扩展含 SG3S 通道),R0.12.1 自动升级 Gate A,自该刻起 Gate A 变 6 项,SG3S 通道 1a/1b 任务必须 R0.12.1 closed 后才允许启动。**注意**:R0.12.1(d) channel enum 扩展同时门控 `camera_rear` (SG8S H120YA)与 SG3S 侧相机的 publishing —— 即便 `camera_rear` 是 SG8S 不需要 (a)(b)(c),它仍受 (d) 门控,直到 R0.12.1(d) closed 才能发布 `camera_rear` 矩阵。
- **Gate A' 全部 closure**(R0.4, R0.5,共 2 项)→ 允许 1b cross-cal 启动。**Gate A' 未 closure 不阻断 Phase 2 进入**,只让 1b 不能起步,系统留在 camera-only + LiDAR-only 模式。
- **Gate B 全部 closure**(R0.8, R0.9,共 2 项)→ 允许首个矩阵进 atomic publisher → traffic-light。
- **Gate C 全部 closure**(R0.10, R0.11,共 2 项)→ 允许首份 `docs/reports/phase_1.md` 走 coverage gate 提交。

部分 closure 允许 stage 推进(例如 Gate A done 而 Gate B 未 done → 跑标定、写工件、不发布;Gate A done 而 Gate A' 未 done → 跑 1a,1b 暂缓),但**不允许跨 Gate 借用**(例如 Gate A 未 closure 强行跑 1a 任务,即使是为了"先看看效果",必须列入 `bypass_log.csv`)。

R0 项编号(R0.1-R0.12, R0.12.1)与 gate 分类**正交**:gate 反映依赖关系,编号反映规划次序。重排顺序保持 R0.1-R0.7 = 物理硬件 / 工具链组(Gate A 或 A'),R0.8-R0.11 = plumbing 与 deliverable 组(Gate B 或 C),**R0.12 = Watchlist 已 closed**(物理硬件类但非阻断;2026-05-15 SG3S 登记追加并同日 closure),**R0.12.1 = Watchlist Gate-conditional**(2026-05-15 由 R0.12(b) ≠ catalog-only 衍生;Gate A iff R0.6(e)=`full_11_sensor_rig`)。子项 .1 编号约定:当某 R0.X 主项 closure 但 closure 过程产出新衍生阻断,新衍生项命名 R0.X.1 / R0.X.2 ... 以保留追溯链;新衍生项 Gate 独立判定,不继承 R0.X 的 Gate。

## §3 Phase 1a — REQUIRED(门禁 Phase 2)

### 1a.C 相机标定(门禁 Phase 2)

按 baseline 各跑一次(50mm + 250mm 各一套);两套结果独立。

#### 1a.C.intrinsic — Cam-W + Cam-T 内参

| 子任务 | 工具 | 产出 | 通过判据 |
|---|---|---|---|
| 1a.C.W1 — Cam-W 工厂内参读取 + archive | I2C `0x51` EEPROM read(详 calibration_scope.md §一)→ raw `.txt` 进 `calibrations/camera_intrinsic/` → `scripts/import_factory_intrinsic.py` 转 §二 §A schema | `runs/intrinsic/factory_intrinsics/<cam_w_serial>.yaml` | YAML 通过 §二 §A 必填字段(`artifact_kind`, `sensor{channel, serial, lens_variant}`, `intrinsic_source`, `factory_doc_ref`, `factory_rms_px`, `read_at`, `read_method`, `raw_dump_sha256`, `coefficients{FX,FY,CX,CY,K1..K6,P1,P2}`, `provenance`); raw `.txt` 的 SHA-256 logged 在 `raw_dump_sha256` 字段;factory RMS ≤ 0.5 px(本批 4 只均 ≤ 0.012 px,远低于阈值) |
| **1a.C.ISP0 — ISP 输出域分类**(blocks W2/W3/T2/T3 — 见本节总门禁) | 测试场拍含直线特征(墙角 / 标线 / 棋盘)YUV 帧,查角点弯曲与否 | `runs/intrinsic/<run_id>/isp_domain.txt` = `raw_distorted \| isp_dewarped` | 单选写入完成;每只相机一次;后续 published_matrix `provenance.isp_output_domain` 必填该值(详 calibration_scope.md §一 ISP eWARP) |
| 1a.C.W2 — Cam-W 工厂内参验证(H120 lens) | OpenCV ChArUco + fixed-intrinsic 重投影 @ 3840×2160 — **前置:1a.C.ISP0 完成,且 `isp_output_domain = raw_distorted`**;若 `isp_dewarped` → 走 R0.11 重新定义的 dewarped-domain 判据(blocks until R0.11 closure) | `runs/intrinsic/cam_w_<run_id>/residuals.json`(canonical schema [`workflow_v1.md`](workflow_v1.md) §7)+ published_matrix(含 `provenance.isp_output_domain`) | `normalized_px_residual.p95 < 0.5 px @ 3840×2160 native`;train/holdout split;holdout 值 ≤ 1.5× train;**仅日光 / 连续光源**(AR0820 无 LFM) |
| 1a.C.W3 — Cam-W 重标定 fallback | OpenCV `calibrateCamera` w/ `CALIB_RATIONAL_MODEL`(畸变模型已由 R0.1 锁定为 rational radtan,见 calibration_scope.md §一)— **前置:1a.C.ISP0 完成**(recalibration 也需要知道 YUV 像素域;raw_distorted 用现行流程;isp_dewarped 走 R0.11) | published_matrix `intrinsic_source=project_recal`(含 `provenance.isp_output_domain`) | 同 W2 + `recal_reason` 字段必填 |
| 1a.C.T1 — Cam-T 工厂内参读取 + archive | 同 W1(I2C `0x51` EEPROM + import script) | `runs/intrinsic/factory_intrinsics/<cam_t_serial>.yaml` | 同 W1 字段集 |
| 1a.C.T2 — Cam-T 工厂内参验证(H60 lens) | OpenCV ChArUco @ 3840×2160 高分辨率调参 — **前置:1a.C.ISP0 完成,语义同 W2** | 同 W2 | 同 W2(同 3840×2160 native);**仅日光 / 连续光源**(AR0820 无 LFM,与 Cam-W 同 sensor 同约束) |
| 1a.C.T3 — Cam-T 重标定 fallback | 同 W3,but H60 lens tuning — **前置:1a.C.ISP0 完成** | 同 W3 | 同 W3 |

**1a.C.intrinsic 门禁**:`1a.C.ISP0 AND (W2 OR W3) AND (T2 OR T3)` 通过 — ISP 域分类是绝对前置,无论走工厂验证(W2/T2)还是重标定(W3/T3)路径。

#### 1a.C.extrinsic — Cam-W ↔ Cam-T projection-only(per baseline)

| 子任务 | 工具 | 产出 | 通过判据 |
|---|---|---|---|
| 1a.C.X.50.1 — 50mm baseline Kalibr multi-cam 采集 | Kalibr multi-cam,共视 **AprilGrid**(Kalibr 原生靶标;**不是 ChArUco** —— Kalibr 不直接支持 ChArUco,ChArUco 仅用于 OpenCV intrinsic validation 1a.C.W2/T2)| `runs/cam_cam_projection_50mm/<run_id>/` | Capture diversity:Cam-T center cone 内 ≥10 共视靶位置 |
| 1a.C.X.50.2 — 50mm baseline extrinsic 估算 | Kalibr → wrapper `kalibr_to_matrix.py` strip stereo artifacts | `matrix_kind: cam_cam_projection_extrinsic` published | Projection residual P95 < 1px (median <0.5px) **inside Cam-T center cone**;边缘外推不计 |
| 1a.C.X.50.3 — Anti-stereo guard 验证 | `tests/test_anti_stereo_ast.py` + schema validator | CI green | `usage_contract: projection_only` present;无 stereo 字段;AST scanner 无 violation |
| 1a.C.X.250.{1,2,3} — 250mm baseline 同上 | 同上 | 独立 published matrix | 同上 |

**1a.C.extrinsic 门禁**:50mm 套 AND 250mm 套都通过(若车队只有单一基线,只要该套通过)。

#### 1a.C 总门禁

`1a.C.intrinsic` AND `1a.C.extrinsic` 全部通过 → 相机标定完成,该 baseline 的 cam-only 路径可部署。

### 1a.L LiDAR 标定(门禁 Phase 2)

LiDAR 厂家通常出厂校准 intrinsics(beam angle / timing / intensity);本项目做 **`main_lidar` 自检 + scope-dependent `sub_lidar_*` rig tree 注册**。

**Scope-dependent**(R0.6(e) 决定):
- `TL_subset`(R0.6(e) 决定前的缺省视图):rig 关键路径仅 1 颗 `main_lidar`(M1P);1a.L 只需 1a.L.0 自检即关闭。
- `full_11_sensor_rig`(R0.6(e) 决定纳入全 rig 后):1a.L.0 + 5 个 `main_lidar ↔ sub_lidar_*` 注册 + 闭环验证。

| 子任务 | 工具 | 产出 | 通过判据 |
|---|---|---|---|
| 1a.L.0 — `main_lidar` 自检 + 时序基线(永远必要) | `rslidar_sdk` raw frame 抽样 + 时间戳校核 | `runs/lidar_to_lidar/main_lidar_<run_id>/self_check.json` | M1P 持续 10 Hz;PTP 与 1a.T 一致;无 dropped scan |
| 1a.L.1 — `main_lidar ↔ sub_lidar_front_left_up` 注册(仅 `full_11_sensor_rig`) | `small_gicp` GICP/VGICP plane-rich 多车位;`sensor_family` 待 R0.7 确认 | `matrix_kind: lidar_to_lidar` published(`lidar_a.frame_id: main_lidar`, `lidar_b.frame_id: sub_lidar_front_left_up`) | ICP fitness > threshold(R0 实测定);round-trip 残差 P95 < 2 cm |
| 1a.L.2 — `main_lidar ↔ sub_lidar_front_right_up` 注册(仅 `full_11_sensor_rig`) | 同上 | 同上 | 同上 |
| 1a.L.3 — `main_lidar ↔ sub_lidar_front_left_down` 注册(仅 `full_11_sensor_rig`) | 同上 | 同上 | 同上 |
| 1a.L.4 — `main_lidar ↔ sub_lidar_front_right_down` 注册(仅 `full_11_sensor_rig`) | 同上 | 同上 | 同上 |
| 1a.L.5 — `main_lidar ↔ sub_lidar_rear` 注册(仅 `full_11_sensor_rig`) | 同上 | 同上 | 同上 |
| 1a.L.6 — Rig tree 闭环验证(仅 `full_11_sensor_rig`) | 自研 closure check | `runs/lidar_to_lidar/<run_id>/closure_report.md` | 已知 target 在 `main_lidar` + 任两 `sub_lidar` 同视下投影一致性 < threshold;`sub_lidar_X ↔ sub_lidar_Y` 仅由 main_lidar chain 派生,**禁止**直接 ICP 估算 |

**1a.L 总门禁**(scope-aware):
- `TL_subset`:1a.L.0 通过
- `full_11_sensor_rig`:1a.L.0 AND 1a.L.1 AND … AND 1a.L.6 通过

**注**:R0.7 confirm `sensor_family` 前(Hypothesis C 工作假设:2 Bpearl + 2 Helios32 + 1 Bpearl),工具与调参用 small_gicp 的 sensor-family-agnostic 默认;confirm 后按 family 复评(Bpearl 半球近场 vs Helios 32 32 线旋转,scan pattern 不同 → ICP 参数可能分别调)。

### 1a.T 时序对齐验证(门禁 Phase 2)

| 子任务 | 工具 | 产出 | 通过判据 |
|---|---|---|---|
| 1a.T.1 — PTP 基线静态 5 分钟 | sync_log.csv analyzer | `runs/time_alignment/<run_id>/ptp_baseline.json` | P99 < 1ms;max < 5ms;max consecutive streak < 3 frames |
| 1a.T.2 — 跑动 target 互相关 | OpenCV feature track cross-correlation on 5-min moving segment | `runs/time_alignment/<run_id>/xcorr_report.json` | 时延 < 30ms;通过 §7 残差 schema |
| 1a.T.3 — 时序对齐 published matrix | 自研 wrapper | `matrix_kind: time_offset` published | Schema valid;sensor_id list present |

**1a.T 总门禁**:1a.T.1 AND 1a.T.2 AND 1a.T.3 通过。

### Phase 1a 总门禁(Phase 2 进入条件)

```
Phase 1a complete = 1a.C complete AND 1a.L complete AND 1a.T complete
                  AND all matrices through atomic publisher (workflow_v1.md §12)
                  AND audit logs (publish_log.csv, ledger.json) up to date
                  AND R0 Gate B closure (R0.8 publisher/resolver/schema-validator MVP)
                  AND R0 Gate B closure (R0.9 integration v0_protocol.md signed off)
```

R0.8 是把 "atomic publisher(§12)" 从一句口号变成可执行 fail-closed 代码路径的那一项;没有 R0.8,门禁条件 "all matrices through atomic publisher" 就**不可判定**,Phase 1a 即使 1a.C/1a.L/1a.T 全跑完,也会卡在发布这一步无法通过门禁。

## §4 Phase 1b — BEST PRACTICE(parallel,**不**门禁 Phase 2)

Cross-calibration 提供 fusion / LiDAR-aided 距离 GT / OCaMo 漂移监控等能力。Phase 1a 完成后可立即推进 Phase 2(无 cross-cal 时进入 degraded mode);1b 子任务**逐项**完成即逐项启用对应能力。

### 1b.X.M1P — Cam ↔ M1P extrinsic(per baseline)

**全节方向约定**:所有 `cam_to_lidar` 矩阵存 `T_cam←lidar`(matrix key 固定为 `T_cam_from_lidar`,`transform_direction` 字段必填,详 [`calibration_scope.md`](calibration_scope.md) §二 设备 ID 表 `cam_to_lidar` 行);**残差度量在图像 px 域**(`normalized_px_residual`,canonical schema 详 [`workflow_v1.md`](workflow_v1.md) §7);**优化方向 = LiDAR → Camera**(详 [`workflow_v1.md`](workflow_v1.md) §1 †)。

| 子任务 | 工具 | 产出 | 通过判据 | 启用能力 |
|---|---|---|---|---|
| 1b.X.M1P.50.W — 50mm Cam-W ↔ M1P | Target-based OpenCV + retro AprilTag(§10 pilot gate 必须先通过);优化 `T_cam←lidar` | `matrix_kind: cam_to_lidar` published(含 `transform_direction: T_cam_from_lidar`) | `normalized_px_residual.p50 < 2 px` @ 5-30m;LiDAR 靶点投影到 Cam-W 图像域 | 50mm 车型 Cam-W ↔ M1P fusion |
| 1b.X.M1P.50.T — 50mm Cam-T ↔ M1P | 同上,large/far tag per §10 spec | 同上 | 同上 + 必填 DVLC target-less held-out cross-check | 50mm 车型 Cam-T ↔ M1P fusion(远距 TL 距离 GT) |
| 1b.X.M1P.250.{W,T} — 250mm 同上 | 同上 | 同上 | 同上 | 250mm 车型对应 fusion |

### 1b.X.SubLidar — Cam ↔ `sub_lidar_*` 链式闭环验证(仅 `full_11_sensor_rig`)

**禁止直接标定** Cam ↔ `sub_lidar_*`(under-mirror / blind-spot / rear mount,无前向 cam 重叠)。同样**不发布独立 published_matrix**:`T_cam ← sub_lidar_X` 在运行时由 TF tree 组合两条已发布矩阵得到 ——

```
T_cam ← sub_lidar_X = T_cam ← main_lidar @ T_main_lidar ← sub_lidar_X
                       \____________/    \________________________/
                        cam_to_lidar      lidar_to_lidar
                        (1b.X.M1P 已发布)  (1a.L.1 .. 1a.L.5 已发布)
```

本节只做**闭环验证**(确保链式组合在 held-out 场景上不超 threshold),只产 closure_report,**不**进 publisher、**不**新增 matrix_kind(详 [`calibration_scope.md`](calibration_scope.md) §二 `cam_to_lidar` 行末段)。

| 子任务 | 产出 | 通过判据 | 启用能力 |
|---|---|---|---|
| 1b.X.SubLidar.closure | `runs/cam_to_lidar/<run_id>/sub_lidar_closure_<X>.md`(closure report;表头 `consumes: [<cam_to_lidar.matrix_id (cam, main_lidar)>, <lidar_to_lidar.matrix_id (main_lidar, sub_lidar_X)>]`;**不**进 publisher;`lidar.sensor_family` 来自 1a.L.X published_matrix,本节不复定义) | held-out 场景已知 target 同时被 cam + `sub_lidar_X` 见到 → 链式投影误差 ≤ threshold;`Cam-W → main_lidar → sub_lidar_X` round-trip projection residual 在 fusion ROI 内 < 5 px | 横向 / barrier fusion(R3 候选) |

### 1b 完成度逐级解锁

| 完成 1b 子集 | 解锁能力 |
|---|---|
| 1b.X.M1P.50.W | 50mm 车型 Cam-W ↔ M1P 深度融合;LiDAR-aided 距离 GT(R2 dataset enhancement) |
| 1b.X.M1P.50.T | 50mm 车型 远距 TL 距离 GT |
| 1b.X.M1P.50.{W,T} 都完成 | 50mm 车型 完整 fusion;OCaMo 50mm 部署可启用 |
| 全部 1b 完成 | 完整 cross-calibration;Phase 2 fusion-aware monitoring;R3 横向 fusion 可启动 |

**没有任何 1b 完成时**:Phase 2 可进入,但 OCaMo 不可部署(无 baseline);系统运行在 camera-only + LiDAR-only 模式,fusion 关闭。

### Phase 3 reduced capability without 1b

`ocamo_drift_consecutive` 触发器 inert(标 `not_applicable` in `trigger_audit.csv`)。Tier 1-2 (OCaMo-driven monitor + DVLC target-less recheck) **不可用**;Tier 2 abbreviated recheck 路径需要 cam-LiDAR baseline,无 baseline 时 demotes 到直接 Tier 3 (full recalibration)。剩余活跃触发器:`pre_drive_rms` / `ptp_persistent` / `mechanical_intervention` / `scheduled_monthly`。每完成一组 1b.X.M1P 即逐项恢复相应 Tier 1-2 能力。

### Traffic-light 下游 degraded consumer contract

无 cam-LiDAR cross-calibration 时,traffic-light `inference/` 的 LiDAR-aided 距离 GT 路径**不可用**。Degraded contract 由 R0 deliverable `docs/integration/extrinsic_change_protocol.md` 定义(待写);要点占位:

- traffic-light session 启动时检测 cross-cal 矩阵存在;不存在 → `distance_gt_mode = camera_only`(仅相机几何先验,无 LiDAR fusion)
- traffic-light R2 dataset 在 1b 完成前不能生成 LiDAR-aided 距离 GT 标签;手工 / 几何先验距离 GT 作 fallback
- 1b 完成后通过 extrinsic_change_protocol 触发 R2 dataset GT 重算(R3 候选)

## §5 Phase 2 — Online(degraded-mode entry 允许)

| 子任务 | 前置条件 | 工具 | 产出 |
|---|---|---|---|
| 2.1 Basis driving segment 冻结 | 1a 完成 | 标准行驶段录制(10-20 min,urban gantries,变速 + 转弯) | `runs/_basis_segment/<id>/` |
| 2.2 OCaMo + LTO 部署 | **1b.X.M1P 至少一组完成**(无 cross-cal baseline 则 OCaMo 不部署) | OCaMo runtime monitor | `runs/_review/ocamo_log.csv` |
| 2.3 Drift threshold 校准 | 2.2 | 跑 N 个 basis 段,统计 nominal drift signal 分布 → 设 `drift_soft_threshold` / `drift_hard_threshold` | 写入 `configs/ocamo_thresholds.yaml` |
| 2.4 Severity tier dry run | 2.3 | 注入合成 drift 验证 Tier 1/2 routing | `runs/_review/tier_routing_test.json` |

**Phase 2 degraded entry rule**: 1a 完成即可进入 2.1;2.2-2.4 待 1b.X.M1P 至少一组完成后启用。

## §6 Phase 3 — Maintenance(after 1a + Phase 2 baseline)

| 子任务 | 前置条件 | 工具 | 产出 |
|---|---|---|---|
| 3.1 Trigger coverage audit cron | 1a + 2.1 | `scripts/audit_trigger_coverage.py` daily | `runs/_review/trigger_audit.csv` + `cron_heartbeat.csv` |
| 3.2 Recalibration runbook | 1a 全套通过一遍 | 文档化 abbreviated capture protocol(§6 of workflow_v1.md) | `docs/ops/recalibration_runbook.md` |
| 3.3 Extrinsic change protocol | 1a + 任何 1b 完成 | 与 traffic-light maintainer(本人)对齐 | `docs/integration/extrinsic_change_protocol.md` |
| 3.4 Maintenance schedule(cron) | 3.1 + 3.2 | scheduled_monthly cron deployment | per-baseline cron 配置 |

## §7 生产加固(并行,持续推进,任何阶段都可同步进行)

| 子任务 | 前置条件 | 产出 |
|---|---|---|
| PH.1 Atomic publisher(HMAC-SHA256) | R0.3 决定 secret store | `scripts/publish_matrix.py` + key custody runbook |
| PH.2 Anti-stereo AST scanner | 1a.C.extrinsic 任一 run published | `tests/test_anti_stereo_ast.py` + lint variant |
| PH.3 Manifest resolver | 1a 任一 matrix published | `scripts/manifest_resolver.py` + override schema enforcement |
| PH.4 Cross-repo contract tests | PH.1 + PH.3 deployed | `.github/workflows/cross_repo_smoke.yml` in both repos |
| PH.5 Schema versioning + migration ceremony | R0 后任何 schema 改动 | `docs/integration/schema_versioning.md` + `scripts/migrate_schema.py` |
| PH.6 Override review checklist | PH.3 | `docs/ops/override_review_checklist.md` |
| PH.7 Publication key runbook | PH.1 | `docs/ops/publication_key_runbook.md` + `docs/ops/key_rotation_history.md` |

PH 任务对 stage 推进**不门禁**,但每次 published_matrix 流转必须经过 PH.1 / PH.3。早期 R0/R1 可允许 PH.1 + PH.3 以最小可行版本运行(skeleton publisher + skeleton resolver),之后逐步加固。

## §8 R0/R1 推进建议节奏

R0(closure-only):

```
Day 0-3   : R0.1 镜头变体确认 + R0.2 vendor read method 对齐  (PARALLEL)
Day 3-7   : R0.3 ROS distro + R0.4 GPL legal stance        (PARALLEL)
Day 7-10  : R0.5 retroreflective target 采购 + R0.6 CAD survey  (PARALLEL)
Day 10    : R0 closure review + Phase 1 启动判定
```

R1(Phase 1a 主路径):

```
Week 1    : 1a.C.intrinsic(4 个 factory read + validate;并行 Cam-W / Cam-T)
Week 2    : 1a.C.extrinsic(50mm + 250mm Kalibr 各一轮)+ PH.1/PH.3 skeleton
Week 3    : 1a.L `main_lidar` 自检 + scope-dependent `sub_lidar_*` 注册(small_gicp)
Week 4    : 1a.T 时序对齐 + Phase 1a closure review
```

R1 末 → Phase 2 启动准备(2.1 basis segment 录制);1b 并行启动(无 baseline 阻断)。

R2+(per round 节奏对齐 traffic-light R2 SOP):

```
R2.1      : 1b.X.M1P.50.W(50mm 车型 Cam-W ↔ M1P 首发)→ OCaMo 50mm 启用
R2.2      : 1b.X.M1P.50.T  → 50mm 完整 cross-cal
R2.3      : 1b.X.M1P.250.{W,T} → 250mm 完整 cross-cal
R3+       : 1b.X.SubLidar closure 验证 + 横向 fusion
```

## §9 任务追踪建议

每个原子任务一个 ledger entry(`runs/_review/task_ledger.csv`,tracked):

```csv
task_id,owner,started_at,completed_at,status,run_id,verdict,notes
1a.C.W2,<email>,2026-06-01,2026-06-03,completed,intrinsic/cam_w_20260601-001,pass,
1a.C.X.50.1,<email>,2026-06-03,,in_progress,cam_cam_projection_50mm/20260603-001,,kalibr capture round 1
```

Phase 1a closure 检查脚本:`scripts/check_phase_1a_closure.py` — 扫描 ledger,确认所有 REQUIRED 任务 `verdict=pass`,所有 published_matrix 通过 atomic publisher。

## 附录 — 与 workflow_v1.md 的差异

本文档新增的 **gating refinement**(用户 2026-05-13 决定):

| workflow_v1.md 原状 | 本文档 refinement |
|---|---|
| §3 Phase 1 step 4-8(cam ↔ M1P, cam ↔ Helios)是 sequential pipeline | 拆为 1a(required:intrinsic + cam-cam + LiDAR-LiDAR + time)+ 1b(best-practice:cam-LiDAR) |
| §3 Phase 2 preconditions:"Phase 1 baselines 已发布"(implicit ALL) | Phase 2 进入只需 1a 完成;OCaMo 启用需 1b.X.M1P 至少一组 |
| §5 OCaMo monitor 假设 cam-LiDAR 已发布 | 显式 fallback:无 cross-cal 时 OCaMo 不部署;degraded mode |
| §6 abbreviated capture 默认包含全 1a+1b 子集 | abbreviated 区分:1a tier 3 recheck vs 1b tier 3 recheck;1b 失败不门禁 1a session 发布 |

workflow_v1.md §3 与 §5 已同步更新以反映 1a/1b gating split(Phase 1 拆分 + degraded-mode predicates);本文档与之互补,作为执行层任务分解。两文档交叉引用一致。
