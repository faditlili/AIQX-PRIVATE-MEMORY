# AIQX Master Context — الذاكرة الرئيسية

آخر تحديث: 2026-12-18 (إعادة ترتيب الأولويات وتحديث حالة التطبيقات)  
المالك: المستخدم  
الغرض: مرجع مستمر لاستئناف العمل بين المحادثات. هذا الملف تجميعي من المعلومات المتاحة والموثقة في سياق العمل، وليس تفريغاً حرفياً لكل المحادثات.

## 1) قواعد التعاون

- اللغة المفضلة: العربية.
- المستخدم يفضّل التنفيذ العملي المباشر، والصراحة، وعدم ادعاء إنجاز لم يحدث أو لم يتم التحقق منه.
- افصل دائماً بين: تم تنفيذه، تم اختباره، مخطط له، غير متحقق، وفشل.
- لا تطلب من المستخدم إعادة معلومات موجودة في هذا المرجع أو في سياق المحادثة.
- عند توفر Remote Desktop Commander (RDC)، تابع العمل مباشرة على الجهاز إذا كان الاتصال والأدوات متاحة.
- لا تحذف أو تستبدل ملفات المشروع الأصلية، ولا تغيّر ملفات حساسة أو تدمج فروعاً دون إذن صريح.
- لا تكرر محاولة فاشلة دون سبب جديد أو تغيير في البيئة/الطريقة.
- لا تخلط بين مشروع بوت التداول AI-QUANT-X وتطبيق Android Stage 0؛ هما مشروعان منفصلان.
- لا تخلط بين Ubuntu userspace داخل PRoot وبين Linux كامل الإقلاع.
- لا تفتح bootloader أو تفلش صوراً أو تعدّل أقسام الهاتف أو تمسح بياناته دون موافقة صريحة.
- لا تحفظ كلمات مرور أو مفاتيح API أو tokens أو أسرار وصول في هذا المستودع.

## 2) الجهاز والبيئة

- الهاتف: Infinix X6870.
- المعمارية: ARM64 / aarch64.
- نظام الهاتف: Android 16.
- بيئة Android الطرفية: Termux.
- توجد Ubuntu عبر proot-distro.
- المستخدم لديه Remote Desktop Commander (RDC) للتحكم بالجهاز عند الاتصال.
- الهدف المستقبلي للمستخدم: استكشاف Linux يقلع فعلياً على الهاتف، وليس الاكتفاء بـ PRoot.

### تمييز مهم: PRoot مقابل Linux كامل الإقلاع
Ubuntu الحالية تعمل كبيئة userspace داخل PRoot فوق نواة Android. ظهور Ubuntu shell أو root داخل PRoot لا يعني أن الهاتف أقلع بنواة Linux مستقلة. Linux full boot يحتاج port متوافقاً مع الجهاز ودعم الإقلاع والعتاد. لا توجد في السجل صورة Linux كاملة جاهزة ومثبتة لهذا الطراز.

## 3) الحالة الحية المؤكدة في 2026-12-17 — Ubuntu وAndroid SDK

تم تجهيز Ubuntu 24.04.5 LTS ARM64. الأدوات التي تم تثبيتها والتحقق منها:
- build-essential، GCC/G++ 13.3
- Clang 18.1.3
- CMake 3.28.3 وNinja
- Git وPython 3.12.3
- LLVM/LLD وccache وpkg-config وأدوات مساعدة
- OpenJDK 21؛ تم التحقق من java وjavac

تم تنزيل Android SDK Command-line Tools الرسمية وتثبيتها في:
`/opt/android-sdk/cmdline-tools/latest`

تفاصيل التحقق:
- الحزمة: `commandlinetools-linux-15859902_latest.zip`
- الحجم: نحو 174 MiB
- SHA-256: تم التحقق منه بنجاح
- `sdkmanager --version`: أعاد `22.0`

### قيد الإنترنت الحالي
المستخدم طلب صراحة التوقف بعد تثبيت أدوات Google حتى يجدد باقة الإنترنت.
- لا تبدأ تنزيل platform-tools أو Android SDK Platform أو Build-tools أو NDK أو Gradle dependencies.
- لا تبدأ أي build قد يستهلك بيانات عبر تنزيل dependencies.
- لا تقبل تراخيص Google نيابة عن المستخدم.
- استأنف فقط بعد أن يخبر المستخدم بتجديد الباقة أو يأذن بالمتابعة.

## 4) تطبيق Android Stage 0 — تطبيق Claude

هذا مشروع Android منفصل عن بوت AI-QUANT-X.

- مجلد معروف سابقاً في Code on the Go:
  `.../CodeOnTheGoProjects/AIQX-STAGE0-CLEAN`
- مستودع GitHub منفصل:
  `https://github.com/faditlili/AI-QUANT-X-Android`
- يوجد أيضاً مستودع عمل:
  `https://github.com/faditlili/AI-QUANT-X-Android-work`
