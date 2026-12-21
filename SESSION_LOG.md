# Session Log — سجل الجلسات

## 2026-12-17 — تنظيم مستودع الذاكرة

### المنجز
- فحص الملفات الأربعة الأساسية الموجودة قبل التغيير: README والسياق الرئيسي وسجل الجلسات وجرد البنية التحتية.
- الإبقاء على الملفات الأصلية ومساراتها لتجنب كسر الروابط القديمة أو فقدان مرجع سابق.
- إضافة `PROJECT_STATUS.md` كلوحة حالة مختصرة للمشاريع.
- إضافة `DECISIONS_LOG.md` لفصل القرارات والقيود الدائمة عن السجل الزمني.
- إضافة `docs/REPOSITORY_GUIDE.md` لتحديد مكان كل نوع من المعلومات وقواعد منع التكرار.
- إضافة `templates/SESSION_TEMPLATE.md` لتوحيد تسجيل الجلسات الجديدة.
- إعادة كتابة README ليصبح نقطة الدخول وخريطة المستودع وروابطه.

### تغييرات GitHub
- إضافة لوحة الحالة: commit `b70b713022cb06d243d3f5d6f30ee04b466bb9cf`.
- إضافة سجل القرارات: commit `eef7710c9eb2e677e20938fdb55c948f67589b19`.
- إضافة قالب الجلسة: commit `76ccf95d18c1f0ee8162c0619c0d45344d7eddda`.
- إضافة دليل الصيانة: commit `9c62605ccd4ea1ab5a4bddaa4c018b5f4f65e276`.
- تحديث README ليصبح نقطة الدخول الجديدة.

### حدود العمل
- لم تُحذف أو تُنقل أي ملفات أصلية.
- لم تُغيّر مشاريع AI-QUANT-X أو Android Stage 0.
- لم تُجرَ أي تغييرات على Railway أو Cloudflare أو الجهاز.
- لم تُضف أي كلمات مرور أو tokens أو قيم secrets.
- هذا تنظيم توثيقي؛ لم يُجرَ اختبار برمجي للمشاريع.

### ما بقي
- التحقق من الروابط والملفات الجديدة.
- يمكن لاحقاً تقسيم السياق الرئيسي إلى ملفات مستقلة حسب المشروع، لكن الأفضل فعل ذلك على مراحل مع الحفاظ على الروابط القديمة وعدم تكرار المعلومات.


## 2026-12-17 — توثيق مشروع Android بالكامل

### المنجز
- قراءة ملفات مستودع الذاكرة الحالية قبل التحديث.
- إضافة docs/ANDROID_PROJECT_MASTER_PLAN.md بوصفه المخطط الهندسي للمنتج النهائي من Stage 0 إلى Stage 7.
- إضافة docs/ANDROID_FAILURES_AND_TEST_EVIDENCE.md لتجميع النجاحات الجزئية والإخفاقات والعوائق ومصفوفة القبول.
- تحديث README والسياق الرئيسي ولوحة الحالة وسجل القرارات لربط الوثائق الجديدة.

### المحتوى الموثق
- الهدف: تطبيق Android أصلي مستقل، دون اعتماد تشغيل على Termux أو Railway أو VPS أو خادم inference خارجي.
- المعمارية: Kotlin/Jetpack Compose، Python/Chaquopy حيث يتوافق، C++/JNI/llama.cpp، Room/SQLite/DataStore، Binance network، Model Manager، diagnostics، lifecycle، backup/restore.
- المراحل: Stage 0 Foundation، Stage 1a native inference، Stage 1b runtime، Stage 2 trading core، Stage 3 storage، Stage 4 model manager، Stage 5 UI/network/services، Stage 6 validation، Stage 7 release.
- توثيق نجاحات جزئية مثل Qwen في Termux، Kotlin compile لوحدات محددة، اختبار استخراج 50MiB، تثبيت command-line tools، وبيانات Binance.
- توثيق تعثر AAPT2/resource packaging، NDK/licenses، عدم اكتمال SDK، ADB غير المكتشف في فحص سابق، وGradle غير الموجود في PATH في جلسة Code on the Go.
- توضيح أن سبب AAPT2 الجذري غير مثبت لغياب stderr الكامل، وأنه لا يوجد إثبات موثوق لـ APK نهائي مثبت ومختبر.

### حدود الدقة
- لم يتم فحص مستودعات Android أو الجهاز في هذه العملية؛ الوثائق مبنية على الأدلة التاريخية المستعادة ولا تمثل تحققاً حياً جديداً.
- لم يتم تنزيل أي أدوات أو تعديل مشروع Android أو بوت التداول.
- لم يتم إجراء أي تغييرات على Railway أو Cloudflare.
- لا تزال قيود الإنترنت المسجلة سارية.

### ملفات/commits
- docs/ANDROID_PROJECT_MASTER_PLAN.md: commit c3d864b539fd992bb5b21903c5f25ee66b5480cb
- docs/ANDROID_FAILURES_AND_TEST_EVIDENCE.md: commit 61b7f6647e18d8de60c21a237e44721c3d784df6
- تحديثات الفهرسة والسياق والحالة وسجل القرارات نُفذت في commits لاحقة منفصلة.

### الخطوة التالية
- عند استئناف التنفيذ: فحص Gradle files والـ branch والـ working tree في مستودع Android، دون تنزيل؛ مطابقة المتطلبات مع أدوات Ubuntu المثبتة، ثم عزل AAPT2 وNDK blockers بسجلات كاملة.


## 2026-12-18 — توثيق تقدم Linux-X6870

### المنجز
- مراجعة مستودع الذاكرة الخاص `faditlili/AIQX-PRIVATE-MEMORY` والتأكد من أنه المستودع المعتمد لتجميع حالة المشاريع والقرارات وسجلات الجلسات.
- إضافة `docs/LINUX_X6870_PROGRESS.md` لتوثيق هدف Linux full boot على Infinix X6870، مصادر النواة والمرجع المقارن، بيئة البناء، تجربة Generic GKI الجزئية، العوائق، وبوابات الاستقرار.
- ربط الوثيقة من README وتحديث لوحة الحالة والسياق الرئيسي.

