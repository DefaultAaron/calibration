# Docker 运行手册 (docker_setup.md)

Bench 主机(macOS)上为 Kalibr 与 DVLC 构建并运行 Docker 镜像的 step-by-step 流程。两个镜像隔离运行(不要合并 —— ROS 1 与 ROS 2 不共存),所有 ROS / GTSAM / Ceres / PCL 等 C++ 系统级依赖都封装在容器内部,**macOS 宿主只需要 Docker daemon + Python `uv` venv**(已就绪)。

适用范围:本项目 Phase 1a Cam-W ↔ Cam-T extrinsic(Kalibr)+ Phase 1b Cam ↔ M1P cross-check / Phase 3 hot recheck(DVLC)。bench-only 路径;on-vehicle (Orin) 容器化策略另行评估(R0.3 closure 之后)。

References: [`dependencies.md`](dependencies.md) §2.1(主栈 license + deployment 矩阵)· [`../planning/workflow_v1.md`](../planning/workflow_v1.md) §8(production-hardening + SuperGlue 硬门禁)· [`../../CLAUDE.md`](../../CLAUDE.md)(OSS-first 原则)。

---

## §0 前置条件

- macOS(Intel 或 Apple Silicon 皆可)
- Docker Desktop ≥ 4.20(包含 `docker compose` v2;`docker-compose` v1 兼容垫片可用)
- 至少 20 GB 可用磁盘空间(Kalibr 镜像 ~3 GB + DVLC 镜像 ~5-8 GB + 中间层 cache)
- `calibration` 仓已 clone,`kalibr/` 与 `direct_visual_lidar_calibration/` 顶层目录存在

**上游 base image 来源(供 audit log + Apple Silicon 兼容核验)**:

| 我们的镜像 | 上游 base | 类型 | ARM64 兼容性 |
|---|---|---|---|
| `kalibr:*` | `osrf/ros:noetic-desktop-full` | Docker Hub 官方 multi-arch(amd64 + arm64) | ✓ 原生 |
| `dvlc:humble-*` | `koide3/gtsam_docker:humble`(上游作者维护)| 第三方;非 Docker 官方 | **需核验** —— 见下 |

在 Apple Silicon 上首次构建前,核验 `koide3/gtsam_docker:humble` 是否包含 ARM64 manifest:

```bash
docker buildx imagetools inspect koide3/gtsam_docker:humble | grep -i 'platform'
```

若只有 `linux/amd64`,Docker Desktop 会自动跑 QEMU 模拟 —— 构建时间会从 25-40 min 涨到 60-90 min,且 GTSAM 编译可能 OOM。此时改在 amd64 主机上构建并 push 到内部 registry,或单独 fork `gtsam_docker` 加 ARM64 支持。

```bash
# 工作目录假设(下文所有命令默认在此运行)
cd /Users/aaron/Documents/Projects/mingtai/calibration

# 核验 Dockerfile 存在
ls kalibr/Dockerfile_ros1_20_04
ls direct_visual_lidar_calibration/docker/humble/Dockerfile
```

---

## §1 启动 Docker daemon

```bash
# 启动 Docker Desktop(macOS app)
open -a Docker

# 等待 daemon 就绪,最多 60s,超时报错退出(避免无限挂)
SECONDS=0
until docker info >/dev/null 2>&1; do
  if (( SECONDS >= 60 )); then
    echo "Docker daemon did not come up within 60s — check Docker Desktop UI." >&2
    exit 1
  fi
  sleep 2
done
docker version
```

预期输出包含 `Client` + `Server` 两段;若 `Server` 一段报错说明 daemon 没启起来。

---

## §2 (可选) XQuartz —— GUI 可视化支持

Kalibr 的残差检查 GUI 与 DVLC 的 viewer 需要 X11。**仅在你打算实际看 GUI 时配置;批跑流程不需要**。

