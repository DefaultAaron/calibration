# 标定项目初始范围 (calibration_scope.md)

种子计划文档。本项目为 `../traffic-light/` 自动驾驶感知栈的多传感器标定流水线,目标是从初始静态标定打通到运动标定与维护性重标定,**全程采用成熟开源标定工具的集成与封装,不从零造轮子**。

> 所有传感器硬件、同步、标定档归档、freshness 规则的**唯一权威**是 [`../traffic-light/docs/data/r2_data_collection_sop.md`](../../../traffic-light/docs/data/r2_data_collection_sop.md)(下称 R2 SOP)。本文档发现任何与 R2 SOP 不符之处,**以 R2 SOP 为准**,并提交修订 PR 同步本文档。

## 一、传感器配置

**权威源**:相机/LiDAR 详规以 [`docs/hardware/`](../hardware/) 下的产品手册 PDF 为准;同步、采集、freshness、归档规则以 [`../../../traffic-light/docs/data/r2_data_collection_sop.md`](../../../traffic-light/docs/data/r2_data_collection_sop.md) 为准。本节为运营摘要,**不替代源文档**。

### 异构双相机(必须分别标定,**禁止**作为 stereo 测距对)

| 通道 | 模组型号 | 传感器 / ISP | 分辨率 | 像元 | 曝光特性 | 水平 FOV(R2 SOP) | 输出 / 接口 | 外形 / 防护 |
|---|---|---|---|---|---|---|---|---|
| **Cam-W**(wide) | 森云 SG3S-ISX031C-GMSL2F | Sony ISX031 + built-in ISP | 1920×1536(≈2.95 MP) @ 30 fps | 3.0 µm | HDR + **LFM** | ~38° | YUV422@8bit / GMSL2(Max96717F,3 Gbps)/ Fakra Z | 25×25×18.6 mm,<50 g,IP67,-40~85°C |
| **Cam-T**(tele) | 森云 SG8S-AR0820C-5300-G2A | OnSemi AR0820 + GW5300 ISP | 3840×2160(≈8.3 MP) @ 30 fps | 2.1 µm | HDR only(**no LFM**) | ~10° | YUV422@8bit / GMSL2(Max9295A,6 Gbps)/ Fakra Z | 30×30×22.57 mm,<80 g,IP67,-40~85°C |

**角色**:Cam-W 主感知通道(路口横向 / 龙门两侧 / 近中距 TL / PWM-LED 安全关键);Cam-T 远距增强(80 m+ pixel-on-target 优势 ~7×),视场是 Cam-W 中心 cone 的真子集。

**遗留标签**:2026-05-12 之前归档 session 使用 `Cam-N` 旧标签 —— metadata reader 必须保留 `Cam-N → Cam-W` legacy alias。新 session 一律 `Cam-W` / `Cam-T`。

#### 工厂内参(关键运营事实)

两款相机均支持**出厂存储内参**(详 SG3S 数据手册 p.3、SG8S 数据手册 p.3:"摄像头可以存储摄像头内参,如需获取内参读取方法,请在下单前备注清晰")。读取方法由厂家(森云)提供,需在订货时备注。

**对 Phase 1 的影响(重要)**:相机内参子问题的**主路径不是从零标定**,而是:

```
[Step 1] 读取每只相机的厂家出厂内参 → 持久化到本仓 archive(`runs/<sub_problem>/factory_intrinsics/<camera_serial>.yaml`)
[Step 2] 用 ChArUco / 棋盘共视靶在本项目测试场拍数据 → 用厂家内参做重投影 → 计算残差
[Step 3] 残差通过项目阈值(§三 Phase 1 决策规则) → 直接采纳厂家内参,标 `intrinsic_source = vendor_factory`
[Step 4] 残差不通过 → 诊断(运输损伤?镜头干预?厂家批次问题?)→ 升级用户;只在确认必要后才走本项目重标定
```

OSS 工具(OpenCV / Kalibr / camodocal / ROS `camera_calibration`)在 Phase 1 的主用途变为**验证器**而非**主估计器**;主估计器路径只在工厂内参验证失败时启用。

**对 R0 的影响**:Round 0 的第一个跑通任务不再是"从零标定 Cam-W 内参",改为:
- 与厂家(森云)对齐工厂内参读取方法(I2C / SDK / 工具命令)
- 实跑读取 → 持久化 → 验证流水线一次,产出第一份工件
- 该流水线打通后,所有其他子问题(cam-cam 外参、cam-LiDAR 外参)就有了已知良好的内参可用