### نتائج موثقة
- مصدر Infinix kernel branch `15` commit `23fa422a03fe3cf108fee376be4b827708f39497`؛ لا توجد ضمن الشجرة المفحوصة ملفات X6870-specific DTS/DTB/defconfig كافية للـ bring-up.
- CMF Mainline commit `7aa0cfd967e0e729b0ca43b76517d564d52fa1ee` مرجع MT6878 فقط، ولا يجوز نقل DTB/DTS منه مباشرة إلى X6870.
- Generic GKI عبر Clang 18 وصل إلى تجميع أجزاء متعددة ثم أوقف قبل إنتاج Image؛ لا يُعد بناءً مكتملاً ولا دليلاً على قابلية الإقلاع.
- bootloader ما زال مقفلاً، ولم يحدث unlock أو flash أو تعديل أقسام.

### حدود العمل
- التغييرات توثيقية في مستودع الذاكرة الخاص فقط.
- لم تُعدّل مستودعات AI-QUANT-X أو Android Stage 0 أو مصادر النواة.
- لم يحدث أي تغيير على الجهاز أو أقسامه.
- لم تُختبر صورة Linux على الهاتف؛ لا توجد صورة قابلة للإقلاع مثبتة.

### الخطوة التالية
- متابعة استخراج/مطابقة معلومات X6870 وDTB/DTBO والـ firmware بطرق read-only، والتحقق من سجل الجهاز المحلي قبل أي عملية بناء أو تنزيل جديدة.


## 2026-12-18 — متابعة تدقيق Linux-X6870 واكتشاف مرجع GKI مطابق

### فحص مباشر عبر RDC
- اتصال localhost عبر RDC ناجح، وUbuntu 24.04.5 LTS ARM64 تعمل.
- تأكد عدم وجود جلسة بناء نشطة؛ PID 18640 كان سجلاً قديماً. مخرجات GKI السابقة جزئية ولا تحتوي Image أو vmlinux أو modules.order.
- مستودعا Infinix kernel وCMF المرجعي المحليان نظيفان.
- تم التحقق read-only من X6870-OP / MT6878، Android 16، system incremental 301600017، vendor_dlkm وsystem_dlkm incremental 301600037، وODM/ODM_DLKM 301600014. هذه القيم تتوافق مع baseline 160SP03 الذي يشير إليه مرجع GKI.

### اكتشاف مرجع X6870
- العثور على sohamxda7/kernel_infinix_mt6878، الذي يحدد X6870 بالاسم الرمزي x6870_h781.
- استنساخه محلياً إلى references/x6870-gki عند commit 0b202fc881c74ef232f7c2867f8965654efaf89e.
- مراجعة release v6.1.195-5 وتقرير G1-G12؛ التقرير يسجل نجاح اختبارات module ABI لـ 588 وحدة X6870 وفحوص الرموز والـ hooks والتوقيع والإعدادات.
- هذه الاختبارات لا تثبت إقلاع النواة على الجهاز، والمشروع Android GKI وليس توزيعة Linux مستقلة. لا تستخدم حزمة AnyKernel أو تعليمات التفليش.
- المرجع يوفر stock config وقوائم الوحدات، لكنه لا يوفر X6870 DTS/DTB.

### تجربة إعدادات stock config
- مقارنة إعداد generic GKI السابق مع stock_config.txt أظهرت 14 اختلافاً.
- في مجلد بناء مستقل، تم تشغيل make olddefconfig باستخدام إعداد X6870 الأصلي على مصدر Infinix.
- بقيت 9 اختلافات، معظمها إصدارات Clang/LLD وpahole وبعض رموز التصحيح. إعدادات module signature protection وtrim unused symbols وmodule SCM version قُبلت.
- لم يبدأ أي تجميع Kernel جديد.

### ما بقي
- DTS/DTB/DTBO مطابق لـ X6870-OP، ونسخ stock partition images، والنسخ الاحتياطي الكامل وخطة rollback ما زالت غير متوفرة.
- لم يحدث unlock أو root أو flash أو partition write أو تعديل Android.
- تم تحديث PROGRESS.md وSTABILITY_GATES.md محلياً لتوثيق هذه النتائج وتغيير حالة البوابات إلى جزئية/غير مستوفاة حسب الدليل.


## 2026-12-18 — تدقيق سلسلة الإقلاع وDTBO لهاتف X6870

### مطابقة مصدر النواة الحي
- قراءة uname من الهاتف: 6.1.157-android14-11-ga8b0b542991e-ab15601211.
- مطابقة مع Google GKI Android14-6.1-2025-12_r23، commit a8b0b542991eabd473658cc6e32f4d7eb5bcfc9c، build ID 15601211. مصدر Infinix المحلي لا يحتوي هذا commit ولا DTS خاصاً بـ MT6878؛ لذلك لا نعتبر بناء GKI السابق إعادة إنتاج للنواة الحية.

### vendor_boot وDTB
- شجرة X6870-OP exact-build في sohamxda7/device_infinix_x6870_h781 commit 3109e8e7ae38f3338fc37da5b112ccd95ebe8a2d تضبط FW 160SP03 / incremental 301600017 المطابق للهاتف.
- الحصول على prebuilt vendor_boot-160SP03 المرجعي والتحقق من SHA256 029a68f0260686641d387eda6716a9239d9d827352c80c2a43dbec7e4bc0dce2.
- استخراج DTB table وbase FDT وDTS؛ base FDT SHA256 1f290e332831cded86dae776d52434f3de4d40d69b345a83f956c34bde437acf. DTB يعرّف MT6878 عاماً، ويحتوي touch-panel generic وGoodix fingerprint، لكنه لا يحل تفاصيل اللوحة دون DTBO index 0.
- حفظ artifacts في مجلد audit/artifacts/160SP03 محلياً، والتفاصيل في docs/X6870_STOCK_BOOTCHAIN_REVIEW.md.