```bash
# 安装 XQuartz(一次性)
brew install --cask xquartz

# 首次安装后需登出 macOS 一次,再重新登录使 X11 socket 生效

# 启动 XQuartz 并允许网络客户端
open -a XQuartz
# XQuartz → Preferences → Security → 勾选 "Allow connections from network clients"

# 允许 localhost 连入 X server
xhost +localhost

# 运行容器时使用 DISPLAY=host.docker.internal:0(见 §3/§4 的 docker run 示例)
```

**`xhost +localhost` 不是持久状态** —— XQuartz 重启 / `xhost -localhost` / macOS 重启 / 登出后会失效。**每次打开新 shell 准备跑带 GUI 的 docker run 之前**,先核验:

```bash
xhost | grep -i 'LOCAL:on' || xhost +localhost
```

注:若用 SSH X11 forwarding 代替 XQuartz,需将 `-e DISPLAY` + `-v $HOME/.Xauthority:/root/.Xauthority` 一并传入容器。

---

## §3 镜像 1:Kalibr(Cam-W ↔ Cam-T extrinsic)

**Base**: `osrf/ros:noetic-desktop-full` (Ubuntu 20.04 + ROS 1 Noetic) —— Kalibr upstream 没有迁移到 ROS 2,**容器永远是 ROS 1**;这与 R0.3(ROS 2 distro 决策)解耦。

**Entrypoint 警告**(影响所有 `docker run` 用法):`Dockerfile_ros1_20_04` 用的是 **shell-form ENTRYPOINT**(`ENTRYPOINT export KALIBR_MANUAL_FOCAL_LENGTH_INIT=1 && ...`)。shell-form 会把 `docker run <image> <args>` 中的 `<args>` 静默丢弃(只跑 entrypoint 那行 shell)。**正确做法**:每次 `docker run` 都加 `--entrypoint /bin/bash` 显式覆写;否则容器会跑完默认入口直接退出,而不会执行你想要的命令。

### §3.1 构建

```bash
# 用上游 Dockerfile_ros1_20_04 构建。Build context = kalibr/。
docker build \
  -t kalibr:ros1-noetic-2026-05-15 \
  -f kalibr/Dockerfile_ros1_20_04 \
  kalibr/

# 额外打一个滚动 tag(指向最新构建,运行时使用)
docker tag kalibr:ros1-noetic-2026-05-15 kalibr:latest
```

预计耗时:**15-25 分钟**(取决于网络与本机 CPU)。

### §3.2 Smoke test

**必须**使用 `--entrypoint /bin/bash`(详见上方 entrypoint 警告)。

```bash
# 验证 kalibr 命令在 PATH 中可见
docker run --rm --entrypoint /bin/bash kalibr:latest -lc "
  source /opt/ros/noetic/setup.bash &&
  source /catkin_ws/devel/setup.bash &&
  which kalibr_calibrate_cameras
"

# 验证可以打印 help(确认 Python + Boost + sm/aslam 链路完整)
docker run --rm --entrypoint /bin/bash kalibr:latest -lc "
  source /opt/ros/noetic/setup.bash &&
  source /catkin_ws/devel/setup.bash &&
  rosrun kalibr kalibr_calibrate_cameras --help | head -30
"
```

预期:第一条返回 `/catkin_ws/devel/lib/kalibr/kalibr_calibrate_cameras` 之类的绝对路径;第二条输出 `--bag --topics --models --target ...` 参数说明,且 `--models` 帮助列出 **`pinhole-radtan`、`pinhole-equi`、`pinhole-fov`、`omni-radtan`、`omni-none`、`eucm-none`、`ds-none`**(注意 Kalibr 不支持 OpenCV 12-param rational distortion 模型;下一节说明影响)。

### §3.3 实际运行示例(Cam-W ↔ Cam-T extrinsic-only BA)

**模型选择约束**:Kalibr 只支持 `pinhole-radtan`(5-8 param)、`pinhole-equi` 等;**不支持** OpenCV 12-param rational distortion 模型(K1-K6 + P1-P2 + CX/CY/FX/FY)。生产 rig 的工厂内参 dump 用的就是 rational radtan,因此本项目策略:

