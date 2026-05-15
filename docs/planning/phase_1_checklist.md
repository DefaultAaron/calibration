# Phase 1 执行 Checklist (phase_1_checklist.md)

按依赖顺序逐项 check off。门禁 = 同 stage 内全部勾选 + closure 行勾选。详细规格见 [`task_breakdown.md`](task_breakdown.md);本表只列**做什么** + **通过判据**。

```
§A 准备工作  →  §0 R0 closure  →  Stage 1 M1P 自检
                                        │
                          ┌─────────────┼─────────────┐
                          ▼             ▼             ▼
                    Stage 2          Stage 3       Stage 4
                    其他 LiDAR        相机         时序对齐    (三路并行)
                          └─────────────┼─────────────┘
                                        ▼
                              Phase 1a 总门禁  →  Phase 2

  Phase 1b(并行分支,不门禁 Phase 2;条件见 §2):
        Stage 3c closure + Stage 1 closure + R0 Gate A' closure
                                ▼
                       Stage 5  Cam ↔ M1P
                                ▼
                       Stage 6  Cam ↔ sub_lidar 链式闭环
```

---

## §A 准备工作(prep — 全部 Stage 启动前)

> 涵盖工具、env、脚本、Orin 部署、物理资产。每项 closure 即 unblock 对应 stage 的"准备就绪"前提;实跑仍受 §0 R0 gate 约束。详 [`docs/ops/dependencies.md`](../ops/dependencies.md)。

### A.1 全局环境(共用)

- [ ] A.1.1 Python ≥ 3.11 + `uv`(`uv sync` 通过)
- [ ] A.1.2 Git + LFS(若任何 capture 走 LFS)
- [ ] A.1.3 OpenCV w/ contrib(`opencv-contrib-python` ≥ 4.10;ChArUco / AprilTag detectors)
- [x] A.1.4 ROS 发行版 = **ROS 2 Humble(Ubuntu 22.04)** —— **R0.3 closed(2026-05-15,用户锁定 distro)**。项目全局 distro:bench DVLC 容器 = Humble(`koide3/gtsam_docker:humble`,`linux/amd64` 仿真,详 `docs/ops/docker_setup.md` §0);bench Kalibr 容器 = ROS 1 Noetic(Kalibr 未迁 ROS 2,与本决策解耦;Kalibr base 亦仅 `linux/amd64`,Apple Silicon 走 amd64 仿真,详 `docs/ops/docker_setup.md` §0);Orin 车端 native = Humble(需 JetPack 6 / L4T r36;见 §A.5 A.5.1)。容器运行时 = OrbStack。**非 R0.3 的后续工作**(不阻断 R0.3 closure):Orin Phase 2/3 部署矩阵 detail = Phase 1 closure 后随 Phase 2 规划写 `docs/ops/orin_deployment.md`;DVLC bench Docker OrbStack 仿真首次实测 perf = Gate A'(`dependencies.md` §7 "DVLC bench 构建通过" 项),不阻断 Phase 1a。
- [ ] A.1.5 `linuxptp`(`ptp4l` + `phc2sys`)on bench + Orin;PTP master 源(GPS 模块 / bench switch)
- [ ] A.1.6 I2C tools(`i2c-tools` 含 `i2ctransfer`)on bench host + Orin;`/dev/i2c-N` udev 规则
- [ ] A.1.7 NumPy / SciPy / Pandas(残差统计 + 互相关)
- [ ] A.1.8 `HMAC` secret(`CALIB_PUBLISH_SECRET`)≥ 32 字节安置在 bench secret store(详 PH.7 runbook;**fail-closed**)— **仅在首次 publisher 调用前需要**(Gate B,不阻断 Stage 1/2/3 capture / self-check)

### A.2 Vendored OSS 工具(top-level dirs,gitignored)

- [x] A.2.1 `rslidar_sdk/`(已下载;Stage 1 + Stage 2)
- [ ] A.2.2 `kalibr/`(Stage 3c multi-cam;ROS 2 兼容分支或 docker)
- [ ] A.2.3 `direct_visual_lidar_calibration/`(DVLC;Stage 5 held-out cross-check;**不**走 SuperGlue init)
- [ ] A.2.4 `small_gicp/`(Stage 2 GICP/VGICP)
- [ ] A.2.5 `apriltag_ros/`(Stage 5 retro tag 检测;或 `pupil-apriltags` Python 替代)
- [ ] A.2.6 Open3D(pip,Stage 2 + Stage 6 几何工具)

每加入一个新仓 → 同步更新 `.gitignore` + `.graphifyignore` + `THIRD_PARTY_LICENSES.md`(上游 commit + 本地 patches 记录)。