### أجهزة اللمس والبصمة وOTA
- إعداد ODM الحي يحدد Goodix GW9598 وبصمة العرض nt37703a.
- شجرة X6870 تحدد FocalTech FT3683G؛ hash الوحدة يطابق stock module inventory. لكن vermagic الوحدة g96f885be21ae يختلف عن uname الحي ga8b0b542991e-ab15601211؛ يلزم فحص ABI/module loader.
- تم تحليل metadata فقط من OTA بحجم 461,902,265 بايت؛ لم تُنزل الحزمة كاملة. DTBO target 8MiB يعتمد على source DTBO من 150SP06 OP006. source hash 73da57de7ca599e22b204d3da735b76f2933f35deaaae082985cc9361feb348b، target hash 84be60c3cc366d3a00f64bb61c5c348bbcf7eeef002c788df9b0a5cce22300c3. تحديث DTBO يحتوي SOURCE_COPY وBROTLI_BSDIFF صغيراً وZERO، لذا يلزم source image المطابق.
- لا يمكن قراءة /dev/block/by-name/dtbo من Termux، ولا يوجد adb device أو root. لم يحدث أي unlock/flash/partition write.
- الحالة: base DTB متوفر، DTBO مفقود، full backups/rollback/rescue غير مثبتة، لا Image مكتملة ولا boot test.


## 2026-12-18 — Ubuntu desktop integration follow-up
- Confirmed Ubuntu 24.04.5 ARM64 PRoot and active XFCE/Termux:X11 session; added `~/bin/linux-x6870-gui` as a one-command desktop entry point (syntax checked; cold-start test pending).
- Shared Android storage is mapped to `/root/Android-Storage`; read/write verified, no project files altered.
- PulseAudio 17.0 is running in Termux; Ubuntu's PulseAudio client connected and a WAV playback command succeeded. Actual audible output still needs user confirmation.
- Android development stack confirmed: Java 21, Gradle 9.1, CMake 3.22.1, SDK platform 36, build-tools 36.1.0, adb and NDK 31.0.16996043. NDK Clang 23.0.1 produced a valid AArch64 shared-library probe for Android API 24.
- Epiphany 46.5 installed but WebKit sandbox startup fails under PRoot due to `/dev/snd` access. Added an Android-browser handoff wrapper/menu item; not yet visually tested.
- Installed Termux API CLI 0.60.1 and staged matching F-Droid companion APK 0.54.1 in Android Downloads. Companion app not installed, so clipboard bridge is pending and not yet tested.
- This is Ubuntu PRoot hosted by Android, not a native bootable Linux OS. No bootloader/partition/firmware changes.


## 2026-12-18 — SDK architecture cleanup
- SDK manager inventory succeeded: Android 36, build-tools 36.1.0, platform-tools 37.0.3 and ARM64 CMake 3.22.1.
- Quarantined (did not delete) two x86-64-only binaries found in the ARM64 SDK tree: the duplicate x86_64 CMake package and the newer Android CLI executable. Kept the ARM64 CMake and Java sdkmanager, which continues to work despite its deprecation notice.
- ADB 37.0.1 is installed, with no attached device. Git/Python/Node/npm/GCC/Clang/Ninja are available.
- Patched the GUI launcher existing-session branch to provide DISPLAY and PulseAudio to the interactive Ubuntu shell; bash syntax validated.


## 2026-12-18 — NDK stability qualification
- Verified the installed NDK source.properties revision is `31.0.16996043-beta1`.
- Official Android NDK downloads currently identify r30 as LTS and r31 beta1 as prerelease; the published Linux ARM64 package is for r31 beta1, while r30 Linux is listed as x86_64. Thus the phone's native ARM64 toolchain is beta, not stable. Keep it pinned and validate each native project; a stable ARM64 LTS package or separate x86_64 build host is needed for a fully stable NDK path.
- Shared-library probe passed; a real Gradle/AGP app build remains pending.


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

## 2026-12-18 — NEBULA X desktop redesign and browser/YouTube investigation

### User request
- User asked for a complete futuristic redesign of the Ubuntu XFCE desktop, optimized for the portrait screen of the Infinix X6870, and said download size was not a concern.
- User's immediate browser goal was simply to try YouTube (clarified with “اردت فقط تجربة يوتيوب”).

### Desktop work and observed result
- Prepared/installed Orchis dark teal theme assets, Tela Circle Dracula icon theme assets, and a NEBULA X wallpaper asset; adjusted panel/dock-related settings.
- User screenshot after the theme attempt still showed a plain dark navy desktop, small File System/Home icons, and a partially styled bottom panel. User explicitly said the visible result had barely changed. Therefore the requested futuristic redesign is not complete.
- Converted /usr/share/backgrounds/nebula-x-wallpaper.svg to PNG at 1080×2087 and wrote XFCE backdrop settings to point to the PNG. Set desktop icon-size property to 128 and label font-size to 18. The user has not supplied a screenshot proving the new wallpaper or larger icon artwork appeared.
- Adjusted DesktopDefault/DesktopSizes metadata in the custom icon theme. An icon-cache update became slow/hung and was stopped; cache completion is unverified.
- An earlier NEBULA backup path was noted as /root/.config/NEBULA-X/backups/20261218-130048; verify before depending on it.

### Browser troubleshooting
- User screenshot showed a browser window with address/search field and multiple tabs, but a blank white page and Loading…. This is not successful browsing.
- curl from Ubuntu to https://example.com returned HTTP/2 200 and valid HTML; DNS/network reachability were working in those tests.
- Epiphany is installed. WebKit startup under PRoot showed sandbox/device-access problems. Disabling the WebKit sandbox allowed child WebKit processes to start, but this disables a security boundary and is not suitable as a permanent safe fix.
- A fresh private Epiphany profile attempt later aborted during profile migration with missing/moved web-app profile directory errors. Epiphany's stable operation is not verified.
- Visible screenshot tab text included “Testing in Chromium”; visible browser identity was not conclusively mapped to the Epiphany processes. No verified Chromium executable/package was found in the Ubuntu PATH/package checks.
- Configured /usr/local/bin/epiphany-x11 with temporary WebKit sandbox/compositing workarounds and updated XFCE browser launcher/helper settings. Final configuration has not been visually tested.
- WebKit child processes appeared, but Epiphany's parent process exited shortly afterward. No rendered web page was verified.
- YouTube page loading, video playback, audio, and hardware acceleration have not been tested successfully.

### Accurate outcome
- XFCE remains visible and a browser window can be opened.
- Ubuntu HTTPS connectivity is demonstrated by curl.
- Desktop redesign remains visually incomplete.
- Browser rendering remains unresolved; YouTube playback/audio are untested.
- No Android APK was rebuilt and no Android native app source was updated by these desktop experiments. Changes were in Ubuntu user-space packages/configuration only.
- No bootloader/root/flash/partition/firmware changes occurred; no native Linux boot was attempted.

