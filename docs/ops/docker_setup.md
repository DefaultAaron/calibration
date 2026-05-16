# 容器运行手册 (docker_setup.md)

Bench 主机(macOS)上为 Kalibr 与 DVLC 构建并运行容器镜像的 step-by-step 流程。两个镜像隔离运行(不要合并 —— ROS 1 与 ROS 2 不共存),所有 ROS / GTSAM / Ceres / PCL 等 C++ 系统级依赖都封装在容器内部,**macOS 宿主只需要容器运行时 daemon(OrbStack 或 Docker Desktop)+ Python `uv` venv**(已就绪)。

适用范围:本项目 Phase 1a Cam-W ↔ Cam-T extrinsic(Kalibr)+ Phase 1b Cam ↔ M1P cross-check / Phase 3 hot recheck(DVLC)。bench-only 路径;on-vehicle (Orin) 部署策略见 [`../planning/phase_1_checklist.md`](../planning/phase_1_checklist.md) §A.5(Phase 2/3 detail deferred)。

References: [`dependencies.md`](dependencies.md) §2.1(主栈 license + deployment 矩阵)· [`../planning/workflow_v1.md`](../planning/workflow_v1.md) §8(production-hardening + SuperGlue 硬门禁)· [`../../CLAUDE.md`](../../CLAUDE.md)(OSS-first 原则)。

---

## §0 前置条件

- macOS(Intel 或 Apple Silicon 皆可)
- **容器运行时:OrbStack(本项目选定,推荐)或 Docker Desktop ≥ 4.20** —— 见下方 "容器运行时选择"
- 至少 20 GB 可用磁盘空间(Kalibr 镜像 ~3 GB + DVLC 镜像 ~5-8 GB + 中间层 cache)
- `calibration` 仓已 clone,`kalibr/` 与 `direct_visual_lidar_calibration/` 顶层目录存在

### 容器运行时选择(2026-05-15:本项目选定 OrbStack)

本项目 bench 容器运行时选定 **OrbStack**(macOS 上 Docker Desktop 的替代品,完整 Docker CLI / API 兼容)。对本项目 Apple Silicon + DVLC amd64 仿真的工作负载,OrbStack 相对 Docker Desktop 的优势:

下表数字均为 **vendor-claimed / 一般经验值,非本项目实测**;首次 §4 实跑后可在 cycle archive perf log 回填本机实测值。

| 维度 | Docker Desktop | OrbStack |
|---|---|---|
| Rosetta x86_64 仿真 | 默认关闭,需 Settings 手动开启(本节后续 ARM64 核验一节正是这个坑) | **默认开启** —— 无开关可忘 |
| 闲时内存占用 | 较大(数 GB 级 VM 常驻;vendor 文档与社区普遍报告) | 显著更低(轻量 VM;OrbStack 官网宣称) |
| daemon 启动 | 数十秒级(冷启动) | 数秒级(OrbStack 官网宣称) |
| macOS volume I/O | osxfs / VirtioFS | VirtioFS,大目录(`data/` + `runs/`)一般更快(OrbStack 官网宣称) |
| Docker CLI 兼容 | 完整 | 完整(OrbStack 设计目标 = Docker API 平价)—— 本 runbook 所有 `docker build` / `docker run` / `docker buildx imagetools inspect` 命令不变 |
| `host.docker.internal`(XQuartz DISPLAY) | 支持 | 支持(OrbStack 文档列为兼容项;XQuartz `DISPLAY=host.docker.internal:0` 路径首次跑 GUI 时实测确认) |

**expected-not-verified 前提**:OrbStack 是本项目选定运行时,但上表性能数字 + Docker API 平价 + `host.docker.internal` 在本项目工作负载下均**未实测**;首次 §4.1 build + §4.2 smoke test 必须在 OrbStack 下实跑,确认 `--platform linux/amd64` 行为与预期一致(与本节后续仿真路径同一处理原则:在 §4.2/§4.3 跑通前是 expected path,不是 verified path)。该首次实跑同时产出本节要求的 perf baseline。

