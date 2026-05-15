# Camera hardware reference

Vendor PDFs for camera models registered in this project. Two model families are tracked:

- **SG8S-AR0820C-5300-G2A** — deployed on 3 channels per vehicle (post-2026-05-15 deployment update): **Cam-W (front-wide, H120YA)**, **Cam-T (front-tele, H60SA)**, **`camera_rear` (single-wide, H120YA)**.
- **SG3S-ISX031C-GMSL2F** — registered 2026-05-15; deployed on 2 channels per vehicle (`camera_left` + `camera_right`, both lens variant **H120UA**). **Not in Phase 1a calibration scope** until R0.6(e) scope expands to `full_11_sensor_rig` AND R0.12.1 (SG3S calibration readiness) closes. See `../../planning/calibration_scope.md` §一 "Registered camera models" + R0.12 / R0.12.1.

Both belong to Senyun (森云) and share the GMSL2 + Fakra Z form-factor family, but they differ on sensor, resolution, pixel size, **LFM (LED-flicker mitigation)**, and lens-variant naming convention — these are not interchangeable; the differences propagate into capture-session lighting rules and per-camera intrinsic schemas.

## Files

| File | Coverage | Relevance |
|---|---|---|
| `SG8S-AR0820C-5300-G2A-Hxxx_cn.pdf` | SG8S camera body + all SG8S lens variants (H30YA, H60SA, H120YA) | **Authoritative** for Cam-W (H120YA, front-wide), Cam-T (H60SA, front-tele), and `camera_rear` (H120YA, single-wide rear) deployment |
| `SG3S-ISX031C-GMSL2F-Hxxx_cn.pdf` | SG3S camera body + all SG3S lens variants (incl. H120UA) | **Authoritative** for SG3S model. Un-archived 2026-05-15 when SG3S was registered + deployed on `camera_left` / `camera_right`. R0.12 (registration + deployment decision) **closed 2026-05-15**; calibration readiness tracked by R0.12.1 (Watchlist Gate-conditional). |
| `森云摄像头安装指导文档.pdf` | Generic Senyun camera installation guide (mount, fixturing, sealing) | Generic; covers both SG8S and SG3S form factors |

Earlier (2026-05-14) the SG3S PDF was archived as "not on rig" based on the conclusion that the production rig was SG8S-only. On 2026-05-15 the user added SG3S-ISX031C-GMSL2F (H120UA) as a registered supported camera model; the PDF was un-archived. See `../../_archive/camera_docs/README.md` for the archival history.

## Key facts — SG8S (currently deployed)

Extracted from `SG8S-AR0820C-5300-G2A-Hxxx_cn.pdf`.

### Lens variants (page 4 — "型号和镜头")

| Product code | H-FOV (nominal) | V-FOV | Aperture | Focal | Max optical distortion | IP rating | Lens type |
|---|---|---|---|---|---|---|---|
| SG8S-AR0820C-5300-G2A-**H30YA** | 30° | 17° | f/1.6 | 15.3 mm | -2.7% | IP67 | AA |
| SG8S-AR0820C-5300-G2A-**H60SA** | 60° | 33° | f/1.8 | 7.87 mm | -14% | IP67 | AA |
| SG8S-AR0820C-5300-G2A-**H120YA** | 120° | 66° | f/1.6 | 4.01 mm | -57.9% | IP67 | AA |

The current rig uses **H60SA (Cam-T, front-tele)** and **H120YA on two channels (Cam-W front-wide + `camera_rear` single-wide rear)** — H120YA appears on two physical channels per vehicle (deployment update 2026-05-15).

### Hardware addresses (page 2 — "硬件配置" + page 3 — system block diagram)

| Component | I2C address (8-bit) | Notes |
|---|---|---|
| MAX9295A serializer | `0x80` | GMSL2 6 Gbps |
| GW5300 ISP | `0xDA` | Reset via Max9295A MFP0 |
| AR0820 sensor | `0x20` | Frame sync via Max9295A MFP7 |
| **EEPROM (intrinsics)** | **`0xA2`** (= 7-bit `0x51`) | This is the EEPROM that stores factory intrinsics; read via the I2C bus through the GMSL link |

The 7-bit `0x51` is what the user's `i2ctransfer w2@0x51` command targets; matches the datasheet.

