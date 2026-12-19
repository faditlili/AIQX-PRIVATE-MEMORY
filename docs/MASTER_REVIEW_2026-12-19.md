# مراجعة شاملة موحّدة للمستودعات — 2026-12-19

> هذه الوثيقة هي نقطة الاستئناف الجديدة بعد فحص مستودعات GitHub المتاحة. هي تجميع هندسي موثق للحالة التي ظهرت في المستودعات والوثائق وقت الفحص، وليست ادعاءً بأن كل ملف شُغّل أو خضع لتحليل سطري كامل. لا تعتبر أي لقطة تاريخية حالة حية دون تحقق جديد.

## 1. نطاق المراجعة ومراجع GitHub

تم الوصول إلى المستودعات وقراءة أشجارها ومجموعة من ملفات التوثيق والمصدر والاختبارات الأساسية:

| المستودع | الفرع الافتراضي / HEAD وقت الفحص | حجم الشجرة |
|---|---|---:|
| `AIQX-PRIVATE-MEMORY` | main — `c00ddafd87b7a7566362b5a7ed2e55ca32f5270c` | 17 مدخلاً، منها 15 ملفاً |
| `AI-QUANT-X-Android` | main — `3a9afc18a05f51ae35ae8c427cf7f1461a8597fa` | 389 مدخلاً |
| `AI-QUANT-X-Android-work` | main — `aa71d61a51f6ca792120aef1151abdb7a8accc1b` | 276 مدخلاً |
| `AI-QUANT-X` | main — `4b438ab9d24514a51bfbd5e9e09dc905a3848dd8` | 276 مدخلاً |
| `COTG-SECURE-BRIDGE` | main — `6aa9c5a2929fcdc690000b5862c9d552979a329b` | 59 مدخلاً |

المراجعة شملت شجرة الملفات، ملفات README والخطط والتقارير، ملفات التشغيل الرئيسية، الجسور بين Kotlin/Python/JNI، بعض وحدات المحاسبة والمخاطر والبيانات وML2/Edge، اختبارات Android، ملفات الأمان، وملفات إعداد البنية السحابية.

**حدود المراجعة:** لم يتم تشغيل build أو test suite من GitHub، ولم يتم تثبيت APK أو الاتصال بالهاتف في هذه الجلسة، ولم يتم تحليل كل سطر في مئات الملفات. بعض الملفات عُرفت من الجرد ولم تُقرأ كاملة. لذلك يجب وصف هذه النتيجة بأنها مراجعة بنيوية ومراجعة مركزة للمكونات الحرجة، يتبعها تدقيق سطري واختبارات تشغيلية.

## 2. أهم تصحيح في خريطة المشاريع

لا تخلط بين هذه المستودعات:

1. **`AI-QUANT-X`**: مشروع التداول Python الأصلي؛ هو المرجع الأساسي للاستراتيجيات والمحاسبة والمخاطر والبيانات والبحث.
2. **`AI-QUANT-X-Android`**: مستودع تطبيق Android المستقل. README الحالي يصف الإصدار 7.2.1 وversionCode 6.
3. **`AI-QUANT-X-Android-work`**: اسمه مضلل نسبياً؛ فرع main يحتوي مشروع بوت Python/Railway/Termux وليس مستودع التطبيق Android النهائي. فرع `android/standalone-v1` الذي فُحص يحمل أيضاً README لمشروع Python bot. لا ترفع تطبيق Android إلى هذا المستودع ولا تستبدل محتوياته.
4. **`AIQX-PRIVATE-MEMORY`**: سجل الذاكرة والقرارات والأدلة.
5. **`COTG-SECURE-BRIDGE`**: مشروع مستقل لجسر قراءة الملفات من CodeOnTheGo/Android إلى MCP عبر Cloudflare.

المستودع `AI-QUANT-X-Android` على main كان آخر تحديث GitHub له commit `3a9afc1` بعنوان تحديث README. سجل استرداد 7.2.1 في مستودع الذاكرة يصف تغييرات لاحقة في clone محلي `~/AIQX-ANDROID-PUBLISH` لم يثبت أنها دُفعت إلى main. لا تفترض أن تشخيصات ذلك الـ working tree موجودة في GitHub main.

## 3. تطبيق AI-QUANT-X Android — الحالة الهندسية

### المعمارية الظاهرة في المصدر

