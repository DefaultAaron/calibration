# 标定项目初始范围 (calibration_scope.md)

种子计划文档。本项目为 `../traffic-light/` 自动驾驶感知栈的多传感器标定流水线,目标是从初始静态标定打通到运动标定与维护性重标定,**全程采用成熟开源标定工具的集成与封装,不从零造轮子**。

> **R2 SOP 权威范围**:同步、采集、freshness、标定档归档、cadence 规则的**唯一权威**是 [`../traffic-light/docs/data/r2_data_collection_sop.md`](../../../traffic-light/docs/data/r2_data_collection_sop.md)(下称 R2 SOP);冲突时以 R2 SOP 为准并提交修订 PR 同步本文档。**例外(2026-05-14 起,直到 SOP §2.1 修订)**:**相机识别(model / 分辨率 / 镜头变体 / LFM 存在性 / 像元)** 由本文档 §一 + `CLAUDE.md` + `docs/hardware/camera/README.md` 三处权威 —— R2 SOP §2.1 已知错误描述 Cam-W 为 SG3S-ISX031C(1920×1536 / 38°),实际生产 rig **当前部署**为两只 SG8S-AR0820C(详 §一);**SG3S 作为支持型号已 2026-05-15 重新登记**(lens H120UA),部署上 rig 与 baseline 归属由 R0.12 决定(详 §一 "已登记相机型号 (registered camera models)")。其他所有内容 R2 SOP 仍然为准。

## 一、传感器配置

**权威源**:相机/LiDAR 详规以 [`docs/hardware/`](../hardware/) 下的产品手册 PDF 为准;同步、采集、freshness、归档规则以 [`../../../traffic-light/docs/data/r2_data_collection_sop.md`](../../../traffic-light/docs/data/r2_data_collection_sop.md) 为准。本节为运营摘要,**不替代源文档**。

### 已登记相机型号 (registered camera models)

**"登记"(registered)** = 本项目认证的支持型号(spec 已纳入本文档 + `docs/hardware/camera/README.md`);**"部署"(deployed)** = 当前生产 rig 实际占用通道的型号;**"标定 scope"(in calibration scope)** = 当前 Phase 1a / 1b 必须产 published_matrix 的通道 —— **三者是正交的状态**(已登记 ⊋ 已部署 ⊋ 标定 scope)。

| 型号 | 传感器 | 分辨率 | 像元 | 曝光 / LFM | 镜头变体 | 部署状态(2026-05-15 update) | Phase 1a 标定 scope |
|---|---|---|---|---|---|---|---|
| 森云 **SG8S-AR0820C-5300-G2A** | OnSemi AR0820 + GW5300 ISP | 3840×2160(≈8.3 MP) @ 30 fps | 2.1 µm | HDR only(**no LFM**) | **H120YA**(实测 ~90° H,工厂 FX≈1906)+ **H60SA**(实测 ~54° H,工厂 FX≈3780) | **已部署 3 通道 / 车** — Cam-W front-wide (H120YA) + Cam-T front-tele (H60SA) + `camera_rear` single-wide rear (H120YA,与 Cam-W 同镜头) | **Cam-W + Cam-T 在 scope**(前对,用户 2026-05-15 确认);**`camera_rear` 不在 scope**(`TL_subset`,R0.6(e) `full_11_sensor_rig` 决策前) |
| 森云 **SG3S-ISX031C-GMSL2F** | Sony ISX031C(sensor-integrated ISP,I2C 0x34) | 1920×1536(≈2.95 MP) @ 30 fps | 3.0 µm | HDR + **LFM** present | **H120UA** — 118° H / 92° V / f/2 / 3 mm / -92% max optical distortion / IP67 / AA(PDF Rev.4 page 4 实测填表) | **已部署 2 通道 / 车**(2026-05-15 用户告知)— `camera_left` (H120UA) + `camera_right` (H120UA) | **不在 scope** — gated by (a) R0.6(e) scope expansion to `full_11_sensor_rig` AND (b) R0.12.1 closure(SG3S calibration readiness;详 [`task_breakdown.md`](task_breakdown.md) §2) |

**5 通道 / 车 deployment 摘要**(post-2026-05-15):

| frame_id | channel 名 | 型号 + 镜头 | mount 位置(详 [`../hardware/vehicle_mount.md`](../hardware/vehicle_mount.md)) | Phase 1a scope? |
|---|---|---|---|---|
| `camera_front_wide_optical` | Cam-W | SG8S H120YA | 前对一只;`baseline_id ∈ {50mm, 250mm}` —— 两类车型分别有 50mm(车头牌照下)+ 250mm(cab 前下)两套前对 mount(详 [`../hardware/vehicle_mount.md`](../hardware/vehicle_mount.md) + 本节后续 "双基线" 表) | ✅ 在 scope(两 baseline 各跑一次) |
| `camera_front_tele_optical` | Cam-T | SG8S H60SA | 前对另一只;`baseline_id ∈ {50mm, 250mm}`(同上,与 Cam-W 同 mount 组件) | ✅ 在 scope(两 baseline 各跑一次) |
| `camera_rear_optical` | `camera_rear` | SG8S H120YA | 后单镜,CAD `(-4651.495, 0, 1017.170)` mm | ❌ 不在 scope(R0.6(e) 前) |
| `camera_left_optical` | `camera_left` | SG3S H120UA | 左单镜(CAD 表中位置 TBD,R0.6(h) SN 映射后填入) | ❌ 不在 scope(R0.6(e) + R0.12.1 前) |
| `camera_right_optical` | `camera_right` | SG3S H120UA | 右单镜(CAD 表中位置 TBD,R0.6(h) SN 映射后填入) | ❌ 不在 scope(R0.6(e) + R0.12.1 前) |

