# Linux-X6870 — سجل تقدم مشروع Linux الكامل

آخر تحديث موثق: 2026-12-18

## الهدف والنطاق

استكشاف إمكانية تشغيل Linux بإقلاع مستقل على هاتف Infinix X6870، مع الحفاظ على Android الأصلي واستقرار الجهاز. Ubuntu الحالية داخل PRoot هي بيئة userspace فوق نواة Android، وليست Linux full boot.

المشروع مستقل عن AI-QUANT-X وعن تطبيق Android Stage 0. مساحة العمل المحلية:
`~/Linux-X6870`

## الحالة الحالية

- الجهاز: Infinix X6870، ARM64، Android 16، SoC/board platform المبلغ عنهما MT6878.
- Bootloader مقفل: `ro.boot.flash.locked=1`، Verified Boot green، الجهاز يعمل على slot `_b`.
- Termux غير مروّت؛ صلاحيات التطبيق لا تسمح بقراءة بعض معلومات bootconfig وsysfs و/proc.
- لم يُفتح bootloader، ولم يتم تفليش أي صورة، ولم تُعدّل أقسام الجهاز.
- لم يُنتج أو يُختبر Linux image قابل للإقلاع على X6870.

## مصادر النواة والمرجع

### Infinix MT6878 kernel source

- المستودع: https://github.com/infinix-note50xs/android_kernel_infinix_mt6878
- المسار المحلي: `~/Linux-X6870/sources/infinix-kernel`
- الفرع: `15`
- commit: `23fa422a03fe3cf108fee376be4b827708f39497`
- المصدر يشير إلى Kernel 6.1.157، المطابق لإصدار النواة الذي ظهر على الهاتف.
- بوابة Infinix الرسمية تسرد حزمة `android15_kernel_MT6878` لأجهزة GT 30 وNOTE 50S 5G وNOTE 50X 5G: https://opensource.dev.infinixmobility.com/
- فحص الشجرة المتاحة لم يجد X6870-specific device tree أو defconfig أو DTB/DTBO خاصاً باللوحة؛ لذلك لا تكفي الشجرة الحالية وحدها لعملية bring-up على هذا الهاتف.
- يجب عدم وصف مستودع GitHub بأنه رابط رسمي مباشر من البوابة دون إثبات الربط.

### CMF Phone 1 MT6878 reference

- المستودع: https://github.com/rajmahavir/cmf-mainline
- المسار المحلي: `~/Linux-X6870/references/cmf-mainline`
- commit: `7aa0cfd967e0e729b0ca43b76517d564d52fa1ee`
- مرجع تقني مفيد لمعمارية MT6878، لكنه يستهدف CMF Phone 1 وليس X6870.
- وثائق المشروع تسجل ميزات عاملة ومشكلات متبقية في Wi-Fi/modem cold boot وsuspend والكاميرا وغيرها.
- لا يجوز نسخ DTS/DTB/DTBO أو firmware من CMF إلى X6870 لمجرد اشتراكهما في SoC؛ اختلاف اللوحة والشاشة واللمس والطاقة والتوصيلات قد يمنع الإقلاع أو يسبب ضرراً.

## بيئة البناء

- Ubuntu 24.04.5 LTS ARM64 داخل PRoot.
- تم تثبيت أدوات بناء النواة: `bc`, `bison`, `flex`, `libelf-dev`, `libssl-dev`, `dwarves`, `device-tree-compiler`.
- الأدوات الأساسية الأخرى المثبتة سابقاً تشمل GCC/G++ وClang/LLD 18 وCMake وNinja وGit وPython وJava 21.
- Android SDK command-line tools موجودة في `/opt/android-sdk/cmdline-tools/latest`. لا تفترض أن جميع SDK/NDK/Build Tools مكتملة أو أن التراخيص مقبولة دون فحص جديد.

## تجارب البناء ونتائجها