- واجهة أصلية Kotlin/Jetpack Compose مع Dashboard Pro داخل WebView محلي عبر `appassets.androidplatform.net`.
- Python 3.13 مضمّن عبر Chaquopy؛ المحرك يعمل داخل عملية التطبيق على event-loop thread خاص، ولا يحتاج FastAPI أو Uvicorn أو localhost server.
- `PythonEngineController` يستدعي `android_bridge.py` مباشرة.
- بيانات السوق العامة تأتي من Binance HTTPS/WSS؛ هذا اتصال إنترنت مباشر وليس خادماً خلفياً للاستدلال.
- محرك التداول Paper Simulation فقط وفق إعدادات المصدر والتوثيق؛ لا يحتاج Binance trading API keys ولا يفترض إرسال أوامر حقيقية.
- Qwen3.5-2B عبر llama.cpp/C++/JNI؛ واجهة JNI ضيقة لتوليد النص ولا تعرض واجهات تنفيذ صفقات أو تعديل المخاطر.
- إعداد Telegram محفوظ باستخدام Android Keystore، مع Bot API polling وأوامر محصورة بالـ private chat/user المهيأ.
- App lock يعتمد Android Keystore/HMAC وفق المصدر.
- توجد وحدات Room/DataStore وBackup وDiagnostics وWorkManager وModel Manager وNetwork وForeground Service.

### إعدادات بناء موثقة في main

- `compileSdk=36`, `targetSdk=36`, `minSdk=28`.
- `versionName=7.2.1`, `versionCode=6`.
- ABI المستهدف `arm64-v8a`.
- NDK `31.0.16996043`.
- Chaquopy Python `3.13`.
- Release signing يأخذ بياناته من متغيرات بيئة؛ لا تضع keystore أو كلمات مروره في Git أو الذاكرة.

### المحرك والسوق والمخاطر

- `engine.py` في Android main يحتوي lifecycle lock وidempotent start/stop وstartup rollback وإدارة مهام الخلفية، ويهيئ Qwen advisory عند توفره.
- قواعد المحرك الموثقة: بيانات غير مكتملة أو قديمة تعني HOLD، وفشل بيانات السوق يمنع فتح مراكز جديدة، والمراكز المفتوحة تُحفظ وتُعاد مراجعتها بعد restart.
- `config.py` يثبت PAPER_MODE=True وTRADING_MODE=PAPER SIMULATION.
- الحد الأقصى للمخاطر الموثق في README هو 10%؛ لا تغيّر حدود المخاطر أو إعدادات التداول دون طلب صريح.
- ML/ML2/Edge/BT2 موجودة في المصدر بدرجات مختلفة. وجود الوحدات لا يعني أنها مؤهلة لاتخاذ قرارات تداول. ML2 بحثي ويظل تفعيل التداول مشروطاً ببوابة OOS صارمة؛ لا تفعّل ML لمجرد أن build نجح.

### Qwen والنموذج

- النموذج المحدد في الوثائق: Qwen3.5-2B Q4_K_M.
- الحجم المرجعي: 1,280,835,840 بايت.
- SHA-256 المرجعي: `aaf42c8b7c3cab2bf3d69c355048d4a0ee9973d48f16c731c0520ee914699223`.
- Qwen مساعد استشاري فقط، لا يملك سلطة تنفيذ صفقات أو تعديل المخاطر.
- توجد وثائق تاريخية مختلفة حول تضمين GGUF داخل APK مقابل استيراده إلى مساحة التطبيق الخاصة. الوثائق الأحدث في `docs/android/QWEN-ONLY-INTEGRATION.md` تصف مسار استيراد محلي والتحقق من البصمة؛ وملف `UNIFIED_QWEN_RELEASE_2026-12-19.md` يسجل APK سابقاً احتوى النموذج. يجب فحص `QwenRuntimeProvider` و`ModelCatalog` وملفات الأصول في الـ commit الذي سيُبنى قبل تحديد المسار الفعلي؛ لا تفترض وجود GGUF داخل GitHub.
- لا يوجد إثبات في هذه المراجعة لنجاح inference على الهاتف من APK الحالي.

### Telegram