**R0.12 closure 状态(2026-05-15)**:R0.12 = Watchlist 项(`task_breakdown.md` §2 R0.12 行),覆盖 (a) PDF basic spec sweep + (b) 部署决策记录。两个子项现都已 closure(详 [`docs/hardware/camera/README.md`](../hardware/camera/README.md) "R0.12 closure status")。**R0.12 关闭后衍生出 R0.12.1**(SG3S calibration readiness):

- R0.12.1 默认 = Watchlist(non-blocking),因为 Phase 1a 标定 scope = SG8S 前对,SG3S 通道不参与。
- 若 R0.6(e) 决定扩展到 `full_11_sensor_rig`(标定 scope 含 SG3S `camera_left` / `camera_right`)→ R0.12.1 升级为 Gate A,必须 closure 后 SG3S 才进 1a / 1b。
- R0.12.1 sub-items 详 task_breakdown §2 R0.12.1 行 + camera/README.md §"R0.12.1":(a) ISP eWARP-in-flight 状态(SG3S ISP = ISX031 sensor-integrated,**不**用 GW5300,需独立验证);(b) EEPROM factory intrinsic protocol(SG8S `0x51` 不可假设搬用;PDF page 2 硬件配置表只列 ISP 0x34 + Serializer 0x80,**未列 EEPROM**);(c) distortion model class(SG3S 工厂内参格式 / 模型类是否仍 OpenCV `CALIB_RATIONAL_MODEL`);(d) schema channel enum 扩展(详下);(e) 同步 sweep CLAUDE.md / 本节 / hardware_rig_state / frame tree / mount survey。

**对 published_matrix schema 的影响(R0.12.1 closure 前的硬约束)**:

- **`sensor.channel` 枚举尚未扩展** —— §二 published_matrix schema 当前仅承认 `sensor.channel ∈ {Cam-W, Cam-T}`(详 §二 `matrix_kind: intrinsic` 必填表);新增 `camera_rear` / `camera_left` / `camera_right` 三个枚举值是 R0.12.1 sub-item (d) 的产物。**该枚举扩展未发生前**,publisher MVP(R0.8 —— 尚未实现;详 `task_breakdown.md` §2 R0.8 + `workflow_v1.md` §12 Step 1)**必须 enforce** 拒发布任何 `sensor.channel` 不在 {Cam-W, Cam-T} 的矩阵 —— R0.8 publisher MVP 的 schema validator 在 publish gate 上必须 fail-closed 此 enum 校验。
- **SG3S 不可出现在 published_matrix** —— 由于 SG3S 通道(`camera_left` / `camera_right`)对应的 channel 枚举值尚未在 schema 中放行,任何 `lens_variant: H120UA` 或对应 `serial` 的 SG3S 内参 / 外参矩阵将被 publisher 拒绝;这条约束是 schema 强制(不是文档规约),由 publisher MVP 校验,不依赖人工 review。
- **SG8S `camera_rear` 同样受阻** —— `camera_rear` 枚举值也未在 schema 中,所以即便 SG8S H120YA 内参 / 外参在技术上可标定(同 SG8S 工厂内参流程),`camera_rear` 矩阵在 R0.12.1(d) closure 前 publisher MVP 同样拒发布。R0.12.1 因此同时门控两类后/侧相机 publishing(SG8S 后相机 + SG3S 侧相机)。

**Distortion model 锁定的边界**:OpenCV `CALIB_RATIONAL_MODEL`(12-param rational radtan)是 **SG8S 锁定**(R0.1 closure);**SG3S 的模型类未验证**,R0.12.1(c) closure 前不假设与 SG8S 一致。`camera_rear` 因为是 SG8S H120YA,延用 SG8S 模型类。

**Factory intrinsic protocol 锁定的边界**:I2C `0x51` + 2-byte addr + sequential-read 是 **SG8S 锁定**(R0.2 partial closure);**SG3S 的 EEPROM 协议未验证**,R0.12.1(b) closure 前不假设协议搬用。`camera_rear` 因为是 SG8S H120YA,延用 SG8S 协议。

**LFM 规则相机型号条件化**(详 [`docs/hardware/camera/README.md`](../hardware/camera/README.md) "LFM implication"):SG8S 全无 LFM(本节后续 "LFM 影响范围" 仍是 SG8S 三通道 / Cam-W / Cam-T / `camera_rear` 的硬约束);SG3S 含 LFM,但**LFM 不自动放行 PWM 调制光源** —— 调制光源对 SG3S 仅在专项 pilot validation(PWM 频率 / 占空比 / 曝光窗口对角点稳定性 + 曝光一致性的实测)通过后才允许;pilot validation 未做之前,SG3S 与 SG8S 同样按 no-PWM 处理。Mixed-session(含任一 SG8S 通道 + 任一 SG3S 通道)永远遵循 SG8S no-PWM 规则。

### 同型号 + 异镜头双相机(必须分别标定,**禁止**作为 stereo 测距对)

