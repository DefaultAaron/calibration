# 依赖清单与获取计划 (dependencies.md)

本项目所有第三方源代码仓、库、应用、厂家 SDK、参考资源的跟踪文档。每行带一个复选框 —— 本地获取完成后勾选。清单与 [`../planning/workflow_v1.md`](../planning/workflow_v1.md) §1 + §8(license + deployment 矩阵)+ [`../planning/task_breakdown.md`](../planning/task_breakdown.md) §2(尤其 Gate A 工具链、Gate A' 1b cross-cal、Gate B publisher plumbing)中的 OSS-first 栈一致。

约定:

- `uv add <pkg>` / `uv sync --extra <name>` —— 已声明在 `pyproject.toml` 的 Python 包。
- `git clone <url> <calibration-repo>/<dir>` —— 第三方 OSS 标定仓 vendoring。顶层目录 gitignored;上游 commit + 本地修改记录到 `THIRD_PARTY_LICENSES.md`(详 [`../../CLAUDE.md`](../../CLAUDE.md) "Vendoring policy"),同改动同步进 `.gitignore` + `.graphifyignore`。
- "Verify URL" 标记(⚠ verify)= 上游仓 URL 须在 clone 前确认,**禁止盲跑**。
- License + deployment 单元格与 `workflow_v1.md` §8 一致;每个 sub-problem 一旦敲定候选,信息即同步进表。

## §1 Python 包(uv 托管)

`pyproject.toml` 中声明;从 `<calibration-repo>` 运行。

**重要**:`uv sync` 对 extras 是破坏性的 —— 单独传一个 `--extra` 会移除其他没列在该次调用里的 extras。`camlidar` + `lidar` 一起装,需要同一条命令传两个 flag(或用 `--all-extras`);**串行执行只会留下最后那个 extra 处于激活状态**。

```bash
uv sync                                    # 仅 base
uv sync --extra camlidar --extra lidar     # base + small-gicp + laspy(推荐)
# 或
uv sync --all-extras                       # base + 所有可选 extras
```

单 extra 形式仅在你**有意丢弃**其他 extras 时用:

```bash
uv sync --extra camlidar   # base + small-gicp(若之前装过 laspy,会被移除)
uv sync --extra lidar      # base + laspy       (若之前装过 small-gicp,会被移除)
```

- [x] **numpy** —— base
- [x] **scipy** —— base
- [x] **opencv-python** —— base;内参重标定 fallback + Cam-W ↔ Cam-T 粘合
- [x] **open3d** —— base;LiDAR ↔ LiDAR + cross-cal 辅助
- [x] **pyyaml** —— base;矩阵 YAML I/O
- [x] **tqdm** —— base
- [x] **matplotlib** —— base;残差图
- [x] **jsonschema** —— base;矩阵 schema validator(R0.8 Gate B)
- [x] **small-gicp** —— `--extra camlidar`;LiDAR ↔ LiDAR 主路径工具(workflow §1 top-3)
- [x] **laspy** —— `--extra lidar`;LAS/LAZ 点云 reader

## §2 Vendored OSS 标定仓

Clone 到顶层(`<calibration-repo>/<dir>/`),gitignored。每个 clone 必须 pin 一个具体 upstream commit,并在 `THIRD_PARTY_LICENSES.md` 加条目(upstream URL + commit + license + 本地修改摘要)。

### §2.1 主栈(workflow §1 top-3,§8 license 已清)

- [x] **Kalibr** —— BSD。多相机 extrinsic(Cam-W ↔ Cam-T projection-only;1a.C.extrinsic)。Bench 主用;on-vehicle ⚠ Docker。

  ```bash
  cd <calibration-repo>
  git clone https://github.com/ethz-asl/kalibr.git
  # 上游 Dockerfile 构建;on-vehicle 验证完成前仅 bench 主路径。
  ```

- [x] **direct_visual_lidar_calibration (DVLC, koide3)** —— MIT。Cam ↔ LiDAR(1b.X.M1P held-out cross-check + Phase 3 maintenance recheck)。**Bench-only**;**不上车**(on-vehicle = out of scope,decision 2026-05-15)。Bench image = `koide3/gtsam_docker:humble`(`linux/amd64` only,Apple Silicon 走 `--platform linux/amd64` 仿真路径,详 `docker_setup.md` §0 + R0.3 部分 closure)。SuperGlue 路径硬禁(workflow §8)。

  ```bash
  cd <calibration-repo>
  git clone https://github.com/koide3/direct_visual_lidar_calibration.git
  ```

  **禁止启用 SuperGlue feature-matching init 路径** —— SuperGlue 是非商业许可证(workflow §8 hard rule)。

- [ ] **OCaMo** —— MIT(clone 时核验)。Advisory-only 在线 drift monitor;仅 Tier 1-2 routing(workflow §8)。Bench 主用;on-vehicle ⚠ 验证 Orin 构建。⚠ **Verify URL** —— clone 前确认上游仓。

  ```bash
  # Upstream URL 待定 —— clone 前 verify 上游仓(独立 TODO,与 R0.3 已解耦:
  # R0.3 distro 已锁 Humble,OCaMo 以 Humble 为目标 distro)。
  ```

### §2.2 辅助 / fallback 路径

- [x] **camodocal** —— 已 clone 但**默认不启用**。旧触发条件("非 pinhole / fisheye 镜头")已被 R0.1 closure(2026-05-14)淘汰:工厂 dump 证明 pinhole + OpenCV `CALIB_RATIONAL_MODEL` 对 H120(最大畸变 -57.9%)和 H60(-14%)均足够,RMS ≤ 0.012 px。新触发条件:仅当未来 rational radtan 重标定不收敛或显示系统性模型不匹配时启用。保留 clone 作 contingency。

  ```bash
  cd <calibration-repo>
  git clone https://github.com/hengli/camodocal.git
  ```

- [x] **apriltag_ros** —— ROS-coupled AprilTag 检测 plumbing,用于 1b cam ↔ LiDAR 靶采集。

  ```bash
  cd <calibration-repo>
  git clone https://github.com/AprilRobotics/apriltag_ros.git
  ```

- [ ] **lidar_camera_calibration** —— 备选 target-based Cam ↔ LiDAR 流水线。⚠ **Verify URL**(多个同名仓)。

  ```bash
  # 确认上游身份(Autoware? ankitdhall? Livox?)后再 clone。
  ```

### §2.3 参考架构(默认不 clone —— 取决于 Gate)

- [x] **TIER IV CalibrationTools** —— **GPL-3.0**(copyleft)。仅作参考架构(sensor-kit pattern、manager UI)。**当且仅当 R0.4 法律立场放行**(Gate A')允许 bench-only clone;**永不**捆入 on-vehicle runtime;**永不**再分发。

  ```bash
  # R0.4 closure 且 bench-only 限制写入文档后:
  cd <calibration-repo>
  git clone https://github.com/tier4/CalibrationTools.git
  ```

- [x] **Apollo calibration** —— Apache-2.0 但与 Apollo runtime 深度耦合;**仅参考**(不要 bundle)。

  ```bash
  # 只读;若研究需要,clone 到别处:
  git clone https://github.com/ApolloAuto/apollo.git
  ```

- [x] **OpenCalib (PJLab SensorsCalibration)** —— Apache-2.0;仅作 taxonomy 参考,不进主栈。

  **Defer 理由(2026-05-15 更正)**:原 "维护停滞 >1 年" 措辞不成立 —— OpenCalib 最近 commit 2024-06-17(~11 mo),Kalibr 是 2024-03-08(~14 mo),OpenCalib 反而更新;**maintenance 不是差异点**。真实 defer 理由如下:
  - **算法适配**:Cam-W ↔ Cam-T 是非对称 pinhole 对(H120 + H60,焦距比 ~2×)。Kalibr `kalibr_calibrate_cameras` 是为异焦多相机 rig 设计的联合 BA 优化器(每相机独立 distortion model;相机间 extrinsic 联合估计);OpenCalib `camera2camera` 是 stereo 风格成对外参工具,不针对该 use case 优化。注:`kalibr_calibrate_cameras` 本身**不做相机间时间偏移联合估计**(只 `kalibr_calibrate_imu_camera` 做);相机间时间对齐由 Stage 4 的 cross-correlation 单独处理。
  - **凝聚度**:Kalibr 是单一优化器、单一 config 表面。OpenCalib 是 `camera2camera` / `lidar2camera` / `surround_camera` / `lidar2lidar` 等多个独立工具的集合,质量参差(Issue 关闭率不均),逐一 vet 成本高。
  - **生态 / 引用**:Kalibr 引用 >5000、Docker 镜像稳定(`Dockerfile_ros1_20_04` CI 维持)、异焦多相机参考 rig 文档多(Skybotix / Realsense)。OpenCalib 2022 发布,PJLab 外采用稀薄,第三方 issue / Stack Overflow 覆盖薄。
  - **License**:两边都不卡(Kalibr BSD,OpenCalib Apache-2.0)—— 不是差异点。

  **MATLAB Camera Calibrator / Lidar Toolbox** 在更上游被 OSS-first gate 卡掉(CLAUDE.md §"OSS-first principle (load-bearing)"):专有许可证不能 vendor,每个 contributor / 未来 agent / 新机器都需独立 seat;`R20XX` 版本间算法漂移(默认 RANSAC + outlier 阈值)不利于复现性 plumbing 的 pin-到-commit 契约;GUI-first 工具链在 `-nodisplay` 下 evidence 捕获不顺。算法质量本身不是问题。

  ```bash
  # 只读 taxonomy 参考:
  git clone https://github.com/PJLab-ADG/SensorsCalibration.git
  ```

## §3 ROS / 系统级工具链

- [x] **ROS 2 发行版 = Humble(Ubuntu 22.04)** —— **R0.3 closed(2026-05-15,用户锁定 distro)**。项目全局 distro。落地:bench DVLC 容器 = `koide3/gtsam_docker:humble`(`linux/amd64` 仿真,详 `docker_setup.md` §0);bench Kalibr 容器 = ROS 1 Noetic(Kalibr 未迁 ROS 2,与本决策解耦;Kalibr base `osrf/ros:noetic-desktop-full` 亦仅 `linux/amd64`,Apple Silicon 走 amd64 仿真,详 `docker_setup.md` §0);Orin 车端 native = ROS 2 Humble(需 JetPack 6 / L4T r36 提供 Ubuntu 22.04 —— A.5.1 待确认项)。apriltag_ros、Autoware 标定工具均以 Humble 为目标 distro。容器运行时 = OrbStack(详 `docker_setup.md` §0)。**非 R0.3 的后续工作**:Orin Phase 2/3 部署矩阵 detail = deferred(Phase 1 closure 后写 `orin_deployment.md`);DVLC bench Docker OrbStack 仿真首次实测 perf = Gate A'(下方 §7 Gate A' "DVLC bench 构建通过" 项),不阻断 Phase 1a。

  ```bash
  # R0.3 closed —— distro = ROS 2 Humble。bench 在 Docker 容器内提供
  # (Kalibr / DVLC 镜像);Orin 车端按 ROS 官方文档 native 安装 Humble。
  ```

- [ ] **Autoware `extrinsic_calibration_manager`** —— 随 Autoware 安装一起拉取,非独立仓。以 Humble 为目标 distro(R0.3 closed);多 LiDAR 注册脚手架是 1b.X 用途,on-vehicle 使用属 Phase 2/3 部署工作。

- [ ] **GTSAM** —— DVLC 构建依赖。apt(ROS 2 发行版 PPA)或源码装。
- [ ] **Ceres Solver** —— DVLC 构建依赖。apt 或源码。
- [ ] **PCL** —— DVLC 构建依赖。apt(ROS 2 发行版 PPA)。

各工具安装 runbook 落在 `docs/ops/<tool>_install.md`,每次实际跑通后写。

## §4 厂家 SDK 与驱动(私有 / portal-gated)

- [x] **森云(Senyun)工厂内参 I2C 读取** —— 2026-05-14 在生产相机上确认。生产 rig 为**两只 SG8S-AR0820C-5300-G2A**(不是旧 SOP 说的一只 SG3S + 一只 SG8S);读取方法 = `i2ctransfer` 以 2-byte 内部地址 pointer 对 slave `0x51`(EEPROM,与传感器主 I2C 地址分开)操作。4 只相机的工厂内参 dump 已下载到 `calibrations/camera_intrinsic/`(raw `.txt`;12-param rational radtan + RMS)。R0.2 部分 closure —— 剩余:ISP eWARP in-flight apply 状态 + `scripts/import_factory_intrinsic.py` 将 raw `.txt` 转 canonical `runs/intrinsic/factory_intrinsics/<sn>.yaml`(按 `calibration_scope.md` §二 §A)。

  ```bash
  # 例:i2c bus 2 上从 EEPROM 偏移 0x0000 起读 256 字节
  sudo i2ctransfer -y -f 2 w2@0x51 0x00 0x00 r256
  ```

  读取无需单独的"森云 SDK";唯一仍缺的是 vendor EEPROM layout 文档(或从 4 只 dump 的 raw 字节流反向工程)。在 R0.2 中跟踪。

- [x] **RoboSense rslidar_sdk** —— M1P + Helios 32 的采集驱动。同一 SDK 系列覆盖三只 LiDAR。

  ```bash
  cd <capture-host-or-vehicle>
  git clone https://github.com/RoboSense-LiDAR/rslidar_sdk.git
  ```

## §5 硬件(物理靶 —— 非源代码,列此为完整性)

- [ ] **ChArUco / AprilTag36h11 印刷靶** —— 1a 相机内参 / 多相机标定。可打印;A0-A1 刚性背板。非 R0 项。

  ```
  生成:OpenCV / apriltag-generation 工具;按校准 DPI 在 foam-core 上印刷。
  ```

- [ ] **0.5m × 0.5m 反光 AprilTag(3M DG3 背材)** —— 1b 远距 Cam-T ↔ M1P 靶。**R0.5(Gate A')** closure 依赖此靶生产 + `spec_artifact_hash` 按 workflow_v1.md §10 logged。

  ```
  获取:把 AprilTag36h11 图样印刷到 3M Diamond Grade DG3 反光膜;层压到刚性背板;
       背面打序列号;计算 spec YAML 的 SHA-256 入 log。
  ```

## §6 协同 sibling 仓

- [ ] **traffic-light** —— sibling 仓位于 `../traffic-light/`。本项目标定矩阵发布到其 `runs/_camera_calib_<baseline>mm.yaml`。用户已 clone(详 CLAUDE.md "Relationship to traffic-light")。

  ```bash
  # 若不存在:
  cd /Users/aaron/Documents/Projects/mingtai/
  # git clone <traffic-light-upstream> traffic-light  # 与项目所有者确认 URL。
  ```

## §7 按 R0 Gate 划分的获取清单

每个 Gate closure 的最小集。下面每条都是**汇总**复选框 —— 实际命令见 §1-§5。

**Gate A(5 项,阻断 Phase 1a / Phase 2 进入;R0.12 已 closed(Watchlist;SG3S 登记 + 部署记录);R0.12.1 = Watchlist Gate-conditional(SG3S calibration readiness;升级 Gate A iff R0.6(e)=`full_11_sensor_rig`);见 task_breakdown §2)**:

- [ ] §1 Python 依赖装好(`uv sync --extra camlidar --extra lidar` 通过;或 `uv sync --all-extras`)
- [ ] §2.1 Kalibr clone + bench Docker 构建通过
- [ ] §4 森云内参读取流程跑通(closes R0.2)
- [ ] §4 RoboSense rslidar_sdk clone(供采集流水线)
- [~] §3 ROS 2 发行版选定(R0.3 closed = Humble)—— Gate A 范围内,bench ROS 随 **§2.1 Kalibr 镜像**构建一并就绪(Gate A 只需 Kalibr 容器;**DVLC 镜像不在本 Gate A 项**,属下方 Gate A' "DVLC bench 构建通过")。故本项 `[~]`:distro 决定已 closed,Kalibr 镜像构建未跑

**Gate A'(2 项,阻断 Phase 1b cross-cal)**:

- [ ] §2.1 DVLC clone + bench 构建通过(SuperGlue 路径已禁)
- [ ] §2.2 apriltag_ros clone
- [ ] §5 反光靶制作 + spec hash logged(closes R0.5)
- [ ] R0.4 GPL 法律审查记录(决定 §2.3 TIER IV CalibrationTools clone 资格)

**Gate B(2 项,阻断首次 published_matrix 流转)**:

- [ ] §1 jsonschema 已在 base(自动检查)
- [ ] `<calibration-repo>/scripts/` 骨架脚本实现(**非** clone —— 是 R0.8 的第一方交付物):
  - [ ] `scripts/publish_matrix.py`(workflow §12)
  - [ ] `scripts/manifest_resolver.py`(workflow §4)
  - [ ] `scripts/validate_matrix_schema.py`(workflow §13)
  - [ ] `tests/test_anti_stereo_ast.py`(workflow §11)

**Gate C(2 项,阻断首份 R1 phase report)**:

- (无 download / clone —— 这些是文档交付物:`docs/integration/v0_protocol.md`(R0.9)、`docs/integration/extrinsic_change_protocol.md`(R0.10)、Phase 1 决策规则量化(R0.11)。详 task_breakdown.md §2。)

## §8 追踪规范

每项本地获取完成后:

1. 在本文档勾选其复选框。
2. 若是 vendoring clone(§2):在 `THIRD_PARTY_LICENSES.md` 加条目(upstream URL + commit hash + license + 本地修改摘要);并把顶层目录加进 `.gitignore` + `.graphifyignore`(同一改动)。
3. 若是受限分发的厂家 SDK(§4):把访问来源(portal 账户、销售联系人、内部镜像)记到私有 note —— **永不**提交凭据。
4. 若是硬件靶(§5):记录制造规格 + 序列号 + `spec_artifact_hash`(按 workflow_v1.md §10)。