- `telegram_notifier.py` يستخدم Telegram Bot API مباشرة.
- polling للأوامر يعمل فقط أثناء تشغيل المحرك، ويجب أن يكون هناك poller واحد فقط لكل bot token.
- التوثيق يذكر أوامر الحالة والرصيد والأداء والمخاطر والمراكز والتاريخ والتغطية وshadow intel والإيقاف/الاستئناف والإغلاق الورقي، مع أوامر تحليل إضافية وأزرار callbacks في سجل الإصلاح.
- إغلاق المركز يتطلب سعراً حديثاً ويستخدم PaperTrader؛ لا يرسل أمراً حقيقياً.
- لم يثبت اختبار Telegram live على الهاتف.

### مشكلة 7.2.1 الحالية — لا تعتبرها محلولة

آخر سجل استرداد في الذاكرة يصف أن التطبيق يعرض الواجهة لكن المحرك وكل الاتصالات لا تعمل: منصة/Market حمراء، Spot/Futures غير متاحة، Paper engine متوقف. ظهور Qwen باللون الأخضر لا يثبت أن الاستدلال أو المحرك يعمل.

في clone محلي منفصل أضيفت تشخيصات لـ Application وService وPython bridge وTelegram وQwen. نجح الأمر:
`./gradlew --offline --no-daemon :app:compileDebugKotlin :model-manager:test`
مع `BUILD SUCCESSFUL`، لكن `:model-manager:test` كانت UP-TO-DATE وليست اختبارات أعيد تشغيلها. لم يُبنَ APK ولم يُثبت في checkpoint الاسترداد، ولم تُجمع سجلات الجهاز، والسبب الجذري ما زال مجهولاً.

**اختلاف مصدر مهم يجب حسمه:** ملف `EngineForegroundService.kt` في GitHub main يضع تحميل Telegram credentials وتهيئة Telegram قبل `PythonEngineController.start()` داخل try واحد. إذا رمى `TelegramSecretStore.load()` استثناءً، يمكن أن يمنع محاولة تشغيل المحرك. وثيقة الاسترداد المحلية تقول إن patch لاحقاً فصل إعداد credentials عن تشغيل المحرك، لكن هذا الفصل غير ظاهر في نسخة الملف التي قُرئت من main. افحص الـ working tree/commit الذي يحتوي patch ولا تفترض أنه نُشر.

### تاريخ البناء والاختبارات — افصل النسخ

توجد عدة نتائج تاريخية لنسخ مختلفة:
- APK parity-hardening 0.5.0: 214,397,951 بايت، SHA-256 `4edef861...`، و23 اختبار Android؛ لا تثبت تثبيتاً أو تشغيل جهاز.
- APK موحد Qwen أقدم: نحو 1.496 GB، SHA-256 `6e4c532f...`، مع GGUF مضمن؛ لا تثبت inference.
- فرع Android completion لاحق: سجل build APK نحو 1.474 GB، SHA-256 `94be06a4...`، و251 اختبار Python ناجحاً في بيئة Python 3.13 حسب سجل العمل. لم يثبت تثبيت APK على الهاتف.
- سجلات لاحقة للـ 7.2.1 تضمنت compile Kotlin فقط، لا APK ولا اختبار runtime.
- لا تستخدم أي hash أعلاه باعتباره hash للـ APK الحالي دون مطابقة artifact فعلي.

نتائج تدقيق parity القديمة (38 متطابقة / 31 معدلة / 28 مفقودة) كانت على حالة أقدم من عمل الاستكمال اللاحق. لا تعتمدها كحكم نهائي على شجرة Android main الحالية؛ أعد حساب parity من commits محددة بعد تثبيت baseline.

### أولوية الاستئناف لتطبيق Android

1. حدد بدقة commit/branch الذي يحتوي آخر إصلاحات Android completion وQwen/Telegram والـ diagnostics. قارنها بـ GitHub main.
2. احصل على سجلات logcat والتشخيص الخاصة بتشغيل 7.2.1 بعد إعادة إنتاج المشكلة؛ ابحث عن أول استثناء سببي، لا آخر رسالة فقط.
3. افحص Service وPython bridge وChaquopy startup وDB initialization وconfig validation وnetwork session.
4. افصل فشل Telegram Keystore عن بدء المحرك.
5. أصلح سبباً مثبتاً فقط، ثم نفّذ اختبارات مستهدفة ومعزولة تستورد فعلاً من `app/src/main/python`.
6. ابنِ APK واحداً بعد الإصلاح المثبت، ثم ثبّت واختبر على الجهاز: المحرك، Spot/Futures، Qwen generation، PIN، Telegram، foreground/background، restart، backup/restore.
7. لا تعلن الاستقرار قبل اختبار الجهاز الحقيقي.