#### 镜头型号 / FOV 开放问题(R0 必须 closure)

公开数据手册显示 SG3S 与 SG8S 各有多种镜头变体:

| 型号 | SG3S(Cam-W)变体 水平 FOV | SG8S(Cam-T)变体 水平 FOV |
|---|---|---|
| 候选 | 30° / 60° / 100° / 118° / 196° | 30° / 60° / 120° |
| 焦距(对应) | 10.96 / 5.8 / 3.55 / 3 / 1.51 mm | 15.3 / 7.87 / 4.01 mm |
| 最大光学畸变 | -2.5 / -21 / -58 / -92 / -155 % | -2.7 / -14 / -57.9 % |

但 R2 SOP §2.1 标注 Cam-W ~38° 和 Cam-T ~10° —— **均不与公开变体精确吻合**。可能原因:(a) 我们持有定制镜头 SKU;(b) R2 SOP 的 FOV 标注为近似值;(c) 实际镜头与 SOP 不一致。

**对标定模型的影响**:畸变 < 30% → pinhole + radtan(OpenCV 标准);> 50% → fisheye / equidistant(OpenCV `fisheye` 或 Kalibr `omni`);> 100% → 严重广角变体,需专用模型。**FOV 不锁定 → 标定模型不能锁定 → 工厂内参的存储格式可能也不一样**。

**R0 必查**:核对实物相机模组的完整型号后缀(H30X / H60FA / H100F1A / H120UA / H190XA 对应 Cam-W;H30YA / H60SA / H120YA 对应 Cam-T),把结果写入本节并同步至 R2 SOP §2.1 修订。

#### 同步与采集
- **PTP 同步**:可用 GMSL 采集卡 CCG3-4H/8H 完成 PTP 授时,与 LiDAR PTP 域同步。
- **外触发 / 帧同步**:相机支持 frame sync(MFP7 控制),用于硬同步多相机。
- **PoC 供电**:9~16 V over-coax(POC),Cam-W <200 mA、Cam-T <400 mA @ 12 VDC。

### 双基线 × 双安装位置(车队两类车型)

`baseline_id ∈ {50mm, 250mm}` —— 两套水平基线对应**不同车型 + 不同安装高度**。**每个 published matrix 必须显式打 `baseline_id`**(关联到具体车辆 / 安装位);**例外**:factory intrinsic archive 不打 `baseline_id`,因为厂家内参与车辆 / 安装无关 —— 详 §二 schema A 分支。

| `baseline_id` | 水平基线 | 安装位置 | 标定操作影响 |
|---|---|---|---|
| `50mm` | ~50 mm+ | **车头牌照下方** | 低位 → 距地面近;振动通过悬挂传入;标定靶可放低 + 近;清洁度需关注(雨/泥/盐霜);Cam-T 与 Cam-W 共享相同结构基座 |
| `250mm` | ~250 mm+ | **车顶**(LiDAR M1P 同位置区) | 高位 → 风载 / 车顶柔性;标定靶需放高 + 远 + 大;与 M1P 物理相邻,有利于 cam ↔ M1P 标定;车顶振动模态 ≠ 牌照位 |

归档契约与 schema 分支(含 factory-archive 例外)详 §二。

### LiDAR 三联(M1P 主前向 + Helios 32 双盲区)

车队配置:**1 × M1P + 2 × Helios 32 = 3 LiDARs / 车**。

| LiDAR | 型号 / 厂商 | 安装位置 | 类型 | 范围 | FOV(水平 × 垂直) | 角分辨率 | 帧率 | 时序同步 |
|---|---|---|---|---|---|---|---|---|
| **M1P** | RoboSense RS-LiDAR-M1P | 车顶前向 | MEMS 固态 | 0.5 m ~ 200 m(180 m @ 10% NIST) | **120°**(-60°~+60°) × **25°**(-12.5°~+12.5°) | 0.2°(均值,H 和 V) | 10 Hz | PTP / GPS,1000Base-T1 |
| **Helios-L** | RoboSense Helios 32 | 左后视镜下方(盲区) | 32 线机械旋转 | 厂商规格(详 PDF) | 360° × 厂商规格 | 厂商规格 | 10 Hz | PTP / GPS |
| **Helios-R** | RoboSense Helios 32 | 右后视镜下方(盲区) | 32 线机械旋转 | 同 Helios-L | 360° × 厂商规格 | 厂商规格 | 10 Hz | PTP / GPS |