- الهدف: APK أصلي قابل للتثبيت على Android 16 ARM64، وليس مجرد تشغيل المشروع في Termux أو Railway.
- المستخدم لا يعتبر التطبيق منجزاً قبل إنتاج APK فعلي وتثبيته وتشغيله واختبار GGUF.

### ما تم توثيقه من المحاولات السابقة
- Gradle 9.1.0 كان متاحاً في محاولة سابقة.
- نجح `:backup:compileDebugKotlin` في محاولة سابقة.
- تعطل إخراج APK عند مرحلة AAPT2 أو تغليف الموارد في Ubuntu PRoot على ARM64.
- `adb` لم يكن يكتشف الهاتف في تحقق سابق.
- لا يوجد تأكيد موثوق في السجل أن APK نهائياً تم بناؤه وتثبيته واختباره.
- وجود المصدر أو رفع ZIP إلى GitHub لا يعني أن APK بُني.

### خطة متابعة سليمة
1. احترام توقف الإنترنت الحالي.
2. عند استئناف الإنترنت، فحص ملفات Gradle الفعلية قبل اختيار SDK/NDK: `compileSdk`, `targetSdk`, Android Gradle Plugin، Gradle wrapper، NDK version.
3. عدم تخمين إصدارات SDK/NDK.
4. فصل نجاح Kotlin compilation عن نجاح resource packaging وعن إنتاج APK.
5. التحقق من ملف APK فعلي، تثبيت ناجح، تشغيل التطبيق، واختبار GGUF على الهاتف قبل إعلان الإنجاز.

## 5) بوت AI-QUANT-X الأصلي

- المستودع: `https://github.com/faditlili/AI-QUANT-X`
- المسار المحلي المعتاد في Termux: `~/AI-QUANT-X-ANDROID`
- هذا بوت تداول Python، وليس تطبيق Android Stage 0.

### Git والفروع والحماية
- المستخدم يريد مراجعة التغييرات قبل دمجها في main.
- فرع ML2 hardening:
  `hardening/ml2-gate-audit`
  لا تدمجه في main دون موافقة صريحة.
- لا تلمس `ml_filter.py` خارج نطاق المهمة أو خلافاً لتوجيه المستخدم.
- قبل أي تعديل: افحص الفرع، `git status`، الملفات المتغيرة، والـ diff.
- لا تستبدل عمل المستخدم أو تمسح stashes أو ملفات محلية دون إذن.

### تحديث موثق بتاريخ 2026-12-17
وفق سجل الجلسة، رُفع إصلاح `tour_fix.zip` إلى `AI-QUANT-X/main` في commit:
`4b438ab`
- الاختبارات المستهدفة: 19/19 ناجحة بحسب نتيجة الجلسة.
- GitHub Actions لم تكن تعمل في ذلك السياق؛ التحقق المحلي تم في Termux.
- المجموعة الكاملة لم تكن نظيفة بسبب اعتماديات ناقصة: 1206 ناجحة، 19 متجاوزة، و18 أخطاء.
- لذلك لا تصف جميع الاختبارات بأنها ناجحة.

### نتائج اختبارات تاريخية أقدم
- حماية ML legacy: `480 passed, 13 skipped, 12 subtests passed`.
- `tests/test_ml_legacy_protection.py`: 11 passed.
- هذه نتائج تاريخية في بيئتها ولا تثبت نجاح APK أو حالة الفرع الحالية.

### أولويات مراجعة البوت
المستخدم يركز على:
- سلامة المحاسبة والانضباط.
- حد المخاطر 10%.
- trade ledger.
- atomic transactions.
- اتساق backtest مع live.
- جودة edge الفعلية، وليس كثرة المؤشرات.
- لا تضف تعقيداً أو ML/filters جديدة دون اختبار ودليل على التحسن.
- لا تغيّر إعدادات التداول أو إدارة المخاطر دون طلب واضح.

## 6) تكامل Qwen المحلي

- المستخدم أكد أنه اختبر تكامل Qwen بنفسه وأنه يعمل في بيئته.
- لا تفترض أن Qwen لا يعمل لمجرد أن أوزان GGUF غير موجودة داخل أرشيف المصدر.
- إعداد سابق:
  - llama.cpp مبني على Android aarch64 في Termux.
  - النموذج: `Qwen3.5-2B-Q4_K_M.gguf`.
  - خادم محلي سابق: `127.0.0.1:8080`.
  - health أعاد `{"status":"ok"}`.
  - اختبار chat completion أعاد `QWEN API WORKS` عند `enable_thinking=false`.
- نجاح Qwen في Termux لا يثبت أن النموذج يعمل مستقلاً داخل APK.

## 7) بيانات Binance التاريخية

- فرع سابق: `feature/binance-historical-data-downloader`.
- تم اختبار BTC/ETH/BNB للفواصل 5m و15m و1h و4h.
- تحقق يوم واحد و30 يوماً أظهر أعداد klines المتوقعة وفجوات صفرية ضمن النتائج المسجلة.
- فروق funding timestamps الصغيرة بالميلي ثانية حول فاصل 8 ساعات لا تعني تلقائياً فجوات حقيقية.
- لا تبدأ تنزيلات كبيرة دون حاجة واضحة ومراعاة توفر الإنترنت.