- **内参不在 Kalibr 里重优化** —— Phase 1a 的 1a.C.intrinsic 用工厂 dump + OpenCV 验证(见 `task_breakdown.md` §1a.C.intrinsic)。
- **Kalibr 仅做 extrinsic** —— 用 `--models pinhole-radtan pinhole-radtan` 跑联合 BA;Kalibr 会同时拟合 5-8 param radtan 作为副产物,**该副产物被丢弃**,**不发布**。published `cam_cam_projection_extrinsic` 只取 Kalibr 输出里的 `T_cn_cnm1` / `baseline`。
- **靶标格式**:Kalibr 原生只支持 **AprilGrid**、棋盘格 (`checkerboard`)、圆点格 (`circlegrid`),**不直接支持 ChArUco**。推荐 `aprilgrid`(噪声鲁棒性最好)。

**靶标 + bag 路径约定均为 R0 之后落地** —— 下面的命令骨架只展示 docker run + flag 形态,具体路径在 R0.5 + capture session SOP 完成后填实:

```bash
# 骨架(占位路径在 capture SOP 完成后替换):
docker run -it --rm \
  --entrypoint /bin/bash \
  -v "$(pwd)/data:/data:ro" \
  -v "$(pwd)/runs:/runs" \
  -v "$(pwd)/configs:/configs:ro" \
  -e DISPLAY=host.docker.internal:0 \
  kalibr:latest -lc "
    source /opt/ros/noetic/setup.bash &&
    source /catkin_ws/devel/setup.bash &&
    cd /runs &&
    rosrun kalibr kalibr_calibrate_cameras \
      --target /configs/targets/aprilgrid_a0.yaml \
      --bag /data/calib/<session>/cam.bag \
      --topics /cam_w/image_raw /cam_t/image_raw \
      --models pinhole-radtan pinhole-radtan \
      --bag-from-to 0 60
  "
```

输出落在 `runs/` 下(容器内 `/runs` 挂载);其后由 `scripts/publish_matrix.py`(R0.8 待写)从 Kalibr 原生 YAML 中**只取 extrinsic 字段**(`T_cn_cnm1`)转 canonical schema;Kalibr 副产物 intrinsic 字段丢弃,published intrinsic 来源仍是工厂 dump。

⚠ **`configs/targets/aprilgrid_a0.yaml` 尚不存在** —— 是 R0.5(靶标制作 + spec_artifact_hash)与 capture SOP 的依赖物。Kalibr smoke test (§3.2) 可独立先跑;此处 §3.3 实际 BA 等 R0.5 closure。

---

## §4 镜像 2:DVLC(Cam ↔ LiDAR target-less + Phase 3 recheck)

**Base**: `koide3/gtsam_docker:humble`(上游作者 koide3 维护的中间层,内含 ROS 2 Humble + GTSAM 预构建),最终是 Ubuntu 22.04 + ROS 2 Humble。本项目 R0.3 待 closure;若 R0.3 选 Jazzy,改用 `docker/jazzy/Dockerfile` —— 注意**不是完全无脑替换**:Jazzy Dockerfile 多一段 `libpcl-dev` apt 安装,ROS setup 路径也略不同。流程**模板相同,smoke test 必须独立重跑并独立 log**。

**SuperGlue 硬门禁(workflow §8)**:
- ❌ **不要**用 `docker/humble/Dockerfile_with_superglue` 构建。
- ❌ **不要**调用 `find_matches_superglue.py`(注意:**该脚本在两种 Dockerfile 里都被 install 到镜像内** —— CMakeLists.txt 无条件 `install(PROGRAMS scripts/find_matches_superglue.py ...)`。正规 Dockerfile 不带 SuperPoint/SuperGlue 权重和 PyTorch deps,脚本运行时会失败 —— 但**策略上**也禁止尝试调用,以防意外构建出带依赖的镜像版本)。
- ❌ **不要**调用 `initial_guess_auto` —— 该可执行需要 `find_matches_superglue.py` 产生的 `*_matches.json`,等价于 SuperGlue 路径。
- ✅ **使用 `initial_guess_manual`**(交互式或脚本化的 4-6 点 click-to-match),输出同样 RANSAC 估计的 initial guess。