**License 注意(adoption 前置项)**:OrbStack 个人用途免费;**freelance / business / 商业用途需购付费 license**(以 [OrbStack licensing 页](https://docs.orbstack.dev/licensing)当前条款为准)。本项目属自动驾驶研发,大概率落入需付费档 —— **OrbStack 作为本项目选定运行时,以 commercial license 由项目负责人确认 / 激活为前置**;在 license 落实前,runbook 把 OrbStack 记为 "selected pending license activation",§8 checklist 有对应核验项。runbook 不替项目断定 license 类别,也不在 license 未确认时把 OrbStack 当作 "已就绪默认"。

**下文约定**:runbook 命令本身对两种运行时通用(Docker CLI 平价)。**runtime-specific 操作差异**(daemon 启动方式、Rosetta toggle、volume 转发层、registry mirror / file sharing / 内存等设置入口)分别在 **§1、§5、§7** 就地标注 —— 不是"只有 §1 + Rosetta 不同"。OrbStack 用户:Rosetta 默认开启,跳过手动 toggle;Docker Desktop 用户:按本节 ARM64 核验段说明手动开启。

**上游 base image 来源(供 audit log + Apple Silicon 兼容核验)**:

| 我们的镜像 | 上游 base | 类型 | ARM64 兼容性 |
|---|---|---|---|
| `kalibr:*` | `osrf/ros:noetic-desktop-full`(OSRF 维护)| 单平台 manifest(非 multi-arch index)| ❌ **仅 `linux/amd64`** —— 2026-05-15 实测核验(见下);Apple Silicon 同走 Rosetta/QEMU amd64 仿真,§3 所有 Kalibr `docker build` / `docker run` 已加 `--platform linux/amd64` 显式声明 |
| `dvlc:humble-*` | `koide3/gtsam_docker:humble`(上游作者维护)| 第三方;非 Docker 官方 | ❌ **仅 `linux/amd64`** —— 2026-05-15 实测核验(见下);Apple Silicon **必须**走 Rosetta/QEMU 模拟,本 runbook 所有 DVLC `docker build` / `docker run` 都已加 `--platform linux/amd64` 显式声明 |

**ARM64 manifest 核验结果(2026-05-15,Apple Silicon bench)** —— 两个 base image 都核验:

```bash
# DVLC base
$ docker buildx imagetools inspect koide3/gtsam_docker:humble | grep -i 'platform'
  Platform:    linux/amd64
  Platform:    unknown/unknown    # attestation/SBOM blob — 不是可执行 arch

# Kalibr base
$ docker buildx imagetools inspect osrf/ros:noetic-desktop-full
  MediaType: application/vnd.docker.distribution.manifest.v2+json   # 单平台 manifest,非 manifest list
  # config.architecture = amd64 —— 无 manifest list / 无 arm64 变体
```

两个 base image **都只有 `linux/amd64`**:`koide3/gtsam_docker:humble` 的 `unknown/unknown` 是 OCI attestation(SBOM 签名)blob,不可作为运行平台;`osrf/ros:noetic-desktop-full` 是单平台 `manifest.v2`(不是 multi-arch manifest list),config 自报 `amd64`。**结论**:Kalibr 与 DVLC 的 base image 在 Apple Silicon 上**都**不能原生运行;容器运行时会通过 amd64 仿真层执行。仿真层是 Rosetta(M-series 上较快)还是纯 QEMU(完整但慢),取决于运行时:

- **OrbStack(本项目选定)**:Rosetta x86_64 仿真**默认开启**,无需任何设置 —— 这是选 OrbStack 的原因之一(详 "容器运行时选择" 表)。
- **Docker Desktop**:Rosetta 需手动开启 —— **"Use Rosetta for x86_64/amd64 emulation on Apple Silicon" 设置**(Docker Desktop ≥ 4.16 提供该选项,默认关闭,需用户主动启用);未启用则 fallback 到纯 QEMU。该设置在 Docker Desktop UI 中的位置随版本变化(常见于 Settings → General 或 Features in development),按当前版本搜索 "Rosetta" 字样定位。

**本项目对此的处理(2026-05-15 锁定;首次跑前 perf 数据待 §4.2/§4.3 实测填回)**:

- **采用方案**: DVLC 走 **amd64 仿真路径**,每个 `docker build` / `docker run` 必须显式加 `--platform linux/amd64` 标志(下文 §4 + §6 + §7 已全部体现)。仿真层在 Apple Silicon 上的速度取决于 Rosetta toggle 是否启用 + 工作负载特性(GTSAM/Ceres 模板重 + Eigen SIMD 重,Rosetta 表现通常优于 QEMU,但实测仍可能慢于 native amd64;**首次 §4.2 smoke test + §4.3 BA 必须把 wall-clock 写入 cycle archive 作为后续 perf baseline**)。
- **预期开销**(planning estimate,**未实测**;待首次 BA log 回填):冷启动 2-5×;稳态 BA 1.5-2×。这些数字来自 Rosetta/QEMU 仿真 amd64 上 C++ 数值栈的一般经验,**不是**本项目实测;真正落地的 perf 数据由 §4.3 第一次 BA 写入 `runs/_review/codex-cycle-2026-05-15-arm64-amd64-emulation/perf_baseline.md`(或后续 perf log)后才算 closure。
- **可接受的理由**:DVLC 在本项目中 **仅是 target-less cross-check + Phase 3 maintenance recheck**(workflow_v1.md §3.1 + §A.4),不在热路径,**不是** `cam_to_lidar` 发布路径,运行频次低(每个 baseline 月度一次 + 重大事件后)。即便实测仿真开销落到上述预期上限(2× 稳态),绝对耗时(~每月 ×2 baseline ×<1h)仍可接受。**若**首次 §4.3 BA 实测显示显著超出预期,触发"未来切换路径"决策。
- **GTSAM/Ceres/PCL 在仿真层下的正确性**:从架构上**预期可行**(Rosetta 文档化 amd64 数值栈兼容性;QEMU 在 GTSAM CI 也有先例),但**本项目尚未实测**;必须由 §4.2 smoke test(`ros2 pkg executables` + `ldconfig` 链接验证)+ §4.3 第一次 `calibrate` 跑通 confirm。在 confirm 前,这是 expected path,不是 verified path。
- **未来切换路径**(分为 build-time mitigation 与 runtime mitigation,两类问题不互相解决):
  - **Build-time only**(只解决构建慢)—— (i) 在 amd64 Linux bench 构建并 push 到内部 registry,本机 pull native amd64 镜像;后续 `docker run` 在 Apple Silicon 上仍走 Rosetta/QEMU 仿真,不解决 runtime BA 慢的问题。
  - **Runtime mitigation**(才能解决 BA 慢)—— (ii) 把 DVLC 整套 deferred 到一台 amd64 Linux / Intel macOS bench 上跑(需重新 wire 数据流;`runs/dvlc/` 路径要镜像同步;XQuartz 与 GUI 操作迁移到该 bench);(iii) fork `gtsam_docker` 加 ARM64 multi-arch 支持 —— 这在 CLAUDE.md vendoring 边界中属"build glue + dependency pin 类的可接受修改"(只涉及 Dockerfile + base FROM,不替换核心算法 / 不改默认超参 / 不删 upstream license),但**实务成本不低**:需 license 检查、上游 GTSAM/Ceres 在 ARM64 下的二次测试、长期维护负担,需要 vetter 重新评估再启动。
- **不要做**的事:不要试图通过 `--platform linux/arm64` 拉镜像 —— 该 manifest 不存在,会直接 pull fail;也不要在 Dockerfile 里改 `FROM` 指向其他 base —— 那会绕开 koide3 的 GTSAM 预编译,把构建成本拖到 1+ 小时,且偏离 vendoring 边界。

**Kalibr base 同为 amd64-only —— 处理与影响**:`osrf/ros:noetic-desktop-full` 也只有 `linux/amd64`(见上核验),Apple Silicon 上 Kalibr 镜像同样走 amd64 仿真。§3 所有 Kalibr `docker build` / `docker run` 已加 `--platform linux/amd64`(与 DVLC 同一显式声明原则:消除 `docker build` 的 `InvalidBaseImagePlatform` 告警 + 镜像平台确定)。**与 DVLC 的区别**:(1) Kalibr 是 Phase 1a / Gate A,DVLC 是 Phase 1b / Gate A';(2) Kalibr 负载轻 —— multi-cam BA 只拟合少量相机 + AprilGrid 角点,远小于 DVLC 的 GTSAM 稠密点云 BA,仿真开销绝对值小;(3) 构建一次性(native 预计 15-25 min → 仿真下预计 30-60 min,planning estimate,首次构建后回填)。**Kalibr 仿真不威胁 R0.3 / Gate A**:构建 + smoke test 在仿真下跑通即 closure,无单独 perf-baseline 关卡(不同于 DVLC §4.3);若首次构建 wall-clock 远超预期,与 DVLC perf 一并记入 `runs/_review/codex-cycle-2026-05-15-arm64-amd64-emulation/perf_baseline.md`。ROS Noetic 已 EOL(2025-05),`osrf/ros:noetic-desktop-full` 几乎不会再出 arm64 manifest —— 固定 `--platform linux/amd64` 不会 mask 未来 native 路径。

**R0 关系**:R0.3(ROS distro + bench vs on-vehicle deployment split)本身 = **closed**(distro = Humble;Phase 1 标定计算全在 bench;详 [`../planning/task_breakdown.md`](../planning/task_breakdown.md) §2 R0.3 状态行)。Kalibr base 为 amd64-only **不改变** R0.3 closure —— Kalibr 仿真路径可构建可运行,属 Gate A 范围内、Phase 1a 无遗留阻断。本节锁定的 DVLC amd64 仿真路径是**策略已记录(strategy recorded),经验性 closure 仍待**首次 §4.1 build + §4.2 smoke + §4.3 BA 在 OrbStack 上跑通;该 DVLC bench Docker readiness 属 **Gate A'**(DVLC 是 Phase 1b cross-check + Phase 3,不阻断 Phase 1a),tracked by `dependencies.md` §7 Gate A' "DVLC bench 构建通过" 项 + 本 runbook §8 checklist。

```bash
# 工作目录假设(下文所有命令默认在此运行)
cd /Users/aaron/Documents/Projects/mingtai/calibration

# 核验 Dockerfile 存在
ls kalibr/Dockerfile_ros1_20_04
ls direct_visual_lidar_calibration/docker/humble/Dockerfile
```

---

## §1 启动容器运行时 daemon

```bash
# 启动容器运行时(macOS app)。二选一,取决于 §0 选定的运行时:
open -a OrbStack        # OrbStack(本项目选定);通常 2-5s 内就绪
# open -a Docker        # Docker Desktop(备选);通常 30-60s 内就绪

# 等待 daemon 就绪,最多 60s,超时报错退出(避免无限挂)。
# 60s 上限对两种运行时都够(OrbStack 远快于此;Docker Desktop 冷启动接近此值)。
SECONDS=0
until docker info >/dev/null 2>&1; do
  if (( SECONDS >= 60 )); then
    echo "Container runtime did not come up within 60s — check OrbStack / Docker Desktop UI." >&2
    exit 1
  fi
  sleep 2
done
docker version
```

预期输出包含 `Client` + `Server` 两段;若 `Server` 一段报错说明 daemon 没启起来。OrbStack 与 Docker Desktop 都提供 `docker` CLI 与 `Server` 端,本步骤对两者通用。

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

**ARM64**:`osrf/ros:noetic-desktop-full` 只有 `linux/amd64` manifest(详 §0 核验),**不是** multi-arch。Apple Silicon 上 §3.1 / §3.2 / §3.3 所有 `docker build` / `docker run` 已加 `--platform linux/amd64` —— **不要删**;不加该 flag 时 `docker build` 会报 `InvalidBaseImagePlatform`(base amd64 vs host arm64;非致命,但镜像平台不确定),加上后告警消除、平台确定。Intel macOS / Linux x86 上加该 flag 行为等价(本就是 amd64)。

**Entrypoint 警告**(影响所有 `docker run` 用法):`Dockerfile_ros1_20_04` 用的是 **shell-form ENTRYPOINT**(`ENTRYPOINT export KALIBR_MANUAL_FOCAL_LENGTH_INIT=1 && ...`)。shell-form 会把 `docker run <image> <args>` 中的 `<args>` 静默丢弃(只跑 entrypoint 那行 shell)。**正确做法**:每次 `docker run` 都加 `--entrypoint /bin/bash` 显式覆写;否则容器会跑完默认入口直接退出,而不会执行你想要的命令。

### §3.1 构建

```bash
# 用上游 Dockerfile_ros1_20_04 构建。Build context = kalibr/。
docker build \
  --platform linux/amd64 \
  -t kalibr:ros1-noetic-2026-05-15 \
  -f kalibr/Dockerfile_ros1_20_04 \
  kalibr/

# 额外打一个滚动 tag(指向最新构建,运行时使用)
docker tag kalibr:ros1-noetic-2026-05-15 kalibr:latest
```

预计耗时:native amd64 **15-25 分钟**;Apple Silicon amd64 仿真预计 **30-60 分钟**(planning estimate,首次构建后回填)。

**构建告警**:加了 `--platform linux/amd64` 后,`docker build` **预期输出 2 条** warning,均非致命、不阻断,且都来自 Kalibr **上游 `Dockerfile_ros1_20_04`** 的写法 —— (1) `JSONArgsRecommended`(ENTRYPOINT 用 shell-form)+ (2) `LegacyKeyValueFormat`(ENV 用 legacy `key value` 格式):属 vendoring 边界外,**不修改上游 Dockerfile**(CLAUDE.md vendoring policy:可接受改动不含 upstream Dockerfile 风格清理),忽略即可。shell-form ENTRYPOINT 的实际运行影响已由 §3 顶部 entrypoint 警告处理(每次 `docker run` 加 `--entrypoint /bin/bash`)。**第 3 条 `InvalidBaseImagePlatform`** 只在**漏加** `--platform linux/amd64` 时出现(base amd64 vs host arm64);加了 flag 就**不会**出现 —— 若你仍看到它,说明 flag 没加上,补上重跑。

### §3.2 Smoke test

**必须**使用 `--entrypoint /bin/bash`(详见上方 entrypoint 警告)。

```bash
# 验证 1:kalibr 可执行文件已构建到 catkin lib 目录。
# ROS 1 catkin 把 package 可执行文件装到 <ws>/devel/lib/<pkg>/,该目录**不在** $PATH 上 ——
# 所以 `which kalibr_calibrate_cameras` / `command -v` 会"找不到",这是**正常现象**,
# 不代表构建失败;catkin 用 `rosrun <pkg> <exec>` 解析 package 可执行文件(见验证 2)。
docker run --rm --platform linux/amd64 --entrypoint /bin/bash kalibr:latest -lc "
  source /opt/ros/noetic/setup.bash &&
  source /catkin_ws/devel/setup.bash &&
  ls /catkin_ws/devel/lib/kalibr/kalibr_calibrate_cameras
"

# 验证 2:用 rosrun 打印 help(确认 Python + Boost + sm/aslam 链路完整)
docker run --rm --platform linux/amd64 --entrypoint /bin/bash kalibr:latest -lc "
  source /opt/ros/noetic/setup.bash &&
  source /catkin_ws/devel/setup.bash &&
  rosrun kalibr kalibr_calibrate_cameras --help | head -30
"
```

预期:验证 1 回显 `/catkin_ws/devel/lib/kalibr/kalibr_calibrate_cameras`(文件存在 = 构建成功)—— **不要用 `which` / `command -v` 验证**:catkin lib 目录不在 `$PATH` 上,这两个命令会"找不到"但**不代表 Kalibr 没装好**,`rosrun` 才是 ROS 1 package 可执行文件的正确解析方式。验证 2 输出 `--bag --topics --models --target ...` 参数说明,且 `--models` 帮助列出 **`pinhole-radtan`、`pinhole-equi`、`pinhole-fov`、`omni-radtan`、`omni-none`、`eucm-none`、`ds-none`**(注意 Kalibr 不支持 OpenCV 12-param rational distortion 模型;下一节说明影响)。

**headless 运行的 GTK / X11 告警(预期,无害)**:验证 2(以及任何 kalibr Python 入口)在**没有 XQuartz / 没有 `DISPLAY`** 时,会在 stderr 打印 `Unable to init server: Could not connect: Connection refused` + `Gdk-CRITICAL ... gdk_cursor_new_for_display: assertion 'GDK_IS_DISPLAY (display)' failed` —— kalibr 启动时 import 了带 GUI 的库,无 X display 时它**告警后继续**,`--help` 仍正常打印,**不是失败**。要消除:跑 §2 的 XQuartz,或在命令尾部加 `2>/dev/null`(仅 smoke test 可这样;实跑标定若要看残差 GUI 仍需 XQuartz)。

### §3.3 实际运行示例(Cam-W ↔ Cam-T extrinsic-only BA)

**模型选择约束**:Kalibr 只支持 `pinhole-radtan`(5-8 param)、`pinhole-equi` 等;**不支持** OpenCV 12-param rational distortion 模型(K1-K6 + P1-P2 + CX/CY/FX/FY)。生产 rig 的工厂内参 dump 用的就是 rational radtan,因此本项目策略:

- **内参不在 Kalibr 里重优化** —— Phase 1a 的 1a.C.intrinsic 用工厂 dump + OpenCV 验证(见 `task_breakdown.md` §1a.C.intrinsic)。
- **Kalibr 仅做 extrinsic** —— 用 `--models pinhole-radtan pinhole-radtan` 跑联合 BA;Kalibr 会同时拟合 5-8 param radtan 作为副产物,**该副产物被丢弃**,**不发布**。published `cam_cam_projection_extrinsic` 只取 Kalibr 输出里的 `T_cn_cnm1` / `baseline`。
- **靶标格式**:Kalibr 原生只支持 **AprilGrid**、棋盘格 (`checkerboard`)、圆点格 (`circlegrid`),**不直接支持 ChArUco**。推荐 `aprilgrid`(噪声鲁棒性最好)。

**靶标 + bag 路径约定均为 R0 之后落地** —— 下面的命令骨架只展示 docker run + flag 形态,具体路径在 R0.5 + capture session SOP 完成后填实:

```bash
# 骨架(占位路径在 capture SOP 完成后替换):
docker run -it --rm \
  --platform linux/amd64 \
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

**Base**: `koide3/gtsam_docker:humble`(上游作者 koide3 维护的中间层,内含 ROS 2 Humble + GTSAM 预构建),最终是 Ubuntu 22.04 + ROS 2 Humble。**ROS 2 distro = Humble + Ubuntu 22.04 已锁定(R0.3(a) closed,2026-05-15)**,Humble 是 DVLC base 的固定目标 —— 不再有 Humble vs Jazzy 的选择,`docker/jazzy/Dockerfile` 不在本项目使用范围。bench DVLC = Humble image + Apple Silicon `linux/amd64` 仿真路径(详 §0 + `../planning/task_breakdown.md` §2 R0.3 状态行;策略已记录,首次 §4.1/§4.2/§4.3 跑通后经验性 closure)。

**Apple Silicon emulation 警告(影响本节所有 `docker build` / `docker run` 命令)**:`koide3/gtsam_docker:humble` 没有 ARM64 manifest(详 §0 核验结果),在 Apple Silicon 上必须通过 Rosetta/QEMU 跑 amd64 仿真。本节所有命令已加 `--platform linux/amd64` —— **不要删**,且不要在 Apple Silicon 上尝试 `--platform linux/arm64`(manifest 不存在,pull 会立刻失败)。Intel macOS 或 Linux x86 主机加该 flag 在 DVLC 当前 amd64-only base 下行为等价(本就是 amd64);**保留 flag 的代价**:若未来上游 DVLC base 增 ARM64 multi-arch 支持,固定 flag 会强制走 amd64 仿真而 mask 掉 native ARM64 路径。该回归由 §8 checklist 的 "§0 ARM64 verification(每次 base image bump 重新核验)" 项控制 —— 重新跑 `docker buildx imagetools inspect`;若发现 ARM64 manifest 已加入,删本节所有 `--platform linux/amd64` flag 让 Docker 自动选 native。性能影响详 §0 "本项目对此的处理"。

**SuperGlue 硬门禁(workflow §8)**:
- ❌ **不要**用 `docker/humble/Dockerfile_with_superglue` 构建。
- ❌ **不要**调用 `find_matches_superglue.py`(注意:**该脚本在两种 Dockerfile 里都被 install 到镜像内** —— CMakeLists.txt 无条件 `install(PROGRAMS scripts/find_matches_superglue.py ...)`。正规 Dockerfile 不带 SuperPoint/SuperGlue 权重和 PyTorch deps,脚本运行时会失败 —— 但**策略上**也禁止尝试调用,以防意外构建出带依赖的镜像版本)。
- ❌ **不要**调用 `initial_guess_auto` —— 该可执行需要 `find_matches_superglue.py` 产生的 `*_matches.json`,等价于 SuperGlue 路径。
- ✅ **使用 `initial_guess_manual`**(交互式或脚本化的 4-6 点 click-to-match),输出同样 RANSAC 估计的 initial guess。

### §4.1 构建

**构建前置:DVLC thirdparty submodules 必须已 checkout。** 上游 DVLC 的 `CMakeLists.txt` 直接从 `thirdparty/Sophus`、`thirdparty/json/include`、`thirdparty/nanoflann/include` 加 include path;这些不是 apt/rosdep 依赖。若 `git submodule status` 行首是 `-`,说明只注册了 submodule、内容未拉取;此时 Docker build context 会很小(约 1-2 MB),`colcon build` 最终会报 `sophus/se3.hpp` 或 `nlohmann/json.hpp` 找不到。

```bash
# 必须三行都不是 "-" 开头;预期为空格或 "+" 开头
git -C direct_visual_lidar_calibration submodule status --recursive

# 若看到 "-" 开头,先拉取 thirdparty 内容再 build
git -C direct_visual_lidar_calibration submodule update --init --recursive

# fail-fast 检查:这三条都必须存在
test -f direct_visual_lidar_calibration/thirdparty/Sophus/sophus/se3.hpp
test -f direct_visual_lidar_calibration/thirdparty/json/include/nlohmann/json.hpp
test -f direct_visual_lidar_calibration/thirdparty/nanoflann/include/nanoflann.hpp
```

```bash
docker build \
  --platform linux/amd64 \
  -t dvlc:humble-2026-05-15 \
  -f direct_visual_lidar_calibration/docker/humble/Dockerfile \
  direct_visual_lidar_calibration/

docker tag dvlc:humble-2026-05-15 dvlc:latest
```

预计耗时(**planning estimate,首次构建后由实测回填**):Linux x86 / Intel macOS native **25-40 分钟**(有 GTSAM/PCL 源码编译先例可参考);Apple Silicon Rosetta/QEMU 仿真 **预期 45-75 分钟**(planning estimate,来自仿真层 amd64 C++ 数值栈一般经验,未实测;首次构建后把实际 wall-clock 写入 cycle archive perf_baseline 以确认或修正)。若构建超过 90 分钟还没完成,见 §7 故障排查的 QEMU/Rosetta 行。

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
docker run --rm --platform linux/amd64 dvlc:latest \
  bash -lc "ros2 pkg executables direct_visual_lidar_calibration"

# 验证 GTSAM / PCL 动态库可见,且 Ceres 静态库已安装
docker run --rm --platform linux/amd64 dvlc:latest \
  bash -lc "
    ldconfig -p | grep -E 'libgtsam|libpcl_common' | head -10
    test -f /usr/local/lib/libceres.a
  "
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

第二条应打印至少各一行 GTSAM / PCL `.so` 路径(libgtsam.so / libpcl_common.so),且 `/usr/local/lib/libceres.a` 存在。Ceres 在当前上游 Dockerfile 路径下以 static library 安装,所以 `ldconfig -p` 不会列出 `libceres.so`;这不代表 Ceres 缺失。

### §4.3 实际运行示例(target-less cross-check)

DVLC 标准 4-stage 流程:`preprocess` → `initial_guess_manual` → `calibrate` → `viewer`。**`initial_guess_auto` 路径已被 SuperGlue 硬门禁阻断,不在本项目流程中**。

**Stage 1 — preprocess**(从 rosbag 抽帧 + 点云 + intrinsic):

```bash
# 路径占位待 capture SOP 填实
docker run -it --rm --platform linux/amd64 \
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
docker run -it --rm --platform linux/amd64 \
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
docker run -it --rm --platform linux/amd64 \
  -v "$(pwd)/runs:/runs" \
  dvlc:latest \
  bash -lc "
    ros2 run direct_visual_lidar_calibration calibrate \
      /runs/dvlc/<run_id>/preprocessed
  "
```

**Stage 4 — viewer**(残差可视化,GUI):

```bash
docker run -it --rm --platform linux/amd64 \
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

**Apple Silicon 注意**:macOS volume mount 经容器运行时的文件转发层(Docker Desktop = osxfs / VirtioFS;OrbStack = VirtioFS),大文件 I/O 比 Linux 原生慢一截。点云 preprocess 在 macOS 上预期慢于 Linux bare-metal(planning estimate ~1.5-2×,未实测;首次跑后回填);OrbStack 的 VirtioFS 一般快于 Docker Desktop osxfs。批跑流程仍然可接受。

---

## §6 镜像版本追踪

每次重建镜像时,**必须**:

1. **打日期 tag**(避免 `:latest` 漂移),如 `kalibr:ros1-noetic-YYYY-MM-DD`。
2. **记录上游 commit + base image + 本地 image SHA digest + 构建时间**,落到 `docs/ops/docker_image_log.csv`。CSV 是 append-only audit 文件 —— **不要**用 `>` 覆写;**必须**用幂等 header 写入 + `>>` 追加:

   ```bash
   LOG=docs/ops/docker_image_log.csv
   EXPECTED_HEADER='image_tag,upstream_repo,upstream_commit,base_image,local_image_id,image_platform,host_platform,built_at_utc,built_by'

   # 幂等 header + schema-safety:文件不存在则创建;若存在但 header 与当前预期不符,
   # 立即 fail closed(防止旧 schema 行 + 新 schema 行混在同一文件)。
   if [ ! -f "$LOG" ]; then
     echo "$EXPECTED_HEADER" > "$LOG"
   else
     ACTUAL_HEADER=$(head -1 "$LOG")
     if [ "$ACTUAL_HEADER" != "$EXPECTED_HEADER" ]; then
       echo "ERROR: $LOG header mismatch." >&2
       echo "  expected: $EXPECTED_HEADER" >&2
       echo "  actual:   $ACTUAL_HEADER" >&2
       echo "  manually migrate or archive the old file before re-running." >&2
       exit 1
     fi
   fi

   # Host platform normalization —— uname -m 与 image manifest 的 platform 字符串
   # 不直接可比(host x86_64 vs image linux/amd64 是同一 arch,字符串不同)。
   # 这里把 host arch 归一化到 Docker 的 manifest 风格,避免假阳性仿真告警。
   case "$(uname -m)" in
     x86_64|amd64)   HOST_PLATFORM=linux/amd64 ;;
     arm64|aarch64) HOST_PLATFORM=linux/arm64 ;;
     *)             HOST_PLATFORM=linux/$(uname -m) ;;
   esac

   # 每次构建后追加(Kalibr)
   KALIBR_SHA=$(git -C kalibr rev-parse HEAD)
   KALIBR_TAG=kalibr:ros1-noetic-$(date -u +%Y-%m-%d)
   KALIBR_IMG_ID=$(docker image inspect --format '{{.Id}}' "$KALIBR_TAG")
   KALIBR_PLATFORM=$(docker image inspect --format '{{.Os}}/{{.Architecture}}' "$KALIBR_TAG")
   BUILT_AT=$(date -u +%Y-%m-%dT%H:%M:%SZ)
   echo "${KALIBR_TAG},ethz-asl/kalibr,${KALIBR_SHA},osrf/ros:noetic-desktop-full,${KALIBR_IMG_ID},${KALIBR_PLATFORM},${HOST_PLATFORM},${BUILT_AT},$(whoami)" >> "$LOG"

   # DVLC
   DVLC_SHA=$(git -C direct_visual_lidar_calibration rev-parse HEAD)
   DVLC_TAG=dvlc:humble-$(date -u +%Y-%m-%d)
   DVLC_IMG_ID=$(docker image inspect --format '{{.Id}}' "$DVLC_TAG")
   DVLC_PLATFORM=$(docker image inspect --format '{{.Os}}/{{.Architecture}}' "$DVLC_TAG")
   echo "${DVLC_TAG},koide3/direct_visual_lidar_calibration,${DVLC_SHA},koide3/gtsam_docker:humble,${DVLC_IMG_ID},${DVLC_PLATFORM},${HOST_PLATFORM},${BUILT_AT},$(whoami)" >> "$LOG"
   ```

   **`image_platform` + `host_platform` 字段的语义(谨慎区分)**:
   - `image_platform`(原 `built_platform`)来自 `docker image inspect --format '{{.Os}}/{{.Architecture}}'`,反映**镜像 manifest 自报的目标平台**。对 Kalibr 与 DVLC 在 Apple Silicon 上,因为 §3/§4 命令都加了 `--platform linux/amd64` 强制,这一定是 `linux/amd64`。
   - `host_platform`(原 `host_arch`,归一化后)来自 `uname -m` 经 case 映射(`x86_64` → `linux/amd64`;`arm64`/`aarch64` → `linux/arm64`),反映**宿主真实平台 manifest 风格字符串**。
   - **两者不一致(`image_platform ≠ host_platform`)**意味着"镜像与宿主平台不一致,**该镜像在该宿主上运行时会经过 Rosetta/QEMU 仿真**";它并不证明本次 `docker build` 本身经过了仿真(build 阶段也可能是从 amd64 registry pull base 再 amd64 layer 编译,本身就是 amd64-native 行为,只是 base image 也是 amd64),也不证明任一未来 `docker run` 一定经过仿真(只是默认会)。如果需要 *run-level* 证据(本次 BA 确实跑在仿真上),应在 BA 包装脚本里独立 log(R0.8 publisher MVP / 标定 wrapper 落地后实现)。
   - **不一致是 Apple Silicon 上 Kalibr / DVLC 两个镜像的正常预期**(Apple Silicon `linux/arm64` host + image `linux/amd64`),不视为告警;**一致**(例如 Linux x86 / Intel macOS 上 both = `linux/amd64`)代表 native 路径,无仿真开销。Audit log 的用途是事后追溯环境上下文,**不**作为"emulation triggered = yes/no"的二态标签。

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

**运行时设置说明**:下表凡提到 "Docker Desktop → Settings → ..." 的行,OrbStack 有对应能力但 UI 路径不同 —— OrbStack 设置项较少,多数 resource 限制由 OrbStack 自动管理(动态内存、磁盘),通常无需手动调;若确需调整,在 OrbStack 设置内按关键词查找。Rosetta-toggle 行是 Docker-Desktop-only(OrbStack Rosetta 默认开启,详 §0)。

| 症状 | 排查点 |
|---|---|
| `docker build` 在 `apt-get install` 阶段挂死 | 网络;在中国大陆需配 registry mirror(Docker Desktop:`~/.docker/daemon.json` 加 `"registry-mirrors": [...]` 后重启;OrbStack:在 OrbStack 设置的 Docker engine config 里加同样的 `registry-mirrors` 键)。 |
| `docker run kalibr:latest ...` 容器立刻退出、命令不执行 | Kalibr Dockerfile 是 shell-form ENTRYPOINT,会吞掉 `<args>`。**必加** `--entrypoint /bin/bash`(详 §3 顶部 entrypoint 警告)。 |
| Kalibr `rosrun` 报 `command not found`(已经加了 `--entrypoint`) | source 顺序错;**必须** `source /opt/ros/noetic/setup.bash` **再** `source /catkin_ws/devel/setup.bash`,顺序不能颠倒。 |
| Kalibr `docker build` 报 `InvalidBaseImagePlatform: ... pulled with platform "linux/amd64", expected "linux/arm64"` | base image 只有 amd64、host 是 arm64。§3.1 build 命令加 `--platform linux/amd64` 后该告警**应消除**;若仍出现说明 flag 没加上。同批次另两条告警(`JSONArgsRecommended` ENTRYPOINT shell-form / `LegacyKeyValueFormat` ENV)来自 Kalibr 上游 Dockerfile,非本项目可改 —— 忽略。详 §3.1 "构建告警"。 |
| DVLC `docker build` 在 `colcon build` 阶段报 `fatal error: sophus/se3.hpp: No such file or directory` 或 `fatal error: nlohmann/json.hpp: No such file or directory` | DVLC 的 git submodules 未 checkout,不是缺 apt 包。先跑 `git -C direct_visual_lidar_calibration submodule status --recursive`;若 `thirdparty/Sophus`、`thirdparty/json`、`thirdparty/nanoflann` 任一行以 `-` 开头,执行 `git -C direct_visual_lidar_calibration submodule update --init --recursive`,再按 §4.1 的三条 `test -f ...` fail-fast 检查确认。 |
| DVLC `ros2 run` 找不到 package | 容器内未 `source /root/ros2_ws/install/setup.bash`;或镜像构建中 colcon build 失败(回看 `docker build` 末尾输出)。 |
| GUI 启不来,X11 报 `cannot open display` | (1) XQuartz 未运行;(2) 未跑 `xhost +localhost`;(3) `DISPLAY=host.docker.internal:0` 没传入 `-e`。三项缺一不可。 |
| volume mount 内容 "看不见" | **Docker Desktop**:Settings → Resources → File Sharing 需包含 `/Users/aaron/Documents`(默认包含,改过路径需手动加)。**OrbStack**:默认共享整个 macOS 文件系统,通常不会触发本问题;若仍看不见,核验 `docker run -v` 路径拼写与宿主绝对路径一致。 |
| DVLC `preprocess` OOM | **Docker Desktop**:Settings → Resources → Memory 调到 ≥ 12 GB(默认 8 GB 对大场景点云不够)。**OrbStack**:内存按需动态分配(不是固定 VM 上限),比 Docker Desktop 少踩"固定 VM cap"这一类 OOM;但动态分配**不消除**宿主物理内存压力 / 容器内存上限 / linker 峰值 / 进程级 OOM 风险。若仍 OOM:查宿主 RAM 压力(关闭其他大内存 app)、OrbStack 设置里的内存上限、以及 GTSAM/PCL linker 阶段峰值内存。 |
| 构建产生大量 `<none>` dangling 镜像 | 定期 `docker image prune -f` 清理;**不要** `docker system prune -af`(会连有 tag 的镜像一起删)。 |
| Apple Silicon 上 DVLC `docker build` 超过 90 分钟仍未完成 / GTSAM 编译卡死 | Rosetta/QEMU 仿真层下 C++ 模板重的代码(GTSAM、Ceres)可能卡死。**OrbStack 用户**:Rosetta 默认开启,本行 Rosetta-toggle 步骤跳过,直接看内存与兜底。**Docker Desktop 用户**:先确认 "Use Rosetta for x86_64/amd64 emulation on Apple Silicon" 设置已开启(Rosetta 比纯 QEMU 快 2-3×);该设置在 UI 中位置随版本变化(常见于 Settings → General,部分版本在 Features in development),搜索 "Rosetta" 定位;未勾选则勾选并重启重试。两种运行时通用兜底:把容器运行时可用内存上调至 ≥ 16 GB(GTSAM linker 阶段 RAM 峰值高;OrbStack 自动管理内存,一般无需手动调,但若宿主物理内存紧张需留足空间)。最终兜底:转去 amd64 Linux bench 构建。 |
| `docker pull koide3/gtsam_docker:humble` 报 `no matching manifest for linux/arm64` | 不要尝试 `--platform linux/arm64` —— 该 manifest 不存在,详 §0 ARM64 核验。改用 `--platform linux/amd64`(本 runbook 所有 DVLC 命令默认已加)。Apple Silicon 走 amd64 仿真(Rosetta if Docker Desktop 设置已启用,否则 QEMU fallback;详 §0 + 上一行 troubleshooting row)。 |
| DVLC 仿真路径下 `calibrate` BA 跑得比 native 慢(planning estimate:1.5-2×;实测以首次 BA 为准) | Rosetta/QEMU 开销;**预期行为,不是 bug**。详 §0 "本项目对此的处理"。若实测显著超出 planning estimate(例如 > 3× 稳态),见 §0 "未来切换路径" build-time / runtime mitigation 分类。`docker_image_log.csv` 的 `image_platform` ≠ `host_platform` 表示该镜像在该宿主上**会**走 amd64 仿真路径(详 §6 字段语义);具体一次 `docker run` 是否经过仿真需在 BA 包装脚本侧独立 log(R0.8 publisher MVP / 标定 wrapper 落地后实现)。 |
| Kalibr / DVLC GUI 操作"卡顿"明显 | XQuartz over Docker 本来不流畅;Apple Silicon Rosetta 仿真路径再叠加一层。XQuartz Preferences → Rendering 可尝试切换 OpenGL renderer;但 `initial_guess_manual` 4-6 点 click 体验本来就足够,卡顿不阻塞功能。 |

---

## §8 状态追踪

每项三态:`[ ]` 未做 · `[~]` 构建成功但 smoke test 未通过(部分完成)· `[x]` 构建 + smoke test 都通过。

- [ ] §0 容器运行时安装就绪(OrbStack 本项目选定;Docker Desktop 备选)—— `docker version` 同时返回 `Client` + `Server`
- [ ] §0 OrbStack commercial license 已由项目负责人确认 / 激活(若用 OrbStack 且属商业用途;详 §0 "License 注意")—— 用 Docker Desktop 则本项不适用,标 `[x]` 跳过
- [ ] §0 ARM64 manifest 核验记录在案(Apple Silicon 必做;`koide3/gtsam_docker:humble` **与** `osrf/ros:noetic-desktop-full` 实测均仅 `linux/amd64`,2026-05-15 已记入本 runbook;每次 base image bump 重新核验一次)
- [ ] §1 容器运行时 daemon 就绪(`docker info` 通过)
- [ ] §2 (可选)XQuartz 安装并 `xhost +localhost` 验证可见(`xhost | grep LOCAL:on`)
- [ ] §3.1 Kalibr 镜像构建成功(tag = `kalibr:ros1-noetic-YYYY-MM-DD`;Apple Silicon 上必须 `--platform linux/amd64`;加 flag 后预期 2 条上游 Dockerfile 告警,详 §3.1 "构建告警")
- [ ] §3.2 Kalibr smoke test 通过(两条 `docker run` 都加 `--platform linux/amd64`,都返回预期)
- [x] §4.1 DVLC thirdparty submodules 已 checkout(`thirdparty/Sophus/sophus/se3.hpp`、`thirdparty/json/include/nlohmann/json.hpp`、`thirdparty/nanoflann/include/nanoflann.hpp` 均存在)
- [x] §4.1 DVLC 镜像构建成功(tag = `dvlc:humble-YYYY-MM-DD`,**不是** with_superglue 变体;Apple Silicon 上必须 `--platform linux/amd64`)
- [x] §4.2 DVLC smoke test 通过(`ros2 pkg executables` + `ldconfig` 都返回预期;两条 `docker run` 都加 `--platform linux/amd64`)
- [x] §6 `docs/ops/docker_image_log.csv` 存在,header 行齐全(含 `image_platform` + `host_platform`,二者都是 manifest 风格字符串如 `linux/amd64` / `linux/arm64`),每个 image 至少一行(image_id + upstream_commit + base_image + 平台字段 均填);header schema 一旦存在,不可静默改 schema(重跑会 fail-closed,见 §6)
- [ ] §6 `THIRD_PARTY_LICENSES.md`(R0 待落)中 Kalibr / DVLC 条目 commit hash 与 csv 一致;若 `THIRD_PARTY_LICENSES.md` 尚不存在,本条仍处 `[ ]` —— 不阻断 §1-§6 标记 `[x]`

全部 12 项 `[x]` 后,本 runbook 视为 **bench 容器 plumbing closure**,可在 [`dependencies.md`](dependencies.md) §7 Gate A 对应行打勾(Kalibr bench 容器构建通过)+ Gate A' 对应行打勾(DVLC bench 构建通过 —— Apple Silicon 仿真路径同样计 closure)。Gate 归属:Kalibr bench 容器 = Gate A(Phase 1a Cam-W↔Cam-T extrinsic);DVLC bench 容器 = Gate A'(Phase 1b cross-check + Phase 3,不阻断 Phase 1a)。`[~]` 状态可记入 phase report 但不计 Gate closure。