| 通道 | 模组型号 | 传感器 / ISP | 分辨率 | 像元 | 曝光特性 | 镜头变体(实测 H-FOV) | 输出 / 接口 | 外形 / 防护 |
|---|---|---|---|---|---|---|---|---|
| **Cam-W**(wide) | 森云 SG8S-AR0820C-5300-G2A | OnSemi AR0820 + GW5300 ISP | 3840×2160(≈8.3 MP) @ 30 fps | 2.1 µm | HDR only(**no LFM**) | **H120** 镜头(实测 ~90° H,工厂 FX≈1906;镜头名义 120°) | YUV422@8bit / GMSL2(Max9295A,6 Gbps)/ Fakra Z | 30×30×22.57 mm,<80 g,IP67,-40~85°C |
| **Cam-T**(tele) | 森云 SG8S-AR0820C-5300-G2A | OnSemi AR0820 + GW5300 ISP | 3840×2160(≈8.3 MP) @ 30 fps | 2.1 µm | HDR only(**no LFM**) | **H60** 镜头(实测 ~54° H,工厂 FX≈3780;镜头名义 60°) | YUV422@8bit / GMSL2(Max9295A,6 Gbps)/ Fakra Z | 30×30×22.57 mm,<80 g,IP67,-40~85°C |

**关键事实(2026-05-14 更正)**:生产 rig 上**两通道均为 SG8S-AR0820C-5300-G2A**,wide/tele 区别**仅在镜头**(H120 vs H60)。R2 SOP §2.1 历史记录 Cam-W 为 SG3S-ISX031C(1920×1536 / ~38°)+ Cam-T ~10° 是**错误描述**,需提交 SOP 修订;在 SOP 更新前,本节为唯一权威。

**角色**:Cam-W 主感知通道(路口横向 / 龙门两侧 / 近中距 TL);Cam-T 远距增强(视场是 Cam-W 中心 cone 的真子集)。

**LFM 影响范围扩大**:旧 SOP 仅 Cam-T 标注 no LFM;**两通道现在均无 LFM**(AR0820 系列均不带 LED-flicker mitigation)。**所有标定采集**必须用日光 / 真正连续光源;PWM 驱动的 LED 标定靶 / 调制照明对两路相机均不可靠。

**遗留标签**:2026-05-12 之前归档 session 使用 `Cam-N` 旧标签 —— metadata reader 必须保留 `Cam-N → Cam-W` legacy alias。新 session 一律 `Cam-W` / `Cam-T`。

#### 工厂内参(关键运营事实)

两通道均**出厂存储内参**(SG8S 数据手册 p.3:"摄像头可以存储摄像头内参,如需获取内参读取方法,请在下单前备注清晰")。**读取方法已 demonstrate**(2026-05-14):I2C slave `0x51`(EEPROM,与图像传感器主 I2C 地址分开)+ 2-byte 内部地址 pointer + 顺序读。命令模式 `sudo i2ctransfer -y -f <bus> w2@0x51 <addr_hi> <addr_lo> r<n>`。生产 4 只相机的工厂内参 dump 已下载(`calibrations/camera_intrinsic/`,raw `.txt` 格式;待按本节 §二 §A schema 转 YAML 并归档到 `runs/intrinsic/factory_intrinsics/`)。

**畸变模型已锁定**:OpenCV `CALIB_RATIONAL_MODEL`(rational radtan;参数 FX FY CX CY K1 K2 P1 P2 K3 K4 K5 K6,共 12 个)。**不是 fisheye**。4 只相机工厂残差 RMS 均 ≤ 0.012 px。R0.1 的 "畸变模型类未锁定" 问题已解。

**对 Phase 1 的影响(重要)**:相机内参子问题的**主路径不是从零标定**,而是:

```
[Step 1] 读取每只相机的厂家出厂内参 → 持久化到本仓 archive(`runs/intrinsic/factory_intrinsics/<camera_serial>.yaml`)
[Step 2] 用 ChArUco / 棋盘共视靶在本项目测试场拍数据(日光 / 连续光源,no PWM)→ 用厂家内参做重投影 → 计算残差
[Step 3] 残差通过项目阈值(§三 Phase 1 决策规则) → 直接采纳厂家内参,标 `intrinsic_source = vendor_factory`
[Step 4] 残差不通过 → 诊断(运输损伤?镜头干预?厂家批次问题?)→ 升级用户;只在确认必要后才走本项目重标定
```

OSS 工具(OpenCV / Kalibr / camodocal / ROS `camera_calibration`)在 Phase 1 的主用途变为**验证器**而非**主估计器**;主估计器路径只在工厂内参验证失败时启用。

**R0 进展(2026-05-14)**:
- **R0.2 部分 closure**:I2C 读取已 demonstrate(slave `0x51` + 2-byte addr + sequential read,详上节命令模式);4 只生产相机工厂内参已下载到 `calibrations/camera_intrinsic/`。**待 closure**:ISP 是否在输出 YUV 前应用了存储 intrinsics(决定残差解释口径)+ raw `.txt` → 本仓 §二 §A factory_intrinsic_archive YAML schema 的导入脚本。
- **R0.1 部分 closure**:实际生产 rig 为两只同型号 SG8S-AR0820C,镜头变体 H120(Cam-W,实测 ~90° H)+ H60(Cam-T,实测 ~54° H)。畸变模型 = pinhole + rational radtan(OpenCV `CALIB_RATIONAL_MODEL`)。**SOP 中的 SG3S Cam-W / 1920×1536 / 38° 全为错误描述**,待提交 R2 SOP §2.1 修订。

#### 镜头变体参考(SG8S 公开数据手册)

| SG8S 镜头变体 | 水平 FOV 名义 | 焦距 | 最大光学畸变 |
|---|---|---|---|
| H30YA | 30° | 15.3 mm | -2.7 % |
| **H60SA**(本项目 Cam-T) | 60° | 7.87 mm | -14 % |
| **H120YA**(本项目 Cam-W) | 120° | 4.01 mm | -57.9 % |