1. تجربة Generic GKI من مصدر Infinix على إعداد `gki-6.1.157`:
   - محاولة NDK Clang 23 توقفت بسبب تحذير أصبح خطأ `-Werror` في `arch/arm64/kvm/sys_regs.c`.
   - محاولة Ubuntu Clang/LLD 18.1.3 تجاوزت موضع الخطأ السابق وبدأت تجميع مكونات ARM64 متعددة.
   - أُوقف البناء عمداً قبل إنتاج ملف `Image` لتقليل الحرارة والحمل على الهاتف.
   - مخرجات البناء الجزئية في `/root/Linux-X6870-build/gki-6.1.157-clang18`.
   - النتيجة: تحقق جزئي من toolchain وإمكانية تجميع أجزاء GKI فقط؛ ليس بناء نواة مكتملاً، وليس kernel مخصصاً للهاتف.
2. لا توجد صورة boot صالحة أو تجربة إقلاع Linux على X6870 حتى تاريخ هذا السجل.

## بوابات الاستقرار — شروط إلزامية قبل أي محاولة إقلاع

1. تحديد نسخة/لوحة X6870 الدقيقة والمنطقة والبناء، والشاشة ومتحكم اللمس والتخزين وPMIC والمودم والاتصال.
2. الحصول على stock firmware مطابق تماماً لنسخة الجهاز والبناء، بما يشمل DTB/DTBO وvendor firmware اللازمة.
3. نسخ احتياطي كامل وموثّق للأقسام ذات الصلة، مع SHA-256 ونسختين خارج الهاتف وخطة استعادة مجرّبة.
4. إعداد X6870 DTS/DTB حقيقي؛ لا تستخدم CMF DTS مباشرة.
5. بناء قابل للتكرار على host مناسب وفحص config وDTB/DTBO وmodules وABI وImage والتحذيرات.
6. وجود rescue path وخطة rollback مثبتتين قبل أي تغيير لقسم قابل للإقلاع.
7. اختبارات مرحلية قابلة للتراجع تشمل الشاشة واللمس والتخزين والشحن والحرارة والشبكات والاتصال الخلوي والصوت والسكون وإعادة التشغيل.

## حدود الصلاحية والسلامة

- لا فتح bootloader، لا root، لا تفليش، لا تعديل partitions، ولا مسح بيانات دون إذن منفصل وصريح.
- الإذن العام بالتطوير لا يشمل هذه الإجراءات عالية المخاطر.
- لا تستخدم firmware أو OTA لمنطقة/نسخة مختلفة كأنها نسخة احتياطية مطابقة.
- لا تعتبر نجاح Generic GKI أو نجاح PRoot دليلاً على دعم الإقلاع المستقل.
- الأولوية لاستقرار Android الأصلي وإمكانية الاسترجاع، لا لإثبات الإقلاع بأي ثمن.

## الخطوة التالية

التركيز على جمع أدلة read-only تخص X6870 نفسه: exact build/variant، ومصدر DTB/DTBO المطابق، ومطابقة ملفات firmware. افحص الحالة المحلية وسجل التقدم قبل أي تنزيل أو بناء إضافي، ولا تكرر Generic GKI ما لم يظهر سبب تقني جديد.

## مراجع

- Infinix Open Source Portal: https://opensource.dev.infinixmobility.com/
- Infinix MT6878 kernel source: https://github.com/infinix-note50xs/android_kernel_infinix_mt6878
- CMF Mainline reference: https://github.com/rajmahavir/cmf-mainline


## Live audit update — 2026-12-18

### Device and firmware identity verified read-only through RDC
- Infinix X6870 / X6870-OP, product device Infinix-X6870, SoC MT6878, Android 16.
- System fingerprint: Infinix/X6870-OP/Infinix-X6870:16/BP2A.250605.031.A3/301600017.
- Live partition build properties include vendor_dlkm incremental 301600037, system_dlkm incremental 301600037, product/system incremental 301600037, and ODM/ODM_DLKM incremental 301600014.
- This matches the 160SP03 reference's vendor_dlkm baseline 301600037 and is consistent with the published X6870 OTA postcondition metadata. It does not replace the need to acquire and verify exact stock partition images.
- Bootloader remains locked, Verified Boot green, active slot _b.

