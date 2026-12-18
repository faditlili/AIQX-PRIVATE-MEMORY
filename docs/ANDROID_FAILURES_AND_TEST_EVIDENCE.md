# Android Project — سجل الأخطاء والتجارب والاختبارات والأدلة

آخر تجميع: 2026-12-17  
السجل تاريخي من نتائج المحادثات. لا نخترع رسائل stderr حرفية أو أسباباً جذرية غير مثبتة.

## 1. تصنيف الأدلة
- **مثبت تاريخياً:** نتيجة واضحة في جلسة سابقة.
- **نجاح جزئي:** نجح جزء محدد فقط.
- **فشل موثق:** تعطل/فشل بحسب السجل.
- **غير محسوم:** لا يوجد دليل إغلاق.
- **لم يُختبر:** لا توجد نتيجة كافية.
- **يحتاج تحققاً حياً:** النتيجة قديمة.

## 2. التجارب والاختبارات الناجحة

| التجربة | النتيجة المسجلة | ما تثبته | ما لا تثبته |
|---|---|---|---|
| استخراج ملف 50 MiB | SHA-256 مطابق؛ 340.1 MiB/s؛ 147 ms | نجاح مسار استخراج/تحقق الملف | لا يثبت APK المنتج أو GGUF lifecycle |
| :backup:compileDebugKotlin | نجح في محاولة سابقة | تجميع Kotlin للوحدة | لا يثبت AAPT2 أو APK كاملاً |
| تجميع وحدات Kotlin | نجح لبعض الوحدات | صحة compile للنطاق المشمول | لا يثبت resource packaging/native build |
| Qwen في Termux | health status ok واختبار chat أعاد QWEN API WORKS مع enable_thinking=false | النموذج المحلي يعمل في Termux | لا يثبت inference من APK |
| llama.cpp في Termux ARM64 | llama-cli وllama-server؛ إصدار 1.1.1-dev build 13040 | runtime محلي في Termux | لا يثبت دمجه في Android app |
| Android command-line tools في Ubuntu | SHA-256 تحقق وsdkmanager --version = 22.0 | وجود command-line tools | لا يثبت SDK Platform/Build Tools/NDK/licenses |
| Ubuntu toolchain | GCC/G++ 13.3، Clang 18.1.3، CMake 3.28.3، Ninja، Python 3.12.3، OpenJDK 21 | وجود أدوات عامة | لا يثبت مطابقة Android build requirements |
| Binance smoke | BTCUSDT 5m لساعة: 12 صفاً، gaps=0، timestamps فريدة ومتزايدة | نجاح downloader في هذا النطاق | لا يثبت APK |
| Binance 30-day | BTC/ETH/BNB على 5m/15m/1h/4h بالأعداد المتوقعة وklines gaps=0 | سلامة بيانات الشموع ضمن النطاق | لا يثبت كل endpoints أو استمرار التنزيل |

## 3. أخطاء Android والبناء

### AAPT2 / Resource Packaging
- فشل AAPT2 أو تغليف موارد Android داخل Ubuntu PRoot ARM64 في محاولة سابقة.
- بعض Kotlin compile نجح، لكن APK لم يكتمل.
- نص stderr الحرفي ورقم AAPT2 والملف المسبب غير محفوظة في المرجع الحالي.
- الحالة: **غير محسومة**.
- المطلوب: حفظ build log كامل، تحديد task ونسخة AAPT2 وexit code قبل تغيير البيئة.

### SDK components
- command-line tools وحدها لا تعني اكتمال SDK.
- platform-tools وSDK Platform وBuild Tools وNDK لم تكن جميعها مثبتة/مؤكدة في فحص Ubuntu.
- الحالة: **نقص/غير متحقق**.
- المطلوب: استخراج الإصدارات المطلوبة من ملفات Gradle أولاً ثم فحص المثبت محلياً دون تنزيل.

### NDK / CMake / Google licenses
- ورد أن بناء ai-runtime توقف بسبب NDK/التراخيص ومتطلبات native build.
- سجل Ubuntu يذكر CMake 3.28.3، بينما محاولة أخرى أشارت إلى طلب CMake 3.22.1؛ لا تفترض التطابق.
- لم يثبت قبول تراخيص SDK/NDK.
- الحالة: **عائق غير مغلق**.
- المطلوب: قراءة ndkVersion وCMake version من Gradle، وفحص sdkmanager --list_installed والتراخيص بعد إذن المستخدم فقط.

### ARM64 / Ubuntu PRoot
- البيئة ARM64، وبعض أدوات Android الرسمية قد تختلف في التوافق والسلوك داخل PRoot.
- لا يوجد دليل أن كل فشل AAPT2 سببه ARM64 وحده.
- الحالة: **السبب الجذري غير مثبت**.
- المطلوب: عزل task وحفظ logs ومقارنة toolchain الفعلي، لا تبديل البيئات عشوائياً.