工厂 FX 实测略低于名义焦距推算值(尤其 H120,本项目 FX≈1906 对应实测 H-FOV ~90° 而非名义 120°);**以工厂存储的 K1-K6 + FX/FY 为准**,名义 FOV 仅作目标尺寸 / 距离规划的初值。

#### 重标定 / Distortion correction 可行性(2026-05-14 research closure)

**问题**:工厂内参不达标 / 镜头干预后,本项目能否重标定并写回相机?

**结论**:两条路径均可行,但风险与成本不同:

**Path A — 外部重标定(always available, recommended fallback)**:
- 用 OpenCV `cv2.calibrateCamera(..., flags=CALIB_RATIONAL_MODEL)` 在本项目场地 ChArUco 共视靶下重估 FX/FY/CX/CY + K1-K6 + P1/P2(12 参,与厂家 dump 同 schema)。
- 输出存为 published_matrix,字段 `intrinsic_source: project_recal` + `recal_reason: <validation_failed | lens_intervention | ...>`(详 §二 §B)。
- 工厂 dump 保留为 archive(`intrinsic_source: vendor_factory`)。
- **下游消费者**(traffic-light inference / undistort 流水线)使用 published_matrix 中的项目重标定值,不再读相机 EEPROM。
- 不依赖厂家服务,无 RMA 风险,完全可控。**这是 §三 Phase 1 fallback 路径(1a.C.W3 / T3)的实际实现**。

**Path B — EEPROM 写回(vendor 服务 or 自研 EEPROM 解码)**:
- 把项目重标定值写回相机 EEPROM(slave `0x51` / 8-bit `0xA2`),让所有下游不经我们项目直接读相机的消费者(若存在)也拿到正确值。
- 数据手册原文:**"如需获取内参读取方法,请在下单前备注清晰"**(订货时备注),意味着读 / 写协议由厂家(`Sales@sensing-world.com`)按订单提供。我们的 4 只相机已经走过这条订单流程(`是否写入:` 字段证明了存储字段就绪)。
- **自研路径**:从 4 只相机的 raw EEPROM dump 反向工程出 layout(字段偏移 + 字节序),写自定义工具直接写回。**风险**:写错 EEPROM 砖相机,无 vendor 兜底;**只在 Path A 不够用、且我们能验证 dump 解码正确性后**才走。
- **R0.2 sub-item (b) 推荐**:先实现 raw `.txt` → §二 §A YAML 的导入(只读路径),不碰写回;若未来需要写回再单独立项。