## 4. بوت AI-QUANT-X الأصلي

### الحالة والوظائف

- مستودع `faditlili/AI-QUANT-X` على main عند `4b438ab9d24514a51bfbd5e9e09dc905a3848dd8` وقت الفحص.
- المشروع Python للتشغيل على Railway/Docker وTermux، وليس تطبيق Android.
- PAPER SIMULATION فقط؛ بيانات سوق عامة من Binance، ورصيد افتراضي. لا يحتاج مفاتيح تداول Binance.
- يتضمن محاسبة وقاعدة SQLite وRiskManager وPaperTrader وBacktesting وBT2 وML/ML2 وEdge وMarket Intelligence وShadow Intelligence وTelegram وQwen اختياري.
- README الخاص بـ `AI-QUANT-X-Android-work/main` يصف نسخة Python أخرى/فرع عمل؛ لا تعتبرها مستودع تطبيق Android.

### الحماية والبحث

- سلامة الحسابات والقيود المالية والـ atomic transactions والـ trade ledger من الأولويات.
- يجب الحفاظ على حدود المخاطر ورفض القيم غير finite والبيانات غير الصالحة.
- نتائج ML/ML2 وBT2 بحثية حتى تجتاز التحقق الزمني وOOS والـ baseline وتكاليف التنفيذ. لا تعتبر نتيجة backtest وحدها دليلاً على edge حقيقي.
- لا تدمج فرع `hardening/ml2-gate-audit` في main دون موافقة صريحة.
- لا تغيّر `ml_filter.py` خارج نطاق مهمة صريحة.
- لا تستخدم GitHub Actions إذا كان المستخدم قد طلب العمل المباشر المحلي؛ سجلات سابقة تقول إن Actions لم تكن تعمل في سياق العمل.

### Railway — لقطة تاريخية

جرد 2026-12-17 وثّق خدمة AI-QUANT-X Online في Railway، مصدرها `AI-QUANT-X/main` على commit `4b438ab`، وvolume `/data` وbackup bucket. هذا ليس فحصاً حياً في 2026-12-19؛ أعد الفحص قبل restart أو deploy أو تغيير إعدادات. لا تحفظ أي قيمة secret.

## 5. COTG Secure Bridge

- مستودع مستقل: `faditlili/COTG-SECURE-BRIDGE`, main عند `6aa9c5a`.
- الهدف: جسر قراءة آمن بين ChatGPT/MCP وCodeOnTheGo/Android عبر Cloudflare Worker وD1 وKV.
- المصدر يتضمن OAuth 2.1 / Authorization Code + PKCE S256 / CIMD، موافقة مالك، scope `bridge:read`، pairing tickets أحادية الاستخدام، device tokens منفصلة، وleases/heartbeats.
- Android SAF يقرأ فقط من المجلد الذي يختاره المستخدم. إضافة IDE تقرأ الملفات المفتوحة في المحرر فقط.
- الحدود الموثقة: list/read فقط، لا Shell ولا Git ولا Gradle ولا تشغيل اختبارات ولا كتابة/حذف؛ 16 KiB حد قراءة الملف؛ حظر مسارات وأسماء ملفات حساسة ومحاولات كشف محتوى سري.
- Debug يتجه إلى Worker staging منفصل. Staging Worker مخصص لمسارات الجهاز ولا يحتوي OAuth/MCP.
- **المتبقي الحرج:** README وMCP_SETUP وSECURITY_MODEL تنص أن Worker الإنتاج المنشور أقدم من مصدر GitHub الحالي ولا يحتوي OAuth/MCP الحالي. لا تعتبر تكامل ChatGPT/MCP جاهزاً حتى build/test/dry-run ونشر مضبوط واختبارات OAuth/MCP على بيئة معزولة. لا تعِد تطبيق migrations 0002–0006 على D1 الإنتاجية؛ الوثائق تقول إنها طُبقت.
- `worker.js` ما زال يحتوي issuer/resource origin ثابتاً للإنتاج بحسب الوثائق؛ يجب فصل الإعداد حسب البيئة قبل اختبار OAuth على staging.
- لا تنشر أو تغيّر Cloudflare resources أو secrets دون إذن واضح. لا تحفظ قيم pairing/owner/device/OAuth secrets.

## 6. Infinix X6870 وLinux

