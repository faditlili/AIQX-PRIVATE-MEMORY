# X6870 stock boot-chain review — 2026-12-18

## Scope and safety
Read-only audit of the exact Infinix X6870-OP / MT6878 device and public exact-build references. No bootloader unlock, root, flashing, partition writes, or Android changes. Community-sourced images are reference artifacts, not user-generated backups and must not be flashed.

## Live device identity (RDC)
- Model Infinix X6870; product device Infinix-X6870; variant X6870-OP; SoC MT6878.
- Firmware display ID: X6870-16.3.0.160SP03(OP004PF001AZ).
- System incremental 301600017.
- vendor_dlkm and system_dlkm incremental 301600037; ODM/ODM_DLKM incremental 301600014.
- Live kernel: 6.1.157-android14-11-ga8b0b542991e-ab15601211.
- Bootloader locked; Verified Boot green; active slot _b.
- Live boot properties: dtb_idx=0 and dtbo_idx=0.
- Termux app UID cannot access /dev/block/by-name/dtbo_a or dtbo_b; adb devices reports no attached device. No root/readback route was found.

## Exact Google GKI source identified
The live uname release suffix maps to Google's Android 14 GKI 6.1 release:
- Branch android14-6.1-2025-12; version 6.1.157.
- Tag android14-6.1-2025-12_r23.
- Full source commit a8b0b542991eabd473658cc6e32f4d7eb5bcfc9c.
- Google CI build ID 15601211, matching the live uname suffix -ab15601211.
Official references:
- https://source.android.com/docs/core/architecture/kernel/gki-android14-6_1-release-builds
- https://android.googlesource.com/kernel/common/+/refs/tags/android14-6.1-2025-12_r23

The local Infinix kernel repository (branch 15, commit 23fa422a03fe3cf108fee376be4b827708f39497) is not the Google common-kernel commit identified by the live device and contains no MT6878/X6870 DTS under arch/arm64/boot/dts. Therefore the earlier generic GKI build against that source is not an exact reproduction of the live GKI source. Any future GKI build should start from the exact Google tag/commit and then validate the X6870 vendor-module ABI. The separate public X6870 GKI v6.1.195-5 repository is newer than the live 6.1.157 kernel; its module ABI report is useful reference evidence but is not the exact initial kernel baseline.

## Exact-build X6870 recovery reference and vendor_boot
Community device tree:
- https://github.com/sohamxda7/device_infinix_x6870_h781
- Branch fox_14.1, commit 3109e8e7ae38f3338fc37da5b112ccd95ebe8a2d (2026-12-14).
- device.conf pins FW=160SP03, FW_DISPLAY=X6870-16.3.0.160SP03, FW_INCREMENTAL=301600017, matching the live phone's system incremental.
- Common tree commit pinned by that device tree: 58f3d8c00883e98f8c55030701186bd44c5a32c4.
- Its prebuilt/vendor_boot-160SP03.img is 67,108,864 bytes; SHA256:
  029a68f0260686641d387eda6716a9239d9d827352c80c2a43dbec7e4bc0dce2
- This hash is pinned by the repository's stock_bases.txt and is also cited in the XDA OrangeFox release thread. It is a community-sourced exact-build reference, not a device-originated backup.
- The vendor_boot image was unpacked read-only. The extracted DTB table is 328,212 bytes, SHA256:
  629a85775217b7082e38b6513c6258e5d15b6745edce889d2b2203c1f2cef3fe
- The single raw base FDT entry is 328,148 bytes, SHA256:
  1f290e332831cded86dae776d52434f3de4d40d69b345a83f956c34bde437acf
- Decompiled DTS is 402,031 bytes, SHA256:
  415474548e1ff947ecc9a9261c714a5e991005aa7e455d48a8455906dd6ab889
- Root model/compatible identify MT6878. The base tree contains a generic touch-panel0 node and a Goodix fingerprint node (mediatek,goodix-fp), but no X6870-specific panel/touch controller details. The separate DTBO overlay remains required.
- Artifacts are preserved under local audit/artifacts/160SP03/ and the original vendor_boot image remains in local references/x6870-recovery-stockbase/.