### Exact X6870 GKI reference found
- Cloned public repository to local read-only reference path: references/x6870-gki.
- Repository: https://github.com/sohamxda7/kernel_infinix_mt6878
- Main commit: 0b202fc881c74ef232f7c2867f8965654efaf89e (2026-12-17).
- Identifies X6870 codename x6870_h781.
- Release v6.1.195-5, kernel 6.1.195-android14-11-gdc66390f7ca4.
- Its CI report says G1-G12 pass, including ABI checks for 588 X6870 stock modules across vendor_boot/vendor_dlkm/odm_dlkm/system_dlkm, symbol CRC/export checks, vendor hooks, signing certificate and config checks.
- These are build and module-compatibility checks, not proof of a successful boot on X6870 and not a mainline Linux distro port.
- Release pins firmware 160SP03 / vendor_dlkm incremental 301600037, matching the live vendor_dlkm incremental property.
- The repo includes stock config and module inventories, but no X6870 DTS/DTB. Its source archive is Google Android common GKI source. Do not flash its AnyKernel package.

### Stock config validation
- The exact-device reference includes ci/checks/common/stock_config.txt for Linux/arm64 6.1.157.
- Compared it with the earlier partial generic GKI config: 14 differences.
- In a separate output directory, copied the stock config and ran make olddefconfig against the Infinix source tree.
- Result: 9 differences remain, mainly Android Clang/LLD 17 vs Ubuntu Clang/LLD 18, pahole version, and optional debug symbols absent from the source. Key settings including CONFIG_MODULE_SIG_PROTECT=y, CONFIG_TRIM_UNUSED_KSYMS=y and CONFIG_MODULE_SCMVERSION=y are accepted.
- This validates configuration processing only; no new kernel compilation was started.

### Current build state and limits
- RDC shows no active build session. The previously logged PID 18640 was stale.
- Partial output still has .config/intermediate objects only; no Image, vmlinux or modules.order.
- Local Infinix and CMF source repositories remain clean.
- Exact X6870 DTS/DTB/DTBO and verified stock partition images are still missing. Full backup, rescue path and rollback remain unproven.
- No bootloader unlock, root, flashing, partition writes or Android modifications occurred.

### Next safe steps
1. Identify the exact active panel/touch/sensor hardware from trusted exact-build sources; do not infer the active panel from the broad module inventory.
2. Locate X6870-OP DTS/DTB/DTBO and matching vendor firmware assets.
3. Pin or reproduce the matching Android Clang r487747c toolchain, then validate the stock config in a separate build output.
4. Keep build-only validation separate from boot testing. No boot test until all stability gates and rollback requirements are satisfied.


## Exact stock boot-chain and DTBO audit — 2026-12-18
A detailed evidence record is now maintained in [X6870_STOCK_BOOTCHAIN_REVIEW.md](./X6870_STOCK_BOOTCHAIN_REVIEW.md).

Key verified findings:
- Live kernel 6.1.157-android14-11-ga8b0b542991e-ab15601211 maps to Google's Android14 GKI 6.1 tag android14-6.1-2025-12_r23, full commit a8b0b542991eabd473658cc6e32f4d7eb5bcfc9c, CI build ID 15601211. The local Infinix source branch is not this GKI commit and contains no MT6878/X6870 DTS.
- Exact-build community device tree sohamxda7/device_infinix_x6870_h781 commit 3109e8e7ae38f3338fc37da5b112ccd95ebe8a2d pins FW 160SP03 / incremental 301600017, matching the live phone.
- Its stock vendor_boot reference SHA256 is 029a68f0260686641d387eda6716a9239d9d827352c80c2a43dbec7e4bc0dce2. Extracted base FDT SHA256 is 1f290e332831cded86dae776d52434f3de4d40d69b345a83f956c34bde437acf. The base tree is MT6878-generic; board-specific overlay index 0 is still required.
- Phone configuration identifies Goodix GW9598 fingerprint and display IC nt37703a; the exact-device recovery tree identifies FocalTech FT3683G touch, and its module hash matches the stock X6870 module inventory. The module's vermagic differs from the live kernel release and requires ABI/module-loader validation.
- OTA metadata analysis identified source DTBO hash 73da57de7ca599e22b204d3da735b76f2933f35deaaae082985cc9361feb348b and target hash 84be60c3cc366d3a00f64bb61c5c348bbcf7eeef002c788df9b0a5cce22300c3 (both 8 MiB). The target update depends on the source 150SP06 OP006 DTBO; only 627,208 bytes of metadata were downloaded, not the full OTA.
- No exact DTBO, full partition backup, tested rollback or rescue path yet. No unlock/root/flash/partition writes or Android modifications.