### Sensor + exposure properties

| Field | Value |
|---|---|
| Sensor | OnSemi AR0820 |
| Native resolution | 3840×2160 (≈8.3 MP) @ 30 fps |
| Pixel size | 2.1 µm |
| Exposure | HDR only (**no LFM** — load-bearing for capture-session lighting) |
| Output | YUV422 @ 8-bit / GMSL2 (MAX9295A, 6 Gbps) / Fakra Z |
| ISP | GW5300 (eWARP geometric processor present; in-flight dewarp state R0.2(a) open) |

### ISP capability (GW5300 — relevant to recalibration question)

The GW5300 ISP has an **eWARP geometric processor** capable of lens distortion correction, ePTZ, digital calibration, and programmable warp maps (per public GW5300 spec — see Ridgerun GW5300 V4L2 wiki). This means the ISP *can* apply distortion correction in-flight, before YUV output, if loaded with warp maps. **Whether the SG8S firmware actually enables this by default is not stated in the datasheet** — given that our 4 production cameras have `是否写入:` (write-back flag) empty, the most likely state is that ISP eWARP is dormant and YUV output is raw / distorted; downstream consumers must apply distortion correction in software using the stored intrinsics. This is R0.2 sub-item (a), still open — confirm by inspecting whether a captured frame at the corners shows distortion-curved straight lines or already-rectified ones.

### Factory intrinsic order-time service

Datasheet page 3 (system block diagram caption): "支持存储摄像头内参,如需获取内参读取方法,请在下单前备注清晰" ("Camera intrinsic storage supported; if you need the read method, note it at order time.").

Per Senyun public Q&A (mirrored in product listings): factory intrinsic calibration + EEPROM write is a **custom order-time service** — by default, the EEPROM is not populated. Our 4 production cameras have it populated, so this service was elected at order. Re-calibration with vendor write-back is presumably available through the same channel (`Sales@sensing-world.com`); not documented as a self-service protocol.

## Key facts — SG3S (registered 2026-05-15; deployed on `camera_left` + `camera_right` per user 2026-05-15)

**Deployment recorded 2026-05-15**: SG3S is deployed on the **left + right side cameras** (frame_ids `camera_left`, `camera_right`; lens variant **H120UA** for both side channels). The **rear camera** (`camera_rear`) is the other SG8S variant — **SG8S-AR0820C-5300-G2A-H120YA** (same wide H120YA lens family as Cam-W front, on a single-wide rear mount). The front pair (Cam-W H120YA + Cam-T H60SA) is unchanged.

Per-vehicle camera deployment (5 cameras / vehicle, post-2026-05-15 update):

| Frame ID | Channel name | Model | Lens variant | In Phase 1a calibration scope? |
|---|---|---|---|---|
| `camera_front_wide_optical` | Cam-W | SG8S-AR0820C-5300-G2A | H120YA | **Yes** (front pair; user confirmation 2026-05-15) |
| `camera_front_tele_optical` | Cam-T | SG8S-AR0820C-5300-G2A | H60SA | **Yes** (front pair; user confirmation 2026-05-15) |
| `camera_rear_optical` | `camera_rear` | SG8S-AR0820C-5300-G2A | H120YA | No (out-of-scope per current `TL_subset`; in scope if R0.6(e) expands to `full_11_sensor_rig`) |
| `camera_left_optical` | `camera_left` | **SG3S-ISX031C-GMSL2F** | **H120UA** | No (out-of-scope per current `TL_subset`; in scope if R0.6(e) expands to `full_11_sensor_rig` AND R0.12.1 closes) |
| `camera_right_optical` | `camera_right` | **SG3S-ISX031C-GMSL2F** | **H120UA** | No (out-of-scope per current `TL_subset`; in scope if R0.6(e) expands to `full_11_sensor_rig` AND R0.12.1 closes) |

**Scope vs deployment is a separate axis**: SG3S is *deployed* (physically on the rig) but *not yet in calibration scope* (Phase 1a targets the front SG8S pair only). Whenever calibration scope expands to side / rear cameras, a new Gate-A R0 item (R0.12.1, see `../../planning/task_breakdown.md` §2) gates SG3S inclusion until ISP / EEPROM / distortion-model / channel-enum closure is complete.