### Next steps
1. Inspect active XFCE session, actual display resolution/scaling and icon renderer; adjust icon artwork scale and label font separately, verifying every change with a fresh screenshot.
2. Identify the exact executable behind the visible browser launcher/window.
3. Prefer a safe Android-browser handoff or diagnose Epiphany using a clean profile with WebKit sandbox enabled. Do not leave WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 enabled for normal browsing.
4. Once a normal page renders, test YouTube page loading, then video playback, then audio separately.
5. Integrate only validated lifecycle/launcher fixes into the Android project source and rebuild/test the APK; do not claim the APK contains the current Termux/Ubuntu changes.


## 2026-12-18 مساءً — إعادة ترتيب المشاريع وإزالة تطبيقي Linux

### قرار المستخدم
- أوضح المستخدم أن الأولوية يجب أن تعود إلى مشروع تطبيق Android الأصلي بدلاً من مواصلة استنزاف الوقت في Linux X6870.
- المشروع المقصود وفق اسم المستودع المسجل: `AI-QUANT-X-Android` (Stage 0–7). يجب إبقاؤه منفصلاً عن بوت التداول Python `AI-QUANT-X` وعن مستودع الذاكرة `AIQX-PRIVATE-MEMORY`.
- المستخدم طلب الاحتفاظ بـ Termux:API لمشروع لاحق؛ لا تحذفه.

### إجراءات RDC المنفذة والنتائج
- الجهاز المتصل: `localhost`، RDC device ID `20aa6859-917f-4516-ab08-4810657e543e`.
- فحص الحزم أكد وجود `com.termux` و`com.termux.x11`، ووجود تطبيقي Linux قبل الإزالة.
- أمر `pm uninstall --user 0` فشل بخطأ داخلي Android AppOpsService؛ لم يُعتبر نجاحاً.
- فتح واجهة إلغاء التثبيت عبر Android intent، وأكد المستخدم إتمام الإزالة لكل تطبيق على حدة.
- تحقق لاحق بـ `pm path`: `com.faditlili.linuxx6870` و`com.faditlili.linuxx6870.poc` لم يعودا مثبتين.
- تحقق `pm path` أكد بقاء Termux وTermux:X11.
- Termux:API: طلب المستخدم صراحة إبقاءه. لم يُجرَ في هذه الجولة فحص package مباشر يثبت حالة companion APK؛ لا تدّعِ ذلك.
- تحققت مجلدات المصدر: `~/Linux-X6870/android-app` و`~/Linux-X6870/android-app-vnc-poc` و`~/AI-QUANT-X-ANDROID` موجودة. لا تخلط مجلد بوت التداول `~/AI-QUANT-X-ANDROID` مع مستودع تطبيق Android.
- فحص `~/bin/linux-x6870-app-status` بعد إزالة التطبيقين أعاد `STATE=READY` مع XFCE PID وX11 socket؛ Ubuntu/XFCE بقيت تعمل ولم تُحذف.

### ما لم يحدث
- لم تُحذف Ubuntu أو Termux أو Termux:X11 أو Termux:API عمداً.
- لم تُحذف مجلدات المصدر أو النسخ الاحتياطية.
- لم يبدأ بناء تطبيق Android ولم يُعدّل مستودعه في هذه الجولة.
- لا يوجد APK نهائي مثبت ومختبر مؤكداً حتى الآن.

### الخطوة التالية
- استئناف `AI-QUANT-X-Android`: تحديد نسخة Stage 0 الصحيحة من المستودع/الأرشيف، فحص Gradle/AGP/SDK/NDK والاعتماديات وGit status، ثم بناء تدريجي واختبار APK على الهاتف. لا تبدأ تنزيلات كبيرة أو تبديل toolchains قبل إثبات الحاجة.


## 2026-12-19 — Android parity build and Telegram command integration

### Workspace and branch
- Continued only in ~/AI-QUANT-X-ANDROID-QWEN-WORK, branch integration/qwen35-android-standalone, HEAD observed as 8a7fd59.
- Kept Python bot repository and its local changes separate. Preserved pre-existing Android workspace changes; no reset, clean, merge, or push.

### Implemented
- Added Telegram private-chat command polling, restricted by configured chat ID and sender ID. Commands: status, balance, performance, risk, positions, history, coverage, shadow-intel, count, pause/resume, and force-exit paper positions.
- Force-exit uses a fresh live market price and refuses to close if no price is available. Added authorization and fail-closed unit tests.
- Integrated polling start/stop with engine lifecycle; updated setup instructions to specify private chat.
- Added docs/android/ORIGINAL_PARITY_STATUS.md describing ported modules, Android-specific substitutions, intentionally omitted server paths, and validation limits.
- Version 0.5.0-parity-hardening / versionCode 5.

### Tests and build
- Android suite: 23 tests passed. Original regression suite: 262 tests passed against Android-packaged Python modules. Python compileall succeeded.
- Gradle debug APK build: BUILD SUCCESSFUL. Package com.aiquantx.android, target SDK 36, versionCode 5, versionName 0.5.0-parity-hardening.
- zipalign and apksigner verification passed. Debug signature only; not release APK.
- APK size 214,397,951 bytes, SHA-256 4edef861cc376cbe4cd74e170453fe1e528a03f7cacd390fc1f4a7720bf679f2; copied to shared Downloads.

### Not proven
- APK not installed or launched on Android; ADB had no attached device.
- No on-device GGUF import/inference, PIN lifecycle, Telegram bot exchange, or long-running engine test.
- ML remains disabled; no compatible model artifact/dependency set validated.
- No claim of final release or complete parity is justified by these tests.

### Next instruction
- User requested updating this memory repository first, then inspecting the original Android repository file-by-file and comparing it with the work branch. Use actual repository contents and hashes, not assumptions from the workspace report. Do not merge/push or alter main during this audit.


## 2026-12-19 — File-by-file parity audit against canonical AI-QUANT-X main

