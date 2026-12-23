# OnePlus 15 (`infiniti`)

| | |
| --- | --- |
| Device | OnePlus 15 (`CPH2747`, project `24831`) |
| SoC | Qualcomm Snapdragon 8 Elite Gen 5 (SM8850 / `canoe` / `kaanapali`); `soc.dtsi` |
| State | XNU Darwin 27.2 (`24B119`) kernel + hardware driver stack + hardware-accelerated iOS 27 userspace verified on the phone (6 Oryon cores with PSCI deep idle, 120 Hz DPU 13 dual-pipe hardware scanout flipping + Night Shift colour matrix, backlight, Synaptics S3910 touch, buttons, RTC, UEFI 2S battery, SCMI fastchannel CPU DVFS with `scmi_max`/`scmi_prime_max` thermal caps, RPMh DDR, TSENS thermal, UFSHCI 4.0 native RO + Auto-Hibernate (AH8), PMH0101 torch, PMIH010x HAP530_HV haptics, WCN7861 Bluetooth `bt=2` + BLE discovery, Hexagon ADSP + FastRPC + 7 SSC sensors, AudioReach GPR + dual NXP TFA9866 speakers, WCD9395 AMIC1 microphone over SoundWire v2.0.2 + AudioReach GPR, Adreno 840v2 Gen8 GPU + 160 MHz idle-floor DVFS + 2-ring GPU preemption + Turnip A840 / `metal2vulkan` `WAIT_ANY` busy-spin fix (45–48 C thermals) / Zink+OSMesa, and 120 Hz smooth SpringBoard + Home Screen widgets), last verified 2026-12-24. |

With the default configuration (`log-other-cpu` unset and no `storage { }` section), nothing in this procedure writes to the phone's storage. It runs from RAM via UEFI (`xnuloader`); a reboot brings Android / ColorOS back. (Enabling `log-other-cpu` in `loader { }` would write boot logs to a `logdump` partition.) It needs an unlocked bootloader.

## State