LiDAR 角色(继承自 R2 SOP §2.2 现实预期):**不**假设每盏灯 3D bbox 可直接给出。主作用:
1. **M1P** —— 主前向 3D 真值通道(龙门/立柱位置 → 距离 GT 代理;TL 背景几何;深度融合)。
2. **Helios-L / Helios-R** —— 侧 / 后盲区覆盖(主用途是路口横向 / 转弯检测的几何先验,**不**直接用于 TL 检测路径);本项目仍需标定其与车体 + 与 M1P 的相对位姿,以备 R3 横向 TL / barrier fusion 使用。

LiDAR 锁定后,本节具体参数(尤其 Helios 32 的 FOV / 分辨率)需从 PDF 手册精确填入并把 `lidar_id` 模式确定(序列号 vs 出厂 ID)。

### 同步(PTP,与 R2 SOP §2.3 完全对齐)

PTP(IEEE 1588)服务器 + 相机外触发,3 个 LiDAR 跑同一 PTP 域。所有时间戳从同一 epoch 走,漂移目标 **< 1 ms**。

| 漂移 | 状态 | 处置 |
|---|---|---|
| 目标态 | `< 1 ms` | 正常 |
| 单帧 `> 5 ms` | warn | bag 写入 `sync_warn=1` |
| 连续 `> 100 ms` | unusable | session 标 `unusable_for_training`,仅留 replay raw |

时序对齐验证(跑动目标互相关)与 PTP 监控是**第一级标定子问题**,与空间外参同等重要。

## 二、与 R2 SOP §2.4 完全对齐的标定档发布契约

| 类型 | 主路径 / 方法 | 月度节奏含义 | 本项目主负责 |
|---|---|---|---|
| 内参(每相机) | **主**:厂家工厂内参读取 + 月度本项目重新验证(ChArUco / 棋盘);**备**:验证失败时走 OpenCV / Kalibr / camodocal 重标定 | "月度"=月度**重新验证**(对 `vendor_factory` 分支);月度**重新标定**(对 `project_recal` 分支)。详 §二 schema 分支 | ✅ |
| 相机-相机外参(per-baseline) | 共视棋盘格 / ChArUco | 月度估算;两套基线(50mm / 250mm)各自一份 | ✅ |
| 相机-LiDAR 外参(target-based,**首次发布**) | 反光板 / AprilTag 反光靶 | 月度估算 | ✅ |
| 相机-LiDAR 外参(target-less,**仅复核**) | NID 互信息(`direct_visual_lidar_calibration`) | 月度对比 target-based baseline 是否漂移;**不**作首次发布来源 | ✅ |
| 时序对齐验证 | 跑动目标互相关 | 每次出车一次(5 分钟段) | ✅(工具 + 流程,日常自检由车队执行) |
| Reprojection RMS 自检 | 共视靶残差 | 每次出车前;**> 2 px 拒绝出车** | ✅(自检脚本) |

**发布路径(强约束,严禁偏离)**:

- 标定输出**最终归档**为 `runs/_camera_calib_<baseline>mm.yaml`(注:`runs/` 在 traffic-light 仓内,本项目按 R2 SOP 推送到该位置;具体协议见 §五 集成契约)。
- 每个 traffic-light session 起点写入 `calib/<session_id>.yaml`,**冻结**指向当时的 baseline 标定档。
- **重处理永远引用 session 冻结档,严禁引用"全局最新"**。
- Freshness:age > 30 天 OR pre-drive RMS > 2 px → 该 session calib 标 `stale=true`;fusion 评测降权。

**Schema 分两种工件类型**(必填字段依条件而定):

### A. Factory intrinsic archive(只读快照,coefficients 永不"过期")

`intrinsic_source = vendor_factory` 时的存档,**不归入 published matrix 路径**(它本身不直接送 traffic-light),只作本仓 archive + 验证回溯证据。路径:`<calibration-repo>/runs/intrinsic/factory_intrinsics/<camera_serial>.yaml`。

```yaml
artifact_kind:               factory_intrinsic_archive
sensor:                      {channel: Cam-W | Cam-T, serial: <...>, lens_variant: <part_number_suffix>}
intrinsic_source:            vendor_factory
factory_calibration_date:    <vendor 工厂校准日期,ISO 8601>
factory_doc_ref:             <vendor 校准证书 ID / 文档号>
read_at:                     <本项目读取时间,ISO 8601>
read_method:                 <I2C | SDK | tool_cmd 描述>
coefficients:                {<标准内参 + 畸变模型,按工厂格式>}
provenance:                  {calibration_repo_commit, vendor_supplied}
# 注:不含 baseline_id / calib_session / freshness_until —— 工厂内参与车辆安装无关,
# 也不按 R2 SOP 月度节奏过期(详 §B 验证档)。
```