### §4.1 构建

```bash
docker build \
  -t dvlc:humble-2026-05-15 \
  -f direct_visual_lidar_calibration/docker/humble/Dockerfile \
  direct_visual_lidar_calibration/

docker tag dvlc:humble-2026-05-15 dvlc:latest
```

预计耗时:**25-40 分钟**(GTSAM + PCL 源码编译占大头)。

镜像内已经包含的系统级 C++ 栈:
- ROS 2 Humble + colcon
- **GTSAM**(BA / factor-graph)
- **Ceres Solver**(非线性优化)
- **PCL**(点云处理)
- **OpenCV** + **Eigen3**
- DVLC 主程序(`preprocess`, `initial_guess_manual`, `initial_guess_auto`, `calibrate`, `viewer`)

### §4.2 Smoke test

DVLC 镜像继承上游 `koide3/gtsam_docker:humble` 的 entrypoint(`/ros_entrypoint.sh` exec-form,允许 `CMD` 透传),所以 **不需要** `--entrypoint` 覆写 —— `bash -lc "..."` 会作为 CMD 经 `ros_entrypoint.sh` exec 进 bash。

```bash
# 列出 DVLC 提供的 ros2 可执行
docker run --rm dvlc:latest \
  bash -lc "ros2 pkg executables direct_visual_lidar_calibration"

# 验证 GTSAM / Ceres / PCL 三方库已链入
docker run --rm dvlc:latest \
  bash -lc "ldconfig -p | grep -E 'libgtsam|libceres|libpcl_common' | head -10"
```

**预期 `ros2 pkg executables` 输出**(每行 `direct_visual_lidar_calibration <name>`,顺序可能不同):
- `preprocess`
- `preprocess_map`
- `initial_guess_manual` ← **我们用这个**
- `initial_guess_auto` ← **已被 SuperGlue 硬门禁阻断**(见 §4 顶部)
- `calibrate`
- `viewer`
- `find_matches_superglue.py` ← **被 install,但策略禁止调用**

`find_matches_superglue.py` 出现在 `ros2 pkg executables` 输出中**不算 smoke test 失败** —— CMakeLists.txt 无条件 install,且我们用的是正规 Dockerfile(无 PyTorch / SuperGlue weights),即便误调用也会运行时报错。

第二条 `ldconfig` 应打印至少各一行 `.so` 路径(libgtsam.so / libceres.so / libpcl_common.so)。

### §4.3 实际运行示例(target-less cross-check)

DVLC 标准 4-stage 流程:`preprocess` → `initial_guess_manual` → `calibrate` → `viewer`。**`initial_guess_auto` 路径已被 SuperGlue 硬门禁阻断,不在本项目流程中**。

**Stage 1 — preprocess**(从 rosbag 抽帧 + 点云 + intrinsic):

```bash
# 路径占位待 capture SOP 填实
docker run -it --rm \
  -v "$(pwd)/data:/data:ro" \
  -v "$(pwd)/runs:/runs" \
  dvlc:latest \
  bash -lc "
    ros2 run direct_visual_lidar_calibration preprocess \
      -a \
      /data/calib/<session>/dvlc_input \
      /runs/dvlc/<run_id>/preprocessed
  "
```