- Updated private memory first, then cloned canonical AI-QUANT-X main separately at 4b438ab and the original Android Stage-0 repository main at f47e46f. Neither source repository was modified.
- Canonical AI-QUANT-X main: 262 tracked files (97 runtime Python modules, 108 tests, 10 scripts, 47 other files). Android package has 72 Python sources (69 corresponding modules plus android_bridge.py, android_dashboard_api.py, telegram_notifier.py).
- Runtime module parity: 38 identical, 31 modified, 28 missing.
- Dashboard main has 12 files; Android has 11. Nine shared assets differ, two are identical, and pro_boot.js is missing as a separate asset but boot code is inline. Android bundle tests compare against local SOURCE-SHA256SUMS, not canonical main. Android API lacks /api/pro/market-intelligence.
- Main engine lifecycle lock/rollback, diagnostics, Qwen advisory, training-data and Edge task paths are absent/reduced in Android. Multiple safety checks in coverage, indicators, correlation, symbol scanner, order book, optimizer, BT2, Edge and ML2 were reduced.
- Native Qwen model import/chat UI exists but is not integrated into the engine advisory context. ML remains disabled and ML2 remains research-only. Telegram commands are partial. Backup is manual/local, not scheduled/offsite. No foreground service keeps the trading engine continuously alive.
- Corrected prior test claim: tests/_env.py inserts project root first, so the earlier 262-test run cannot be claimed as testing app/src/main/python. Isolated selected regression runs against Android package produced 189 tests: 109 failures, 36 errors, 1 skipped; another 34 tests: 19 failures, 14 errors. The wider isolated suite was interrupted during a long optimizer noise test and is incomplete.
- Android-specific tests remain 23 passed; Gradle debug build, zipalign and apksigner passed. No Android install/launch or real Qwen/PIN/Telegram device validation.
- Full audit report: docs/ANDROID_PARITY_AUDIT_2026-12-19.md.


## 2026-12-19 — توحيد تطبيق Android ودمج Qwen محلياً

### نطاق العمل
- مساحة العمل: `~/AI-QUANT-X-ANDROID-QWEN-WORK`.
- الفرع المحلي: `integration/qwen35-android-standalone`، HEAD الأساسي قبل تعديلات اليوم `8a7fd59` (فرع `android/standalone-v1`).
- لم تُجرَ عمليات reset أو clean أو حذف للـ backups؛ بقيت تغييرات working tree السابقة محفوظة.
- مستودع `AI-QUANT-X-Android-work` فرعه `main` يحتوي مشروع بوت Python (README يصف Railway/Termux)، لذلك لا يجوز استبداله بتطبيق Android. مستودع `AI-QUANT-X-Android` هو مستودع التطبيق الأصلي وله main مستقل صغير/Stage 0. لا تعتبر أي نسخة منشورة حتى يتم وضع التطبيق فيه بشكل صحيح ومراجعة اختلاف الشجرة.

### دمج Qwen داخل APK
- ملف النموذج المضمّن: `app/src/main/assets/models/Qwen3.5-2B-Q4_K_M.gguf`.
- الحجم: 1,280,835,840 bytes.
- SHA-256: `aaf42c8b7c3cab2bf3d69c355048d4a0ee9973d48f16c731c0520ee914699223`، مطابق للملف المصدر.
- `app/build.gradle.kts`: ملف gguf غير مضغوط داخل APK لدعم الاستخراج/الـ mmap.
- `QwenRuntimeProvider`: تثبيت تلقائي من APK assets إلى app-private storage، تحقق الحجم وSHA-256 وGGUF magic، مساحة احتياطية، نسخ ذري عبر .part.
- ربط مساعد Compose ومحرك Python Android بمزود runtime واحد عبر `QwenRuntimeBridge`/JNI؛ Qwen استشاري فقط ولا يملك واجهات تنفيذ صفقات أو تعديل المخاطر.
- الافتراضي Android: Qwen enabled advisory. لا يوجد اختيار نموذج أو استيراد يدوي في واجهة المستخدم بعد آخر تعديل؛ Qwen3.5-2B هو النموذج الثابت.
- أزيلت شاشة ModelManagerScreen ومسار models من AppRoot لتجنب الواجهة القديمة/المتداخلة.

### الواجهة والحماية والخلفية
- شاشة Qwen أصبحت مساحة مركزة وليست AppRoot القديم؛ زر Qwen داخل Dashboard يفتح المساعد ثم الرجوع يعود إلى لوحة Pro.
- PIN: جلسة فتح persistent بعد نجاح التحقق لتجنب طلب الرمز عند كل عودة/فتح؛ لا يعني ذلك إزالة PIN كحاجز أول مرة. يعتمد المستخدم على قفل Android لحماية الجهاز بعد تفعيل بقاء الجلسة.
- شاشة الحماية تستخدم palette داكنة سوداء مع accent ليموني مشابه للوحة.
- زر إعدادات Telegram مضبوط ضمن قياس/محاذاة حقل PIN.
- رجوع التطبيق يرسل Activity إلى الخلفية بدلاً من إنهاء التطبيق، وEngineForegroundService موجود في manifest لتشغيل المحرك بخدمة أمامية وإشعار مستمر.
- Android قد يوقف الخدمة/العملية بسبب سياسات البطارية أو القيود؛ الاستمرار الفعلي بعد قتل العملية أو reboot لم يُختبر.

### البناء والتحقق
- Gradle: `BUILD SUCCESSFUL in 1m 58s`، 194 actionable tasks (10 executed، 184 up-to-date).
- APK: `app/build/outputs/apk/debug/app-debug.apk`.
- الحجم: 1,495,715,231 bytes.
- SHA-256 APK: `6e4c532fd4cc3c996ceca762bfcabe300fb13020aa624c479532b91102209256`.
- النسخة نُسخت إلى الهاتف: `/storage/emulated/0/Download/AI-QUANT-X-Android-Unified-Qwen-debug.apk`، وتطابق SHA مع build output.
- `zipalign -c 4` و`apksigner verify` نجحا.
- تحقق استخراج GGUF من APK: بصمته مطابقة تماماً للقيمة أعلاه، وظهر كملف uncompressed في `assets/models/`.
- تحقق نصي من إزالة عناصر اختيار/استيراد النموذج نجح.
- تحذير Gradle غير الحرج: `TRIM_MEMORY_RUNNING_LOW` deprecated.
- `:ui:testDebugUnitTest` كان NO-SOURCE في build أقدم؛ لا تُحوّل ذلك إلى اختبار ناجح. لا يوجد اختبار end-to-end جديد.