| What | Feature / boot argument | State |
| --- | --- | --- |
| Kernel bring-up (6 Oryon cores) | `bootcpu=2 cpus=7` | Seen working on the phone (2026-12-21; 60s+ sustained runs, PSCI deep idle, clean return to loader) |
| Display & 120 Hz hardware scanout | `display-scan`, `screen { }` / `display_probe=1 fb_scan=1` | Seen working on the phone (`1272x2772` @ 120 Hz, `AD296 P 3 A0020` DSC command panel; DPU 13.0 dual-pipe `VIG0`+`VIG1` on `CTL_0` flipping in 43 MiB `flip-region` with `CURRENT_SRC0_ADDR` latch verification, Night Shift DSPP PCC display colour matrix, `0` underruns / `0` missed flushes, clean `flipQuiesce` teardown) |
| Brightness | `backlight { }` / `backlight=2` | Seen working on the phone (MIPI DCS 2-byte MSB-first, `1..3515`, restore `1638`) |
| Touch | `touch-synaptics` / `touchscreen=1` | Seen working on the phone (Synaptics S3910 TCM v1 on QUP4 SE0 SPI, 10 contacts) |
| Buttons & RTC | `buttons-pmic`, `rtc { }` / `buttons=1` | Seen working on the phone (PMK8850 PON + RTC, PMH0101 GPIO6 vol-up via SPMI v8) |
| Battery (UEFI) | `battery-uefi` / `battery=1` | Seen working on the phone (`uefi-charger-noself` ABI, 2S pack telemetry) |
| CPU frequency & DDR | `cpufreq-scmi`, `ddr-rpmh` / `scmi_perf=2 ddr=2` (`scmi_max=`, `scmi_prime_max=`) | Seen working on the phone (SCMI Perf v4.0 fastchannels + per-domain CPU DVFS governor with `scmi_max`/`scmi_prime_max` thermal caps and SM8850 prime-cluster sustained fallback; RPMh v3 `MC0`/`SH0`) |
| Temperature | `thermal { }` / `thermal=2` | Seen working on the phone (7 TSENS blocks) |
| Storage (UFS RO + Native + AH8) | `ufs=2 ufs_native=1 ufs_ro=1` | Seen working on the phone (UFSHCI 4.0, 6 LUNs, 32-slot parallel native reads verified byte-for-byte, irreversible read-only latch `ufs_ro=1`, and Auto-Hibernate (AH8) wakeup/exit handling) |
| Flashlight / Torch | `torch-pm8350c` / `torch=2` | Seen working on the phone (PMH0101 flash LED `0x1ee` + Gen2 temp alarm `0x10a`) |
| Haptics | `haptic-qcom-hv` / `haptic=1..5` | Seen working on the phone (PMIH010x `HAP530_HV` on SPMI bus 1, 0816 LRA FIFO + direct play) |
| Bluetooth UART | `bluetooth-wcn-uart` / `bt=2` | Seen working on the phone (WCN7861 on QUP3 SE5, Peri ROM + BT firmware upload, HCI init, BLE discovery, and Darwin 27.2 Bluetooth UI) |
| ADSP & SSC Sensors | `adsp` / `adsp=1 sensors=1` | Seen working on the phone (split PAS `0x24`+`0x1`, `no-pmic-glink`, FastRPC `sensorspd`, 7 sensors: `lsm6dsv` accel/gyro, `ak0991x` mag, `tcs3760` front `wise_rgb` ALS + prox, `pedometer`, `pick_up_motion`) |
| Audio (Speakers) | `speaker-tfa9865` / `adsp=1 sound=1` (`speaker_probe=1..2`) | Seen working on the phone (AudioReach GPR over `adsp_apps` + dual NXP TFA9866 @ `0x34`/`0x35` on Primary MI2S SD1, 48 kHz 24-bit Q27 audible playback) |
| Audio (Microphone) | `mic-wcd9395`, `lpass { }`, `mic { }` / `adsp=1 mic=3..4` | Seen working on the phone (SM8850 LPASS SoundWire v2.0.2 `swr2` + WCD9395 AMIC1 with +20.5 dB PGA over AudioReach GPR; `/dev/hakios-mic` capture verified) |
| GPU (Adreno 840v2) | `gpu-gen8` / `gpu=1 metal=1` | Seen working on the phone (Gen8 `0x44050a01`, GMU HFI v2.7, 2-ring GPU preemption, 18-level Bin 1 OPP table with dynamic GPU DVFS down to 160 MHz idle floor (`default-speed = <1>`), touch-triggered GPU boost, and clean `Gen8 slumber` / TZ zap release teardown; Turnip A840 + `metal2vulkan` with `WAIT_ANY` busy-spin fix (45–48 C thermals) + Zink/OSMesa, alongside `HakiosMetal` + Mesa freedreno) |
| Darwin 27.2 (`24B119`) Userspace | `metal=1` (+ `libhakios-ids.dylib`, `libhakios-sb.dylib`) | Seen working on the phone (120 Hz smooth hardware-accelerated Lock Screen, SpringBoard, PosterBoard, and Home Screen widgets via `WidgetRenderer_Default` / `chronod`, Night Shift colour matrix, exact-class 1 Hz clock display-link throttling, 45–48 C thermals after `WAIT_ANY` busy-spin fix) |
| Wi-Fi / Camera | — | Not yet brought up (WCN7861 PCIe Wi-Fi, camera) |