## Hosted Ubuntu desktop environment on the X6870 — 2026-12-18 (separate from native Linux boot)
- Ubuntu 24.04.5 ARM64 remains installed through Termux `proot-distro`; this is a hosted user-space environment, not a native/bootable Linux port.
- Termux:X11 1.03.01+20261208-1 and XFCE are installed; the user previously confirmed the desktop appeared. XFCE processes were still active during this follow-up.
- Added Termux launcher `~/bin/linux-x6870-gui` to start/reuse Termux:X11, start PulseAudio and enter Ubuntu XFCE. Syntax validated; cold-start/reboot behavior is not yet tested.
- Android shared storage is available inside Ubuntu as `/root/Android-Storage` -> `/storage/emulated/0`; read/write tests passed. Existing AI-QUANT-X folders were visible and not modified.
- Audio bridge: Termux PulseAudio 17.0 over loopback TCP; Ubuntu pulseaudio-utils installed. `pactl info` connected and a generated WAV was sent through `paplay` successfully. Actual user-perceived volume/quality remains unconfirmed.
- Android build environment confirmed: Java 21.0.13, Gradle 9.1.0, CMake 3.22.1, Android SDK platform 36, build-tools 36.1.0, adb, NDK 31.0.16996043. NDK toolchain path is in PATH; Clang 23.0.1 compiled a test shared library verified as ELF64 AArch64 for API 24.
- Epiphany/WebKitGTK 46.5 was installed, but WebKit's bubblewrap sandbox cannot inspect `/dev/snd` under PRoot and the GUI browser aborts. A wrapper `linux-browser` and XFCE menu entry delegate links to Android's default browser; this fallback is not yet visually tested.
- Termux API CLI 0.60.1 is installed. The phone's Termux source is F-Droid 0.119.0-beta.2; matching F-Droid companion APK Termux:API 0.54.1 was downloaded to Android Downloads (3.8 MiB, SHA256 `db1c0f87fa09453566ed3298a505a6dbac4817b0606351a68964ab921c03baf4`). Companion APK is not installed yet; clipboard get/set remains untested and awaits the user's Android installation approval.
- No bootloader unlock, flashing, partition writes, root changes or firmware modifications. Android remains intact. Native Linux boot gates remain unchanged and unmet.


### SDK architecture cleanup and final inventory — 2026-12-18
- `sdkmanager --list_installed` works and lists Android platform 36, build-tools 36.1.0, platform-tools 37.0.3 and ARM64 CMake 3.22.1.
- Two x86-64 executables had been placed inside the ARM64 SDK tree: CMake `3.22.1.google-x86_64` and the new `cmdline-tools/latest/bin/android` CLI. Both were moved, not deleted, to `/root/.cache/android-sdk-quarantine/`. The ARM64 CMake and Java-based sdkmanager still work. sdkmanager prints a deprecation notice; the proposed replacement binary is x86-64-only and cannot run on this ARM64 device.
- ADB 37.0.1 is installed; `adb devices` reports no attached devices. Git, Python 3.12.3, Node 18.19.1, npm 9.2.0, GCC 13.3.0 and Ninja 1.11.1 are available.
- Updated the GUI launcher so that when XFCE is already active it enters an Ubuntu shell with DISPLAY and PulseAudio variables set; script syntax passes.


### NDK stability caveat — 2026-12-18
- `/opt/android-sdk/ndk/31.0.16996043/source.properties` identifies the installed toolchain as `31.0.16996043-beta1`, not stable.
- Google's NDK downloads page identifies r30 (`30.0.16248370`) as latest LTS and r31 beta1 as prerelease. The listed Linux r30 package is x86_64, while the Linux ARM64 package is listed for r31 beta1. Therefore r31 beta is currently the native ARM64-host option on this phone; do not call it stable. Pin per project and validate native builds. A stable native ARM64 path requires an official ARM64 LTS package or a separate x86_64 build host.
- The NDK shared-library probe passed, but no real Gradle/AGP app build was run in this session.