- الجهاز المرجعي في السجلات: Infinix X6870-OP / MT6878 / Android 16 / ARM64.
- Ubuntu 24.04.5 ARM64 تعمل داخل PRoot فوق نواة Android؛ ليست Linux full boot.
- bootloader مقفل، Verified Boot أخضر، slot `_b`.
- kernel الحي 6.1.157 يطابق Google Android 14 GKI tag `android14-6.1-2025-12_r23` والـ commit `a8b0b542991eabd473658cc6e32f4d7eb5bcfc9c`.
- تم استخراج base DTB من vendor_boot مرجعي مطابق للبناء، لكن DTBO index 0 المطابق مفقود. يلزم مصدر DTBO exact build، والتحقق من module ABI، ونسخ stock partitions وخطة rollback قبل أي تجربة.
- لم تُبنَ صورة Linux كاملة، ولم يحدث boot test أو unlock أو root أو flash أو partition write.
- لا تفتح bootloader ولا تفلش ولا تعدل partitions دون إذن منفصل وصريح.
- Desktop XFCE redesign غير مثبت بصرياً بالكامل. المتصفح يفتح نافذة لكن rendering/YouTube لم يثبت. Ubuntu→Android clipboard نجح؛ Android→Ubuntu غير مثبت.

## 7. قواعد التعاون والسلامة الدائمة

- اللغة المفضلة العربية، مع التنفيذ العملي والصراحة.
- افصل دائماً بين: منفذ، مختبر، مخطط، غير متحقق، وفشل.
- لا تدّعِ build أو test أو install أو inference أو deploy لم يحدث.
- لا تحفظ كلمات مرور أو API keys أو bot tokens أو pairing codes أو مفاتيح توقيع أو أي secrets.
- لا تحذف أو تستبدل ملفات أصلية، ولا تستخدم reset/clean أو overwrite واسعاً.
- افحص branch وHEAD وworking tree وdiff قبل أي تعديل أو push.
- لا تخلط تطبيق Android مع بوت Python أو Linux X6870 أو COTG bridge.
- لا تنشر إلى main أو تدمج branches دون إذن واضح.
- لا تجعل Qwen/LLM يقرر المخاطر أو ينفذ الصفقات.
- Paper mode يبقى الافتراضي؛ لا تفعّل التداول الحقيقي.
- لا تنفذ عمليات bootloader/flash/partition.
- احترم قيود الإنترنت والتنزيلات السابقة؛ أعد التحقق من حالة الاتصال قبل أي تنزيل كبير.

## 8. الخطوة التالية المحددة

**الأولوية الأولى: حل مشكلة تشغيل Android 7.2.1 بالدليل.**

ابدأ من:
1. `docs/ANDROID_7_2_1_RUNTIME_RECOVERY_2026-12-19.md`
2. `docs/ANDROID_REPAIR_PROGRESS_2026-12-19.md` داخل مستودع التطبيق
3. `docs/ANDROID_PARITY_PLAN_2026-12-20.md`
4. `docs/ANDROID_PARITY_AUDIT_2026-12-19.md` مع اعتبار تقرير parity قديماً نسبياً ويحتاج إعادة حساب بعد إصلاحات completion.
5. ملفات `EngineForegroundService.kt`, `AIQuantXApplication.kt`, `PythonEngineController.kt`, `android_bridge.py`, `engine.py`, `config.py`, `database.py`, `QwenRuntimeProvider.kt`, `QwenRuntimeBridge.kt`, `telegram_notifier.py`.

لا تبدأ بتعديلات واسعة. اجمع أولاً logcat والـ diagnostics بعد إعادة إنتاج العطل، حدّد أول exception، ثم أصلح واختبر.

## 9. سجل حالة هذه المراجعة

- تم جرد أشجار المستودعات الخمسة وقراءة الوثائق الأساسية ومجموعة من الملفات الحرجة.
- لم يتم تعديل أي مستودع مصدر أو نشر أي تطبيق أو Worker.
- لم يتم تشغيل الاختبارات أو build من هذه الجلسة.
- لم يتم الاتصال بالجهاز أو جمع logcat.
- لا يوجد root cause مثبت لمشكلة 7.2.1.
- هذه الوثيقة هي نقطة استئناف جديدة، ويجب تحديثها بعد كل محطة عمل مع إضافة التاريخ والـ commit والاختبارات الفعلية.
