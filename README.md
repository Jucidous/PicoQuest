# Pico Neo 3 — firmware 4.6.3 (PICOA7H10) — extracted boot image & main menu

Source file: `C:\Users\ethan\Downloads\update_PicoNeo3_4.6.3-202203312043-RELEASE-user-neo3-b678-55ecdee5d1_SEKSA-B678.7z.zst`

The `.7z.zst` is a zstd-compressed 7z containing an Android A/B OTA package
(`update_PicoNeo3_4.6.3-...`, 66 files, ~3.37 GB) for the **Pico Neo 3**:

- device: `PICOA7H10` / `A7H10` ("Pico Neo 3"), brand Pico
- Android 10 (SDK 29), security patch 2021-04-05
- build: `ro.pvr.internal.version=c000_rf01_bv1.0.1_sv4.6.3_202203312043_neo3_b678_user`
- SoC: Qualcomm Snapdragon XR2 (SM8250 family), arm64-v8a / armeabi-v7a
- OTA type: full A/B block-based update (`system/product/vendor/odm.new.dat.br` + `.transfer.list`, `boot.img`, firmware-update/*, `META-INF`)

## Contents of this folder

### boot/ — stock boot image
- `boot.img` — stock boot image pulled straight from the OTA (100,663,296 bytes)
- `boot_header.txt` — parsed header + ramdisk listing
- `kernel` — Linux kernel (`Linux version 4.19.81-perf+`, clang 8.0.12 NDK, built 2022-03-31), 37,330,956 bytes
- `dtb` — device tree blob(s) for the Pico Neo 3 board (7 FDTs, Pico 6DoF camera pinctrl nodes), 3,129,317 bytes
- `ramdisk.cpio` — decompressed first-stage ramdisk (gzip → newc cpio, 1,889,536 bytes)
- `ramdisk/` — unpacked ramdisk: `init`, `fstab.qcom`, `avb/*.avbpubkey`

Boot image header v2, 4096-byte pages, Android 10 (2021-04 patch level).
Kernel cmdline: `console=ttyMSM0,115200n8 earlycon=msm_geni_serial,0xa90000 androidboot.hardware=qcom ... androidboot.selinux=permissive buildvariant=user`

`fstab.qcom` mounts `system`/`product`/`vendor`/`odm` as dynamic logical partitions with AVB
(`avb=vbmeta_system`, `avb_keys=/avb/q-gsi.avbpubkey:...`), `userdata` as f2fs, etc.

### main_menu/ — Pico's PUI home/launcher stack (extracted from system.img `/system/priv-app`)
| File | Package | Version | Role |
|---|---|---|---|
| `PVRLauncher.apk` | `com.pvr.launcher` | 2.1.1 (1035) | **The HOME launcher / main menu entry.** `com.pvr.launcher.MainActivity` handles `MAIN` + `CATEGORY_HOME` and `pvr.intent.action.LAUNCHER_MAIN`; meta-data `isPUI=1`. Tip/Light/Video activities + `MainService`. |
| `PVRHome.apk` | `com.pvr.home` | 1.1.0 (1014) | Home content & app pages (`pvr.intent.action.HOME_REC`, `pvr.intent.action.HOME_APP`); Kotlin/AndroidX app. |
| `VRShell2.apk` | `com.pvr.vrshell` | 2.4.5 (956) | **3D VR shell / main menu environment** (Unity il2cpp, 109 MB; arm64-v8a + armeabi-v7a `libPvr_UnitySDK.so`, `libtracking_module.so`, `libunity.so`, `libil2cpp.so`). `com.pvr.vrshell.MainActivity` handles `MAIN` + `pvr.intent.action.VRSHELL`. |
| `PvrManager.apk` | `com.pvr` | 1.0 (1) | Pico's XR/VR manager system service (reference only). |
| `manifests/*.txt` | — | — | Manifest/permission summaries produced with `tools/inspect_apk.py`. |

All four declare `android:sharedUserId="android.uid.system"` and are signed with Pico's
platform certificate (`CN=AndroidTeam, OU=SW, O=Pico, L=Beijing, C=CN`,
SHA-256 `DC:30:28:9E:...:DC:D4:82`).

The complete home flow is split across the three apps: `PVRLauncher` is what Android starts
as HOME, `PVRHome` provides the 2D home feed/app list, `VRShell2` is the 3D VR environment
that talks to Pico's `com.pvr.pvrservice.PvrService`, `com.pvr.scenemanager`,
`com.pvr.verify`, `com.pvr.pm`, `com.pvr.configuration` services and `persist.pvr.*` props.

### images/ — raw ext4 partition images rebuilt from the OTA
Reconstructed from `*.new.dat.br` + `*.transfer.list` with `tools/br2img.py`
(streaming Brotli + transfer-list parser; verified ext4 superblocks, volume labels):

| Image | Size | Label |
|---|---|---|
| `system.img` | 4,277,665,792 bytes (4.28 GB) | `/` |
| `vendor.img` | 939,053,056 bytes (939 MB) | `vendor` |
| `product.img` | 296,230,912 bytes (296 MB) | `product` |
| `odm.img` | 929,792 bytes (0.9 MB) | `odm` |

They can be browsed/extracted with 7-Zip (ext4 support) or mounted in Linux.

### tools/
- `br2img.py` — converts `*.new.dat.br` + `*.transfer.list` (v4) into a raw ext4 image (streaming)
- `unpack_boot.py` — parses Android boot header v0–v2 and unpacks kernel/ramdisk/dtb + cpio listing
- `inspect_apk.py` — dumps package, sharedUserId, permissions, components, libs using pyaxmlparser
- `sdat2img_ref.py` — reference xpirt sdat2img script (for comparison)

### quest_experiment/ — "make the main menu installable on Quest" test builds
`PVRLauncher-quest-test.apk`, `PVRHome-quest-test.apk`, `VRShell2-quest-test.apk`:
the three launcher APKs above with `sharedUserId="android.uid.system"` removed and
re-signed with a debug key so a Quest will let them install. They are **not** Pico OS
and will almost certainly crash or show a black screen, because every Pico system
service/runtime they call is missing on Quest. See `quest_experiment/README.md`.

## Can this run on a Meta Quest? (short answer: no)

1. **The boot image is not portable.** Quest 2/3 bootloaders are locked and verify
   Meta-signed images (secure boot + AVB). A Pico `boot.img` cannot be flashed or booted;
   its kernel + DTB are built for the Pico Neo 3 board (`PICOA7H10` — Pico's display,
   6DoF camera, sensor and power drivers). Quest hardware/board support packages differ,
   and Pico's vendor/odm partitions, HALs, SELinux policy and system services are required
   for the OS to come up. The OTA itself also refuses to install on non-`PICOA7H10` devices.
2. **The launcher APKs are not portable.** On Quest, installing them as-is fails
   (`sharedUserId=android.uid.system` + Pico platform signature ≠ Meta platform key →
   `INSTALL_FAILED_SHARED_USER_INCOMPATIBLE`). Even if re-signed and stripped of
   `sharedUserId`, they would crash on launch on a Quest: they depend on Pico-only
   system services not present on Quest (`com.pvr.pvrservice`, `com.pvr.scenemanager`,
   `com.pvr.configuration`, `com.pvr.pm`, `com.pvr.verify`, `com.pvr.home`, ...),
   signature-level permissions, `persist.pvr.*` properties, and (for VRShell2) Pico's
   native XR runtime through `libPvr_UnitySDK.so` / `/dev/pvr*` devices.
3. **There is no existing Pico-OS-on-Quest port** to install. Running Pico OS without
   Pico hardware would require a full device bring-up (kernel, drivers, XR runtime)
   and an unlocked bootloader — neither is available on retail Quest headsets.

### Realistic alternatives
- To actually try Pico OS / PUI: use a Pico headset (Neo 3 with this exact 4.6.3 OTA, or a
  newer Pico 4 / 4 Ultra / 4 Pro).
- On a Quest, use a Quest-compatible custom launcher (e.g. piLauncher / Lightning Launcher /
  QuestPiLauncher) if the goal is a custom VR launcher UI.
- Offline, these images/APKs can be explored further with 7-Zip, jadx/apktool, etc.


## PUI Remake (fan-made menu)

pui_remake/ contains a standalone Android launcher APK (com.jucid.PicoQuest, "PUI Remake") that recreates the Pico Neo 3 PUI 4 home menu (Announcement / Highlights / Leaderboard, dock, and All Apps) using the real PVRHome/VRShell2 resources from this firmware. See pui_remake/README.md for install and details. Not affiliated with Pico/ByteDance.
