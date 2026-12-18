# AI-QUANT-X Android — المخطط الهندسي الكامل

آخر تجميع: 2026-12-17  
الحالة: مخطط المنتج النهائي، وليس دليلاً على اكتمال المراحل.

## 1. الرؤية والهدف النهائي

تحويل AI-QUANT-X إلى تطبيق Android أصلي مستقل يعمل محلياً على Infinix X6870. ليس WebView، ولا مجرد واجهة لـ Python في Termux، ولا يعتمد تشغيله على Railway أو VPS أو خادم استدلال خارجي. يستخدم الإنترنت عند الحاجة لبيانات Binance الحية أو مزامنة اختيارية، مع تخزين محلي للنماذج والبيانات والإعدادات والسجلات.

### شروط اكتمال المنتج
1. APK أصلي موقع ومثبت ومختبر على Android 16 / ARM64.
2. تشغيل التطبيق دون Termux أو خادم خارجي.
3. تشغيل GGUF والاستدلال محلياً من داخل التطبيق.
4. عمل محرك التداول والاستراتيجيات والإشارات وإدارة المخاطر والصفقات.
5. تخزين دائم ونسخ احتياطي واستعادة مختبرة.
6. اتصال Binance ومعالجة انقطاع الشبكة.
7. اختبارات دورة حياة Android والذاكرة والاستقرار والحرارة والبطارية.
8. مقارنة نتائج المحرك مع المشروع الأصلي.
9. دليل تثبيت وتشغيل واستيراد نموذج واستعادة وتشخيص.

لا يكفي نجاح Gradle أو Kotlin compile أو إنتاج APK تجريبي.

## 2. حدود النطاق والفصل بين المستودعات

| المستودع/المشروع | الدور |
|---|---|
| AI-QUANT-X | بوت التداول Python الأصلي والمرجع السلوكي |
| AI-QUANT-X-Android | مشروع التطبيق الأصلي Android / Stage 0 |
| AI-QUANT-X-Android-work | مساحة عمل Android منفصلة |
| AIQX-PRIVATE-MEMORY | التوثيق والذاكرة فقط |

لا تعدّل main في مشروع التداول أو تدمج ML2 دون إذن. لا تخلط نجاح Qwen في Termux مع تشغيله داخل APK. لا تخلط Ubuntu PRoot مع Linux كامل الإقلاع. لا تحذف ملفات أو stashes أو بيانات دون إذن.

## 3. المعمارية المستهدفة

### Android UI — Kotlin + Jetpack Compose
Dashboard، الرسوم والمؤشرات، الصفقات، الإعدادات والمخاطر، محادثة محلية، إدارة النماذج والبيانات والنسخ الاحتياطي والتشخيص، وإشعارات الحالة. لا تنفذ أعمالاً ثقيلة على UI thread.

### Trading Core — Python عبر Chaquopy حيث يثبت توافقه
نقل المؤشرات والاستراتيجيات والإشارات وقواعد الدخول والخروج وإدارة المخاطر والمحفظة ودفتر الصفقات وBacktesting وPaper Simulation. واجهات Kotlin/Python بعقود واضحة. يجب تدقيق كل اعتماد Python؛ لا نفترض توافق جميع الحزم مع Android.

### AI Runtime — C++ / JNI / llama.cpp
بناء ARM64 native داخل التطبيق، وواجهة JNI مستقرة. دعم GGUF مثل Qwen وLlama. نموذج واحد نشط في RAM افتراضياً. استيراد ملف النموذج من الهاتف والتحقق من الحجم وSHA-256. دعم load/unload/cancel/switch واستعادة الحالة وتحرير الذاكرة. عدم تجميد UI، وعزل inference في عملية مستقلة عندما تسمح البنية. لا تجعل النموذج مسؤولاً عن حدود المخاطر الحتمية.

### Storage
Room/SQLite للصفقات والبيانات والسجلات، وDataStore للإعدادات. معاملات ذرية، ترحيلات Schema، استعادة بعد الإغلاق المفاجئ، ونسخ احتياطي واستعادة مع اختبار سلامة.

### Network / Binance
Android Connectivity APIs، جلب بيانات Binance، rate limits وإعادة المحاولة والتراجع التدريجي، منع الطلبات المكررة، تخزين محلي ومعالجة فجوات البيانات. تخزين مفاتيح API بأمان عبر Android Keystore أو آلية مناسبة، لا كنص مكشوف.

### Model Manager
استيراد GGUF عبر Storage Access Framework، SHA-256، قائمة النماذج، نموذج واحد في RAM، إدارة التحميل والإيقاف والتبديل، ومعالجة OOM والملفات التالفة. لا تنزيل تلقائي لنماذج كبيرة.

### Diagnostics / Lifecycle / Backup
قياس RAM وCPU والحرارة والبطارية وزمن الاستجابة وtokens/sec. إدارة إلغاء المهام واستعادتها. Foreground Service عند الحاجة للمهام الطويلة المسموح بها مع إشعار واحترام قيود Android. نسخ احتياطي واستعادة قابلان للتحقق.

## 4. هيكل الوحدات المقترح

    android/
    ├── app/
    ├── core/          # common, trading contracts, lifecycle
    ├── ui/            # Compose screens/navigation/theme
    ├── storage/       # Room, SQLite, DataStore, migrations
    ├── network/       # Binance, connectivity, retries
    ├── ai-runtime/    # JNI, C++, llama.cpp
    ├── model-manager/
    ├── diagnostics/
    └── backup/

هذا هيكل مستهدف وليس تأكيداً بأن جميع الوحدات موجودة الآن.

## 5. مراحل التنفيذ وبوابات القبول