Spec data below is extracted from `SG3S-ISX031C-GMSL2F-Hxxx_cn.pdf` (Oct 2024 Rev.4; un-archived 2026-05-15).

### Sensor + exposure properties (page 1)

| Field | Value | Note |
|---|---|---|
| Sensor | Sony **ISX031** RGGB (2.95 MP) | Different family from SG8S (OnSemi AR0820) |
| Native resolution | 1920×1536 (≈2.95 MP) @ 30 fps | ≈36% of SG8S pixel count (2.95 MP ÷ 8.3 MP) |
| Image area | 1/2.42-inch CMOS | (SG8S = 1/2-inch AR0820) |
| Pixel size | 3.0 µm × 3.0 µm | Larger than SG8S 2.1 µm — more light per pixel |
| Exposure | HDR yes + **LFM yes** | **Key differentiator from SG8S** — see "LFM implication" below |
| Output | YUV422 @ 8-bit | Same as SG8S |
| Serializer | MAXIM **MAX96717F** @ GMSL2 3 Gbps | Different from SG8S (MAX9295A @ 6 Gbps) — same protocol family, different chip + rate |
| Camera Interface | GMSL2 / Fakra Z | Same form-factor family as SG8S |
| Power | 9–16 V over-coax (PoC), <200 mA @ 12 V | Lower than SG8S Cam-T <400 mA |
| Dimensions | W 25 × L 25 × H 18.6 mm, <50 g, IP67 | **Smaller** than SG8S (30 × 30 × 22.57 mm, <80 g) |
| Operating temp | -40 to +85 °C | Same as SG8S |
| ISP | **Built-in, sensor-integrated** (model `ISX031`, I2C `0x34` 8-bit; see "Hardware addresses" below) | Different architecture from SG8S — **no separate GW5300 external ISP**; in-flight dewarp / eWARP-equivalent capability TBD (R0.12.1(a)) |
| Distortion model class (for project intrinsic archive) | TBD — to be confirmed against factory-intrinsic dump format if SG3S is deployed | If model class differs from OpenCV `CALIB_RATIONAL_MODEL` (rational radtan 12-param), `calibration_scope.md` §二 §A factory_intrinsic_archive schema needs a `model_class` discriminator and downstream consumers must dispatch. SG8S `CALIB_RATIONAL_MODEL` lock does **not** automatically extend to SG3S. |

### Hardware addresses (page 2 — "硬件配置")

| Component | I2C address (8-bit) | Notes |
|---|---|---|
| MAX96717F serializer | `0x80` | GMSL2 @ 3 Gbps (vs SG8S MAX9295A @ 6 Gbps) |
| ISX031 ISP (sensor-integrated) | `0x34` | Frame sync via MAX96717F MFP7; Reset via MAX96717F MFP0; Sensor-error via MFP5 (per page 3 system block diagram) |
| **EEPROM (factory intrinsics)** | **Not documented in PDF page 2 hardware-config table** | The PDF page 3 system block diagram caption confirms factory intrinsic storage is available ("摄像头可以存储摄像头内参,如需获取内参读取方法,请在下单前备注清晰"), but the EEPROM I2C address is **not listed in the page 2 hardware-config table** (only ISP + Serializer addresses appear). **The SG8S `0x51` EEPROM address protocol must NOT be assumed for SG3S** — confirmation is a sub-item of R0.12.1(b) (contact `Sales@sensing-world.com` for read protocol, or `i2ctransfer` dry run on bench when an SG3S unit is available). |

Compared to SG8S: SG8S has 4 published I2C addresses (MAX9295A serializer `0x80`, GW5300 ISP `0xDA`, AR0820 sensor `0x20`, EEPROM `0xA2` = 7-bit `0x51`). SG3S publishes only 2 (serializer + ISP — no separate sensor address since the ISP is integrated with the ISX031 sensor; no EEPROM address). The protocols are similar but not identical.

### Lens variants (page 4 — "型号和镜头")

