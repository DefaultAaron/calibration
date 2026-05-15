# 车辆 mount survey (vehicle_mount.md)

R0.6 closure 的一部分 —— 记录每只传感器的安装坐标(平移分量)。**旋转分量待补**(由 SN ↔ 实物方向 + REP-103 optical-axis 约定推导,或由 1b cross-cal 估算后回填)。

数据源:[`../front_coor.jpg`](../front_coor.jpg)(前向区,9 个点)+ [`../back_coor.png`](../back_coor.png)(后向区,2 个点 + 1 个未标注雷达占位)。

## 一、坐标系定义

- **原点**:`base_link` = `(纵向参考点 ∩ 车辆中线, y=0, z=0)`,其中 `z=0` 为地面,`y=0` 为车辆纵向中线;**纵向参考点(x=0)的具体几何定义**(车架几何中心 / 后轴中点 / 前轴 / 其他)**待 R0.6(a) 从 CAD 元数据读取**。本表所有坐标解释为 `T_base_link ← sensor` 的平移分量。
- **+x**:车辆前进方向(参 `front_coor.jpg` "车辆前进方向" 红色箭头)。
- **+y**:左侧(**假定 REP-105 右手系**;待 CAD 文件轴向元数据确认,若反则全表 y 取反 —— **R0.6(d) 子项**)。
- **+z**:向上(垂直地面)。
- **单位**:mm。

## 二、Reference point 约定(用户 2026-05-15 锁定)

每只传感器的坐标点指向**该 sensor 的下列几何特征**:

| Sensor 类型 | Reference point |
|---|---|
| 相机(Cam-W / Cam-T / 4 surround) | **镜头中点** (lens midpoint) |
| **Helios 32**(`H32`) | **圆柱中心** (cylinder center) |
| **Bpearl**(`bp`) | **半球中心** (hemisphere center) |
| **M1P** | **表面中心**(median of the midline;"surface center along midline") |
| mmWave 雷达 | (本期不直接标定;CAD 占位但不入表) |

**与 OpenCV 内参的关系**:本表的相机 reference point 是**机械镜头中点**,作为该相机 optical frame(REP-103 `_optical` 子帧)pose 的**平移分量初值 (prior)**。标定优化估计的是 optical frame 的完整 SE(3) pose(平移 + 旋转);K 矩阵的 `cx`/`cy` 是 principal point 在**图像像素坐标**中的位置(2D pixel,**非** 3D 安装点),不参与本表的几何意义。机械中点与 optical center 一般偏几 mm,prior 进 1b cross-cal 后会被优化后的 optical frame 平移替代。

## 三、平移 (`T_base_link ← sensor`) 数值结果

### A. 后向区(`docs/back_coor.png`,**全部 CAD lock**)

| frame_id | x (mm) | y (mm) | z (mm) | Reference point |
|---|---|---|---|---|
| `camera_rear` | -4651.495 | 0.000 | 1017.170 | lens midpoint |
| `sub_lidar_rear`(Bpearl) | -4641.106 | 0.000 | 800.119 | hemisphere center |
| `radar_rear`(毫米波) | (中间体未标注;CAD 显示位于上述两者之间) | — | — | — |

> 后向三件(相机 / Bpearl / 雷达)均处于 `y=0` 车辆中线,匹配 [`../back_pos.jpg`](../back_pos.jpg) 中后向单组配置("广角" / "毫米波" / "后Bpearl")。

### B. 前向区(`docs/front_coor.jpg`,部分 CAD lock + 部分按 Hypothesis C 推断)

**CAD lock(无歧义)**

| frame_id | x (mm) | y (mm) | z (mm) | Reference point |
|---|---|---|---|---|
| `main_lidar` (M1P) | +5568.146 | 0.000 | 1181.766 | 表面中心 midline |
| 前对相机 a(Cam-W 或 Cam-T,**通道分配 pending**) | +5543.948 | -123.965 | 1173.444 | lens midpoint |
| 前对相机 b(Cam-W 或 Cam-T,**通道分配 pending**) | +5544.349 | +125.764 | 1173.218 | lens midpoint |

