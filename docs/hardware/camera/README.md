# Camera hardware reference

Vendor PDFs for the production rig. **Both Cam-W and Cam-T are the same camera model** (SG8S-AR0820C-5300-G2A); they differ only in lens variant (H120 wide / H60 tele). See `../../planning/calibration_scope.md` §一 for the full sensor table.

## Files

| File | Coverage | Relevance |
|---|---|---|
| `SG8S-AR0820C-5300-G2A-Hxxx_cn.pdf` | SG8S camera body + all lens variants (H30YA, H60SA, H120YA) | **Authoritative** for both Cam-W and Cam-T |
| `森云摄像头安装指导文档.pdf` | Generic Senyun camera installation guide (mount, fixturing, sealing) | Generic; covers our SG8S form factor |

The legacy `SG3S-ISX031C-GMSL2F-Hxxx_cn (2).pdf` was archived to `../../_archive/camera_docs/` on 2026-05-14 — SG3S is **not** on this rig (the R2 SOP §2.1 mislabel; production cameras are all SG8S).

## Key facts extracted (load-bearing for downstream docs)

From the SG8S datasheet text:

### Lens variants (page 4 — "型号和镜头")

| Product code | H-FOV (nominal) | V-FOV | Aperture | Focal | Max optical distortion | IP rating | Lens type |
|---|---|---|---|---|---|---|---|
| SG8S-AR0820C-5300-G2A-**H30YA** | 30° | 17° | f/1.6 | 15.3 mm | -2.7% | IP67 | AA |
| SG8S-AR0820C-5300-G2A-**H60SA** | 60° | 33° | f/1.8 | 7.87 mm | -14% | IP67 | AA |
| SG8S-AR0820C-5300-G2A-**H120YA** | 120° | 66° | f/1.6 | 4.01 mm | -57.9% | IP67 | AA |

Our rig uses **H60SA (Cam-T)** and **H120YA (Cam-W)**.

### Hardware addresses (page 2 — "硬件配置" + page 3 — system block diagram)

| Component | I2C address (8-bit) | Notes |
|---|---|---|
| MAX9295A serializer | `0x80` | GMSL2 6 Gbps |
| GW5300 ISP | `0xDA` | Reset via Max9295A MFP0 |
| AR0820 sensor | `0x20` | Frame sync via Max9295A MFP7 |
| **EEPROM (intrinsics)** | **`0xA2`** (= 7-bit `0x51`) | This is the EEPROM that stores factory intrinsics; read via the I2C bus through the GMSL link |

The 7-bit `0x51` is what the user's `i2ctransfer w2@0x51` command targets; matches the datasheet.

### ISP capability (GW5300 — relevant to recalibration question)

The GW5300 ISP has an **eWARP geometric processor** capable of lens distortion correction, ePTZ, digital calibration, and programmable warp maps (per public GW5300 spec — see Ridgerun GW5300 V4L2 wiki). This means the ISP *can* apply distortion correction in-flight, before YUV output, if loaded with warp maps. **Whether the SG8S firmware actually enables this by default is not stated in the datasheet** — given that our 4 production cameras have `是否写入:` (write-back flag) empty, the most likely state is that ISP eWARP is dormant and YUV output is raw / distorted; downstream consumers must apply distortion correction in software using the stored intrinsics. This is R0.2 sub-item (a), still open — confirm by inspecting whether a captured frame at the corners shows distortion-curved straight lines or already-rectified ones.

### Factory intrinsic order-time service

Datasheet page 3 (system block diagram caption): "支持存储摄像头内参,如需获取内参读取方法,请在下单前备注清晰" ("Camera intrinsic storage supported; if you need the read method, note it at order time.").

Per Senyun public Q&A (mirrored in product listings): factory intrinsic calibration + EEPROM write is a **custom order-time service** — by default, the EEPROM is not populated. Our 4 production cameras have it populated, so this service was elected at order. Re-calibration with vendor write-back is presumably available through the same channel (`Sales@sensing-world.com`); not documented as a self-service protocol.