### A.3 自有脚本盘点(本仓 `scripts/` + `tests/`)

| 脚本 | 用途 | 阻断 stage | 状态 |
|---|---|---|---|
| `scripts/import_factory_intrinsic.py` | raw I2C `.txt` → §二 §A YAML | Stage 3b | R0.2(b) 待写 |
| `scripts/publish_matrix.py` | atomic publisher + HMAC-SHA256 | 所有 published_matrix | R0.8 / PH.1 待写 |
| `scripts/manifest_resolver.py` | 跨仓 matrix 路径解析 + override 校验 | 所有 publish + Stage 6 chain | R0.8 / PH.3 待写 |
| `scripts/validate_matrix_schema.py` | §二 schema fail-closed 校验 | 所有 published_matrix | R0.8 待写 |
| `scripts/lidar_self_check.py` | M1P raw frame 10 Hz / PTP / drop 统计 | Stage 1 | 待写 |
| `scripts/lidar_to_lidar_register.py` | small_gicp 包装 + closure 检查 | Stage 2 | 待写 |
| `scripts/isp_domain_classify.py` | YUV 直线特征 → `isp_domain.txt` | Stage 3a | 待写 |
| `scripts/cam_intrinsic_validate.py` | ChArUco fixed-intrinsic 重投影 + residual | Stage 3b W2/T2 | 待写 |
| `scripts/cam_intrinsic_recal.py` | OpenCV `CALIB_RATIONAL_MODEL` fallback | Stage 3b W3/T3 | 待写 |
| `scripts/kalibr_to_matrix.py` | Kalibr 输出 → `cam_cam_projection_extrinsic`(strip stereo) | Stage 3c | 待写 |
| `scripts/ptp_baseline_analyzer.py` | PTP 5-min 静态统计 + P99 | Stage 4.1 | 待写 |
| `scripts/sync_xcorr.py` | 跑动 target 互相关时延估计 | Stage 4.2 | 待写 |
| `scripts/time_offset_to_matrix.py` | PTP + xcorr 报告 → schema-valid `time_offset` YAML | Stage 4.3 | 待写 |
| `scripts/cam_to_lidar_optimize.py` | LiDAR → Camera 方向 + retro AprilTag + DVLC held-out | Stage 5 | 待写 |
| `scripts/dvlc_residual_extract.py` | DVLC `calib.json` → NID 残差 + ΔT (vs target-based published) → closure_report evidence(**非** publisher 路径) | Stage 5 cross-check + Phase 3 maintenance recheck | 待写 |
| `scripts/sub_lidar_closure_check.py` | chain 投影 round-trip 残差 | Stage 6 | 待写 |
| `scripts/check_phase_1a_closure.py` | ledger 扫描 + 总门禁判定 | Phase 1a 收尾 | 待写 |
| `scripts/check_calibration_coverage.py` | PreToolUse hook;evidence ledger 覆盖率 | Phase report 提交 | 待写(见 CLAUDE.md 覆盖闸) |
| `tests/test_anti_stereo_ast.py` | AST scanner 禁 stereo 字段 | Stage 3c.3 | PH.2 待写 |
| `scripts/migrate_schema.py` | schema 版本迁移仪式 | 任何 schema 改动 | PH.5 待写 |

### A.4 物理资产 / 场地