- `-a` = `--auto_topic`,自动从 bag 选取 image / camera_info / points topic;**仅在 bag 中 image+camera_info+points 各只有一条 topic 时可用**。
- 若 bag 含多个相机或多个 LiDAR(我们的 rig 是 Cam-W + Cam-T + M1P + 多个 sub_lidar):**必须**显式传 `--image_topic /cam_t/image_raw --camera_info_topic /cam_t/camera_info --points_topic /m1p/points`,**不要** `-a`。
- **distortion 限制**:DVLC `preprocess` 的 `--camera_distortion_coeffs` 只接受 5 参 `[k1,k2,p1,p2,k3]`,**不接受**生产 rig 工厂 dump 的 12 参 rational(K1-K6+P1-P2)。两条出路:
  - (a) 把工厂 12 参 dump 通过 `cv2.undistort` + `CALIB_RATIONAL_MODEL` **预 undistort** 图像,送进 DVLC 一份零畸变 image bag + `camera_intrinsics`(fx,fy,cx,cy)+ distortion 全零。这是推荐路径,完全保真。
  - (b) 若现场需要快速 cross-check,可截断成 5 参 radtan(`k4-k6` 设 0)并接受 ~0.3-1 px 残差膨胀(H120 边缘更严重)。仅做 sanity check,不发布。
- **源图像 domain 必须记入 DVLC run manifest**(不是 `provenance.isp_output_domain` —— 那个字段仅属于发布矩阵):DVLC 输入的图像必须先经过 1a.C.ISP0 分类(`runs/intrinsic/<run_id>/isp_domain.txt` 为 `raw_distorted` 或 `isp_dewarped`),并将分类结果连同上面 (a)/(b) 的选择记入 `runs/dvlc/<run_id>/manifest.yaml` 的 `input_image_domain` + `distortion_handling` 两字段,作为 cross-check 可解释性记录。这与 `task_breakdown.md` §1a.C.ISP0 的源域分类同源,但**不**走 publisher / **不**写入 `published_matrix.provenance`。

**Stage 2 — initial_guess_manual**(GUI;XQuartz 需就绪):

```bash
docker run -it --rm \
  -v "$(pwd)/runs:/runs" \
  -e DISPLAY=host.docker.internal:0 \
  dvlc:latest \
  bash -lc "
    ros2 run direct_visual_lidar_calibration initial_guess_manual \
      /runs/dvlc/<run_id>/preprocessed
  "
```

GUI 中手动点 4-6 对图像↔点云对应点,生成 initial extrinsic guess。结果落 `<preprocessed>/calib.json`。

**Stage 3 — calibrate**(NID 优化):

```bash
docker run -it --rm \
  -v "$(pwd)/runs:/runs" \
  dvlc:latest \
  bash -lc "
    ros2 run direct_visual_lidar_calibration calibrate \
      /runs/dvlc/<run_id>/preprocessed
  "
```

**Stage 4 — viewer**(残差可视化,GUI):

```bash
docker run -it --rm \
  -v "$(pwd)/runs:/runs" \
  -e DISPLAY=host.docker.internal:0 \
  dvlc:latest \
  bash -lc "
    ros2 run direct_visual_lidar_calibration viewer \
      /runs/dvlc/<run_id>/preprocessed
  "
```

**DVLC 输出的角色(workflow_v1.md §3.1 + §A.4 锁定)**:DVLC 是 **target-less cross-check / Phase 3 maintenance recheck**,**不是** `cam_to_lidar` 的发布路径。published `cam_to_lidar` 来自 target-based **custom OpenCV + retroreflective AprilTag** 主路径(workflow §3.1 L21)。

具体落地:Stage 3 输出 `calib.json` 经 `scripts/dvlc_residual_extract.py`(R0.8,待写)抽取 NID 残差 + ΔT(对比 target-based published `cam_to_lidar` 的偏差),作为 **closure_report evidence** 入 `runs/_review/ledger.json`:
- Phase 1b 1b.X.M1P held-out cross-check:DVLC ΔT 与 target-based published 的差异需 ≤ workflow §7 决策规则阈值(R0.11 待量化);超出 → 1b.X.M1P 该 baseline 标记 `degraded`,降级到 Phase 1a closure。
- Phase 3 maintenance recheck:DVLC 重跑 frozen 内/外参,残差超阈 → `stale=true` + 触发重标定 SOP。

