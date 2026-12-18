# AIQX Master Context — الذاكرة الرئيسية

آخر تحديث: 2026-12-17  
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

## 8.1) تقدم مشروع Linux-X6870 — 2026-12-18

سجل التقدم التفصيلي وبوابات الاستقرار في [docs/LINUX_X6870_PROGRESS.md](./docs/LINUX_X6870_PROGRESS.md). الخلاصة:
- مساحة العمل المستقلة على الهاتف: `~/Linux-X6870`.
- الجهاز X6870، MT6878، Android 16، ARM64، bootloader مقفل وslot `_b`.
- مصدر Infinix kernel branch `15` commit `23fa422a03fe3cf108fee376be4b827708f39497`، لكنه لا يحتوي حالياً على X6870-specific DTS/DTB/defconfig كافية للـ bring-up.
- CMF Phone 1 mainline مرجع MT6878 فقط، وليس device tree قابلاً للنقل إلى X6870.
- Generic GKI build باستخدام Clang 18 جرى جزئياً ثم أوقف قبل Image؛ لا يوجد kernel image مكتمل أو boot test.
- لم يحدث unlock أو flash أو تعديل partitions.
- الخطوة التالية: جمع بيانات X6870 الدقيقة وDTB/DTBO والـ firmware المطابق بطرق read-only، مع إبقاء بوابات النسخ الاحتياطي والاسترجاع إلزامية.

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


## 14) Linux-X6870 — live audit update 2026-12-18
- Live read-only identity via RDC: Infinix X6870-OP, MT6878, Android 16, system build 301600017; vendor_dlkm and system_dlkm incremental 301600037; ODM/ODM_DLKM 301600014; locked bootloader, Verified Boot green, slot _b.
- Exact-device public GKI reference found and cloned locally: sohamxda7/kernel_infinix_mt6878, codename x6870_h781, commit 0b202fc881c74ef232f7c2867f8965654efaf89e. Its v6.1.195-5 report passes module ABI and build gates for 588 X6870 modules, but does not prove hardware boot or provide X6870 DTS/DTB.
- Its stock firmware baseline 160SP03 / vendor_dlkm 301600037 matches the live vendor_dlkm incremental property.
- X6870 stock config from the reference was processed by the Infinix source using olddefconfig in a separate output; 9 differences remain, mainly Clang/LLD and pahole versions plus optional debug symbols. No new kernel compilation.
- Prior GKI output is partial only; no Image/vmlinux/modules.order. Local source repos are clean; no active build.
- Exact board DTS/DTB/DTBO, verified stock partition images, full backups, rescue path and rollback remain outstanding. No unlock/root/flash/partition writes or Android changes.
- Next: identify exact active hardware from exact-build sources, locate X6870-OP board assets, pin Android Clang r487747c, then validate build-only in an isolated output. No boot test until every stability gate is met.