### ما لم يُختبر / القيود
- لا ADB device متصل في البيئة؛ لم يتم تثبيت APK فعلياً أو فحص الواجهة على الهاتف.
- Qwen inference داخل APK غير مثبت؛ تم التحقق من البناء والتغليف والبصمة فقط، لا من تشغيل JNI/llama.cpp مع النموذج على Android.
- لم يُثبت أن Qwen يتم تحميله في RAM تلقائياً دون فتح المساعد؛ التثبيت يبدأ عند تهيئة QwenRuntimeProvider، والتحميل الفعلي مرتبط بفتح المساعد/طلب inference.
- خدمة الخلفية ودوامها بعد force-stop/reboot/قيود البطارية غير مختبرة.
- استمرار جلسة PIN بعد عملية قتل كاملة/إعادة تشغيل الجهاز غير مختبر؛ لا توصف بأنها تحقق أمني نهائي.
- Telegram polling/callbacks لم تختبر مباشرة على الهاتف.
- ML يبقى معطلاً عمداً لغياب model artifact واعتماديات inference المثبتة؛ لا تفعل ML أو تضع عتبة ثقة شكلية.
- الاختبارات المعزولة السابقة لا تثبت parity؛ راجع تقرير ANDROID_PARITY_AUDIT_2026-12-19.

### ملفات/حالة Git
- APK موجود في Downloads على الهاتف، لكنه artifact debug وليس release.
- working tree لا يزال يحوي تعديلات وحذوفات tracked وملفات untracked ونسخ backup؛ لا تستخدم `git add -A` قبل استبعاد `.cxx/` وملفات `.before-*` و`.pre-*` والملفات المؤقتة ومراجعة قائمة الملفات.
- `AI-QUANT-X-Android-work/main` هو مشروع بوت Python، لا ترفع تطبيق Android فوقه.
- المطلوب عند الاستئناف: مراجعة main في `AI-QUANT-X-Android`، ثم نقل/نشر مصدر التطبيق بعناية. ملف GGUF حجمه 1.28GB يتجاوز حد الملفات العادية في GitHub؛ يلزم Git LFS أو توزيع النموذج كـ Release asset، ولا تضعه كـ blob Git عادي.
- لا تدّعِ push/commit حتى يتم التحقق من remote commit SHA والملفات بعد الدفع.


## 2026-12-19 — رفع تطبيق Android مباشرة من Termux إلى GitHub main

- المستخدم طلب صراحةً الرفع المباشر من Termux وعدم استخدام GitHub Actions؛ تم الالتزام بذلك باستخدام Git المحلي وGitHub CLI على Termux.
- المستودع الصحيح: `faditlili/AI-QUANT-X-Android`، وليس `AI-QUANT-X-Android-work` الذي يحتوي مشروع Python bot.
- تمت مزامنة مصدر Android إلى clone نشر منفصل `~/AIQX-ANDROID-PUBLISH` مع استبعاد APK وGGUF وملفات البيئة والأسرار.
- تم دفع المصدر مباشرة إلى `main`:
  - commit `823b815` — `Build unified standalone Android app with bundled Qwen integration`.
  - commit `b44a149` — `chore: exclude native build outputs from source control`.
  - تحقق remote: `refs/heads/main = b44a149555429e1601f0136a8580d51814e1e99e`.
- تنبيه تاريخ Git: commit الأول تضمّن بالخطأ 102 ملفاً مولداً تحت `ai-runtime/.cxx/`؛ commit الثاني أزالها من شجرة main وأضاف قواعد تجاهل `.cxx` وGradle build outputs. لا تزال هذه الملفات في تاريخ commit الأول، لكن الشجرة الحالية لا تتعقبها.
- تم تثبيت Git LFS في Termux، لكن لم نستخدمه لرفع GGUF كـ Git object؛ النموذج 1,280,835,840 bytes ويُوزع مع APK بدلاً من ذلك.
- تم بدء إنشاء GitHub Release مباشرة من Termux عبر `gh release create`:
  - tag: `v0.5.0-unified-qwen`
  - title: `AI-QUANT-X Android Unified Qwen 0.5.0 (Debug)`
  - الرابط: `https://github.com/faditlili/AI-QUANT-X-Android/releases/tag/untagged-4e4fedceb9364552a228`
  - آخر تحقق أثناء الجلسة أظهر `assets: []`، أي إن رفع APK بحجم 1,495,715,231 bytes ما زال جارياً ولم يثبت اكتماله بعد. لا تقل إنه اكتمل قبل ظهور APK في assets.
- APK الموجود في worktree الأصلي، والذي بدأ رفعه مباشرة، SHA-256:
  `6e4c532fd4cc3c996ceca762bfcabe300fb13020aa624c479532b91102209256`.
- GGUF المضمّن: SHA-256 `aaf42c8b7c3cab2bf3d69c355048d4a0ee9973d48f16c731c0520ee914699223`.
- بدأ أيضاً build تحقق مستقل من clone النشر `AIQX-ANDROID-PUBLISH` باستخدام Gradle/NDK على الهاتف؛ آخر حالة كانت native llama.cpp CMake/Ninja compile قيد التنفيذ، ولم تظهر نتيجة نهائية بعد. لا تدّعِ نجاح هذا البناء حتى ظهور `BUILD SUCCESSFUL`.
- لا يوجد ADB device؛ لا تثبيت أو اختبار end-to-end على Android.
- عند الاستئناف: أولاً تحقق من انتهاء PID رفع Release (كان PID 15452) ثم افحص `gh release view v0.5.0-unified-qwen --json assets,url`. ثم تحقق من نتيجة Gradle PID 11510. إذا اكتمل APK asset، تحقق من اسمه وحجمه وchecksum/رابط التنزيل. لا تستخدم Actions.