**不**经 `publish_matrix.py`、**不**写 `published_matrix` 字段、**不**有 `provenance.isp_output_domain` 要求 —— 那些只针对发布矩阵。DVLC 内部 pre-undistort(把 12-param rational 转 5-param 输入)是 cross-check pipeline 的内部步骤,不构成新的发布域。

---

## §5 卷挂载与数据流约定

| 宿主路径 | 容器路径 | 权限 | 用途 |
|---|---|---|---|
| `./data/` | `/data` | `:ro` | 只读;rosbag、点云、靶图原始采集 |
| `./configs/` | `/configs` | `:ro` | 只读;target spec、sensor profile、Kalibr camchain init |
| `./runs/` | `/runs` | rw | 读写;OSS 工具落 raw 输出 + 中间产物 |
| `./calibrations/` | `/calibrations` | `:ro` | 只读;工厂 intrinsic dump、参考矩阵 |

**为什么 `data/` 只读**:防止容器内意外覆盖原始采集。**为什么 `runs/` 可写**:OSS 工具(Kalibr / DVLC)需要写日志、residual、临时 `.bag`。canonical published matrix 由 `scripts/publish_matrix.py`(R0.8,bench-only)从 `runs/<sub_problem>/<run_id>/` 中提取后写入,不由容器直接生成。

**Apple Silicon 注意**:macOS volume mount 通过 Docker Desktop 的 osxfs / VirtioFS 转发,大文件 I/O 比 Linux 原生慢一截。点云 preprocess 可能比 Linux bare-metal 慢 1.5-2×;批跑流程仍然可接受。

---

## §6 镜像版本追踪

每次重建镜像时,**必须**:

1. **打日期 tag**(避免 `:latest` 漂移),如 `kalibr:ros1-noetic-YYYY-MM-DD`。
2. **记录上游 commit + base image + 本地 image SHA digest + 构建时间**,落到 `docs/ops/docker_image_log.csv`。CSV 是 append-only audit 文件 —— **不要**用 `>` 覆写;**必须**用幂等 header 写入 + `>>` 追加:

   ```bash
   LOG=docs/ops/docker_image_log.csv

   # 幂等 header(文件不存在时才创建,避免重跑覆盖既有行)
   [ -f "$LOG" ] || echo "image_tag,upstream_repo,upstream_commit,base_image,local_image_id,built_at_utc,built_by" > "$LOG"

   # 每次构建后追加(Kalibr)
   KALIBR_SHA=$(git -C kalibr rev-parse HEAD)
   KALIBR_TAG=kalibr:ros1-noetic-$(date -u +%Y-%m-%d)
   KALIBR_IMG_ID=$(docker image inspect --format '{{.Id}}' "$KALIBR_TAG")
   BUILT_AT=$(date -u +%Y-%m-%dT%H:%M:%SZ)
   echo "${KALIBR_TAG},ethz-asl/kalibr,${KALIBR_SHA},osrf/ros:noetic-desktop-full,${KALIBR_IMG_ID},${BUILT_AT},$(whoami)" >> "$LOG"

   # DVLC
   DVLC_SHA=$(git -C direct_visual_lidar_calibration rev-parse HEAD)
   DVLC_TAG=dvlc:humble-$(date -u +%Y-%m-%d)
   DVLC_IMG_ID=$(docker image inspect --format '{{.Id}}' "$DVLC_TAG")
   echo "${DVLC_TAG},koide3/direct_visual_lidar_calibration,${DVLC_SHA},koide3/gtsam_docker:humble,${DVLC_IMG_ID},${BUILT_AT},$(whoami)" >> "$LOG"
   ```

3. **同步更新 `THIRD_PARTY_LICENSES.md`**(待创建)中 Kalibr / DVLC 条目的 commit hash 字段。`THIRD_PARTY_LICENSES.md` 每条目最小 schema(在该文件创建时一并采用):

   ```
   ## <repo-name>
   - **Upstream**: <github URL>
   - **License**: <SPDX identifier;e.g. BSD-3-Clause / MIT / Apache-2.0>
   - **Vendored as of**: <upstream commit hash>(<YYYY-MM-DD>)
   - **Local changes**: <一行总结,或 "none">
   - **Used in**: <bench / on-vehicle / both>;Docker base = <若适用>
   ```