`tools/device.py add --from https://github.com/kieled/hakios-device-infiniti` and `tools/boards.py status infiniti` (in a checkout of [`kieled/hakios-xnu-kernel-infiniti`](https://github.com/kieled/hakios-xnu-kernel-infiniti) on `port/infiniti-sm8850`, or upstream once merged) list every feature with what it still needs.

## Where the values come from

- **`soc.dtsi`**: Extracted from the OnePlus 15 Android device tree (`/sys/firmware/fdt`), cross-checked against upstream Linux `kaanapali` clock/pinctrl/DPU drivers (`gcc-kaanapali.c`, `dispcc-kaanapali.c`, `pinctrl-kaanapali.c`, `dpu_13_0_kaanapali.h`) and live ColorOS `debugfs` (`clk_summary`, `regulator_summary`, `cmd-db`, `spmi` address maps). `display { }` adds the DPU 13.0 dual-LM UEFI splash pipes (`VIG0 @ 0x0982c000`, `VIG1 @ 0x09835000`, flush bits `0`/`1`, `CTL_0 @ 0x09820000`) verified via live `display_probe=1`.
- **`board.dts`**:
  - `screen { }` / `loader { }`: `cont_splash_region` framebuffer (`0xfc800000`, size `0x2b00000` = 43 MiB `flip-region`, centered punch-hole `statusbar-leading-shift = <0>`), `uefi-charger`, and `uefi-charger-noself` for the SM8850 Qualcomm UEFI charger protocol ABI.
  - `adsp { }`: `remoteproc-adsp@3000000`, `adspslpi_mem`, and `q6_adsp_dtb_mem` reserved-memory regions (`no-apr` for AudioReach GPR; `no-pmic-glink` because PMIC GLINK lives off ADSP).
  - `speaker { }`: `qupv3_se9_i2c` (`gpio80` SDA, `gpio83` SCL), dual NXP TFA9866 smart amps at `0x34` (left / slot 0) and `0x35` (right / slot 1) with active-low resets `gpio2` and `gpio160`, Primary MI2S (`gpio122..125`, func 1, `i2s-sd-line = <2>` / SD1), and `qcom,msm-audio-ion` SMMU streams `0x1001/0x80` and `0x1041/0x20`.
  - `mic { }` / `lpass { }`: SM8850 LPASS codec macros (`va-macro @ 0x07660000`, `tx-macro @ 0x06ae0000`, `rx-macro @ 0x06ac0000`), SoundWire v2.0.2 masters (`swr2 @ 0x07630000`, `swr1 @ 0x06ad0000`), LPI TLMM (`0x07760000`), TLMM GPIO 161 codec reset (`wakeup-reg = <0x0f1a4008>`), and WCD9395 AMIC1 (+20.5 dB PGA) over AudioReach GPR.
  - `touch { }`: `qupv3_se19_spi` (`spi@1a80000`) Synaptics S3910 node, `gcc-kaanapali.c` QUP4 SE0 clocks/RCG, and `pmh0110_d` GPIO9 AVDD enable (`0x390`).
  - `haptic-hv { }`: `qcom,hv-haptics@f000` on `pmih010x@7` (SPMI bus 1) and `hap_cfg_sdam@9d00` on `pmk8850@0`.
  - `bluetooth { }`: `qupv3_se18_4uart` (`0x01994000`), `pmh0104@9` GPIO5 (`0x98c`, SPMI bus 1), and RPMh VRM rails (`S7F_E0` marked `supply-keep-on` because it is shared with `1d84000.ufshc`).
  - `gpu { }` / `adreno { }`: `qcom,kgsl-3d0@3d00000`, `qcom,gmu@3d37000`, `kgsl-smmu@3da0000` (QSMMU-v500), `qfprom` speed-bin/CPR fuses (`+0x142` / `+0x9dc`), `0x9959a000` zap carveout, and the 18-level Bin 1 OPP table (`160..1200 MHz`, `default-speed = <1>` 160 MHz idle floor).

## What a boot needs besides this package

- The phone's own signed Adreno 840v2 GPU firmware (`gen80200_sqe.fw`, `gen80200_gmu.bin`, `gen80200_zap.mbn`) placed in `/fw/` inside the ramdisk (`gpu=1`).
- The phone's own signed Hexagon ADSP firmware (`adsp.mdt`, `adsp.b*`, `adsp_dtb.mdt`, `adsp_dtb.b*`) placed in `/fw/` inside the ramdisk (`adsp=1`).
- Sensor registry files extracted from the phone's vendor/persist sensor directories into `/fw/sensors/` inside the ramdisk, accompanied by `/fw/sensors/manifest` — a newline-delimited, lexicographically sorted list of relative paths under `/fw/sensors/` (for example `json/...` and `registry/...`) that `fastrpc.c` serves to `sensorspd` (`sensors=1`).
- The phone's own NXP TFA9865/66 speaker container (`/fw/tfa98xx.cnt`) extracted from the phone's vendor firmware into the ramdisk (`adsp=1 sound=1`).
- An iOS / Darwin userspace image for booting past the kernel into SpringBoard.
- Launching `loader.efi` under the phone's UEFI (e.g. chained through EFI or `fastboot boot`).

## Notes

- **Multi-core UEFI (SMP DXE):** SM8850 UEFI keeps core `0x100` active alongside core `0x000` (`PSCI_AFFINITY_INFO == 0`). `xnuloader` detects active firmware cores automatically (`othercore_start.c`), keeps Core 0 interrupts unmasked past `NOTE_SECONDS`, and avoids mid-run `QcomChargerDxe` GLINK polling while XNU owns GICD.
- **OnePlus `PhoenixDxe` watchdog:** `loader.c` disables the 60-second `EFI_OPPO_PHOENIX_PROTOCOL` UEFI timer at startup so USB bench sessions stay alive.
- **TLMM eGPIO ownership:** On SM8850, pins with `egpio_present` (`BIT(11)`, including QUP4 SE0 `gpio48..51`) boot routed to the island domain; `tlmm.h` sets `egpio_enable` (`BIT(12)`) when APPS configures them and restores prior config on quiesce.
- **Shared UFS/BT rail (`S7F_E0`):** Never vote `S7F_E0` off when powering down Bluetooth; it backs `1d84000.ufshc` `vccq-parent`.