> 前对相机两点的 y 跨度 ≈ 249.7 mm —— **对应 `baseline_id = 250mm`**(详 [`../planning/calibration_scope.md`](../planning/calibration_scope.md) §一 双基线表);具体 Cam-W vs Cam-T 通道分配等 SN ↔ frame_id 映射(R0.6(c))关闭后定。

**按 Hypothesis C 推断(详 §四)**

| frame_id(working assumption) | x (mm) | y (mm) | z (mm) | Reference point | Sensor 类型 |
|---|---|---|---|---|---|
| `sub_lidar_front_left_up` | +5479.743 | +1254.241 | 1775.280 | hemisphere center | Bpearl |
| `sub_lidar_front_right_up` | +5478.084 | -1254.241 | 1774.691 | hemisphere center | Bpearl |
| `camera_left` | +5478.084 | +1254.241 | 1601.302 | lens midpoint | 侧广角相机 |
| `camera_right` | +5478.084 | -1254.241 | 1601.303 | lens midpoint | 侧广角相机 |
| `sub_lidar_front_left_down` | +5395.918 | +1296.341 | 1588.732 | cylinder center | Helios 32 |
| `sub_lidar_front_right_down` | +5396.124 | -1296.341 | 1589.490 | cylinder center | Helios 32 |

## 四、Hypothesis C — 工作假设(2026-05-15)

前向 6 个 side-region 点的镜像配对分为 3 组(按 z 高度降序):

| 配对 | x | |y| | z | 推断 |
|---|---|---|---|---|
| Pair-Top | ≈5478-5479 | ≈1254 | ≈1775 | 上 Bpearl(roof corner) |
| Pair-Mid | =5478 | ≈1254 | ≈1601 | 侧广角相机(`camera_left`/`_right`,挂在上 Bpearl 正下方的 cab front 面) |
| Pair-Low | ≈5395-5396 | ≈1296 | ≈1589 | 下 Helios 32(under-mirror,稍后(`Δx = -83 mm`)+ 稍宽(`Δy = +42 mm`),与 CLAUDE.md "Helios 32 under left/right mirror" 描述吻合) |

**支持 Hypothesis C 的证据**:
1. TF tree 副 LiDAR 数 = 5 = 2 上 + 2 下 + 1 后,与 Bpearl 数 + Helios 32 数 = 3 + 2 = 5 一致;
2. 用户 reference-point 约定明确列出 `H32`(圆柱中心)与 `bp`(半球中心)两类型 —— 暗示 rig 中**两类都有**;
3. CLAUDE.md 历史记载 Helios 32 在 "under left/right mirror";Pair-Low 的 (x 稍后 + y 稍宽 + z 较低)三轴偏移与 "under-mirror" 几何吻合;
4. `back_pos.jpg` 后向 LiDAR 标签为 "后Bpearl"(半球形,确认 sub_lidar_rear = Bpearl);`front_pos.png` 上部 Bpearl 多次标注(确认上 corner = Bpearl)。

**Hypothesis B(备选)**:Pair-Mid 与 Pair-Low 互换 → 4 全部为 Bpearl + 2 侧广角在最低 z 位。Hypothesis C 优于 B 的关键差异:Pair-Low 的 `x` 比上 Bpearl 偏后 83 mm,这与 "在 cab 前面同一立柱上下排列" 不符,反而与 "挂在 mirror 上(mirror 本身比 cab 前面靠后)" 一致。

**确认手段(R0.7 closure 同步处理)**:
- (a) 拍照对照实物 Helios 32 / Bpearl 外观;
- (b) PDF 手册比对(Helios 32 是 32 线旋转,Bpearl 是半球近场);
- (c) 实物 SN ↔ frame_id 映射(每只 LiDAR SN 写入 `sub_lidar_<position>` 表)。

Hypothesis C 在 R0.7 confirm 前**仅可作 dry-run / initial-optimizer-seed 使用**:可作 1b cross-cal 优化器初值(rotation 仍 pending),但**不进 published_matrix 生产路径**(`lidar.sensor_family` 必须填 `pending`,publisher 拒绝 `sensor_family=pending` 进生产 — 详 [`../planning/calibration_scope.md`](../planning/calibration_scope.md) §二 `cam_to_lidar` / `lidar_to_lidar` schema);不进 Gate 闭合判定;不进 `provenance.sensor_family` 字段。R0.7 confirm 后,符合 family 的 `sub_lidar_*` 矩阵方可发布生产。