- [ ] A.4.1 **ChArUco 板**(打印件即可,A2 或更大;**Stage 3a + 3b OpenCV intrinsic validation 用**)— 平整背板 + 已知边长
- [ ] A.4.1b **AprilGrid 板**(Kalibr 原生 6×6 标准 board,A0/A1;**Stage 3c Kalibr multi-cam extrinsic 用** —— Kalibr 不直接支持 ChArUco,所以 1a.C.X 必须用 AprilGrid)— 平整背板 + 已知 tag 边长 + 已知 spacing-to-tag-size 比;`configs/targets/aprilgrid_a0.yaml` 同步落 spec
- [ ] A.4.2 测试场直线特征源(墙角 / 地面标线 / 已知棋盘;Stage 3a ISP 分类用)
- [ ] A.4.3 普通 AprilTag(打印件,Stage 4.2 跑动 target 可复用)
- [ ] A.4.4 **R0.5 0.5m × 0.5m 3M DG3 retroreflective AprilTag**(Stage 5,**Gate A'**)
- [ ] A.4.5 标定场地:平坦地面、足够多车位(plane-rich,Stage 2 注册用);Cam-T center cone 内 ≥ 10 共视位点(Stage 3c)
- [ ] A.4.6 PTP grandmaster 源:车上 GPS / GMSL deserializer board PTP 输出 / bench switch
- [ ] A.4.7 日光或连续光源(AR0820 无 LFM;**禁用 PWM LED**;Stage 3 全部 + Stage 5)
- [ ] A.4.8 远距标定段(Cam-T 5-30 m;Stage 5.T 起步,Stage 3c 远点位补充)
- [ ] A.4.9 车型 × 2 baseline:50mm(license plate)+ 250mm(**stale 2026-05-15: CAD 实测 cab front-low,z ≈ 1173 mm,**不是** roof**;详 `docs/hardware/vehicle_mount.md` 与 hardware_rig_state.md;R0.6/R0.7 sweep 后批量更正);**每 baseline 一套 2 相机(1 Cam-W + 1 Cam-T)**;两 baseline 合计 4 只生产相机 + 对应 LiDAR rig

### A.5 Orin on-vehicle 部署矩阵(R0.3(b):Phase 1 边界已 closed;Phase 2/3 detail deferred)

**R0.3(b) closure 状态(2026-05-15)**:本节表是 Orin 部署矩阵的 **Phase 1 边界权威**。**Phase 1(1a + 1b)标定计算全部在 bench,无任何 Phase 1 步骤的 critical path 经过 Orin**。工厂内参 I2C/EEPROM 读取由 **R0.2**(独立 R0 项,已 demonstrate)覆盖,跑在"接了相机 GMSL 链路的主机"上 —— 下表把该读取的**主路径定为 bench**(配 GMSL 采集卡 / USB converter;Sensing CCG3-4H/8H 采集卡或 SG8-U30-GMSL2 USB converter),Orin 侧为可选(热复测);究竟用 bench 还是 Orin 读是采集 rig 拓扑细节,不改变 "Phase 1 计算在 bench" 的结论。Phase 2/3 完整组件 placement(在线优化 / OCaMo / drift 监控)+ 详细 `docs/ops/orin_deployment.md` **deferred 到 Phase 1 closure 后**,非 Gate A / 非 Gate A'。

约定:**标定计算 = bench 上**;**Orin = 矩阵 consumer + 时序保持 + 可选热复测**。工厂内参 I2C 读取主路径在 bench(配 GMSL 采集硬件),见下表 `i2c-tools` 行。任何 published_matrix 写入由 bench 经 `publish_matrix.py` 流转到 traffic-light;Orin 不直接写矩阵。

容器运行时:**bench = OrbStack**(详 `docs/ops/docker_setup.md` §0);**Orin = aarch64 Linux native + Docker(若需)** —— Orin 上 ROS 2 Humble 为 native 安装(非 macOS 那种容器隔离),bench 与 Orin 是不同 host 形态但共用 Humble distro。

| 工具 / artifact | Bench (host) | Orin (on-vehicle) | 备注 |
|---|---|---|---|
| Python + uv | ✓ | ✓ | aarch64 wheel 验证:opencv-contrib / numpy / scipy / pandas |
| ROS 2 Humble | ✓(容器内) | ✓(native) | 全局 distro = Humble(R0.3 closed);bench 在 Docker 容器内,Orin native 安装 |
| `linuxptp`(`ptp4l` + `phc2sys`) | ✓(可作 master) | ✓(slave;Orin 时钟同步关键) | Orin 必须 PTP 同步,否则 1a.T fail |
| `rslidar_sdk` | ✓ | ✓ | aarch64 build path;运行时点云入口 |
| `i2c-tools` / `i2ctransfer` | ✓(主路径:EEPROM 读) | (✓ 可选,热复测) | bench 是工厂内参读取的主路径 |
| `kalibr` | ✓(docker 或 native) | — | bench-only(标定时使用,部署不需要) |
| `small_gicp` + Open3D | ✓ | — | bench-only(标定时使用) |
| `direct_visual_lidar_calibration` | ✓ | — | bench-only |
| `apriltag_ros` / `pupil-apriltags` | ✓ | ✓(若 Phase 3 hot recheck / abbreviated recheck 在 Orin 侧运行) | Phase 3 复测可能需要;OCaMo 本身只读 frozen 矩阵 + 监控漂移,不需 AprilTag |
| `manifest_resolver.py` | ✓ | ✓ | 两端都读 frozen 矩阵 |
| `publish_matrix.py` | ✓ | — | **只 bench 发布**;HMAC secret 在 bench secret store |
| `validate_matrix_schema.py` | ✓ | ✓ | Orin 启动时校验 incoming session matrices |
| HMAC secret(`CALIB_PUBLISH_SECRET`) | ✓(secret store) | — | Orin 不持有发布密钥 |
| Anti-stereo AST scanner | ✓(CI) | — | bench / CI only |

Orin 部署清单(Phase 2/3 detail 写入 `docs/ops/orin_deployment.md`,Phase 1 closure 后落地;本节即骨架):

- [ ] A.5.1 JetPack / L4T 版本锁定 —— **目标:JetPack 6(L4T r36)提供 Ubuntu 22.04 native,匹配 ROS 2 Humble**(R0.3 锁定 distro)。若车端实际为 JetPack 5(Ubuntu 20.04),Humble 须经容器或换 distro —— 该冲突在 A.5.1 closure 时确认 Orin 实际 JetPack 版本后解决(属 Phase 2/3 部署工作,不阻断 Phase 1)
- [ ] A.5.2 aarch64 wheel 验证:`opencv-contrib-python`, `numpy`, `scipy`, `open3d`(如需)
- [ ] A.5.3 `linuxptp` 启动单元 + Orin 时钟同步配置(`phc2sys -a -rr`)
- [ ] A.5.4 GMSL deserializer + I2C bus udev 规则(若 Orin 接相机直连)
- [ ] A.5.5 `manifest_resolver` 路径配置:Orin 上 frozen matrix 落点(traffic-light session dir 镜像)
- [ ] A.5.6 启动 health check:PTP sync + LiDAR 10 Hz + 相机 frame rate + manifest schema valid

### A.6 Per-stage 准备就绪 checklist

> 各 stage 启动前逐项过完;A.1-A.5 通用项不再重复列出。

#### Stage 1 准备(M1P 自检)

- [ ] S1.P1 M1P 上电 + 加入车载网络;`ping`/`rslidar_sdk` 可见
- [ ] S1.P2 PTP 域已就绪;M1P 时间戳与 bench 同步
- [ ] S1.P3 `scripts/lidar_self_check.py` 可跑(单点 capture + 帧统计)
- [ ] S1.P4 `runs/lidar_to_lidar/` 目录可写;`SEED.txt` 写入习惯(若有随机性)

#### Stage 2 准备(sub_lidar_* 注册)

- [ ] S2.P1 5 颗 `sub_lidar_*` 全部上电 + 加入网络;rslidar_sdk 全可见
- [ ] S2.P2 R0.7 `sensor_family` 工作假设(Hypothesis C)固化于 capture 配置;PDF + 拍照对照已存档
- [ ] S2.P3 `small_gicp` aarch64 / x86_64 build OK;Python binding import 通过
- [ ] S2.P4 `scripts/lidar_to_lidar_register.py` 可跑(对 main_lidar + 1 个 sub-lidar 走通最小流程)
- [ ] S2.P5 plane-rich 多车位 capture 计划(车位坐标 + LiDAR 共视覆盖)
- [ ] S2.P6 闭环验证脚本 `sub_lidar_closure_check.py`(预 Stage 6;Stage 2 完成可先空跑)

#### Stage 3 准备(相机)

**Stage 3a (ISP0)**:

- [ ] S3a.P1 4 只相机 GMSL2 链路 + deserializer board 已就位;`v4l2-ctl --list-devices` 全可见
- [ ] S3a.P2 测试场直线特征源就位;日光 / 连续光
- [ ] S3a.P3 `scripts/isp_domain_classify.py` 可跑;输出 `isp_domain.txt`
- [ ] S3a.P4 vendor 文档对 ISP eWARP 默认状态的声明已记录(R0.2(a))

**Stage 3b (内参)**:

- [ ] S3b.P1 I2C `0x51` EEPROM 读取已 demonstrate(`i2ctransfer -y -f <bus> w2@0x51 <hi> <lo> r<n>`)
- [ ] S3b.P2 `scripts/import_factory_intrinsic.py` 可跑(raw `.txt` → §二 §A YAML);schema validator pass
- [ ] S3b.P3 4 只相机工厂 intrinsic 已下载到 `calibrations/camera_intrinsic/<sn>.txt`
- [ ] S3b.P4 ChArUco 板已校准(已知边长 + 平整度 ≤ 0.5 mm)
- [ ] S3b.P5 `scripts/cam_intrinsic_validate.py` 可跑 @ 3840×2160 native
- [ ] S3b.P6 `scripts/cam_intrinsic_recal.py`(fallback)可跑;`CALIB_RATIONAL_MODEL` 默认配置已固化
- [ ] S3b.P7 train / holdout 分割策略已写入 capture 协议
- [ ] S3b.P8 Cam-T capture 计划保证标定靶覆盖到达视场边缘 ≥ 80%(scope §三 H60 lens)

**Stage 3c (cam-cam projection)**:

- [ ] S3c.P1 Kalibr docker / native 装好;multi-cam workflow 走通
- [ ] S3c.P2 `scripts/kalibr_to_matrix.py` 可跑;输出 `cam_cam_projection_extrinsic`(strip stereo fields)
- [ ] S3c.P3 `tests/test_anti_stereo_ast.py`(AST scanner)green in CI
- [ ] S3c.P4 `validate_matrix_schema.py` 强制 `usage_contract: projection_only` + 拒绝 stereo 字段
- [ ] S3c.P5 共视采集计划:Cam-T center cone 内 ≥ 10 靶位置(列表)+ 远点位补充

#### Stage 4 准备(时序对齐)

- [ ] S4.P1 PTP master 源稳定 5 分钟以上(grandmaster 时钟未跳变)
- [ ] S4.P2 所有 sensor PTP slave 在 sync state(`pmc -u -b 0 'GET CURRENT_DATA_SET'`)
- [ ] S4.P3 `scripts/ptp_baseline_analyzer.py` 可跑
- [ ] S4.P4 跑动 target capture rig 就绪(行人 / 手持靶 / 慢速车);capture sync 多通道
- [ ] S4.P5 `scripts/sync_xcorr.py` 可跑;OpenCV 特征跟踪 baseline OK
- [ ] S4.P6 `sync_log_summary.csv` 落点 + carve-out 已开

#### Stage 5 准备(Cam ↔ M1P)— Phase 1b

- [ ] S5.P1 **R0.5 retroreflective tag 已采购、贴好、平整度验过**(Gate A')
- [ ] S5.P2 `apriltag_ros` / `pupil-apriltags` 安装 + 跑通 detector
- [ ] S5.P3 DVLC 安装(non-SuperGlue path 配置确认);bench host CUDA 可选
- [ ] S5.P4 `scripts/cam_to_lidar_optimize.py` 可跑;**方向锁定 LiDAR → Camera**(`T_cam_from_lidar`);残差在 px 域
- [ ] S5.P5 远距捕获场段(5-30 m for Cam-W;Cam-T 远点位 per §10 spec)
- [ ] S5.P6 1a.C.intrinsic published_matrix 已在 manifest 且 `manifest_resolver` 可解析;1a.L.0 self_check 证据已落 `runs/_review/task_ledger.csv`(M1P 健康 + PTP 同步基线,**非** published_matrix)

#### Stage 6 准备(Cam ↔ sub_lidar 链式闭环)— Phase 1b

- [ ] S6.P1 Stage 2 全套 published(`lidar_to_lidar`)+ Stage 5 至少一组 published(`cam_to_lidar`)
- [ ] S6.P2 `scripts/sub_lidar_closure_check.py` 可跑(chain compose + held-out 投影)
- [ ] S6.P3 held-out capture:同一 target 同时被 Cam + sub_lidar_X 看到(每 sub-lidar 至少 1 段)
- [ ] S6.P4 closure report 模板(`runs/cam_to_lidar/<run_id>/sub_lidar_closure_<X>.md` 表头:`consumes: [...]`)

---

## §0 R0 前置 closure(详 task_breakdown §2)

### Gate A — 阻断 1a 执行

- [ ] R0.1 镜头变体 / FOV 实物确认(SOP §2.1 修订 + 4 只相机 SN ↔ baseline ↔ vehicle 映射)
- [ ] R0.2(a) ISP eWARP-in-flight apply 状态测试(直线特征拍摄)
- [ ] R0.2(b) `scripts/import_factory_intrinsic.py`(raw `.txt` → §二 §A YAML schema)
- [x] R0.3 ROS 发行版 + bench vs on-vehicle 部署拆分 —— **closed 2026-05-15**:distro = ROS 2 Humble + Ubuntu 22.04(用户锁定);Phase 1 标定计算全在 bench,Orin 不在 Phase 1 critical path(§A.5)。非 R0.3 的后续工作(不阻断 R0.3 / Phase 1a):Orin Phase 2/3 部署矩阵 detail = deferred;DVLC bench Docker OrbStack 仿真首次实测 perf = Gate A'(详 task_breakdown §2 R0.3)
- [ ] R0.6(a) `base_link` 纵向参考点几何定义
- [ ] R0.6(d) +y 方向 REP-105 校核
- [ ] R0.6(e) 全 rig 范围决策(`TL_subset` vs `full_11_sensor_rig`)
- [ ] R0.6(f) Hypothesis C 拍照 + PDF confirm
- [ ] R0.6(g) 11 sensor 旋转分量
- [ ] R0.6(h) SN ↔ frame_id ↔ baseline_id 映射
- [ ] R0.7(a) LiDAR 拍照对照
- [ ] R0.7(b) LiDAR PDF 手册比对
- [ ] R0.7(c) SN ↔ frame_id 映射
- [ ] R0.7(d) confirm 后批量 sweep CLAUDE.md + scope §一 + README.md

### Gate A' — 仅阻断 1b 执行

- [ ] R0.4 GPL-3.0 工具法律立场
- [ ] R0.5 1b 远距 retroreflective AprilTag 靶硬件采购(0.5m×0.5m, 3M DG3)

### Gate B — 阻断首次 published_matrix 流转

- [ ] R0.8 publisher / resolver / schema-validator MVP skeleton + CI smoke green
- [ ] R0.9 `docs/integration/v0_protocol.md` 与 traffic-light 维护者签字

### Gate C — 阻断首份 R1 phase report closure

- [ ] R0.10 `docs/integration/extrinsic_change_protocol.md`
- [ ] R0.11 Phase 1 决策规则量化(replace `calibration_scope.md` §三 草案 TBD)

---

## §1 Phase 1a — REQUIRED(门禁 Phase 2)

### Stage 1 — M1P (`main_lidar`) 自检

> 启动条件:Gate A 全 closure。Stage 1 阻断 Stage 2/3。

- [ ] 1a.L.0.1 `rslidar_sdk` raw frame 抽样;确认 M1P 持续 10 Hz、无 dropped scan
- [ ] 1a.L.0.2 PTP 时间戳校核(与 1a.T.1 同源)
- [ ] 1a.L.0.3 写 `runs/lidar_to_lidar/main_lidar_<run_id>/self_check.json`(**非** published_matrix;无 `matrix_kind`,不进 publisher)
- [ ] 1a.L.0.4 `runs/_review/task_ledger.csv` + `ledger.json` evidence 行追加

**Stage 1 closure**:上述 4 项通过 → 解锁 Stage 2 + Stage 3 + Stage 4。

---

### Stage 2 — 其他 LiDAR (`sub_lidar_*`) 注册

> 启动条件:Stage 1 closure。**仅 `full_11_sensor_rig` scope**;`TL_subset` 跳过。可与 Stage 3 并行。工具 = `small_gicp` GICP/VGICP,plane-rich 多车位;参数等 R0.7 confirm `sensor_family` 后按 family 复评。

- [ ] 1a.L.1 `main_lidar ↔ sub_lidar_front_left_up` 注册 → `lidar_to_lidar` published
- [ ] 1a.L.2 `main_lidar ↔ sub_lidar_front_right_up` 注册 → published
- [ ] 1a.L.3 `main_lidar ↔ sub_lidar_front_left_down` 注册 → published
- [ ] 1a.L.4 `main_lidar ↔ sub_lidar_front_right_down` 注册 → published
- [ ] 1a.L.5 `main_lidar ↔ sub_lidar_rear` 注册 → published
- [ ] 1a.L.6 Rig tree 闭环验证 → `runs/lidar_to_lidar/<run_id>/closure_report.md`

通过判据(逐项):ICP fitness > threshold(R0 实测定);round-trip residual P95 < 2 cm;`sub_lidar_X ↔ sub_lidar_Y` 仅由 main_lidar chain 派生,**禁止**直接 ICP。

**Stage 2 closure**:
- `TL_subset`:n/a
- `full_11_sensor_rig`:1a.L.1..6 全部通过 + 闭环 < threshold

---

### Stage 3 — 相机标定(与 Stage 2 并行)

> 启动条件:Stage 1 closure。Stage 2 不门禁 Stage 3。每个 baseline(50mm + 250mm)独立跑两套。

#### Stage 3a — ISP 输出域分类(阻断 3b/3c)

写入 `runs/intrinsic/<run_id>/isp_domain.txt`(单值 ∈ `{raw_distorted, isp_dewarped}`)→ 后续 image-domain published matrix 的 `provenance.isp_output_domain` 字段(必填)取自该文件。

- [ ] 1a.C.ISP0 (Cam-W 50mm) 测试场拍直线特征 YUV → `isp_domain.txt`
- [ ] 1a.C.ISP0 (Cam-W 250mm) 同上
- [ ] 1a.C.ISP0 (Cam-T 50mm) 同上
- [ ] 1a.C.ISP0 (Cam-T 250mm) 同上

#### Stage 3b — 内参(4 只相机,可并行)

工厂内参主路径;验证失败走 fallback。

- [ ] 1a.C.W1 (Cam-W 50mm) I2C `0x51` EEPROM 读 → archive `runs/intrinsic/factory_intrinsics/<sn>.yaml`
- [ ] 1a.C.W1 (Cam-W 250mm) 同上
- [ ] 1a.C.T1 (Cam-T 50mm) 同上
- [ ] 1a.C.T1 (Cam-T 250mm) 同上
- [ ] 1a.C.W2 (Cam-W 50mm) OpenCV ChArUco fixed-intrinsic 重投影 @ 3840×2160 → published
- [ ] 1a.C.W2 (Cam-W 250mm) 同上
- [ ] 1a.C.T2 (Cam-T 50mm) 同上(H60 lens 调参)
- [ ] 1a.C.T2 (Cam-T 250mm) 同上
- [ ] 1a.C.W3 任一 W2 失败 → OpenCV `calibrateCamera CALIB_RATIONAL_MODEL` 重标定 fallback
- [ ] 1a.C.T3 任一 T2 失败 → 同上,H60 lens 调参

通过判据(逐项):`normalized_px_residual.p95 < 0.5 px @ 3840×2160 native`;train/holdout split,holdout 值 ≤ 1.5× train;factory RMS ≤ 0.5 px(实测 ≤ 0.012 px);**仅日光 / 连续光源**(AR0820 无 LFM);**Cam-T 额外**:标定靶覆盖到达视场边缘 ≥ 80%(scope §三 H60 lens 要求);每只相机 `intrinsic` published_matrix 必填 `provenance.isp_output_domain`。

**ISP 域门禁(T0)**:W2 / T2 当前流程仅在 `isp_output_domain = raw_distorted` 时执行;若 `isp_dewarped` → **阻断**直到 R0.11 定义 dewarped-domain 判据;W3 / T3 重标定路径同样受此门禁约束。

**Stage 3b closure**:每只相机 `ISP0 AND (W2 OR W3)` 或 `ISP0 AND (T2 OR T3)` 通过 + ISP 域门禁 satisfied。

#### Stage 3c — Cam-W ↔ Cam-T projection extrinsic(per baseline)

- [ ] 1a.C.X.50.1 50mm Kalibr multi-cam 采集(Cam-T center cone 内 ≥ 10 共视靶位置)
- [ ] 1a.C.X.50.2 50mm extrinsic 估算 → `matrix_kind: cam_cam_projection_extrinsic` published
- [ ] 1a.C.X.50.3 50mm AST anti-stereo scanner + schema validator CI green;`usage_contract: projection_only` present
- [ ] 1a.C.X.250.1 250mm Kalibr 采集
- [ ] 1a.C.X.250.2 250mm extrinsic 估算 → published
- [ ] 1a.C.X.250.3 250mm AST + schema validator CI green

通过判据(逐项):projection residual P95 < 1 px / median < 0.5 px **inside Cam-T center cone**;无 stereo 字段;AST scanner 无 violation。

**Stage 3c closure**:50mm 套 AND 250mm 套都通过(单基线车队只需该套)。

**Stage 3 closure**:3a AND 3b AND 3c 全部通过。

---

### Stage 4 — 时序对齐

> 启动条件:Stage 1 closure。可与 Stage 2/3 并行。

- [ ] 1a.T.1 PTP 静态 5 分钟 → `runs/time_alignment/<run_id>/ptp_baseline.json`
- [ ] 1a.T.2 跑动 target OpenCV feature track 互相关 → `xcorr_report.json`
- [ ] 1a.T.3 `matrix_kind: time_offset` published

通过判据:1a.T.1 — P99 < 1 ms / max < 5 ms / max consecutive streak < 3 frames;1a.T.2 — 时延 < 30 ms;1a.T.3 — schema valid + sensor_id list present。

**Stage 4 closure**:1a.T.1 AND 1a.T.2 AND 1a.T.3 通过。

---

### Phase 1a 总门禁(Phase 2 进入条件)

- [ ] Stage 1 closure
- [ ] Stage 2 closure(scope-aware)
- [ ] Stage 3 closure
- [ ] Stage 4 closure
- [ ] 所有 published_matrix 通过 atomic publisher
- [ ] `runs/_review/publish_log.csv` + `ledger.json` 已更新
- [ ] R0 Gate B closure(R0.8 + R0.9)

---

## §2 Phase 1b — BEST PRACTICE(parallel,**不**门禁 Phase 2)

> 启动条件:Stage 3c closure(cam-cam projection) + Stage 1 closure(M1P) + R0 Gate A' closure。

方向约定(2026-05-15 schema TF/math split,**四字段全必填**):
- `transform_direction: T_cam_from_lidar`(math 方向)
- `matrix.key: T_cam_from_lidar`,`matrix.value: <4×4>`
- `tf_parent_frame: main_lidar`(TF tree 拓扑)
- `tf_child_frame: <camera optical frame_id>`(如 `cam_front_wide_optical`)

`lidar.frame_id` 必为 `main_lidar`(Cam ↔ `sub_lidar_*` 不发布,见 Stage 6)。残差在图像 px 域(`normalized_px_residual`)。优化方向 = LiDAR → Camera。image-domain 矩阵亦必填 `provenance.isp_output_domain`(来自 Stage 3a)。

### Stage 5 — Cam ↔ M1P extrinsic(per baseline)

- [ ] 1b.X.M1P.50.W 50mm Cam-W ↔ M1P → `matrix_kind: cam_to_lidar` published
- [ ] 1b.X.M1P.50.T 50mm Cam-T ↔ M1P(retro AprilTag §10 pilot gate 必先通过) → published
- [ ] 1b.X.M1P.250.W 250mm Cam-W ↔ M1P → published
- [ ] 1b.X.M1P.250.T 250mm Cam-T ↔ M1P → published

通过判据:`normalized_px_residual.p50 < 2 px` @ 5-30 m;DVLC target-less held-out cross-check pass。

**逐项解锁能力**:
- 1b.X.M1P.50.W → 50mm Cam-W ↔ M1P fusion + LiDAR-aided 距离 GT
- 1b.X.M1P.50.T → 50mm 远距 TL 距离 GT
- 50mm {W,T} 全完 → OCaMo 50mm 部署可启用
- 全 1b 完 → 完整 cross-cal + Phase 2 fusion-aware 监控 + R3 横向 fusion 可启动

### Stage 6 — Cam ↔ `sub_lidar_*` 链式闭环验证(仅 `full_11_sensor_rig`)

> 启动条件:Stage 2 全套 + Stage 5 至少一组完成。**不发布 published_matrix**,只产 closure_report;`T_cam ← sub_lidar_X = T_cam ← main_lidar @ T_main_lidar ← sub_lidar_X`(运行时 TF 组合)。

- [ ] 1b.X.SubLidar.closure_front_left_up → `runs/cam_to_lidar/<run_id>/sub_lidar_closure_front_left_up.md`
- [ ] 1b.X.SubLidar.closure_front_right_up → 同上
- [ ] 1b.X.SubLidar.closure_front_left_down → 同上
- [ ] 1b.X.SubLidar.closure_front_right_down → 同上
- [ ] 1b.X.SubLidar.closure_rear → 同上

通过判据(逐项):held-out 场景下,已知 target 同时被 cam + `sub_lidar_X` 见到时,`Cam-X → main_lidar → sub_lidar_X` round-trip projection residual 在 fusion ROI 内 < 5 px。

---

## §3 生产加固 PH(parallel,持续推进)

> 每次 published_matrix 流转必经 PH.1 + PH.3;早期允许 skeleton(R0.8)。

- [ ] PH.1 Atomic publisher(HMAC-SHA256)`scripts/publish_matrix.py` + key custody runbook
- [ ] PH.2 Anti-stereo AST scanner `tests/test_anti_stereo_ast.py` + lint variant
- [ ] PH.3 Manifest resolver `scripts/manifest_resolver.py` + override schema enforcement
- [ ] PH.4 Cross-repo contract tests `.github/workflows/cross_repo_smoke.yml`(本仓 + traffic-light)
- [ ] PH.5 Schema versioning + migration ceremony(`docs/integration/schema_versioning.md` + `scripts/migrate_schema.py`)
- [ ] PH.6 Override review checklist `docs/ops/override_review_checklist.md`
- [ ] PH.7 Publication key runbook + key rotation history(`docs/ops/publication_key_runbook.md`)

---

## §4 任务追踪

每勾一项 → 一行 `runs/_review/task_ledger.csv`:

```csv
task_id,owner,started_at,completed_at,status,run_id,verdict,notes
1a.L.0.1,<email>,2026-MM-DD,2026-MM-DD,completed,lidar_to_lidar/main_lidar_<run_id>,pass,
```

Phase 1a closure 自动判定:`scripts/check_phase_1a_closure.py` 扫 ledger,确认所有 REQUIRED 任务 `verdict=pass` + 所有 published_matrix 经 atomic publisher。