| Product code | H-FOV | V-FOV | Aperture | Focal | Max optical distortion | IP | Lens type |
|---|---|---|---|---|---|---|---|
| SG3S-ISX031C-GMSL2F-**H30X** | 30° | 24° | f/1.6 | 10.96 mm | -2.5% | IP67 | M12 (screw thread, not AA) |
| SG3S-ISX031C-GMSL2F-**H60FA** | 60° | 46° | f/1.6 | 5.8 mm | -21% | IP67 | AA |
| SG3S-ISX031C-GMSL2F-**H100F1A** | 100° | 78° | f/1.6 | 3.55 mm | -58% | IP67 | AA |
| SG3S-ISX031C-GMSL2F-**H120UA** | **118°** | **92°** | **f/2** | **3 mm** | **-92%** | **IP67** | **AA** |
| SG3S-ISX031C-GMSL2F-**H190XA** | 196° | 154° | f/2.0 | 1.51 mm | -155% | IP67 | AA |

H120UA was added in PDF Rev2 (2024-03) and is the lens variant registered for this project on 2026-05-15. The suffix `UA` is distinct from SG8S `H120YA` (f/1.6, 4.01 mm, -57.9%) — **different optical specs even at the same nominal H-FOV class**: SG3S H120UA's focal length is shorter (3 mm vs 4.01 mm), **aperture is smaller / darker (f/2 vs f/1.6 — higher f-number = narrower physical aperture = less light gathered)**, and max optical distortion is much higher in magnitude (-92% vs -57.9%) — these reflect the smaller ISX031 image circle + 1/2.42-inch sensor, not just a re-coded variant. Calibration parameters MUST NOT be shared across the two model families.

### Factory intrinsic order-time service (same as SG8S)

PDF page 3 (system block diagram caption): **"摄像头可以存储摄像头内参,如需获取内参读取方法,请在下单前备注清晰"** — same wording as SG8S, same custom-order-time service (factory-stored intrinsics available, read protocol provided per order via `Sales@sensing-world.com`). Whether the SG3S factory dump format (parameter set, distortion model class) is identical to SG8S is **not stated in the PDF** — confirmation when an SG3S unit ships with the dump (R0.12.1(b)+(c)).

### LFM implication (vs SG8S no-LFM)

ISX031's `LFM Yes` row (page 1) is a sensor-level **LED Flicker Mitigation** feature — Sony's marketing-and-engineering claim is that ISX031 reduces banding/flicker from PWM-modulated automotive LEDs and traffic-light LEDs at the *imaging* stage. **This does NOT automatically certify any PWM-modulated calibration illumination source as usable** — LFM addresses sensor-level flicker artifacts but does not guarantee photometric stability at calibration corner-detection precision (which depends on PWM frequency, duty cycle, exposure-integration window, and target reflectance). The reliable position is "LFM removes the SG8S no-PWM hard ban, but PWM is allowed only after a SG3S-specific pilot validation".

**Capture-session lighting rules become camera-model-conditional**:

| Active camera model | LFM | PWM-modulated calibration lighting |
|---|---|---|
| SG8S-AR0820C (Cam-W H120YA, Cam-T H60SA) | No | **Categorically forbidden** — daylight or genuinely continuous light source only |
| SG3S-ISX031C (H120UA + future SG3S variants) | Yes | **Not categorically forbidden, but not auto-allowed either** — usable only after a SG3S-specific pilot validation (test the planned PWM frequency, duty cycle, and exposure window against corner-detection stability and exposure consistency; record the validation evidence in the session inputs manifest). Default until that validation: treat as forbidden, same rule as SG8S. |

This split is a session-planning concern: if a calibration session captures both an SG8S and an SG3S camera simultaneously (the case if SG3S is later deployed as a third channel rather than a swap-in), the SG8S no-LFM rule wins for the joint session — any light source visible to the SG8S must be continuous, even when SG3S sees PWM. The SG3S LFM advantage (post-pilot-validation) only materializes in SG3S-only sessions.

### R0.12 closure status (2026-05-15)

R0.12 was a **Watchlist** item in `../../planning/task_breakdown.md` §2 (non-blocking; does not gate Phase 1a, which continues with the SG8S × 2 front pair). It tracked SG3S registration (spec sweep) + deployment decision.