## 五、与 CLAUDE.md / `calibration_scope.md` §一 冲突项(R0.7 closure 时统一 sweep)

CAD 数据为 ground truth;以下三处现行文档描述与 CAD 不符,R0.7 confirm 后统一 sweep(CLAUDE.md + scope §一 + README.md,protocol 同 2026-05-14 SG3S→SG8S):

| 冲突项 | 当前 doc 描述 | CAD 实测 |
|---|---|---|
| M1P 安装高度 | "Roof, forward" | z = 1181.766 mm(cab 前下部) |
| `baseline_id=250mm` 位置 | "at roof, co-located with M1P" | 双相机对 z = 1173 mm(同 M1P 高度,但非车顶) |
| 副 LiDAR 型号 | "Helios 32 ×2 under-mirror" | **Hypothesis C**:2 上 Bpearl + 2 Helios 32 + 1 后 Bpearl(R0.7 待 confirm) |

## 六、旋转分量(R0.6(b) 待 closure)

每只 sensor 的 `R_base_link ← sensor` 来源:
1. **相机**:由 SN 映射 + 实物 mounted 朝向(forward/side/rear)+ REP-103 optical-axis 约定(`_optical` 子帧 x→right, y→down, z→forward)推导初值;
2. **LiDAR**:由 sensor 0° 标记 + 安装姿态推导初值;
3. **精化**:由 1b cross-cal 估算后回填(low-confidence prior + refined posterior;Hypothesis C 平移 + 朝向先验先用 0° 偏角占位)。

## 七、R0.6 closure 检查表

| 子项 | 状态(2026-05-15) | 说明 |
|---|---|---|
| (a) `base_link` 纵向参考点几何定义 + CAD 图入档 | 部分 ⏳ | 5 张 CAD 图(`relationship_schema.png` + `front_pos.png` + `front_coor.jpg` + `back_pos.jpg` + `back_coor.png`)已入档;**纵向参考点几何定义仍待确认**(车架中心 / 后轴中点 / 其他)|
| (b) Frame tree 约定锁定 | ✅ | scope §一 "Frame tree 约定";base_link → main_lidar → 所有 perception |
| (c) Reference-point 约定锁定 + 11 sensor 平移数值入档 | ✅ | 本节 §二 + §三 |
| (d) +y 方向(REP-105 vs CAD 元数据)校核 | ⏳ pending | 1 次性 CAD 元数据 lookup |
| (e) 全 rig 范围决策(`TL_subset` vs `full_11_sensor_rig`) | ⏳ pending | 决定 [`../planning/task_breakdown.md`](../planning/task_breakdown.md) §3 1a.L 任务集大小 + §4 1b.X.SubLidar 是否启用 |
| (f) Hypothesis C 副 LiDAR family 拍照 / PDF confirm(与 R0.7 同步) | ⚠️ working assumption | confirm 前仅 dry-run(详 §四 末尾) |
| (g) 旋转分量 | ⏳ pending | SN + 实物朝向推导,或 1b cross-cal 回填 |
| (h) SN ↔ frame_id ↔ baseline_id 映射 | ⏳ pending | 4 相机 + 6 LiDAR 物理 SN 与 frame_id 一一对应 |

**Gate A 语义**(规则定义于 [`../planning/task_breakdown.md`](../planning/task_breakdown.md) §2 R0 表 + 末段 bypass / 跨 Gate 借用规则):R0.6 属 Gate A,完整 closure 要求 (a)-(h) 全 ✅;在此之前,1a execution 由 §2 Gate A 规则**阻断**(可一次性 `runs/_review/.gate_override` + `bypass_log.csv` 绕过,与其他 Gate A 项一致)。本节当前数据(frame tree + reference-point + 11 平移)是 R0.6 partial-closure 工作存档与初始 prior,**不解锁 1a gate**。