## Clipboard bridge investigation — 2026-12-18 (Termux:X11 / XFCE)
- Termux:X11 Android app version reported by user: `1.03.01-5fb3fe4-13.12.26`; accepted as the installed 1.03.01 line, no reinstall performed.
- User located the setting named **Clipboard sharing** in Termux:X11 Preferences and confirmed it is **ON**.
- Ubuntu 24.04.5 PRoot + XFCE session was already running. `~/bin/linux-x6870-gui` correctly detected this and opened an Ubuntu shell with GUI/audio environment. The recurring `groups: cannot find name for group ID 1077` message is non-fatal; shell prompt appeared.
- `xclip` is installed inside Ubuntu. Within the active X11 session, `echo -n "UBUNTU_TO_ANDROID_TEST" | xclip -selection clipboard` succeeded, and `xclip -selection clipboard -o` returned the same text. The user then pasted `UBUNTU_TO_ANDROID_TEST` into an Android app, verifying **Ubuntu/X11 → Android** clipboard transfer.
- Reverse direction is **not verified and currently failing**: after the user copied fresh Android-side test strings (including `ANDROID_TO_UBUNTU_TEST` and `ANDROID_CLIPBOARD_NEW_731`), `xclip -selection clipboard -o` continued to return the old `UBUNTU_TO_ANDROID_TEST` value. Clipboard sharing is ON, so do not attribute the failure to the toggle being off.
- Running `xclip` after exiting Ubuntu in plain Termux reports that the program is not installed there; this is expected because it was installed only in Ubuntu. No need to install a second copy in Termux for the current test.
- Earlier Termux:API CLI `termux-clipboard-get/set` calls returned exit code 0 but did not transfer clipboard contents. Do not repeat those identical tests or reinstall the companion APK without a new diagnostic reason.
- **Current conclusion:** one-way transfer Ubuntu → Android is demonstrated; Android → Ubuntu is unresolved. Do not claim full bidirectional clipboard synchronization or create permanent clipboard wrappers yet.
- **Next investigation:** inspect Termux:X11 clipboard receiver/logging and selection ownership/event behavior, then run one controlled Android-to-X11 test while observing whether X11 receives a selection update. Avoid repeating the same copy/read loop without new instrumentation.
- User asked to pause and continue tomorrow. Leave the environment and settings unchanged; no package reinstalls, permission changes, root, flashing, or partition modifications.

## Desktop design and browser troubleshooting — 2026-12-18 (RDC / Ubuntu PRoot / XFCE)

### User goal and device constraints
- User requested a complete, more futuristic desktop redesign suitable for the phone's portrait display, explicitly prioritizing visual quality over download size. Device remains Infinix X6870, Android 16, ARM64. User screenshots show a narrow portrait viewport; screenshot dimensions include Android and Termux:X11 chrome and must not be treated as the X server's actual framebuffer resolution.
- User repeatedly reported that earlier icon-size changes did not visibly enlarge desktop file icons. Spacing changed, but icon artwork remained tiny. User rejected claims of success based only on stored settings.

### NEBULA X design work attempted
- Orchis dark teal theme assets, Tela Circle Dracula icon theme assets, and a custom NEBULA X wallpaper asset were prepared/installed in Ubuntu. Dock/panel settings were also adjusted. These were design experiments, not a completed validated redesign.
- The visible follow-up screenshot still showed the plain dark navy desktop, very small File System/Home icons, and an only partially transformed bottom panel. This is direct evidence that the theme/wallpaper/icon redesign was not fully applied or rendered as intended.
- Wallpaper SVG was converted to /usr/share/backgrounds/nebula-x-wallpaper.png at 1080×2087 using rsvg-convert. XFCE backdrop properties were set to that PNG and icon size was set to 128 (later font size 18). However, no subsequent user screenshot verified the new wallpaper or enlarged icon artwork. Do not report those visual outcomes as successful until verified.
- The icon theme's DesktopDefault/DesktopSizes metadata was adjusted and an icon-cache refresh was attempted; gtk-update-icon-cache was slow/hung and was stopped. Cache refresh completion is unconfirmed.
- A forced xfdesktop reload/restart was attempted. Avoid restarting desktop components blindly; inspect the active session and preserve user work first.
- A backup of previous NEBULA-related settings was recorded at /root/.config/NEBULA-X/backups/20261218-130048 (verify its existence before relying on it).