## 2026-12-19 — حفظ خطة استكمال تكافؤ Android لليوم التالي
- طلب المستخدم حفظ خطة الغد في كتاب الذاكرة حتى لا تضيع.
- أُنشئ الملف `docs/ANDROID_PARITY_PLAN_2026-12-20.md` على main، commit: `47182da14846563249c43b6c39dd23894311d1e6`.
- الخطة مبنية على تدقيق 2026-12-19: 38 وحدة متطابقة، 31 معدلة، 28 مفقودة؛ Dashboard الرئيسي 12 ملفاً وAndroid 11 (مع دمج pro_boot.js داخل pro.html).
- ترتيب الغد: (1) preflight ومحرك lifecycle وmarket_intelligence API، (2) مراجعة Qwen analyst مع إبقائه Advisory عبر JNI، (3) Edge/ML2/training_data/data_lifecycle، (4) multisymbol/selection_bias/BT2 واختبارات parity، (5) مزامنة Dashboard Pro من المصدر الرئيسي.
- القيود: لا خلط بين بوت Python وتطبيق Android؛ لا reset/clean أو حذف backups؛ لا نسخ جماعي أو استبدال عشوائي؛ لا تفعيل ML بلا نموذج واعتماديات واختبارات؛ لا live trading؛ لا ادعاء اختبار هاتف/inference/Telegram قبل إثباته؛ لا GitHub Actions؛ لا تعديل Python main دون إذن.
- بوابة الإنجاز: تدقيق الـ28 مفقوداً والـ31 مختلفاً، اختبارات معزولة تستهدف حزمة Android فعلاً، ثم اختبار الهاتف الحقيقي. لا توصف النسخة بالمطابقة أو النهائية قبل ذلك.
- نقطة البدء غداً: قراءة خطة الغد وتقرير parity، فحص Git branches/working tree، والتحقق من حالة رفع APK Release قبل أي تعديل.


## 2026-12-19 — Android 7.2.1 runtime diagnostics and recovery checkpoint

### User-visible issue
- Updated 7.2.1 app displays the UI but engine and all reported connections fail; older app still displays/works as previously reported.
- Status observations: Qwen green, market/platform red, Spot/Futures unavailable, Paper engine stopped.
- Retry button in `pro_core.js` only invokes `Q.refresh()`; it does not restart the engine.

### Changes recorded
- Added RuntimeDiagnostics bridge and initialized it from AIQuantXApplication.
- Added shared process lock to LocalDiagnosticsLog.
- Added Qwen model-session lifecycle diagnostics without prompt/output logging.
- Added Telegram polling/API diagnostic events with bounded backoff and no credential/chat/message logging.
- Added Android bridge and EngineForegroundService lifecycle diagnostics.
- Latest service change isolates Telegram credential/Keystore setup errors so they do not prevent attempting Python engine startup.
- Preserved existing AppRoot.kt local edits.

### Verification
- Ran `./gradlew --offline --no-daemon :app:compileDebugKotlin :model-manager:test`.
- Result: BUILD SUCCESSFUL in 1m 56s; 89 actionable tasks (2 executed, 87 up-to-date); exit code 0.
- `:app:compileDebugKotlin` succeeded. `:model-manager:test` was UP-TO-DATE, so do not claim fresh test execution.
- No APK build/install, no device runtime verification, no connection/Telegram/Qwen/background validation. Root cause remains unconfirmed.

### Access limitation
- RDC quota was reported at approximately 99%. Availability after that point is unknown; do not assume it can be used. If available, use a single focused log collection.

### Next step
- Reproduce the failure on the phone, collect filtered logcat and app-private diagnostics, identify the first causal exception, then patch only that demonstrated cause. Build/install one final APK after targeted tests and validate the real device runtime.

### Safety/continuity rules
- No duplicate project copies or additional backups.
- Preserve all current edits; no reset, clean, deletion, broad overwrite, premature commit/push/merge, or speculative APK iterations.
- Do not store secrets. Do not call the app fixed until engine and connections are verified on-device.
- Full evidence and commands: [docs/ANDROID_7_2_1_RUNTIME_RECOVERY_2026-12-19.md](./docs/ANDROID_7_2_1_RUNTIME_RECOVERY_2026-12-19.md).


## 2026-12-20 — تدقيق وإصلاح AI-QUANT-X Android 7.2.2

- السجل التفصيلي الكامل: [docs/ANDROID_7_2_2_REPAIR_SESSION_2026-12-20.md](./docs/ANDROID_7_2_2_REPAIR_SESSION_2026-12-20.md).
- تم التحقق من تطابق HEAD وشجرة Git بين GitHub وTermux: commit `751ba9f61e6386aff1db2921ffc1473bf3b4e826` وtree SHA `26a83a85cb3a0a04d242b4d35da1429b2b23c3f3`. هذا يثبت تطابق الملفات المتتبعة فقط، ولا يثبت تطابق APK المثبت.
- فُحص مجلد `AIQX-QWEN-5STATE-BACKUP-20261220-01/`؛ اتضح أنه backup جزئي وقديم/مختلف عن المصدر الحالي. حُذف هذا المجلد المحدد فقط بناءً على طلب المستخدم، وتحقق عدم وجوده بعدها. بقي Git working tree نظيفاً.
- APK المثبت يحمل metadata الإصدار 7.2.2 / versionCode 7، لكن SHA-256 لأصول `pro_core.js` و`pro.css` و`pro_i18n.js` داخله تختلف عن أصول المصدر الحالي. لذلك APK المثبت ليس مبنياً من المصدر الحالي الذي تمت مطابقته.
- لم يُبنَ أو يُثبّت APK جديد بعد هذا التدقيق.
- مصدر Qwen يتضمن state machine متعددة الحالات وربط `getQwenModelState()` ومؤشرات واجهة؛ هذا توصيف للمصدر وليس إثباتاً أن runtime أو inference يعملان في APK المثبت.
- Telegram وWebSocket/reconnect ما زالا غير مثبتين باختبار حي على الهاتف. لا تعلن إصلاحهما.
- لم تُعَد كل الاختبارات السابقة في هذه الجولة؛ الاختبارات السابقة تبقى أدلة تاريخية فقط.
- التزامات المستخدم: العمل داخل المشروع الأصلي فقط، لا Axiom، لا نسخ/فروع إصلاح متفرقة، لا APK تجريبي، لا تغيير شكل الواجهة، وعدم حذف أي backup آخر دون إذن.
- النتيجة المحورية: تم كشف عدم تطابق APK المثبت مع source tree رغم تطابق رقم الإصدار؛ الإصلاح التشغيلي النهائي لم يثبت بعد.