**ISP eWARP capability(关键追问)**:
- GW5300 ISP 内含 eWARP geometric processor,支持基于 warp map 的 in-flight 畸变校正(可编程,ePTZ,数字标定,延迟 ~1/6 帧;见 [Ridgerun GW5300 V4L2 wiki](https://developer.ridgerun.com/wiki/index.php/GeoSemi_GW5300_ISP_V4L2_Linux_driver))。
- 但 SG8S 数据手册**没有声明 YUV 输出已 dewarp**(产品页只写 "YUV422@8bit",未注 "rectified output")。结合我们 4 只相机 `是否写入:` 字段为空,**最可能状态**:ISP eWARP 处于 dormant,YUV 输出为 raw distorted,**下游必须用存储的 K1-K6 + FX/FY 在软件侧做 undistortion**。
- **验证手段**(R0.2 sub-item (a) closure):在测试场拍一张含直线特征(墙角 / 路面标线 / 棋盘网格)的 YUV 帧,查直线在角点处是否弯曲 → 弯曲则确认 YUV 是 raw,需软件 undistort;直线则 ISP 已经做了 eWARP,内参用法转为校验而非校正。

**对 Phase 1 决策规则的影响(条件式)**:

YUV 像素域与厂家存储的 K/D 系数域**必须先确定一致**才能跑残差判据。ISP eWARP 状态分两类,验证流程不同:

| ISP 状态 | YUV 输出口径 | 1a.C.W2 / 1a.C.T2 验证方法 | 1a.C.intrinsic 通过判据 |
|---|---|---|---|
| `raw_distorted`(最可能,默认假设) | 原始 lens-projected,畸变未校正 | OpenCV `solvePnPRansac` + 厂家 K/D 做正向重投影 → 算 px 残差(就是 §三 Phase 1 表中现写的) | `normalized_px_residual.p95 < 0.5 px @ 3840×2160 native`(详 §三 + canonical schema 见 [`workflow_v1.md`](workflow_v1.md) §7;`angular_residual` 同时报告,但 px 阈值是判据) |
| `isp_dewarped`(若 R0.2 验证发现) | ISP 已用某套 warp map 做了 in-flight dewarp,YUV 是 rectified 域 | 不能直接用厂家 K/D 重投影(那是 raw 域系数)。改用 (a) 直线一致性 / projection-consistency 判据;或 (b) 申请 ISP 内 warp-map 系数(若 vendor 暴露)作 dewarped-domain intrinsics | TBD —— 由 R0.11 决策规则量化定稿;**禁止**在 R0.2(a) closure 之前盲跑 |

**R0.2(a) closure 前置门禁**:1a.C.W2 / T2 任务**不能启动**,直到 ISP 域分类完成(测试场直线特征帧确认弯曲 / 非弯曲 → 写入 `runs/intrinsic/<run_id>/isp_domain.txt` = `raw_distorted | isp_dewarped`)。该字段写入 published_matrix `provenance.isp_output_domain`,供下游消费者(traffic-light undistort 流水线)做正确选择。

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

> ⚠ **本小节(LiDAR 三联表 + 角色描述)stale,queued for R0.7 sweep**(2026-05-15):CAD 实测显示 rig 实际为 1 × M1P + **5 × `sub_lidar_*`**(Hypothesis C 工作假设:2 上 Bpearl + 2 Helios 32 + 1 后 Bpearl);M1P 在 cab 前下部(z ≈ 1182 mm)而非车顶。**权威源**:本节后续 "Frame tree 约定" + [`../hardware/vehicle_mount.md`](../hardware/vehicle_mount.md)。本小节文字将在 R0.7 confirm 后一次性 sweep(同 SG3S→SG8S protocol)。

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

### Frame tree 约定(2026-05-14 CAD survey 锁定)

车端 ROS TF 拓扑(参 [`docs/relationship_schema.png`](../relationship_schema.png) `view_frames` 输出 + [`docs/front_pos.png`](../front_pos.png) + [`docs/back_pos.jpg`](../back_pos.jpg)):

```
base_link                       ← 车体中点(车辆坐标系原点)
└── main_lidar                  ← M1P;rigid offset 来自机械 CAD,非标定估算
    ├── camera_front / _rear / _left / _right(各自带 `_optical` REP-103 子)
    ├── sub_lidar_front_{left,right}_{up,down} / sub_lidar_rear
    └── radar_front / radar_rear
```

**核心约束(本项目所有发布矩阵的 frame_id / parent / child 字段必须服从)**:

- `base_link` = 车辆中点(几何中心 / 后轴中点之一,具体定义由 R0.6 CAD survey 给出);`T_base_link ← main_lidar` 来自机械 CAD,**不**经标定估算(若需要可作零次 fit 校核)。
- `main_lidar` 为所有 perception 传感器的 TF 父帧 —— 每只 sensor 在 TF 树中以 `T_main_lidar ← <sensor>` 表达,TF broadcaster 在车端发布该方向。
- 本项目 `cam_to_lidar` 标定优化得到 `T_cam ← lidar`(图像 px 残差,详 [`workflow_v1.md`](workflow_v1.md) §1 †);published_matrix 持有此优化口径(单一权威),TF broadcaster 取逆得到 TF 树需要的 `T_main_lidar ← cam`。两方向互为同一刚体的可逆视图,**只存一份**(`T_cam_from_lidar`),消费侧按需派生。
- `cam_to_lidar` 矩阵的 `lidar` 字段在 Phase 1b 主路径下 **始终指向 `main_lidar`(M1P)**;Cam ↔ 副 LiDAR(`sub_lidar_*`)走 rig tree 链式派生(`T_cam ← sub_lidar_X = T_cam ← main_lidar @ T_main_lidar ← sub_lidar_X`),不直接标定(详 [`task_breakdown.md`](task_breakdown.md) §4)。

**rig identity 待 closure(R0.7 关联)**:`front_pos.png` / `back_pos.jpg` 中副 LiDAR 标签为 "Bpearl" / "后Bpearl"(RoboSense **Bpearl** = 半球近场 LiDAR,~30 m 量程,上半球全向);**CLAUDE.md 及本节 §一 LiDAR 表当前描述为 "Helios 32"**(32 线旋转,长距)——两者非同型号。R0.7 PDF 手册比对前,§一 LiDAR 表不更新,只在 TF tree 中以 `sub_lidar_*` 占位 frame_id;Bpearl/Helios 真值确认走与 SG3S→SG8S 同等级的 rig-identity 修订流程(见 §一 "关键事实")。

**TL 检测关键路径子集**:`base_link → main_lidar → {camera_front (物理上为 Cam-W + Cam-T 双相机的合称 frame_id 用法),M1P 自身}`。Phase 1a 聚焦此子集;surround 相机(`_rear` / `_left` / `_right`)+ 5 颗副 LiDAR + 2 颗毫米波雷达落入 Phase 1b 或更晚扩展(若纳入项目范围)。范围确认待 R0.6 / R0.7 完成后正式落定;在此之前,scope §一 表保留 Cam-W / Cam-T + M1P + Helios-L/R 的现有内容作"现 TL 子集"权威,本节作"全 rig"补充视图。

**Mount survey 数值**(2026-05-15,详 [`../hardware/vehicle_mount.md`](../hardware/vehicle_mount.md)):11 sensor 的 `T_base_link ← sensor` 平移 + reference-point 约定(camera = lens midpoint;H32 = cylinder center;Bpearl = hemisphere center;M1P = surface center along midline)+ Hypothesis C 副 LiDAR 推断(2 Bpearl + 2 Helios32 + 1 Bpearl)+ R0.6 子项检查表已归档。**Hypothesis C R0.7 confirm 前仅 dry-run**,不进生产 published_matrix(`sensor_family=pending` publisher 拒绝);**三条与 CLAUDE.md / 本节 §一 LiDAR 表的冲突**(M1P "Roof, forward" / 250mm "at roof" / "Helios 32 ×2 only" — CAD 实测均不符)**待 R0.7 sweep**(同 SG3S→SG8S 修订流程)。

### 同步(PTP,与 R2 SOP §2.3 完全对齐)

PTP(IEEE 1588)服务器 + 相机外触发,**rig 中所有 LiDAR**(具体数量取决于 R0.6(e) `TL_subset` vs `full_11_sensor_rig` 决策;详 §一 + Frame tree 约定)跑同一 PTP 域。所有时间戳从同一 epoch 走,漂移目标 **< 1 ms**。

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
sensor:                      {channel: Cam-W | Cam-T, serial: <...>, lens_variant: <part_number_suffix, e.g. H120YA | H60SA>}
intrinsic_source:            vendor_factory
factory_calibration_date:    <vendor 工厂校准日期,ISO 8601>(若 vendor 提供)
factory_doc_ref:             <vendor 校准证书 ID / 文档号>
factory_rms_px:              <float;vendor dump 中 RMS 字段;单位 px>
read_at:                     <本项目读取时间,ISO 8601>
read_method:                 <"i2ctransfer w2@0x51 ..." | "SDK" | "tool_cmd 描述">
raw_dump_sha256:             <raw .txt EEPROM dump 的 SHA-256;link 回 calibrations/camera_intrinsic/<sn>.txt>
coefficients:                {FX, FY, CX, CY, K1, K2, P1, P2, K3, K4, K5, K6}   # OpenCV `CALIB_RATIONAL_MODEL` 12-param;R0.1 closure 后锁定模型类
provenance:                  {calibration_repo_commit, vendor_supplied: true}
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
provenance:         {calibration_repo_commit, vendored_tool_commit | factory_doc_ref,
                     isp_output_domain: raw_distorted | isp_dewarped    # 仅图像域 matrix_kind 必填;详 §一 ISP eWARP
                    }
```

**`provenance.isp_output_domain` 必填规则**(R0.2(a) closure 产物):
- 仅在 `matrix_kind ∈ {intrinsic, cam_cam_projection_extrinsic, cam_to_lidar}`(任何依赖相机 YUV 像素域的矩阵)时**必填**。
- 取值 `raw_distorted | isp_dewarped`,与 `runs/intrinsic/<run_id>/isp_domain.txt` 一致。
- Publisher MVP(R0.8 —— 尚未实现;详 `task_breakdown.md` §2 R0.8 + `workflow_v1.md` §12 Step 1)**必须 enforce** schema validate:任一图像域 matrix 缺该字段或取值非枚举的发布,以及同一相机 / session 内 `isp_output_domain` 不一致的 chain(防止 raw 域内参与 dewarped 域 extrinsic 混用),publisher 都必须 fail-closed 拒绝。R0.8 实现前,任何 published_matrix 的 `provenance.isp_output_domain` 校验都是 R0.8 deliverable 的硬约束,不是已存在的行为。
- 其他 `matrix_kind`(`lidar_to_lidar`, `time_offset`)不要求该字段。

`matrix_kind = intrinsic` 时,**两条来源分支**:

| `intrinsic_source` | 附加必填 | Freshness 字段 | 含义 |
|---|---|---|---|
| `vendor_factory` | `archive_ref: <factory archive 文件路径 / matrix_id>`,`validated_at: <本项目验证时间>` | `validation_freshness_until: <validated_at + 30d>` | 系数来自厂家(不过期),但**本项目验证证书每 30 天到期** —— 到期则重做验证(不重读厂家系数);验证失败才走 fallback recalibration |
| `project_recal` | `recal_reason: <validation_failed \| lens_intervention \| ...>` | `freshness_until: <captured_at + 30d>` | 系数由本项目估计,coefficients + validation 同步到期 |

其他 `matrix_kind` 使用单字段 `freshness_until: <captured_at + 30d>`(coefficients + validation 同步)。

`matrix_kind` 设备 ID 必填表:

| kind | 必填的设备 ID | 备注 |
|---|---|---|
| `intrinsic` | **正好一个** sensor_id —— `sensor: {channel: Cam-W \| Cam-T, serial}` | 不要求其他通道或 LiDAR 字段。**`sensor.channel` 枚举锁定在 `{Cam-W, Cam-T}` —— 不含 `camera_rear` / `camera_left` / `camera_right`**(2026-05-15 deployment 引入但 schema 未扩展)。**Publisher MVP(R0.8)必须 enforce 此枚举校验**(`workflow_v1.md` §12 Step 1 已显式列出 `sensor.channel` enum check 子项):任何 `sensor.channel` 不在锁定集合的矩阵 — 即便是 SG8S 后相机(`camera_rear` H120YA,内参 / 协议 / 模型类与 Cam-W 一致)— 都不可发布,直到 R0.12.1(d) closure 把 enum 扩展为 `{Cam-W, Cam-T, camera_rear, camera_left, camera_right}` 并同步更新 publisher validator + smoke test。详 R0.12.1 sub-item (d)。|
| `cam_cam_projection_extrinsic` | `camera_w: {serial}`, `camera_t: {serial}`, `usage_contract: projection_only`, `forbidden_downstream: [disparity_computation, depth_from_stereo, rectified_pair_baseline]`, `translation_serializable: false` | 不要求 lidar_id;**禁** `cam_to_cam` 通用 kind(anti-stereo 契约,详 [`workflow_v1.md`](workflow_v1.md) §11);schema validator 缺 `usage_contract` → 拒发布。**Anti-stereo + projection-only 规则扩展到所有相机对**(Cam-W ↔ `camera_rear`,`camera_left` ↔ `camera_right`,SG8S × SG3S 跨型号对),不限于当前 Cam-W ↔ Cam-T —— 任何未来相机对 extrinsic 都是 projection-only,不可作为 stereo ranging 路径。新增相机对 kind 需先扩展 schema(R0.12.1(d) + 新对的 `camera_*: {serial}` 必填字段定义),然后 publisher 才允许发布。 |
| `cam_to_lidar` | `camera: {channel, frame_id, serial}`, `lidar: {frame_id: main_lidar, sensor_family: M1P \| pending, serial}`, **`transform_direction: T_cam_from_lidar`(枚举固定值;math 方向)**, **`tf_parent_frame: main_lidar`(TF 树父帧,固定)**, **`tf_child_frame: <camera._optical frame_id>`(REP-103)**, **`matrix: {key: T_cam_from_lidar, value: <4×4>}`** | **本 kind 仅描述 Cam ↔ `main_lidar`(M1P)直接标定的矩阵**;Cam ↔ `sub_lidar_*` 不发布独立 matrix,运行时由 TF tree 组合 `cam_to_lidar(cam, main_lidar)` + `lidar_to_lidar(main_lidar, sub_lidar_*)` 派生(详 [`task_breakdown.md`](task_breakdown.md) §4 1b.X.SubLidar,只产 closure_report 不产新矩阵)。**TF 字段 vs math 字段分离**(2026-05-15 codex 审查引入):`tf_parent_frame` / `tf_child_frame` 描述 TF 树拓扑(broadcaster 在车端就按此方向广播 `T_main_lidar ← cam_optical`);`transform_direction` + matrix 主键名描述 published_matrix 持有的 math 方向(优化口径 `T_cam←lidar`,详 [`workflow_v1.md`](workflow_v1.md) §1 †);二者刚体可逆,broadcaster 发布到 TF 时取逆,published_matrix 只存优化口径单份避免双向漂移。`sensor_family` 独立字段,R0.7 confirm 前可为 `pending`(M1P 本期已确认 `M1P`,基本不会 pending);带 `pending` 的矩阵只能 dry-run,不可发布生产。Publisher(§12 Step 1)拒发布以下任一:`transform_direction ≠ T_cam_from_lidar`、`tf_parent_frame ≠ main_lidar`、`lidar.frame_id ≠ main_lidar`、matrix key 名不匹配、`sensor_family=pending` 进生产路径 |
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
| **Cam-W 内参**(主路径:厂家工厂内参 + 验证) | 1. 用厂家方法读取出厂内参 → archive;2. 用 ChArUco 共视靶在本项目场地复测 → 重投影残差验证;3. 通过则采纳并标 `intrinsic_source=vendor_factory`;4. 不通过才进入备路径(下一行) | **验证**:OpenCV `solvePnPRansac` + 自研残差脚本。**重标定备路径**:OpenCV `cv2.calibrateCamera` w/ `CALIB_RATIONAL_MODEL`(12-param rational radtan,与厂家 dump 同模型类);Kalibr `kalibr_calibrate_cameras`;ROS `camera_calibration`。`camodocal` **默认不启用** —— 仅在 rational radtan 重标定残差不收敛或显示系统性模型不匹配时考虑(R0.1 closure 后:H120 -57.9% 最大畸变在 rational radtan 下工厂 RMS ≤ 0.012 px,模型类充足) |
| **Cam-T 内参**(同上) | 同上;高分辨率(3840×2160)需 ChArUco 角点检测调参 | 同上 |
| **Cam-W ↔ Cam-T 外参(per-baseline,**非** stereo)** | 用厂家内参 + 共视靶(本项目场地)估外参;主用途是 Cam-T → Cam-W 像素投影对齐 + fusion ROI mask + co-labeling QA | Kalibr 多相机模式;`camodocal`。**禁用** stereo 测距(R2 SOP L339:**同型号但异镜头**(H120 vs H60,FX 差 ~2×)+ ≤25 cm baseline + 远距 stereo depth 分辨率不足)。评估**必须**在 Cam-T cone ⊂ Cam-W 中心重叠区内做 |
| **Cam-W ↔ M1P 外参**(主前向 cam ↔ LiDAR,关键路径) | 基于反光板 / AprilTag 反光靶,前向共视区域采集。**优化方向 = LiDAR → Camera**(优化 `T_cam←lidar`,残差在图像 px 域算)— 详 [`workflow_v1.md`](workflow_v1.md) §1 † | Autoware `extrinsic_calibration_manager`、`lidar_camera_calibrator`(基于靶);`direct_visual_lidar_calibration`(target-less)作为复核;`apriltag_ros` 做靶检测 |
| **Cam-T ↔ M1P 外参** | 同上方向(LiDAR → Camera,图像 px 残差);靶需远 / 大以填满 Cam-T H60 镜头实测 ~54° 视场(中心子集 + 远距占面);具体规格详 [`workflow_v1.md`](workflow_v1.md) §10 | 同上 |
| **Cam ↔ `sub_lidar_*` 外参** | 副 LiDAR 在盲区 / 侧后,与前向相机重叠极少;主目的是**车体框架对齐**而非 fusion。**禁止直接标定** —— 走 rig tree 链式派生 `T_cam ← sub_lidar_X = T_cam ← main_lidar @ T_main_lidar ← sub_lidar_X`(详 [`task_breakdown.md`](task_breakdown.md) §4 1b.X.SubLidar);仅在 mount survey + side staging 允许时尝试直接 target-based 作 cross-check | Autoware `extrinsic_calibration_manager`(支持多 LiDAR);`direct_visual_lidar_calibration` 在拐角处少量共视点上(cross-check) |
| **`main_lidar` ↔ `sub_lidar_*` 外参(LiDAR-LiDAR)** | 主前向 ↔ 盲区 / 侧后;scope-dependent(`TL_subset` 不需要;`full_11_sensor_rig` 5 对);R0.7 confirm `sensor_family` 前 `pending` 仅 dry-run | ICP / NDT(Open3D、`small_gicp`);Autoware multi-LiDAR;`lidar_align`(若有 IMU) |
| **相机 ↔ LiDAR 外参(无靶 / target-less,**仅复核 / 维护用,不做首次发布**)** | 仅作为 **(a)** 月度维护性 recheck:对比静态 target-based baseline 是否漂移;**(b)** Phase 3 维护性重标定的辅助路径(R2 SOP §2.4 月度)。**禁止**作为某一 baseline 的首次 published matrix 来源 —— 该路径必须由 target-based(上两行)初次确立 | `direct_visual_lidar_calibration`(koide3,NID 互信息) |
| **时序对齐验证(PTP 之外的软对齐)** | LiDAR 点时戳 ↔ 相机帧时戳的互相关,每次出车 5 分钟段必跑(R2 SOP §2.4) | 自研脚本调用 OSS 时间互相关库;若有 IMU,Kalibr IMU-camera 估 time offset |

#### Phase 1 决策规则(操作性版本,R0 试跑后定稿)

**通用前置**:每次标定输出必须包含 `residuals.json` 完整 schema(见 §四);**任一字段缺失 → 矩阵不予发布**。

| 规则 | 阈值草案(需 R0 验证) | 防 gaming 措施 |
|---|---|---|
| **Cam-W 内参**(H120 lens) | `normalized_px_residual.p95 < 0.5 px @ 3840×2160 native`(canonical schema [`workflow_v1.md`](workflow_v1.md) §7);**train/holdout 各自报告**;holdout `normalized_px_residual.p95` 不得超过 train 值的 1.5× | 必须按 ChArUco 角点逐位置分布报告;不接受单一 mean;**仅日光 / 连续光源**(no LFM);**前置 1a.C.ISP0 取 raw_distorted** |
| **Cam-T 内参**(H60 lens) | `normalized_px_residual.p95 < 0.5 px @ 3840×2160 native`,同上 train/holdout 规则 | 同上;额外要求标定靶覆盖到达视场边缘 ≥ 80%;**仅日光 / 连续光源**(no LFM);**前置 1a.C.ISP0 取 raw_distorted** |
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

**R0 closure 清单 single source of truth 在 [`task_breakdown.md`](task_breakdown.md) §2**(11 个阻断项 + Gate A/A'/B/C 分类;**外加 R0.12 = SG3S 登记 spec sweep + 部署决策记录,2026-05-15 新增并同日 closure(Watchlist);R0.12.1 = SG3S calibration readiness,2026-05-15 由 R0.12(b) ≠ catalog-only 衍生,Watchlist Gate-conditional**)。本节不再列具体阻断项以避免漂移 —— 任何 R0 项的增减、状态变更都改 task_breakdown 那一张表,**不在本文复制**。

本节仅记**与本 scope 文档强相关**的两类语义提示:

- **第一个跑通的子问题**(operational orientation):推荐从 **Cam-W 工厂内参读取 + 验证流水线**起步(详 §一 工厂内参 + §三 Phase 1)。选这个不是因为它最难,而是因为工厂内参通常已有 → 现实主路径需要先验证,而不是从零标定。打通这条流水线 = §二 schema(`intrinsic_source=vendor_factory`)+ §四 工件 + §五 契约 + 三方并行调研 + 迭代对抗循环的完整端到端跑通。不是 R0 阻断项(不属 Gate A/B/C),但是 R1 进入后的第一推荐路径。
- **靶选型 sanity**:棋盘 vs ChArUco vs AprilTag —— **两通道均无 LFM(同型号 AR0820),仅日光 / 真正连续光源**(PWM 调制光源对两路均不可靠)。建议组合靶(图案 + LiDAR 可见反射)用一次试跑验证。靶尺寸 / 距离需匹配 §一 H120 / H60 lens 镜头的实测 FOV(~90° + ~54°)。本条目对应 task_breakdown §2 R0.5,具体硬件采购规格见 [`workflow_v1.md`](workflow_v1.md) §10。

## 七、Round 结构(承袭 traffic-light)

每个 round 走:scope+rules → data freeze → 标定各子问题(主路径 + 备选) → validate → 应用预承诺决策规则 → evidence 评审 → phase report → carry-forward。详见 [`../ops/agent_design.md`](../ops/agent_design.md) 关于三方并行调研 + 迭代对抗循环的实施细节。

R0 产出物预期:本文档定稿 + Round 0 决策清单(§六 八个问题逐一答)+ 第一次 Cam-W 工厂内参读取 + 验证试跑工件 + §五 集成契约 v0。R1 起进入正式 phase 报告。

## 八、风险与开放项

- **CN 场景下的标定环境**:停车场作为 Phase 1 静态场地;LiDAR 远距精度需要更大空间 —— LiDAR 锁定后专项评估。
- **OSS 工具二次开发成本**:`direct_visual_lidar_calibration` 是 C++ + Iridescence GUI,封装为可批跑需要工作量;首版可走 GUI + 结果导出半自动路径,但纳入 OSS-tool 选型表的"封装成本"权重列。
- **Kalibr 链路**:依赖 ROS 1/2 workspace,与 traffic-light 主 venv 隔离 —— 单独 ROS workspace,不污染本仓主 venv。
- **本项目与 traffic-light 的双向耦合**:外参更新 → R2 数据集 GT 回流策略由 §五 表格的 `extrinsic_change_protocol.md` 锁定。
- **Cam-T 标定的实操难点**:8.3 MP + H60 镜头实测 ~54° H-FOV(R0.1 closure;SOP 旧值 ~10° 是错误描述)→ 标定靶仍需够大(占满 Cam-T 视场中心 + 远距子集)且离镜头距离合适,靶搬运 / 摆位是物理工程问题,不是软件问题。具体硬件规格(0.5m × 0.5m retroreflective AprilTag36h11)详 [`workflow_v1.md`](workflow_v1.md) §10;待 R2 SOP §2.4 修订时同步补充。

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