## 8) Linux كامل الإقلاع على Infinix X6870

- المستخدم جرّب Ubuntu سابقاً ولم ينجح ذلك في إنتاج APK؛ لا تعرض إعادة PRoot كحل جديد مضمون.
- الهدف هو Linux يقلع فعلياً على الهاتف.
- أي متابعة يجب أن تتحقق من دعم الطراز المحدد والـ SoC والـ kernel والإقلاع والشاشة واللمس والشبكة والصوت والطاقة.
- لا تفلش أو تفتح bootloader أو تعدل partitions في هذه المرحلة دون إذن صريح.

## 8.1) تقدم مشروع Linux-X6870 — آخر تحديث 2026-12-18

السجلات التفصيلية:
- [سجل Linux-X6870](./docs/LINUX_X6870_PROGRESS.md)
- [تدقيق سلسلة الإقلاع وDTBO](./docs/X6870_STOCK_BOOTCHAIN_REVIEW.md)

الخلاصة المحدثة:
- مساحة العمل المستقلة: `~/Linux-X6870`. الجهاز X6870-OP / MT6878 / Android 16، bootloader مقفل، Verified Boot أخضر، slot `_b`.
- Firmware الحي X6870-16.3.0.160SP03(OP004PF001AZ)، system incremental 301600017، vendor_dlkm/system_dlkm 301600037.
- kernel الحي `6.1.157-android14-11-ga8b0b542991e-ab15601211` يطابق Google Android14 GKI 6.1 tag `android14-6.1-2025-12_r23`, commit `a8b0b542991eabd473658cc6e32f4d7eb5bcfc9c`, build ID `15601211`.
- مصدر Infinix branch 15 لا يحتوي هذا commit ولا DTS خاصاً بـ MT6878/X6870؛ لا تعتبر تجربة GKI السابقة إعادة بناء للمصدر الحي.
- تم الحصول على vendor_boot مرجعي exact-build والتحقق من SHA، واستخراج base DTB. لكنه MT6878-generic ولا يكفي دون DTBO index 0.
- ملف الهاتف يحدد Goodix GW9598 وبصمة العرض nt37703a؛ شجرة X6870 تحدد FocalTech FT3683G ووحدة touch hash تطابق stock inventory. Vermagic الوحدة يختلف عن uname الحي ويحتاج تحقق ABI.
- OTA metadata يثبت أن target DTBO يعتمد على source DTBO من 150SP06 OP006؛ source/target hashes محفوظة في وثيقة boot-chain. لم يتم تنزيل OTA كاملة.
- لم تُبنَ Image مكتملة، ولم يحدث boot test أو unlock أو root أو flash أو partition write. النسخ الاحتياطي الكامل وrollback/rescue غير مثبتة.
- الخطوة التالية: الحصول على DTBO المطابق، والتحقق من module ABI، ثم build-only معزول. لا boot test قبل استيفاء جميع بوابات الاستقرار.

## 9) قرارات وقيود مستمرة

| القرار | الحالة |
|---|---|
| عدم دمج ML2 في main | قائم حتى موافقة المستخدم |
| حماية ml_filter.py خارج نطاق المهمة | قائم |
| الفصل بين Stage 0 وبوت AI-QUANT-X | دائم |
| Kotlin compile لا يعني APK جاهزاً | دائم |
| لا تنزيلات Google إضافية حتى تجديد الإنترنت | قائم في 2026-12-17 |
| لا قبول تلقائي لتراخيص Google | دائم |
| PRoot ليس Linux full boot | دائم |
| عدم حذف/استبدال ملفات المشروع الأصلية | دائم |
| لا أسرار أو tokens داخل مستودع الذاكرة | دائم |

## 10) بروتوكول بداية كل جلسة

1. اقرأ هذا الملف و`SESSION_LOG.md`.
2. تحقق من أحدث حالة فعلية عبر RDC/GitHub قبل أي تعديل.
3. افحص branch وworking tree وdiff قبل التعامل مع Git.
4. احترم قيد الإنترنت قبل أي تنزيل.
5. لا تعتبر الحالة التاريخية حقيقة حالية دون تحقق.
6. سجّل النتائج والاختبارات والفشل وما لم يتم التحقق منه.

## 11) بروتوكول تحديث الذاكرة

بعد كل محطة مهمة، حدّث سجل الجلسة والمرجع:
- التاريخ والوقت.
- الجهاز والبيئة.
- ما نُفّذ فعلياً.
- الملفات والفروع والـ commits التي تغيرت.
- نتائج الاختبارات بأرقامها.
- ما فشل وسبب الفشل.
- ما لم يتم التحقق منه.
- الخطوة التالية والقيود.

هذا المرجع تجميعي قابل للتحديث، وليس نسخة حرفية كاملة من كل رسالة سابقة. عند وجود معلومة أحدث ومثبتة، أضفها مع تاريخها ولا تمحُ التاريخ القديم.