### B. Published matrix(可送 traffic-light 的工件)

通用必填:

```yaml
matrix_id:          <UUID 或 timestamp-baseline 派生>
matrix_kind:        intrinsic | cam_cam_projection_extrinsic | cam_to_lidar | lidar_to_lidar | time_offset
baseline_id:        50mm | 250mm                # 关联到具体车辆 / 安装位
captured_at:        <ISO 8601>                  # 标定 / 验证发生时间
calib_session:      <采集 session_id>
oss_tool:           {name, version, commit}
residuals:          {<schema 见 §四>}
provenance:         {calibration_repo_commit, vendored_tool_commit | factory_doc_ref}
```

`matrix_kind = intrinsic` 时,**两条来源分支**:

| `intrinsic_source` | 附加必填 | Freshness 字段 | 含义 |
|---|---|---|---|
| `vendor_factory` | `archive_ref: <factory archive 文件路径 / matrix_id>`,`validated_at: <本项目验证时间>` | `validation_freshness_until: <validated_at + 30d>` | 系数来自厂家(不过期),但**本项目验证证书每 30 天到期** —— 到期则重做验证(不重读厂家系数);验证失败才走 fallback recalibration |
| `project_recal` | `recal_reason: <validation_failed \| lens_intervention \| ...>` | `freshness_until: <captured_at + 30d>` | 系数由本项目估计,coefficients + validation 同步到期 |

其他 `matrix_kind` 使用单字段 `freshness_until: <captured_at + 30d>`(coefficients + validation 同步)。

`matrix_kind` 设备 ID 必填表:

| kind | 必填的设备 ID | 备注 |
|---|---|---|
| `intrinsic` | **正好一个** sensor_id —— `sensor: {channel: Cam-W \| Cam-T, serial}` | 不要求其他通道或 LiDAR 字段 |
| `cam_cam_projection_extrinsic` | `camera_w: {serial}`, `camera_t: {serial}`, `usage_contract: projection_only`, `forbidden_downstream: [disparity_computation, depth_from_stereo, rectified_pair_baseline]`, `translation_serializable: false` | 不要求 lidar_id;**禁** `cam_to_cam` 通用 kind(anti-stereo 契约,详 [`workflow_v1.md`](workflow_v1.md) §11);schema validator 缺 `usage_contract` → 拒发布 |
| `cam_to_lidar` | `camera: {channel, serial}`, `lidar: {model: M1P\|Helios-L\|Helios-R, serial}` | LiDAR 锁定**前** `serial` 可填 `pending`,但 `model` 必须确切,且矩阵不进生产路径 |
| `lidar_to_lidar` | `lidar_a: {...}`, `lidar_b: {...}` | 两个 LiDAR 都填 |
| `time_offset` | 参与同步的传感器 ID 列表 | offset 单位 ns;参考通道明确标 |

**禁止占位 `unknown` 或空字符串作通过手段**:无关字段直接**省略**该 key;相关字段未确定 → 矩阵**不予发布**。`lidar.serial: pending` 是唯一允许的命名占位(仅 pre-LiDAR-lock 工具链试跑用)。

**R2 SOP §2.4 "月度"语义解读(消歧)**:R2 SOP 写"内参每月一次 + 镜头干预后",对应本项目语义是:
- `vendor_factory` 分支:每月一次 **重新验证**(不重读厂家系数)→ 更新 `validated_at` + `validation_freshness_until` → 通过则同档继续用 / 失败则触发 fallback recalibration。
- `project_recal` 分支:每月一次 **重新标定**(重估 coefficients)+ 同步更新 `freshness_until`。
- 任何 `intrinsic` 矩阵 `freshness_until` 或 `validation_freshness_until` 到期 → 该 session 该 baseline 的 calib 自动 `stale=true`,fusion 评测降权(对齐 R2 SOP §2.4)。

## 三、阶段划分与子问题(基于上述硬件 / 契约)

### Phase 1 — Static / Initial Calibration(静态初始标定)

**工程目标**:车辆出厂 / 改装后、月度维护时,产出一份满足 freshness 与契约的 per-baseline 标定档。