### Browser investigation and evidence
- User clarified that the immediate purpose was simply to try YouTube. Browser screenshot showed a browser window with tabs/address bar, but the content area was white and status showed Loading…; this is not a successful browsing test.
- Ubuntu network connectivity itself was verified: curl -IL https://example.com returned HTTP/2 200 and the response body contained Example Domain HTML. DNS resolution for example.com/google.com also worked in recorded checks. Thus the phone/Ubuntu network path was not the demonstrated blocker.
- Epiphany was present. Initial WebKit launch under PRoot encountered sandbox/device-access issues (including /dev/snd); a test with WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 proceeded further and spawned WebKit processes. A later fresh private-instance launch ran profile migration and aborted with a profile-migrator error about a missing/moved web-app profile directory. Epiphany is not yet proven stable.
- The screenshot's browser identity is not conclusively established from process evidence; do not assume the visible browser window was the Epiphany instance. Screenshot tab text included “Testing in Chromium”, so the visible window may be Chromium or a Chromium-based browser. No verified Chromium executable/package was found in the inspected Ubuntu PATH/package listing during these checks.
- A wrapper /usr/local/bin/epiphany-x11 was configured with WebKit sandbox/compositing workarounds and GTK_A11Y=none; a local XFCE browser launcher was pointed to it, and WebBrowser=epiphany was added to ~/.config/xfce4/helpers.rc. These settings were written but not visually validated after the final adjustment.
- Security qualification: WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 disables WebKit sandbox protections. Do not present this as a safe permanent browser configuration or encourage sensitive browsing with it. Prefer a safe Android-browser handoff or a browser/runtime configuration that retains sandboxing. If used temporarily for diagnosis, limit it to trusted test sites and restore sandboxing afterward.
- The final test showed WebKitNetworkProcess/WebKitWebProcess spawned, but the Epiphany parent exited shortly afterward; no screenshot confirmed that a web page rendered. Do not claim that browsing or YouTube works.
- YouTube has not been tested successfully yet. The user intended to try YouTube; no successful video playback, audio, controls, or hardware acceleration was verified.

### Current truthful status
- XFCE desktop is visible and interactive enough to show desktop icons, panel, and browser window, as evidenced by user screenshots.
- Requested futuristic redesign remains incomplete: wallpaper, icon artwork scale, and dock appearance still need visible verification and likely correction.
- Browser window launch was observed, but web page rendering is unresolved. Ubuntu outbound HTTPS works by curl; WebKit/Epiphany rendering/profile lifecycle is unresolved. YouTube playback/audio are untested.
- No changes were made to Android bootloader, firmware, partitions, root state, or native Android app APK in this design/browser work. These were Ubuntu user-space configuration/package changes only. Earlier distinction remains: live Termux scripts and settings have not yet been fully integrated into Android app source or a rebuilt APK.

### Next safe actions
1. Reinspect active XFCE session, display dimensions/scaling, actual desktop icon renderer settings, and current wallpaper property before changing more values. Capture/obtain a new screenshot after each controlled change.
2. Make desktop icon artwork size and label font independently visible at portrait scale; verify with the user instead of trusting xfconf values alone.
3. Inspect the installed browser executable and exact desktop launcher behind the visible Chromium-labelled window. Prefer a browser handoff to Android if sandboxed Linux browsing cannot be made reliable.
4. Diagnose Epiphany profile migration using a clean, explicitly separate profile and normal sandbox first. Do not leave WebKit sandbox disabled as a permanent configuration.
5. Only after a normal page renders, test YouTube page loading, then a short video, then audio output separately. Do not infer playback from page loading.
6. After UX is validated, port stable launcher/lifecycle changes into Android project source and rebuild/test APK; current user-space changes alone do not update the APK.

### Scope and safety
- No bootloader unlock, root escalation, flashing, partition writes, firmware modification, or Android system modification occurred.
- No native Linux boot was attempted. Ubuntu remains PRoot hosted by Android.
- Do not mix this project with AI-QUANT-X.