## 12) Railway وCloudflare — جرد مباشر بتاريخ 2026-12-17
تم التحقق من الحسابات عبر الأدوات المتصلة، ونتائج الجرد التفصيلية محفوظة في `INFRASTRUCTURE_INVENTORY.md`.

### Railway
- مساحة العمل الشخصية `faditlili's Projects`، مشروع `accomplished-possibility`، بيئة `production`.
- خدمة `AI-QUANT-X` على `faditlili/AI-QUANT-X:main` كانت Online وقت الفحص، replica واحدة، آخر deployment SUCCESS على commit `4b438ab9d24514a51bfbd5e9e09dc905a3848dd8`.
- URL: `ai-quant-x-production-af7d4c30.up.railway.app`، port 8080.
- Volume `ai-quant-x-volume` 500MB في `/data`، وBucket `ai-quant-x-offsite-backups` في ams.
- الخدمة الثانية `hearty-consideration` كانت Offline ولا deployment لها.
- لم تكن هناك staged changes أو failures حديثة أو alerts عند الفحص.
- لا تفترض أن Railway أُلغي؛ الخدمة كانت تعمل في وقت التحقق.
- أسماء متغيرات البيئة تضمنت أسراراً؛ لا تحفظ أو تعرض قيمها.

### Cloudflare
- الحساب: `Faditlili10@gmail.com's Account`، ID `5540376b39425667beaf5f7f0bbed8c6`.
- Workers: `cloudflare-mcp-server`, `cotg-secure-bridge`, `cotg-secure-bridge-staging`, `web-service-monitor`.
- الجسر الأساسي والنسخة التجريبية يستخدمان D1 وKV منفصلين، وsecret binding names هي MCP_OWNER_CODE وPAIRING_CODE (القيم لا تُقرأ ولا تُحفظ).
- Worker المراقبة يستخدم D1 باسم `web_service_monitor_db`.
- لم تظهر Zones أو Tunnels أو Pages projects أو Worker custom domains في الحساب وقت الفحص؛ لا تعمم ذلك على حسابات أخرى.
- تفاصيل IDs وWorker.dev hostnames وD1/KV موجودة في `INFRASTRUCTURE_INVENTORY.md`.
- لا تحفظ Cloudflare secrets أو pairing codes أو tokens.

### قواعد الاستئناف
- RDC/Termux وUbuntu، Railway، Cloudflare، GitHub، Firecrawl، Data، Notion أدوات/بيئات مختلفة؛ لا تخلط أدوارها.
- فحص Railway وCloudflare في هذه الجلسة كان read-only فقط؛ لا تعديل ولا نشر ولا حذف.


## 13) مرجع Android الهندسي الشامل — 2026-12-17

تم إنشاء وثيقتين تفصيليتين في مستودع الذاكرة لتكونا المرجع الأساسي لمشروع التطبيق:
- [المخطط الهندسي الكامل](./docs/ANDROID_PROJECT_MASTER_PLAN.md): تعريف المنتج النهائي، حدود النطاق، المعمارية Kotlin/Compose + Python/Chaquopy + C++/JNI/llama.cpp، التخزين والشبكة وإدارة النماذج والتشخيص، المراحل Stage 0 إلى Stage 7، وبوابات القبول والانتقال من Railway.
- [سجل الأخطاء والاختبارات والأدلة](./docs/ANDROID_FAILURES_AND_TEST_EVIDENCE.md): ما نجح وما فشل، حدود كل اختبار، أخطاء AAPT2/SDK/NDK/ADB/Gradle، ما لم يُثبت، ومصفوفة اختبارات القبول.

**قاعدة الاستئناف:** اقرأ الوثيقتين قبل أي عمل Android. لا تعِد اختبار Qwen في Termux كأنه مجهول؛ النجاح هناك مثبت تاريخياً. ركّز على إثبات تشغيله من APK نفسه. لا تعتبر Kotlin compile أو استخراج ملف 50 MiB أو وجود command-line tools دليلاً على APK نهائي. قيد عدم تنزيل مكونات Google أو Gradle dependencies ما زال قائماً حتى إذن المستخدم.


## 14) Linux-X6870 — exact boot-chain audit update 2026-12-18
- The detailed evidence, artifact hashes and OTA parsing results are in docs/X6870_STOCK_BOOTCHAIN_REVIEW.md.
- Exact live GKI source/build is identified as Android14-6.1-2025-12_r23, commit a8b0b542991eabd473658cc6e32f4d7eb5bcfc9c, build ID 15601211.
- Exact-build community vendor_boot reference hash 029a68f0260686641d387eda6716a9239d9d827352c80c2a43dbec7e4bc0dce2; extracted base DTB hash 1f290e332831cded86dae776d52434f3de4d40d69b345a83f956c34bde437acf. Base tree is generic MT6878; DTBO index 0 remains missing.
- Hardware evidence: Goodix GW9598 fingerprint, display IC nt37703a, FocalTech FT3683G touch module hash matches stock inventory. Module vermagic differs from live kernel and needs ABI/module-loader validation.
- OTA metadata gives source DTBO hash 73da57de7ca599e22b204d3da735b76f2933f35deaaae082985cc9361feb348b and target hash 84be60c3cc366d3a00f64bb61c5c348bbcf7eeef002c788df9b0a5cce22300c3. Source image is from 150SP06 OP006; no exact source DTBO acquired.
- No complete kernel image, full backups, tested rollback/rescue or boot test. No unlock/root/flash/partition writes or Android changes.