## 2026-12-20 — مراجعة 7.2.3 وتأخر Qwen وفقد الاتصال المؤقت
- أُضيف السجل التفصيلي: [docs/ANDROID_7_2_3_QWEN_CONNECTION_REVIEW_2026-12-20.md](./docs/ANDROID_7_2_3_QWEN_CONNECTION_REVIEW_2026-12-20.md).
- المستخدم أكد نمطاً تشغيلياً مهماً: يرسل رسالة إلى كوين، يتأخر الرد، ثم تفقد الواجهة الاتصال مؤقتاً، وعند عودة الاتصال تصل إجابة كوين المتأخرة. هذا يرجح اختناقاً/حجباً في مسار الاستدلال أو تسليم الرد، لكنه لا يحدد السبب الجذري دون سجلات حية.
- المراجعة الحالية على Android 7.2.3 / versionCode 8، في `AIQX-ANDROID-PUBLISH` وعلى فرع `fix/android-7.2.2-repair`، مع 12 تعديلاً محلياً يجب الحفاظ عليها.
- تم توثيق تداخل Qwen chat وQwen analyst عبر Mutex، واحتمال حجب حلقة Python عند فحص حالة النموذج خلال قفل C++، إضافة إلى قصور الإلغاء والمهلات وغياب البث التدريجي ومشكلات polling وMarketData. هذه أسباب محتملة قوية وليست إثباتاً نهائياً من log حي.
- نتائج التحقق محدودة: 97 ملف Python بلا أخطاء صياغة في الفحص، 10 ملفات JavaScript بلا أخطاء صياغة، Kotlin/Android compilation ناجح، و`git diff --check` ناجح؛ لكن اختبار Python واحد فشل بسبب توقع 7.2.2 مقابل 7.2.3. لا يوجد إثبات inference أو WebSocket end-to-end على الهاتف، وبعض عمليات RDC لم تكتمل نتائجها.
- لم تُنفذ إصلاحات أو تثبيت APK في هذه الجلسة. خطة الإصلاح المقترحة تبدأ بإلغاء Qwen والطلبات المنتظرة للقفل ومنع حجب Python، ثم أولوية المحادثة وزر الإيقاف والاتصال وMarketData والحمل الخلفي.
- المستخدم أكد ضرورة حماية المشروع بسبب ضخامة العمل ومحدودية موارده؛ لا reset/clean أو حذف أو نسخ إصلاح متفرقة أو بناء/تنزيل متكرر بلا ضرورة وموافقة.


## 2026-12-21 — توثيق تقدم المحركين ودمج MLC في AI-QUANT-X Android

- أُنشئ التقرير التفصيلي: [docs/ANDROID_DUAL_ENGINE_MLC_PROGRESS_2026-12-21.md](./docs/ANDROID_DUAL_ENGINE_MLC_PROGRESS_2026-12-21.md).
- نطاق العمل هو مشروع `AIQX-ANDROID-PUBLISH` على Termux/Ubuntu، وليس بوت التداول ولا مستودع Android Stage 0 القديم. نقطة المصدر المسجلة: branch `fix/android-7.2.2-repair` وقاعدة commit `751ba9f61e6386aff1db2921ffc1473bf3b4e826`.
- وثّقنا إضافة `DualModelOrchestrator` و`MlcReviewerRuntime` و`MlcReviewerModelInstaller` ووحدة `mlc4j`، وبطاقتي حالة للمحرك الأساسي Qwen3.5-2B والمراجع Qwen3-0.6B.
- وثّقنا ربط مكتبة MLC المولدة فعلياً ضمن Android runtime، ورمز النموذج `qwen3_0_6b_q4f16_1___tvm_ffi__library_bin`، وملف config وملف runtime الأصلي داخل APK. كما سُجل خفض أولوية عامل MLC إلى NORM_PRIORITY لتقليل منافسته للمحادثة.
- بناء Debug APK نجح: 186,956,247 bytes، SHA-256 `55e6e3068cc0d8173a16fa189c03e2bb33b127bf969932ea313f59dfa6f587c7`، وتوقيع v2 تم التحقق منه. هذا إثبات بناء وتوقيع فقط، وليس إثبات تثبيت أو تشغيل.
- نموذج Qwen3-0.6B MLC وأرشيفه موجودان بحسب الجرد السابق؛ يجب إعادة مطابقة SHA-256 للأرشيف مع installer الحالي قبل الاعتماد على الاستيراد. نموذج Qwen3.5-2B GGUF موجود ولا ينبغي تنزيله مجدداً؛ اكتمال مجلد MLC 2B غير مثبت.
- لم يثبت بعد تثبيت APK الحالية، أو inference للمحركين داخل التطبيق، أو OpenCL، أو دورة primary → reviewer → primary، أو أولوية الرسالة الجديدة أثناء المراجعة. لا إعلان اكتمال قبل هذه الاختبارات.
- نتائج الاختبارات: لا تعتمد 28/28؛ أرقام Kotlin السابقة تحتاج مراجعة XML، وPython سبق أن سجل 5 نجاحات وإخفاقاً واحداً متعلقاً بتوقع قديم ولم يثبت هنا إصلاحه.
- المستخدم صحح المقصود بوضوح: المطلوب من المساعد مباشرة تحديث مستودع الذاكرة على GitHub. هذا الإدخال والتقرير أُضيفا إلى `faditlili/AIQX-PRIVATE-MEMORY` على `main`. لم تُجرَ أي تعديلات في هذا الإجراء على مستودع تطبيق Android نفسه.

## 2026-12-21 — AI-QUWEN-X blockers
User clarified original project identity AI-QUWEN-X; AIQX-ANDROID-PUBLISH is Android app workspace. Four open issues: Qwen chips too large/low, only one model selectable, second reviewer not surfaced, and no response to messages though UI no longer disconnects during inference. Source: both pro_core.js chips use same action/workspace; shared CSS. Next: reproduce and inspect privacy-safe logs, fix primary inference end-to-end, implement paired primary/reviewer UI/orchestration, then adjust chips. No code/build/install/inference success this checkpoint. Preserve local changes and model files; no destructive git operations or model redownload.