`docker_image_log.csv` 按 [`../../CLAUDE.md`](../../CLAUDE.md) "Ignore hygiene" 的精神**应**被 git track(text 小文件,审计需要)—— **不要**写进 `.gitignore`。

---

## §7 故障排查

| 症状 | 排查点 |
|---|---|
| `docker build` 在 `apt-get install` 阶段挂死 | 网络;在中国大陆需配 Docker registry mirror(`~/.docker/daemon.json` 加 `"registry-mirrors": [...]`)。重启 Docker Desktop 生效。 |
| `docker run kalibr:latest ...` 容器立刻退出、命令不执行 | Kalibr Dockerfile 是 shell-form ENTRYPOINT,会吞掉 `<args>`。**必加** `--entrypoint /bin/bash`(详 §3 顶部 entrypoint 警告)。 |
| Kalibr `rosrun` 报 `command not found`(已经加了 `--entrypoint`) | source 顺序错;**必须** `source /opt/ros/noetic/setup.bash` **再** `source /catkin_ws/devel/setup.bash`,顺序不能颠倒。 |
| DVLC `ros2 run` 找不到 package | 容器内未 `source /root/ros2_ws/install/setup.bash`;或镜像构建中 colcon build 失败(回看 `docker build` 末尾输出)。 |
| GUI 启不来,X11 报 `cannot open display` | (1) XQuartz 未运行;(2) 未跑 `xhost +localhost`;(3) `DISPLAY=host.docker.internal:0` 没传入 `-e`。三项缺一不可。 |
| volume mount 内容 "看不见" | macOS Docker Desktop → Settings → Resources → File Sharing 需包含 `/Users/aaron/Documents`(默认是包含的,但若改过路径需手动加)。 |
| DVLC `preprocess` OOM | Docker Desktop → Settings → Resources → Memory 调到 ≥ 12 GB(默认 8 GB 对大场景点云不够)。 |
| 构建产生大量 `<none>` dangling 镜像 | 定期 `docker image prune -f` 清理;**不要** `docker system prune -af`(会连有 tag 的镜像一起删)。 |

---

## §8 状态追踪

每项三态:`[ ]` 未做 · `[~]` 构建成功但 smoke test 未通过(部分完成)· `[x]` 构建 + smoke test 都通过。

- [ ] §1 Docker daemon 就绪(`docker info` 通过)
- [ ] §2 (可选)XQuartz 安装并 `xhost +localhost` 验证可见(`xhost | grep LOCAL:on`)
- [ ] §3.1 Kalibr 镜像构建成功(tag = `kalibr:ros1-noetic-YYYY-MM-DD`)
- [ ] §3.2 Kalibr smoke test 通过(两条命令都返回预期)
- [ ] §4.1 DVLC 镜像构建成功(tag = `dvlc:humble-YYYY-MM-DD`,**不是** with_superglue 变体)
- [ ] §4.2 DVLC smoke test 通过(`ros2 pkg executables` + `ldconfig` 都返回预期)
- [ ] §6 `docs/ops/docker_image_log.csv` 存在,header 行齐全,每个 image 至少一行(image_id + upstream_commit + base_image 均填)
- [ ] §6 `THIRD_PARTY_LICENSES.md`(R0 待落)中 Kalibr / DVLC 条目 commit hash 与 csv 一致;若 `THIRD_PARTY_LICENSES.md` 尚不存在,本条仍处 `[ ]` —— 不阻断 §1-§6 标记 `[x]`

全部 8 项 `[x]` 后,本 runbook 视为 **bench Docker plumbing closure**,可在 [`dependencies.md`](dependencies.md) §7 Gate A 对应行打勾(Kalibr bench Docker 构建通过)+ Gate A' 对应行打勾(DVLC bench 构建通过)。`[~]` 状态可记入 phase report 但不计 Gate closure。