## Hardware evidence from exact-build device configuration
- /odm/etc/vconfig/tran_fp/tran_fp_project_info.json identifies Goodix GW9598 under-display fingerprint hardware and display module tm / display IC nt37703a.
- The exact X6870 recovery BoardConfig reports 1080x2436 display at density 440 and selects FocalTech FT3683G touch.
- The recovery tree's focaltech_ft3683g.ko SHA256 is eaae70d2001a547555384be798a4c393174f92ad595e9e6f309283f7385c8c17, exactly matching the X6870 stock module inventory row in sohamxda7/kernel_infinix_mt6878 (partition odm_dlkm). This is strong evidence for the FocalTech controller, though live driver binding was not directly read from sysfs.
- The recovery tree's adaptive-ts.ko is intentionally modified: its hash differs from the stock inventory. Do not treat it as an unmodified stock module.
- The recovery BoardConfig comments report module vermagic 6.1.157-android14-11-g96f885be21ae, while live uname is 6.1.157-android14-11-ga8b0b542991e-ab15601211. This mismatch must be accounted for in any module-loading plan; the recovery project's ABI/modversions claim is not a substitute for validating actual module loader flags and symbol CRCs.

## Exact DTBO dependency derived from OTA metadata
- OTA checker record: https://otachecker.com/ota/4469
- Source build: X6870-16.3.0.150SP06(OP006PF001AZ).
- Target build: X6870-16.3.0.160SP03(OP004PF001AZ), matching the live phone.
- OTA package size: 461,902,265 bytes. Only a 627,208-byte metadata range was downloaded; the full OTA package was NOT downloaded.
- Metadata artifact: local audit/artifacts/x6870-160SP03-payload-metadata.bin, SHA256:
  bfda579b181bde3e4d808a819b2ca6871cd9af0780e388584c6390e337e80e60
- Parsed DTBO partition size: 8,388,608 bytes.
- Source DTBO SHA256 (150SP06 OP006): 73da57de7ca599e22b204d3da735b76f2933f35deaaae082985cc9361feb348b
- Target DTBO SHA256 (160SP03 OP004): 84be60c3cc366d3a00f64bb61c5c348bbcf7eeef002c788df9b0a5cce22300c3
- The dtbo update consists of 2 SOURCE_COPY operations, 1 BROTLI_BSDIFF operation (718-byte patch blob), and 4 ZERO operations. Therefore the target DTBO cannot be reconstructed from this incremental OTA metadata/patch alone without the exact source DTBO image.
- A third-party listing for the source 150SP06 OP006 full ROM is about 10.5 GB and no separate DTBO was found. It was not downloaded. Do not substitute OP004/IN004/other-region images or other models.

## Current assessment
- Exact live GKI source commit/build identified: YES.
- Exact-build vendor_boot reference acquired and checksum verified: YES (community reference only).
- Base DTB extracted and decompiled: YES.
- X6870 board-specific DTBO overlay: NOT ACQUIRED.
- Exact stock boot/init_boot/vbmeta and all partition images: NOT ACQUIRED.
- Full device backup, off-device copies, tested rollback and rescue route: NOT ESTABLISHED.
- No completed custom kernel image or Linux boot test.

## Next safe steps
1. Obtain the source DTBO image whose SHA256 is 73da57de... from an exact 150SP06 OP006 source, or obtain the target DTBO image with SHA256 84be60c3... from a trusted exact-build source. Verify hashes before using it.
2. Decode the actual DTBO overlay index 0 and compare it with the extracted base DTB to identify board-specific panel, touch, power, PMIC and peripheral configuration.
3. Pin the exact Google GKI source commit and corresponding build toolchain; validate vendor modules, vermagic and symbol CRCs before any new build.
4. Acquire exact stock boot/init_boot/vbmeta/DTBO backups and prove a rollback/rescue route before any boot-related experiment.
5. No bootloader unlock, flashing, partition writes or Android modifications without separate explicit approval.