### Stage 0 — Android Foundation
جرد Gradle wrapper وAGP وcompileSdk وtargetSdk وBuild Tools وNDK وCMake من الملفات الفعلية. بناء Debug APK، ثم توقيع Release لاحقاً، تثبيت وتشغيل على الهاتف والتحقق من ARM64 وAndroid 16.
**القبول:** APK فعلي مع hash، مثبت ويبدأ على الجهاز. Kotlin compile وحده غير كافٍ.

### Stage 1a — Native llama.cpp Proof
بناء مكتبات ARM64 ودمج JNI/llama.cpp، استيراد GGUF، وتنفيذ prompt محلي من APK دون Termux أو Railway أو VPS. قياس التحميل وRAM وtokens/sec والحرارة.
**القبول:** استدلال محلي ناجح من APK مثبت مع قياسات.

### Stage 1b — Production AI Runtime
تثبيت JNI API، إدارة load/unload/cancel/switch، معالجة OOM والملفات التالفة، فصل inference عن UI، استعادة الحالة، واختبار التشغيل الطويل وتحرير الذاكرة.
**القبول:** lifecycle والذاكرة والإلغاء والتبديل ناجحة بلا تجميد UI.

### Stage 2 — نقل Trading Core
تدقيق Python dependencies، نقل المؤشرات والاستراتيجيات والإشارات والمخاطر والمحفظة والصفقات وBacktesting وPaper Simulation، وبناء عقود Kotlin/Python ومقارنة النتائج على بيانات ثابتة.
**القبول:** تكافؤ سلوكي موثق أو تفسير الفروق، دون كسر حدود المخاطر.

### Stage 3 — Local Storage
Room/SQLite/DataStore، atomic transactions، schema migrations، crash recovery، backup/restore.
**القبول:** لا فقد أو تكرار أو تلف في بيانات الاختبار، والاستعادة مطابقة.

### Stage 4 — Model Manager
استيراد GGUF، SHA-256، قائمة النماذج، تفعيل نموذج واحد، load/unload/switch ومعالجة OOM.
**القبول:** إدارة مستقرة بلا تسريب ذاكرة أو تحميل غير مقصود لنماذج متعددة.

### Stage 5 — UI / Network / Services
Dashboard وCharts وTrade History وSettings والمحادثة المحلية وBinance client والإشعارات وForeground Service ومعالجة Doze وإعادة التشغيل.
**القبول:** وظائف أساسية تعمل دون Termux أو خدمة سحابية.

### Stage 6 — Validation / Performance / Safety
Paper Trading، انقطاع الشبكة واستعادتها، قتل التطبيق وإعادة تشغيله، database recovery، model lifecycle، ضغط CPU/RAM، حرارة وبطارية، تشغيل طويل، مقارنة backtest/live، وفحوص المخاطر والعمليات الذرية.
**القبول:** تقارير قابلة للتكرار ومعايير نجاح محددة ولا أعطال حرجة مفتوحة.

### Stage 7 — Release / Handover
Release APK موقّع، version/build/hash، تثبيت نظيف واختبار ترقية، دليل استيراد النموذج والتشغيل والنسخ والاستعادة، وخطة rollback.
**القبول:** APK نهائي مثبت ومختبر، لا مجرد artifact.

## 6. الانتقال من Railway إلى الهاتف
لا توقف Railway أثناء التطوير. أبقِ AI-QUANT-X الأصلي مرجعاً. انقل المحرك والبيانات تدريجياً، اختبر Binance والتخزين المحلي، شغّل Paper Trading وقارن النتائج، واختبر الاستقرار والاستعادة. بعد قبول التطبيق يمكن جعل الهاتف منصة التشغيل الأساسية. لا تحذف Railway أو بياناته قبل قبول البديل وحفظ البيانات. Cloudflare ليس شرطاً لتشغيل المحرك أو inference المحلي.

## 7. المخاطر التقنية والضوابط
- لا تفترض توافق كل Python packages مع Android.
- لا تضع GGUF الضخم داخل APK.
- لا تحمل عدة نماذج في RAM افتراضياً.
- لا تنفذ inference على UI thread.
- لا تجعل AI يغير حدود المخاطر.
- لا تفترض أن Android يسمح بخدمة خلفية دائمة بلا قيود.
- لا تخزن API secrets كنص مكشوف.
- لا تضحِ بالـ ledger أو atomic transactions من أجل السرعة.
- لا تعلن الاستقلال قبل اختبار التطبيق مع إيقاف Termux وخدمات Railway/VPS.
- لا تنزّل SDK/NDK/Gradle dependencies قبل إذن المستخدم.

## 8. خطة الاستئناف العملية
1. فحص مستودعات Android والفرع والـ commit والـ working tree.
2. مراجعة ملفات Gradle ونسخ AGP/Gradle/SDK/NDK/CMake المطلوبة دون تنزيل.
3. مطابقة الموجود فعلياً في Ubuntu مع المطلوب.
4. إنشاء جدول build blockers بأدلة وسجلات.
5. اختيار بيئة بناء واحدة قابلة للتكرار.
6. بعد إذن الإنترنت فقط استكمال الأدوات.
7. إغلاق Stage 0 بإثبات APK مثبت، ثم Stage 1a.


## Audit checkpoint — 2026-12-19

The Android work branch builds, but full parity is not established. See docs/ANDROID_PARITY_AUDIT_2026-12-19.md for the complete file-by-file inventory. P0 acceptance now explicitly requires restoring Engine lifecycle/rollback/cleanup, coverage retry/warmup, strict market/indicator/order-book validation, cooldown propagation, shared scanner client, optimizer worker safety, and BT2/Edge/ML2 input validation. P1 requires current canonical Dashboard Pro assets/API, Qwen advisory-only engine context, Telegram command parity, preflight/diagnostics, backup automation, and foreground service design. Do not mark these stages complete based on a debug APK build.