### ADB
- في فحص سابق لم يكن ADB يرى الهاتف.
- لا توجد نتيجة أحدث مؤكدة.
- الحالة: **يحتاج تحققاً حياً**؛ لا يعني فشل التطبيق نفسه.

### Code on the Go / Gradle
- ظهر gradle: command not found في shell المستخدم في محاولة سابقة، بينما Java 21 كانت متاحة.
- يثبت أن Gradle لم يكن في PATH بتلك الجلسة فقط؛ لا يثبت عجز Code on the Go كلياً.
- الحالة: **مشكلة بيئة/مسار في المحاولة**.

### APK signing
- لا يوجد إثبات APK نهائي موقع ومثبت ومختبر.
- مفتاح توقيع Release لم يكن متوفراً/مؤكداً في الفحص السابق.
- الحالة: **لم يكتمل التحقق**.

## 4. أخطاء/نواقص الكود والتكامل

### Kotlin lifecycle / model management
- ظهرت مشكلات تكرار/تعارض في دورة حياة النموذج وإبقاء الشاشة مضاءة ومتغيرات غير معرّفة.
- سجل الجلسة يشير إلى إصلاح الأجزاء ونجاح تجميع وحدات Kotlin ذات الصلة.
- لا توجد قائمة patch أو commit دقيقة لكل إصلاح؛ لا نعمم أن runtime lifecycle أصبح سليماً.
- الحالة: **إصلاح جزئي/compile ناجح، runtime غير مثبت**.

### Native AI Runtime
- لا إثبات نهائي لتشغيل llama.cpp من APK.
- لا إثبات نهائي لـ load/unload/cancel/switch أو OOM recovery أو process isolation.
- الحالة: **لم يكتمل**.

### Trading Core
- لا اختبار تكافؤ كامل بين محرك Python الأصلي ومحرك داخل Android.
- توافق كل Python dependencies مع Android/Chaquopy غير مثبت.
- الحالة: **لم يكتمل**.

### Storage / backup
- اختبار استخراج 50 MiB لا يساوي اختبار قاعدة بيانات الصفقات.
- لا إثبات شامل لـ Room/SQLite migrations أو atomic transactions أو crash recovery أو backup/restore في APK.
- الحالة: **لم يكتمل**.

## 5. التجارب الفاشلة أو التي لم تحقق الهدف

| التجربة | ما حدث | الاستنتاج |
|---|---|---|
| بناء APK في Ubuntu PRoot | تعطل عند AAPT2/resource packaging | البناء لم يكتمل؛ السبب الجذري يحتاج logs |
| بناء Native ai-runtime | توقف بسبب NDK/التراخيص/متطلبات native حسب سجل التجربة | native integration غير مثبت |
| Code on the Go terminal | gradle غير موجود في PATH | لم يثبت بناء ناجح بهذه المحاولة |
| الاعتماد على Qwen في Termux | الخادم يعمل، لكن APK لم يثبت تشغيل النموذج بنفسه | نجاح Termux لا يحقق الاستقلال |
| اعتبار Kotlin compile نجاح APK | compile نجح لبعض الوحدات ثم فشلت مراحل لاحقة | compile خطوة جزئية |
| اعتبار Ubuntu PRoot Linux full boot | Ubuntu هي userspace داخل PRoot | لا تحقق هدف Linux full boot |

## 6. لقطات بيئة البناء — لا تخلط بينها

### Ubuntu في 2026-12-17
Ubuntu 24.04.5 LTS ARM64 داخل PRoot. GCC/G++ 13.3، Clang 18.1.3، CMake 3.28.3، Ninja، Python 3.12.3، OpenJDK 21. Android command-line tools في /opt/android-sdk/cmdline-tools/latest، الحزمة commandlinetools-linux-15859902_latest.zip بحجم يقارب 174 MiB، SHA-256 تحقق، sdkmanager 22.0. لا تنزيل SDK Platform/Build Tools/NDK/Gradle dependencies قبل الإذن.

### سجل أقدم لبيئة أخرى
OpenJDK 21.0.13، Gradle 9.9.4، API 36، Build Tools 36.0.0، ADB 37.0.1، AAPT 16.0.0، APK Signer 37.0.0، Clang 21.1.8، CMake 4.5.1، Ninja 1.13.2. ورد نجاح APK تجريبي وتوقيعه وبناء Native ARM64 في ذلك السياق. هذا سجل تاريخي منفصل ولا يثبت وجود هذه الأدوات الآن في Ubuntu أو أن APK المنتج يعمل. sdkmanager/licenses وNDK الرسمي ظلت غير مؤكدة.