## Linux-X6870 — hosted Ubuntu desktop integration (2026-12-18)
- Separate from native Linux boot research: Ubuntu 24.04.5 ARM64 runs under Termux PRoot with XFCE via Termux:X11. Existing GUI was user-confirmed; one-command GUI launcher `~/bin/linux-x6870-gui` was added and syntax-checked.
- Android shared storage is available in Ubuntu at `/root/Android-Storage` with read/write verified.
- PulseAudio bridge works at protocol level; Ubuntu client connects to Termux PulseAudio 17.0 and paplay test command succeeded.
- Android dev stack: Java 21.0.13, Gradle 9.1.0, CMake 3.22.1, SDK platform 36/build-tools 36.1.0, adb, NDK 31.0.16996043. NDK Clang 23.0.1 compiled and verified an ELF64 AArch64 shared-library probe for API 24.
- Epiphany/WebKitGTK installed but fails to launch under PRoot due bubblewrap /dev/snd permission limitation; Android-browser handoff wrapper/menu entry exists, not yet visually tested.
- Termux API CLI 0.60.1 installed. Matching F-Droid Termux:API 0.54.1 APK staged in Android Downloads; app not installed, so clipboard not yet functional/tested.
- Native Linux boot remains a separate, blocked research track: no exact DTBO/full backups/rollback/rescue and no permission for bootloader/partition changes. Android remains intact.


### Android SDK cleanup — 2026-12-18
The ARM64 SDK inventory is verified. Two x86-64-only executables accidentally present in the SDK tree (duplicate CMake package and the replacement Android CLI binary) were moved, not deleted, to `/root/.cache/android-sdk-quarantine/`. ARM64 CMake 3.22.1 and Java `sdkmanager` remain functional; sdkmanager warns of deprecation because its suggested replacement is x86-64-only. ADB 37.0.1 is present but has no attached devices. The GUI launcher now sets DISPLAY/PulseAudio even when entering an already-running desktop session.


### NDK stability qualification — 2026-12-18
The installed NDK is `31.0.16996043-beta1`, not stable. Google's downloads page identifies r30 as LTS but lists its Linux package as x86_64; the Linux ARM64 package is listed for r31 beta1. Keep the beta NDK pinned per project and validate native builds. A fully stable native ARM64 NDK path is not currently established on this phone. The NDK compile probe passed, but a real Gradle/AGP app build remains pending.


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

## Linux-X6870 — desktop redesign/browser status update (2026-12-18)
- User requested a complete futuristic portrait-oriented XFCE redesign (NEBULA X). Theme/icon/wallpaper assets and panel settings were prepared, but the user's screenshot still showed a plain dark desktop and tiny file icons. Visual redesign remains incomplete; do not claim success based on xfconf values alone.
- NEBULA wallpaper SVG was converted to PNG 1080×2087 and XFCE properties were pointed to it; desktop icon-size was set to 128 and label font-size 18. No subsequent screenshot verified the visible result. Icon cache refresh was interrupted/uncertain.
- Browser window screenshot showed blank white content with Loading…. Ubuntu curl https://example.com returned HTTP/2 200, so basic outbound network worked. Epiphany/WebKit sandbox failed under PRoot; disabling WebKit sandbox spawned child processes but is insecure and must not be treated as a permanent fix. A clean private-profile attempt aborted during profile migration. Browser rendering is unresolved and YouTube/video/audio have not been tested.
- A wrapper /usr/local/bin/epiphany-x11 and XFCE browser launcher/helper settings were written, but final visual operation is unverified. Visible browser tab text said “Testing in Chromium”; do not assume it maps to Epiphany. Identify actual executable before next changes.
- Prefer safe Android-browser handoff or restore WebKit sandbox and debug a clean profile. Do not browse sensitive sites with WebKit sandbox disabled.
- No Android APK rebuild/source integration, bootloader/root/flash/partition/firmware modification, or native Linux boot occurred in this work.


## 13) إعادة ترتيب الأولويات وحالة الهاتف — 2026-12-18 مساءً