| 子问题 | 主路径 | OSS 候选(走 `oss-tool-vetter` 三方并行调研锁定) |
|---|---|---|
| **Cam-W 内参**(主路径:厂家工厂内参 + 验证) | 1. 用厂家方法读取出厂内参 → archive;2. 用 ChArUco 共视靶在本项目场地复测 → 重投影残差验证;3. 通过则采纳并标 `intrinsic_source=vendor_factory`;4. 不通过才进入备路径(下一行) | **验证**:OpenCV `solvePnPRansac` + 自研残差脚本。**重标定备路径**:OpenCV `cv2.calibrateCamera`;Kalibr `kalibr_calibrate_cameras`;ROS `camera_calibration`;`camodocal`(畸变 > 50% 时) |
| **Cam-T 内参**(同上) | 同上;**注意** Cam-T 无 LFM —— 夜间 PWM-LED 标定靶不可靠,**只在白天 / 室内连续光源下做验证或重标定** | 同上;高分辨率(3840×2160)需 ChArUco 角点检测调参 |
| **Cam-W ↔ Cam-T 外参(per-baseline,**非** stereo)** | 用厂家内参 + 共视靶(本项目场地)估外参;主用途是 Cam-T → Cam-W 像素投影对齐 + fusion ROI mask + co-labeling QA | Kalibr 多相机模式;`camodocal`。**禁用** stereo 测距(R2 SOP L339:异构 + ≤25 cm + 远距 stereo 不可靠)。评估**必须**在 Cam-T cone ⊂ Cam-W 中心重叠区内做 |
| **Cam-W ↔ M1P 外参**(主前向 cam ↔ LiDAR,关键路径) | 基于反光板 / AprilTag 反光靶,前向共视区域采集 | Autoware `extrinsic_calibration_manager`、`lidar_camera_calibrator`(基于靶);`direct_visual_lidar_calibration`(target-less)作为复核;`apriltag_ros` 做靶检测 |
| **Cam-T ↔ M1P 外参** | 同上,但靶需远 / 大以填满 Cam-T 10° 视场 | 同上 |
| **Cam-W ↔ Helios-L / Helios-R 外参** | Helios 是侧后盲区 LiDAR,与前向相机重叠极少;主目的是**车体框架对齐**而非 fusion。可用 (a) 车顶平台已知靶 + 车上标记 / (b) 车体 CAD 先验 + 局部精修 | Autoware `extrinsic_calibration_manager`(支持多 LiDAR);`direct_visual_lidar_calibration` 在拐角处少量共视点上 |
| **M1P ↔ Helios-L / Helios-R 外参(LiDAR-LiDAR)** | 主前向 ↔ 侧盲区,在车体接口处少量共视 + 多次车体姿态 / 标定靶切换。**Phase 1 优先级低**,可推迟到 R3 横向 fusion 需要时 | ICP / NDT(Open3D、`small_gicp`);Autoware multi-LiDAR;`lidar_align`(若有 IMU) |
| **相机 ↔ LiDAR 外参(无靶 / target-less,**仅复核 / 维护用,不做首次发布**)** | 仅作为 **(a)** 月度维护性 recheck:对比静态 target-based baseline 是否漂移;**(b)** Phase 3 维护性重标定的辅助路径(R2 SOP §2.4 月度)。**禁止**作为某一 baseline 的首次 published matrix 来源 —— 该路径必须由 target-based(上两行)初次确立 | `direct_visual_lidar_calibration`(koide3,NID 互信息) |
| **时序对齐验证(PTP 之外的软对齐)** | LiDAR 点时戳 ↔ 相机帧时戳的互相关,每次出车 5 分钟段必跑(R2 SOP §2.4) | 自研脚本调用 OSS 时间互相关库;若有 IMU,Kalibr IMU-camera 估 time offset |

#### Phase 1 决策规则(操作性版本,R0 试跑后定稿)

**通用前置**:每次标定输出必须包含 `residuals.json` 完整 schema(见 §四);**任一字段缺失 → 矩阵不予发布**。