| Tier | Status (2026-05-15) | Evidence |
|---|---|---|
| **(a) PDF basic spec sweep** | ✅ **Closed 2026-05-15** | All-lens table + hardware-address table + module dimensions + factory-intrinsic order-time service existence — populated above from PDF Rev.4 + mirrored into `CLAUDE.md` + `calibration_scope.md` §一 + memory `hardware_rig_state.md` |
| **(b) Deployment decision recorded** | ✅ **Closed 2026-05-15** | User direction: SG3S deployed on `camera_left` + `camera_right` (both H120UA); `camera_rear` = SG8S H120YA; front pair (Cam-W + Cam-T) unchanged |
| **(c) SG3S calibration readiness (spawned as R0.12.1 — see below)** | Open (Watchlist; Gate-conditional) | Spawned 2026-05-15 because (b) ≠ `catalog-only`; gates inclusion of SG3S into any Phase-1a / Phase-1b run |

**R0.12 itself is closed (Watchlist)** as of 2026-05-15. The downstream concern (calibration readiness for SG3S) is now tracked as a new R0 item R0.12.1.

### R0.12.1 — SG3S calibration readiness (NEW 2026-05-15; Watchlist now, Gate-A if scope expands)

R0.12.1 gates inclusion of SG3S cameras (`camera_left`, `camera_right`) into any 1a / 1b run. Its Gate classification is **conditional on the Phase-1 calibration scope decision** (R0.6(e) `TL_subset` vs `full_11_sensor_rig`):

- **If R0.6(e) = `TL_subset` (current default, per user 2026-05-15)** → R0.12.1 is **Watchlist (non-blocking)**: SG3S cameras are deployed on the rig but are not in Phase-1a / Phase-1b calibration scope. Phase 1a proceeds with the SG8S front pair only; no SG3S `published_matrix` is needed.
- **If / when R0.6(e) = `full_11_sensor_rig`** → R0.12.1 becomes **Gate A**: SG3S calibration tasks (intrinsic + extrinsic) join 1a / 1b, but they cannot start until R0.12.1 (a)-(d) are closed.

R0.12.1 sub-items:

- **(a) ISP eWARP / in-flight dewarp status** — SG3S ISP = ISX031 sensor-integrated (not GW5300). The R0.2(a) verification flow developed for SG8S (test-field straight-line frame check) needs to be **re-run for SG3S independently** because the ISP architecture is different (integrated vs external). Output goes into a SG3S-specific `runs/intrinsic/<run_id>/isp_domain.txt`.
- **(b) EEPROM factory intrinsic protocol verification** — the SG8S `i2ctransfer w2@0x51` pattern **must not be assumed** for SG3S. PDF page 2 hardware-config table does **not** list an EEPROM I2C address (only ISP `0x34` + Serializer `0x80`). The factory-intrinsic-storage existence is confirmed (PDF page 3 caption); the read protocol must be requested at order time via `Sales@sensing-world.com`, or `i2ctransfer` swept on bench to discover the address. Confirmation produces a SG3S read-method recipe analogous to SG8S `w2@0x51 <hi> <lo> r<n>`.
- **(c) Distortion model class** — once an SG3S factory-intrinsic dump is obtained, confirm whether the model class matches OpenCV `CALIB_RATIONAL_MODEL` (12-param rational radtan). If different (more parameters, fisheye / EUCM / DS, or vendor-custom), `calibration_scope.md` §二 §A `factory_intrinsic_archive` schema needs a `model_class` discriminator and downstream consumers must dispatch.
- **(d) Schema channel enum expansion** — `calibration_scope.md` §二 `sensor.channel` enum currently admits `{Cam-W, Cam-T}`. Expansion to include `camera_rear` (for SG8S H120YA rear), `camera_left`, `camera_right` (for SG3S H120UA sides) must precede any non-front `published_matrix`. The publisher (`workflow_v1.md` §12 Step 1) must reject any `published_matrix` whose `sensor.channel` is not in the locked enum — so the enum extension is itself a code-and-schema change, not just docs.

Closure rule: R0.12.1 closes when **all of (a) – (d) are done AND a corresponding sync sweep of `CLAUDE.md` + `calibration_scope.md` §一 + `hardware_rig_state.md` + frame tree + `baseline_id` table reflects any new topology** introduced by deployment (e.g., new mount survey rows for the side cameras). Until R0.12.1 closes, no `published_matrix` may reference SG3S `lens_variant`, `serial`, or any of the new channel-enum values — the schema rejects them at the publisher gate.