## 7. ما يمكن الاعتماد عليه كمرجع
1. الجهاز Infinix X6870، Android 16، ARM64/aarch64.
2. الفصل بين Android app وبوت التداول ومستودع الذاكرة.
3. نجاح Qwen/llama.cpp في Termux ضمن الاختبارات المسجلة.
4. نجاح compile لبعض وحدات Kotlin في محاولة سابقة.
5. نجاح استخراج 50 MiB والتحقق من SHA-256.
6. تثبيت Android command-line tools في Ubuntu بتاريخ 2026-12-17.
7. نجاح اختبارات Binance المحددة ضمن نطاقها.
8. القيود الدائمة: لا أسرار، لا تعديل للمشروع الأصلي دون إذن، ولا تنزيلات إضافية حتى رفع قيد الإنترنت.

هذه أدلة تاريخية؛ تحقق من الحالة الحالية قبل البناء أو النشر.

## 8. ما لا يثبت اكتمال المنتج
- Kotlin compile أو :backup:compileDebugKotlin.
- استخراج ملف 50 MiB.
- وجود command-line tools وحدها.
- نجاح llama.cpp/Qwen في Termux.
- وجود APK تجريبي تاريخي.
- نجاح اختبارات Trading Bot.
- نتيجة ADB قديمة أو أدوات من بيئة مختلفة.

## 9. مصفوفة التحقق المطلوبة

| المجال | اختبار القبول | الحالة |
|---|---|---|
| APK | build فعلي وتسجيل hash | غير مثبت نهائياً |
| Install | تثبيت وتشغيل بارد على الهاتف | غير مثبت نهائياً |
| Native ARM64 | تحميل المكتبات دون UnsatisfiedLinkError | غير مثبت |
| GGUF | استيراد والتحقق من SHA-256 داخل APK | لم يثبت |
| Inference | prompt محلي دون Termux/server | لم يثبت |
| Lifecycle | إلغاء/تبديل/إعادة إنشاء Activity | لم يثبت كاملاً |
| Memory | RAM/OOM/تحرير الذاكرة | لم يثبت |
| Trading Core | تكافؤ مع المرجع على fixtures ثابتة | لم يثبت |
| Risk | حدود المخاطر والحالات الحدية داخل Android | لم يثبت |
| Ledger | عدم فقد/تكرار الصفقة مع crash | لم يثبت |
| Storage | migration وatomic transaction | لم يثبت كاملاً |
| Backup | export/restore ومقارنة البيانات | لم يثبت |
| Network | offline/reconnect/rate limits | لم يثبت داخل APK |
| Stability | تشغيل طويل وحرارة وبطارية | لم يثبت |
| Independence | تشغيل دون Termux/Railway/VPS | لم يثبت |

## 10. بروتوكول تسجيل كل تجربة جديدة
سجّل التاريخ والوقت، الجهاز والمعمارية، البيئة (Termux/Ubuntu PRoot/Code on the Go)، branch وcommit وworking tree، الأمر كاملاً، task وexit code، stdout/stderr أو مسار log، النتيجة PASS/FAIL/BLOCKED/NOT RUN، ما يثبته الاختبار وما لا يثبته، التنزيلات وحجمها إن عرف، الإصلاح واختبار الإغلاق. لا تغلق عائقاً دون إعادة اختبار ناجحة.


## 2026-12-19 — Canonical main parity audit and isolated regression evidence

- AI-QUANT-X main at 4b438ab has 262 tracked files; 97 runtime Python modules were compared with app/src/main/python: 38 identical, 31 modified, 28 missing.
- 23 Android-specific tests passed and the 0.5.0 debug APK built and passed alignment/signature verification. No install/device runtime validation was performed.
- Prior 262-test claim was corrected: tests/_env.py prepends the original project root, so it did not prove Android package parity.
- Isolated tests configured to import app/src/main/python first: 189 selected tests -> 109 failures, 36 errors, 1 skipped; separate 34 tests -> 19 failures, 14 errors. Python runtime was Termux 3.14, not Chaquopy 3.12.
- Concrete failures include order-book malformed/non-finite validation, symbol scanner shared MarketData/cooldown behavior, Edge missing-component reporting and database/input validation, ML2 int64 overflow and multi-symbol/group bootstrap, strict indicator timestamps, Engine lifecycle/diagnostics, coverage retry/backoff, and BT2 research validation.
- These are source-level regression results, not Android device results. A wider isolated suite was stopped during a long optimizer noise test and is incomplete.
- Dashboard asset comparison: 12 files in canonical main vs 11 packaged; 9 shared assets differ, 2 match, pro_boot.js is inline/missing as separate file; Android lacks /api/pro/market-intelligence.
- Full details and module lists: docs/ANDROID_PARITY_AUDIT_2026-12-19.md.