### الأولوية الحالية
- أكد المستخدم أن الأولوية الآن هي العودة إلى مشروع تطبيق Android الأصلي `AI-QUANT-X-Android` (Stage 0–7)، وليس مواصلة مشروع Linux X6870.
- المقصود تطبيق Android مستقل ينتج APK قابلاً للتثبيت، وليس بوت التداول Python ولا تشغيل التطبيق داخل Termux.
- لا يوجد حتى الآن دليل موثق على APK نهائي مثبت ومختبر end-to-end أو على inference داخل APK. لا تخلط نجاح Kotlin compilation أو توفر أدوات البناء مع اكتمال التطبيق.
- مستودع التطبيق المعروف: `https://github.com/faditlili/AI-QUANT-X-Android`، ومستودع العمل المعروف: `https://github.com/faditlili/AI-QUANT-X-Android-work`. يجب فحص أي ZIP/نسخة Stage 0 المصححة المشار إليها في السجل قبل اختيار مصدر العمل؛ لا تفترض أن مجلد `~/AI-QUANT-X-ANDROID` هو التطبيق، فهذا المسار موثق لبوت التداول Python.

### قرار Linux X6870
- أوقف المستخدم العمل الحالي على تطبيق Linux وقرر تأجيل تطويره إلى المستقبل.
- عبر RDC تم التحقق من إزالة التطبيقين: `com.faditlili.linuxx6870` و`com.faditlili.linuxx6870.poc`.
- بقيت حزم Termux وTermux:X11 مثبتة (تم التحقق باستخدام `pm path`). المستخدم طلب صراحة الاحتفاظ بـ Termux:API وعدم حذفه؛ لا تنفذ إزالة له.
- بقيت ملفات المصدر المحلية: `~/Linux-X6870/android-app` و`~/Linux-X6870/android-app-vnc-poc`، كما بقي مجلد `~/AI-QUANT-X-ANDROID`. لا تحذف هذه المجلدات أو النسخ الاحتياطية.
- بعد إزالة تطبيقي Linux، أعاد فحص RDC حالة backend: `STATE=READY` مع XFCE PID وX11 socket. Ubuntu/XFCE لم تُحذف ولم تُوقف.
- إزالة تطبيقي Android لا تعني حذف Termux:X11 أو Ubuntu أو ملفات المصدر.

### بيئة التطوير — تفسير دقيق
- توجد سجلات جرد سابقة لأدوات Termux/Ubuntu، منها Java 21 وGradle وAndroid SDK API 36 وBuild Tools وCMake/Clang/Ninja وPython وNode، لكن الإصدارات والمواقع اختلفت بين Termux وUbuntu وبين جلسات مختلفة. لا تنقل إصداراً من بيئة إلى الأخرى ولا تصفه بأنه متحقق حالياً دون فحص مباشر.
- سُجل NDK `31.0.16996043-beta1` في Ubuntu على أنه beta وليس stable؛ shared-library probe نجح، لكن ذلك لا يثبت نجاح بناء تطبيق Gradle/AGP حقيقي.
- المستخدم يريد استخدام Termux/Ubuntu كبيئة تطوير وبناء، مع إبقاء Termux:X11 وTermux:API لمشاريع مستقبلية، وليس الاستمرار في تطوير Linux desktop الآن.
- عند الاستئناف: افحص مستودع Android الصحيح، branch/status/diff، ملفات Gradle والاعتماديات والإصدارات المثبتة، ثم نفذ build مرحلياً دون تنزيلات غير لازمة. لا تستبدل المصدر الأصلي.

### بروتوكول عدم الخلط
1. `AI-QUANT-X` = بوت تداول Python.
2. `AI-QUANT-X-Android` = تطبيق Android الأصلي Stage 0–7.
3. `AIQX-PRIVATE-MEMORY` = مستودع التوثيق والذاكرة.
4. `Linux-X6870` = مشروع Ubuntu/XFCE وتطبيقاته؛ مؤجل حالياً، ومصادره محفوظة.
5. لا تستخدم اسم `AI-QUWEN-X-Android` كاسم مستودع مؤكد؛ الاسم المثبت في السجل هو `AI-QUANT-X-Android`، واطلب تصحيح الاسم فقط إذا ظهر اختلاف في مصدر المستخدم.


## 9) Android standalone integration checkpoint — 2026-12-19

### Source/workspace identity
- Android app repository: faditlili/AI-QUANT-X-Android.
- Separate work repository: faditlili/AI-QUANT-X-Android-work.
- Current local workspace: ~/AI-QUANT-X-ANDROID-QWEN-WORK, branch integration/qwen35-android-standalone, HEAD 8a7fd59.
- This workspace is not the Python trading-bot clone ~/AI-QUANT-X-ANDROID. Never conflate them.
- User requested updating this memory repository first, then reading the original Android repository file-by-file and comparing it with the work branch. Do not assume work branch equals or supersedes original main.