| 规则 | 阈值草案(需 R0 验证) | 防 gaming 措施 |
|---|---|---|
| **Cam-W 内参** | 平均重投影误差 < 0.5 px @ 1920×1536 native,**train/holdout 各自报告**,holdout RMS 不得超过 train RMS 的 1.5× | 必须按 ChArUco 角点逐位置分布报告;不接受单一 mean |
| **Cam-T 内参** | 平均重投影误差 < 0.5 px @ 3840×2160 native,同上 train/holdout 规则 | 同上;额外要求标定靶覆盖到达视场边缘 ≥ 80% |
| **Cam-W ↔ Cam-T 外参** | 在 Cam-T cone ⊂ Cam-W 中心重叠区内,跨视投影像素误差 < 1 px(中位)和 < 3 px(95 分位) | **必须**在 fusion 真实 ROI 内评估;不接受边缘外推或单一 mean |
| **相机 ↔ LiDAR 外参** | LiDAR 点投影到 Cam-W 图像的中位像素误差 < 2 px(目标距 5–30 m 内的靶) | Cam-W 为主投影评估通道(对齐 R2 SOP §295);误差按距离分段报告 |
| **PTP / 时序对齐** | 跑动目标互相关时延 < 30 ms;PTP 漂移 P99 < 1 ms | 全段 sync_log.csv 必填;不接受抽样 |
| **Pre-drive RMS 自检** | 共视靶 RMS < 2 px(R2 SOP `> 2 px 拒绝出车`) | 自检脚本输出必须二态(go/no-go),不接受人工判断 |

任意一项不满足 → 不发布矩阵,记入 evidence,排查根因。

### Phase 2 — Motion / Online Calibration(运动 / 在线标定)

**工程目标**:行驶过程中补偿振动 / 温度 / 形变带来的小幅外参漂移。**Phase 2 拆分进入条件**(对齐 [`task_breakdown.md`](task_breakdown.md) §1 1a/1b gating split):

- **Phase 2.1(basis driving segment 冻结)进入条件**:1a 完成即可。不要求 1b cross-cal,不要求 LiDAR 真值的下游投影非回归判据(因为没有 cam↔LiDAR baseline)。basis 段只录,不评。
- **Phase 2.2-2.4(OCaMo 部署 + drift threshold 校准 + tier dry run)进入条件**:1a 完成 **AND 至少一组 `1b.X.M1P` 完成**(详 [`task_breakdown.md`](task_breakdown.md) §5)。此时(且仅此时)才能用 (a) 残差时间序列 P99 不发散、(b) 与静态基线相比 LiDAR → Cam-W 下游投影误差不变差、(c) 触发 / 收敛步数有界 三条量化"在线标定有效"。
- **Degraded-mode 规则**:1b 全空 → Phase 2.1 可进入,2.2-2.4 暂缓;OCaMo 不部署;系统在 camera-only + LiDAR-only 模式运行;Tier 1-2 routing 不可用,触发器降级到 Tier 3 全重标定路径(详 task_breakdown §4 "Phase 3 reduced capability without 1b")。

**禁止**用 1b 完成度作为 Phase 2 进入的 ALL-OR-NOTHING 门禁 —— 1a 完成 + Phase 2.1 是基础保障;1b.X.M1P 增量解锁 2.2-2.4 子能力。

#### Phase 2 候选工具(R0 之后再调研)

| 子问题 | 候选 |
|---|---|
| 相机 ↔ LiDAR 在线优化 | `direct_visual_lidar_calibration` 在线模式;Autoware online calibrators |
| 外参漂移检测 | Autoware `extrinsic_calibration_validator` 思路 + 本项目自研 residual 时序监控 |
| Hand-eye / IMU-camera | Kalibr `imu-camera`(若车队 IMU 接入标定流) |

#### Phase 2 决策规则(占位,**禁止在 Phase 1 完成前定稿**)

- 残差下降阈值:TBD,需基准段实测
- 不回归约束:TBD,需对照静态基线的下游 GT 投影误差
- 收敛步数 / 触发条件:TBD
- 任何"在线提升"声明**必须**伴随下游投影误差不变差的证据;**禁止**仅凭算法自身目标函数下降下结论

### Phase 3 — Maintenance Recalibration(维护性重标定)

**工程目标**:量产 / 运营阶段的标定健康度监控与重标定触发。R2 SOP §2.4 已给出 freshness 规则(age > 30 天 OR RMS > 2 px = stale),本项目工程化:

- 周期监控:静态基线 vs 在线优化结果残差差
- 触发条件:freshness 失效、机械事件(碰撞 / 重装)、计划性维护
- 回流通道:新矩阵 → §二 schema 验证 → §五 集成契约推送 → traffic-light 侧 GT 失效 / 重算策略评估
- **决策规则**:R0 不定;Phase 1/2 跑通后实跑数据定稿,**禁止**在缺数据时凭直觉填阈值

## 四、工件目录约定(可执行细节)

每次标定运行生成 `runs/<sub_problem>/<run_id>/`,内容**全部必填**:

- `inputs.yaml` —— 传感器配置(对齐 §一)、靶规格、采集 session、OSS 工具版本 + commit
- `<matrix_kind>.yaml` —— 按 §二 schema,所有必填字段不可空
- `residuals.json` —— **canonical schema 由 [`workflow_v1.md`](workflow_v1.md) §7 单一定义**(angular + normalized px 主要指标;`rms_px` 仅作 legacy 字段;`outlier_policy = 3sigma_per_corner` 在 publication 时锁死,任何替代策略需 maintainer + cosigner + 新策略 ID 才允许)。本节不复制 schema 以避免漂移。**任一矩阵的 residuals.json 缺字段 / outlier_policy 不为 `3sigma_per_corner` → 矩阵不予发布**(publisher §12 Step 4 拒绝)。`train_holdout_split` 由各 sub-problem 的决策规则节(§三)单独要求,不在 residuals 主 schema 内。
- `residuals_plots/` —— 角点误差散点 / 时序图 / 距离 binning 直方图
- `SEED.txt`(若 OSS 工具暴露种子)—— **启动时写**,从同目录续跑时不覆盖
- `provenance.yaml` —— 本仓 commit + vendored OSS commit + traffic-light SOP commit(本项目所依赖的契约版本)

详见 [`CLAUDE.md`](../../CLAUDE.md) "Reproducibility plumbing"。

## 五、与 traffic-light 的集成契约

**两条权威路径,任何文档 / 工具不得引入第三条**:

1. **权威 published matrix(可变,逐 baseline 一份)**:`<traffic-light-repo>/runs/_camera_calib_<baseline>mm.yaml`
   - 由 calibration 项目按 R2 SOP §2.4 cadence 推送(具体推送方式 = git PR / 制品库 / 共享盘,R0 与 inference 维护者对齐后写入 [`docs/integration/v0_protocol.md`](../integration/v0_protocol.md))。
   - 同一 baseline 同名文件,**只能整文件原子替换**,不接受字段级 in-place 编辑。
   - 文件 schema 完全等同 §二(generic + per-kind 增量)。
2. **Session-frozen 拷贝(不可变,每 session 一份)**:`<traffic-light-repo>/data/r2/raw/<site>/<session>/calib.yaml`
   - 由 traffic-light 在 session 启动时,把当前 baseline 对应的 published matrix **整文件 copy** 到此处。
   - 此后该 session 的所有重处理 / 评测 **永远引用** 该 frozen 文件,**严禁** 引用 published matrix 或 "latest"。
   - 命名"`calib.yaml`"内容上等价于 R2 SOP §2.4 的"`calib/<session_id>.yaml`"概念,两个表述是**同一文件的两种引用方式**;实操路径是 `data/r2/raw/<site>/<session>/calib.yaml`。

| 方向 | 内容 | 路径 / 协议 |
|---|---|---|
| calibration → traffic-light | 新 published matrix | 推送到 `<traffic-light-repo>/runs/_camera_calib_<baseline>mm.yaml`,schema 严格按 §二 |
| traffic-light → calibration | session 起点冻结 | traffic-light 在 session 开始时把当前 published matrix copy 到 `<traffic-light-repo>/data/r2/raw/<site>/<session>/calib.yaml`,不留可变引用 |
| 双向 | 标定档 stale 告警 | freshness check 在两侧都跑;不一致时以 calibration 项目侧为准 |
| 双向 | 外参变更回流影响 | calibration 发布新 published matrix → traffic-light 评估:(a) 已有 session 的 LiDAR-aided 距离 GT 是否需要重算;(b) 已训模型的评测是否需要重跑。判定与回流策略写入 [`docs/integration/extrinsic_change_protocol.md`](../integration/extrinsic_change_protocol.md)(待写) |

R0 必须先与 traffic-light 侧的 `inference/` 维护者(本人)对齐这两条权威路径的具体执行细节,产出 [`docs/integration/v0_protocol.md`](../integration/v0_protocol.md)。

## 六、Round 0 待解决问题(进入 R1 之前必须 closure)

**R0 closure 清单 single source of truth 在 [`task_breakdown.md`](task_breakdown.md) §2**(11 项 + Gate A/B/C 分类)。本节不再列具体阻断项以避免漂移 —— 任何 R0 项的增减、状态变更都改 task_breakdown 那一张表,**不在本文复制**。

本节仅记**与本 scope 文档强相关**的两类语义提示:

- **第一个跑通的子问题**(operational orientation):推荐从 **Cam-W 工厂内参读取 + 验证流水线**起步(详 §一 工厂内参 + §三 Phase 1)。选这个不是因为它最难,而是因为工厂内参通常已有 → 现实主路径需要先验证,而不是从零标定。打通这条流水线 = §二 schema(`intrinsic_source=vendor_factory`)+ §四 工件 + §五 契约 + 三方并行调研 + 迭代对抗循环的完整端到端跑通。不是 R0 阻断项(不属 Gate A/B/C),但是 R1 进入后的第一推荐路径。
- **靶选型 sanity**:棋盘 vs ChArUco vs AprilTag —— Cam-W LFM 启用下 PWM 标定靶可,Cam-T 无 LFM 仅白天 / 连续光源。建议组合靶(图案 + LiDAR 可见反射)用一次试跑验证。靶尺寸 / 距离需匹配 §一 锁定的镜头 FOV。本条目对应 task_breakdown §2 R0.5,具体硬件采购规格见 [`workflow_v1.md`](workflow_v1.md) §10。

## 七、Round 结构(承袭 traffic-light)

每个 round 走:scope+rules → data freeze → 标定各子问题(主路径 + 备选) → validate → 应用预承诺决策规则 → evidence 评审 → phase report → carry-forward。详见 [`../ops/agent_design.md`](../ops/agent_design.md) 关于三方并行调研 + 迭代对抗循环的实施细节。

R0 产出物预期:本文档定稿 + Round 0 决策清单(§六 八个问题逐一答)+ 第一次 Cam-W 工厂内参读取 + 验证试跑工件 + §五 集成契约 v0。R1 起进入正式 phase 报告。

## 八、风险与开放项

- **CN 场景下的标定环境**:停车场作为 Phase 1 静态场地;LiDAR 远距精度需要更大空间 —— LiDAR 锁定后专项评估。
- **OSS 工具二次开发成本**:`direct_visual_lidar_calibration` 是 C++ + Iridescence GUI,封装为可批跑需要工作量;首版可走 GUI + 结果导出半自动路径,但纳入 OSS-tool 选型表的"封装成本"权重列。
- **Kalibr 链路**:依赖 ROS 1/2 workspace,与 traffic-light 主 venv 隔离 —— 单独 ROS workspace,不污染本仓主 venv。
- **本项目与 traffic-light 的双向耦合**:外参更新 → R2 数据集 GT 回流策略由 §五 表格的 `extrinsic_change_protocol.md` 锁定。
- **Cam-T 标定的实操难点**:8.3 MP + 窄 FOV(SOP ~10°,待 R0 实际镜头型号确认)→ 标定靶必须够大(占满中心)且离镜头距离合适,靶搬运 / 摆位是物理工程问题,不是软件问题 —— 在 R2 SOP §2.4 标定 SOP 细化时补充靶规格。

### License 门禁(硬约束,与 [`../../CLAUDE.md`](../../CLAUDE.md) "License + deployment as a hard pre-selection gate" 一致)

OSS 工具选型必须通过 `oss-tool-vetter` 输出表的 6 个字段(License / Copyleft-risk / Deployment surface / ROS coupling / Maintenance signal / Build complexity),任何下列条件出现 → 候选**前置淘汰**,不进入决策对比池:

- License `unclear`(无 LICENSE 文件 / 含糊声明)
- `AGPL-network-clause`(若无明确豁免路径)
- 不支持 aarch64 + Jetson Orin(若目标部署到车端)
- 仓库 >24 个月无更新且无 active fork

候选短名单(供 R0 参考,选型仍走 vetter):Kalibr (BSD) / OpenCV (Apache-2.0) / Autoware calibrators (Apache-2.0) / `direct_visual_lidar_calibration` (BSD,vetter 需核 LICENSE)。

### Vendoring 边界(与 [`../../CLAUDE.md`](../../CLAUDE.md) "Vendoring policy" 一致)

OSS 工具进入 `<calibration-repo>/<tool>/` 的 fork-and-modify 模式时:

**允许**的本地修改:build glue、format converters、CLI / Python wrappers、deterministic seed 注入、按本项目 residual schema 的钩子、依赖版本对齐 Python / aarch64。

**禁止**(违背 OSS-first 原则):替换核心算法、未文档化改默认超参、增加未文档化功能、移除 / 改写 upstream LICENSE 头。

若本地修改累计偏离过深(主观判断标准:核心 PR diff > 30% 或语义脱离 upstream 主线)→ **考虑换工具,而不是继续 fork**。换工具的判定由 `oss-tool-vetter` 重新跑一轮三方并行调研。