### Build and test evidence
- Debug APK built successfully 2026-12-19: package com.aiquantx.android, versionName 0.5.0-parity-hardening, versionCode 5, target SDK 36, ARM64.
- APK size 214,397,951 bytes; SHA-256 4edef861cc376cbe4cd74e170453fe1e528a03f7cacd390fc1f4a7720bf679f2.
- zipalign and apksigner verification passed (debug signing, v2).
- 23 Android-specific tests passed. Python compileall passed. Correction: the prior 262-test result did not prove app-package coverage because tests/_env.py prepends the original project root to sys.path. Isolated tests with app/src/main/python first exposed regressions (189 selected: 109 failures, 36 errors, 1 skipped; a separate 34-test selection: 19 failures, 14 errors). These ran under Termux Python 3.14, not Android Chaquopy 3.12.
- APK includes ARM64 native runtime, original Dashboard Pro bundle, Android Python bridge, market-data/integrity modules, and Telegram notifier. No GGUF is packaged by design.
- APK copied to Android shared Downloads as AI-QUANT-X-Android-0.5.0-parity-hardening-debug.apk.
- Artifact validation does not prove installation, first launch, real Android engine operation, GGUF inference, PIN lifecycle, or Telegram network commands.

### Port/parity work recorded
- Original Dashboard Pro assets bundled byte-for-byte and mapped to in-process Android API routes without localhost server.
- Android Python package contains trading engine and ported integrity/market-data/HTF/news/backtest helpers; regression tests run against packaged modules.
- Native Qwen runtime uses llama.cpp/JNI and user-imported GGUF; model is not embedded.
- App lock uses Android Keystore-backed PIN verification and lockout. Device lifecycle remains untested.
- Telegram notifier uses aiohttp; credentials encrypted in Android Keystore; private-chat polling and paper-only commands added and unit-tested.
- ML explicitly disabled because compatible inference dependencies and validated model artifact are absent. Do not flip a boolean or claim 54% threshold enables ML.
- Workspace contains many modified/deleted/untracked files and pre-existing changes. Preserve all; no clean/reset/rebase/merge/push or main update without explicit permission.

### Immediate next work
- Inspect original Android repository actual default/main tree and every tracked file; compare directory inventory and content/hash against current work branch.
- Separate original files, work-only additions, changed files, deletions, generated/build artifacts, and platform-specific substitutions.
- Build complete parity matrix: original file/module → Android counterpart → identical/ported/partial/missing/intentionally excluded → evidence/tests → next action.
- Review dashboard routes, engine dependencies, trading/risk/accounting, market data, indicators/strategies, news/sentiment, ML/ML2, Telegram, Qwen, storage/backup, auth/security, service lifecycle, and Android UI.
- Only after inventory and matrix are complete, port missing modules in work branch while preserving existing changes. Do not change original main during comparison.


### File-by-file parity audit result — 2026-12-19
- Canonical AI-QUANT-X main at 4b438ab contains 262 tracked files: 97 runtime Python modules, 108 test files, 10 scripts, and 47 non-Python files.
- Android app package: 72 Python source files, including 69 corresponding runtime modules and 3 Android-specific bridge/API/notifier modules. Of 97 canonical runtime modules: 38 identical, 31 modified, 28 missing.
- Current Dashboard Pro Android snapshot differs from canonical main: 9 of 11 shared packaged files differ, 2 match, and pro_boot.js is absent as a separate asset (boot code is inline). Android checksum tests validate the local snapshot, not canonical main.
- P0 regressions: engine lifecycle lock/rollback/cleanup, coverage retry/backoff/warmup, strict indicators, order-book validation, correlation cooldown propagation, symbol scanner shared client, optimizer worker lifecycle, BT2/Edge/ML2 input and research safety.
- Missing/partial features: market intelligence route, preflight, Qwen engine advisory integration, full Telegram command parity, automatic/offsite backup, training archive/lifecycle manager, Edge runtime, historical downloader workflow, and continuous foreground service.
- The original AI-QUANT-X-Android main at f47e46f is a 10-file Stage-0 spike, not the Python trading engine. Do not conflate it with AI-QUANT-X main.
- Full report: docs/ANDROID_PARITY_AUDIT_2026-12-19.md in the private memory repository.


## 15) Android 7.2.1 runtime recovery — checkpoint 2026-12-19
- Target app: `faditlili/AI-QUANT-X-Android`, versionName 7.2.1, versionCode 6; local publishing clone `~/AIQX-ANDROID-PUBLISH`, branch main.
- User-visible issue: updated app shows UI but engine and all reported connections fail; older app still displays/works as previously reported. Qwen showed green, market/platform red, Spot/Futures unavailable, Paper engine stopped. UI retry only calls `Q.refresh()`, not engine restart.
- Added diagnostics bridge/logger and startup/service/Telegram/model events. Latest service patch isolates Telegram credential/Keystore setup so its failure should not block the engine-start attempt; this is not yet device-verified.
- Verified build task: `./gradlew --offline --no-daemon :app:compileDebugKotlin :model-manager:test` → BUILD SUCCESSFUL, 89 tasks (2 executed, 87 up-to-date). Kotlin compile succeeded; model-manager:test was UP-TO-DATE, not freshly executed.
- No APK assembled/installed in this checkpoint. No on-device logs, engine, market connectivity, Telegram, Qwen inference, or background-survival verification yet. Root cause remains unknown.
- RDC quota was at approximately 99%; do not assume more calls are available. Prefer one focused log collection.
- Detailed file list, evidence boundaries, log commands, next steps and constraints: [Android 7.2.1 Runtime Recovery](./docs/ANDROID_7_2_1_RUNTIME_RECOVERY_2026-12-19.md).
- Permanent constraints: no duplicate project/backup copies; preserve AppRoot.kt and all existing edits; no reset/clean/delete/overwrite; no speculative APK churn; no claim of resolution before actual device validation; no secrets in memory.


## 16) Android 7.2.3 — Qwen latency and transient UI disconnect (2026-12-20)
- Current review target: `AIQX-ANDROID-PUBLISH`, versionName 7.2.3 / versionCode 8, branch `fix/android-7.2.2-repair`, base commit `751ba9f61e6386aff1db2921ffc1473bf3b4e826`.
- Preserve the 12 local modifications listed in the 2026-12-20 Qwen review; do not reset/clean or replace them.
- User reports delayed Qwen reply followed by temporary UI connection loss; once connection returns, the delayed answer arrives. Treat as a strong symptom of blocked/queued inference or response delivery, not proof of a permanent engine crash.
- Suspected architecture: chat and advisory analyst share one Qwen session behind Mutex; native C++ generation/status calls share a mutex; Python's synchronous availability check may block the Python event loop while generation holds the native lock. Timeout of `asyncio.to_thread` does not necessarily stop the underlying JNI thread. These are plausible mechanisms, not yet confirmed by live device logs.
- UI has no fully wired stop control in the reviewed path, no true token streaming, and hiding assistant UI does not cancel generation. Dashboard polling and REST price retrieval may add load and delay.
- Verification boundaries: source syntax and Kotlin compile checks passed as recorded; one Python test failed due to stale 7.2.2 expectation against 7.2.3; no confirmed on-device inference/WebSocket end-to-end proof. Do not claim all tests passed.
- User has limited resources and explicitly fears losing the project. Prefer incremental, low-cost, reversible work. Preserve all current edits; no destructive Git actions, duplicate repair branches/copies, speculative builds, or APK installs without permission.
- Detailed checkpoint and proposed repair sequence: [docs/ANDROID_7_2_3_QWEN_CONNECTION_REVIEW_2026-12-20.md](./docs/ANDROID_7_2_3_QWEN_CONNECTION_REVIEW_2026-12-20.md).


## 17) Android dual-engine / MLC checkpoint — 2026-12-21

- Current Android work area: `~/AIQX-ANDROID-PUBLISH` (absolute Termux path: `/data/data/com.termux/files/home/AIQX-ANDROID-PUBLISH`), branch `fix/android-7.2.2-repair`, recorded base commit `751ba9f61e6386aff1db2921ffc1473bf3b4e826`. Preserve uncommitted work; do not reset/clean or create scattered repair copies.
- Product target: Qwen3.5-2B remains primary; Qwen3-0.6B via MLC is the automatic reviewer. Primary response must take precedence; reviewer runs after it and yields to a new interactive request. Single-resident native engine sequencing is intended to avoid concurrent native model residency.
- Added/modified source components in the working tree include `DualModelOrchestrator.kt`, `MlcReviewerRuntime.kt`, `MlcReviewerModelInstaller.kt`, `mlc4j/`, and `AppRoot.kt` status cards. This is a recorded local source state, not proof that these edits were pushed to the Android application repository.
- A Debug APK was built successfully and v2 signature verified on 2026-12-21: size 186,956,247 bytes; SHA-256 `55e6e3068cc0d8173a16fa189c03e2bb33b127bf969932ea313f59dfa6f587c7`. It contains the MLC Android runtime library and `mlc-app-config.json`; it is not a final Release.
- Qwen3-0.6B MLC package exists locally according to the previous inventory; recheck archive SHA against installer before import. Qwen3.5-2B GGUF exists and must not be downloaded again. Completeness of the separate Qwen3.5-2B MLC directory is unverified.
- On-device installation, OpenCL initialization, actual primary/reviewer inference, preemption, and end-to-end two-engine handoff remain unverified. Do not claim the app is complete until these are demonstrated.
- Full evidence and next steps: [docs/ANDROID_DUAL_ENGINE_MLC_PROGRESS_2026-12-21.md](./docs/ANDROID_DUAL_ENGINE_MLC_PROGRESS_2026-12-21.md). Session chronology is in `SESSION_LOG.md`; current snapshot is in `PROJECT_STATUS.md`.

## AI-QUWEN-X identity correction — 2026-12-21
AI-QUWEN-X is the original/main project name before the Android app. AIQX-ANDROID-PUBLISH is the Android application workspace/branch. Current blockers: oversized/low Qwen chips, single-model selection semantics, second reviewer not surfaced, and no response to submitted prompts despite improved UI continuity. Source shows both dashboard chips route to the same action/workspace. Primary generation end-to-end is P0; paired automatic MLC review P1; chip sizing/alignment P2. No successful inference or new APK is verified. See latest SESSION_LOG entry for constraints and next steps.
