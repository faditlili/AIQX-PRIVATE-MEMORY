# Project Status Dashboard — لوحة حالة المشاريع

آخر تجميع موثق: 2026-12-19 (تحديث Android الموحد وQwen)

> هذه لوحة تنقل سريعة وليست بديلاً عن التحقق الحي. كل حالة أدناه مؤرخة، ولا تُعامل اللقطة التاريخية كحالة حالية.

## نظرة عامة

| المسار | آخر حالة موثقة | المرجع التفصيلي | شرط الاستئناف |
|---|---|---|---|
| AI-QUANT-X Trading Bot | Railway كان Online في فحص 2026-12-17؛ حالة Termux تحتاج تحققاً عند الاستئناف | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md)، [INFRASTRUCTURE_INVENTORY.md](./INFRASTRUCTURE_INVENTORY.md) | افحص Git والفرع والاختبارات قبل التعديل |
| AI-QUANT-X-Android (Standalone Android) | **2026-12-19: مصدر التطبيق الموحد دُفع مباشرةً من Termux إلى المستودع الصحيح `faditlili/AI-QUANT-X-Android` على main، آخر commit `b44a149555429e1601f0136a8580d51814e1e99e`. APK Debug موحد 1,495,715,231 بايت مع Qwen GGUF مضمّن وبصمات موثقة. GitHub Release `v0.5.0-unified-qwen` أُنشئ ورفع APK كان جارياً؛ تحقق assets مطلوب قبل اعتباره مكتملاً. لا يوجد اختبار تثبيت/inference على الجهاز.** | [المخطط الهندسي](./docs/ANDROID_PROJECT_MASTER_PLAN.md)، [سجل الأخطاء والاختبارات](./docs/ANDROID_FAILURES_AND_TEST_EVIDENCE.md)، [السياق الرئيسي](./AIQX_MASTER_CONTEXT.md) | لا تنزيلات؛ افحص Gradle والـ branch والـ working tree أولاً، ثم Stage 0 وStage 1a |
| Qwen المحلي | المستخدم أكد نجاح التكامل في Termux | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md) | لا تخلط نجاح Termux مع تشغيل مستقل داخل APK |
| Linux Full Boot على X6870 | تم تحديد GKI الحي بدقة: 6.1.157 / Google tag r23 / commit a8b0b542... / build 15601211. تم استخراج base DTB من vendor_boot مرجعي مطابق للبناء، لكن DTBO index 0 مفقود؛ OTA يثبت الحاجة إلى source DTBO من 150SP06 OP006. لا توجد Image مكتملة أو backup/rollback أو تجربة إقلاع. bootloader مقفل | [سجل Linux-X6870](./docs/LINUX_X6870_PROGRESS.md)، [تدقيق boot-chain وDTBO](./docs/X6870_STOCK_BOOTCHAIN_REVIEW.md)، [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md) | الحصول على DTBO مطابق والتحقق من module ABI، ثم إعداد نسخة build معزولة؛ لا unlock/flash قبل backups وrollback مثبتين وإذن منفصل |
| Ubuntu Desktop على الهاتف | Ubuntu 24.04.5 ARM64 PRoot + XFCE عبر Termux:X11؛ التخزين مربوط؛ صوت PulseAudio نجح على مستوى الأمر دون تأكيد سمعي. NEBULA X redesign غير مكتمل بصرياً. المتصفح يفتح نافذة لكن الصفحة تبقى بيضاء/Loading؛ curl HTTPS يعمل؛ Epiphany/WebKit تحت التشخيص، وتعطيل sandbox كان اختباراً مؤقتاً غير آمن للاستخدام الدائم. YouTube/video/audio غير مختبرة. Clipboard Ubuntu→Android نجح، والعكس غير مثبت. | [سجل Linux-X6870](./docs/LINUX_X6870_PROGRESS.md) | إصلاح عرض الأيقونات والخلفية والتحقق بصورة؛ تحديد المتصفح وإصلاحه مع sandbox؛ ثم اختبار YouTube والفيديو والصوت؛ لاحقاً دمج التغييرات المثبتة في مصدر APK |
| Binance Historical Data | تحقق تاريخي لبيانات 30 يوماً؛ لا تفترض أن التنزيلات مستمرة | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md)، [SESSION_LOG.md](./SESSION_LOG.md) | لا تنزيلات كبيرة قبل التحقق من الحاجة والإنترنت |
| Railway / Cloudflare | جرد قراءة فقط بتاريخ 2026-12-17 | [INFRASTRUCTURE_INVENTORY.md](./INFRASTRUCTURE_INVENTORY.md) | أعد الفحص قبل أي قرار تشغيلي |

## قواعد قراءة الحالة

- **مؤكد تاريخياً:** حدث أو نتيجة مسجلة بتاريخ محدد.
- **مؤكد حالياً:** لا تستخدم هذا الوصف إلا بعد فحص مباشر في الجلسة الحالية.
- **غير متحقق:** لا يوجد دليل كافٍ؛ لا تملأ الفراغ بالتخمين.
- **متوقف بقرار المستخدم:** لا تستأنف حتى يرفع المستخدم القيد أو يأذن صراحة.

## بوابة بداية أي عمل

1. اقرأ [README.md](./README.md) ثم هذا الملف.
2. اقرأ القسم المناسب من [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md).
3. راجع آخر إدخال في [SESSION_LOG.md](./SESSION_LOG.md).
4. افحص الحالة الحية من الأداة/الجهاز المختص.
5. راجع [DECISIONS_LOG.md](./DECISIONS_LOG.md) قبل تغيير قرار سابق.
6. لا تنفذ إجراءً مدمراً أو مكلفاً أو خارج النطاق دون إذن صريح.


## Android — بوابة الحالة

- **الأولوية الحالية:** استئناف مشروع تطبيق Android الأصلي AI-QUANT-X-Android (Stage 0–7)، وليس بوت التداول Python ولا مشروع Linux X6870.
- **غير مثبت:** APK نهائي موقع ومثبت ومختبر end-to-end؛ نجاح أدوات البناء العامة لا يثبت توافق المشروع أو اكتمال التطبيق.
- **الخطوة الأولى:** تحديد نسخة المصدر الصحيحة من مستودع Android، وفحص Gradle/AGP/SDK/NDK والـ working tree قبل أي تعديل أو تنزيل.
- **قيد:** لا تنزيلات كبيرة أو تحديثات أدوات بلا تحقق من الحاجة والإنترنت؛ لا تفترض أن القيد القديم أُلغي تلقائياً.
- **مرجع المعمارية والأدلة:** docs/ANDROID_PROJECT_MASTER_PLAN.md وdocs/ANDROID_FAILURES_AND_TEST_EVIDENCE.md.

## قرار ترتيب المشاريع — 2026-12-18

- الأولوية الحالية التي أكدها المستخدم: تطبيق Android الأصلي AI-QUANT-X-Android (Stage 0–7).
- بوت AI-QUANT-X Python مشروع مستقل؛ لا تخلط شفرته أو فروعه مع تطبيق Android.
- Linux X6870 مؤجل. أزيل تطبيقا Android ذوا الحزمتين `com.faditlili.linuxx6870` و`com.faditlili.linuxx6870.poc`، وتم التحقق من عدم تثبيتهما. ملفات المصدر بقيت محفوظة.
- Termux وTermux:X11 بقيا مثبتين، وتم التحقق من مساري الحزمتين. المستخدم طلب الاحتفاظ بـ Termux:API أيضاً؛ لا تحذفه، لكن لا تدّعِ تحققاً حياً من تثبيت companion APK في هذه الجلسة.
- عبر RDC تأكد وجود مجلدات `~/Linux-X6870/android-app` و`~/Linux-X6870/android-app-vnc-poc` و`~/AI-QUANT-X-ANDROID`. وجود المجلد الأخير لا يجعله مشروع Android؛ هو مسار بوت التداول Python المعروف.
- حالة Ubuntu/XFCE بعد إزالة التطبيقين: `STATE=READY`، وTermux:X11 socket موجود. لم نوقف Ubuntu أو نحذفها.
- جرد Termux/Ubuntu SDK السابق تاريخي ويجب إعادة التحقق منه عند بدء البناء؛ لا تعِد تثبيت ما هو موجود بالفعل.


### Clipboard bridge checkpoint — 2026-12-18
نتيجة اختبار Termux:X11: خيار Clipboard sharing مضبوط ON. النسخ من Ubuntu/X11 إلى Android نجح وتأكد بلصق النص في تطبيق Android. النسخ من Android إلى Ubuntu لم ينجح؛ قراءة X11 بقيت على النص القديم. لا تعتبر الحافظة ثنائية الاتجاه جاهزة. تفاصيل الاختبار والخطوة التشخيصية التالية في [سجل Linux-X6870](./docs/LINUX_X6870_PROGRESS.md).


## Android — تحديث تنفيذ موثق في 2026-12-19

- مساحة العمل المحلية عبر RDC: ~/AI-QUANT-X-ANDROID-QWEN-WORK.
- الفرع: integration/qwen35-android-standalone، HEAD: 8a7fd59.
- APK Debug: 0.5.0-parity-hardening، versionCode 5، package com.aiquantx.android، target SDK 36، ARM64.
- Gradle BUILD SUCCESSFUL؛ zipalign ناجح؛ apksigner verify ناجح بتوقيع debug v2.
- 23 اختبار Android ناجح. **تصحيح مهم بعد التدقيق:** نتيجة 262 اختباراً السابقة لم تثبت أنها اختبرت حزمة Android؛ tests/_env.py يضيف جذر المشروع إلى sys.path. تشغيل معزول موجّه إلى app/src/main/python أظهر 109 failures و36 errors و1 skipped في مجموعة 189 اختباراً، ومجموعة أخرى 34 اختباراً أظهرت 19 failures و14 errors.
- APK: 214,397,951 bytes، SHA-256: 4edef861cc376cbe4cd74e170453fe1e528a03f7cacd390fc1f4a7720bf679f2، في Downloads باسم AI-QUANT-X-Android-0.5.0-parity-hardening-debug.apk.
- يحتوي APK على llama.cpp JNI ARM64 وDashboard Pro الأصلي وPython engine وTelegram notifier. GGUF غير مضمن عمداً ويجب استيراده داخل التطبيق.
- Telegram commands أضيفت واختُبرت وحداتياً مع authorization وforce-exit fail-closed؛ لم يجر اختبار بوت حقيقي على الهاتف.
- ML ما زال معطلاً لغياب نموذج artifact واعتماديات inference متوافقة ومتحقق منها.
- لم يتم تثبيت APK أو اختبار Qwen GGUF أو PIN lifecycle أو Telegram فعلياً على Android؛ ADB لم يكن متصلاً. لا تعلن اكتمال المراحل اعتماداً على APK وحده.
- لم يحدث دمج أو push إلى GitHub. working tree يحتوي تغييرات كثيرة سابقة وغير ملتزمة ويجب الحفاظ عليها.


### نتيجة تدقيق التكافؤ مع AI-QUANT-X main — 2026-12-19
- المستودع الرئيسي AI-QUANT-X عند 4b438ab: 262 ملفاً، منها 97 وحدة Python تشغيلية و108 ملفات اختبار و10 scripts.
- مقارنة 97 وحدة تشغيلية بحزمة Android: 38 مطابقة، 31 معدلة، 28 مفقودة. لا يوجد تكافؤ كامل.
- Dashboard Android ليس نسخة main الحالية: من 12 ملفاً في main، ملف pro_boot.js مفقود كملف مستقل (الكود مضمن داخل pro.html)، و9 ملفات مختلفة، وملفان مطابقان.
- توجد تراجعات مثبتة في lifecycle وcoverage وindicators وorder_book وsymbol_scanner وBT2 وEdge وML2؛ التفاصيل في [تقرير التدقيق](./docs/ANDROID_PARITY_AUDIT_2026-12-19.md).
- لا تُفعّل ML، ولا تعتبر APK نهائياً، ولا تدفع إلى main. أصلح P0 أولاً.


## Android — خطة الاستئناف التالية (2026-12-20)
- خطة الغد محفوظة في [docs/ANDROID_PARITY_PLAN_2026-12-20.md](./docs/ANDROID_PARITY_PLAN_2026-12-20.md).
- المرجع الفني: [تقرير تكافؤ Android بتاريخ 2026-12-19](./docs/ANDROID_PARITY_AUDIT_2026-12-19.md).
- خط الأساس: 38 وحدة متطابقة، 31 مختلفة، 28 مفقودة؛ المطلوب معالجة الفجوات تدريجياً واختبارها.
- الأولوية: محرك lifecycle وpreflight وmarket-intelligence API ثم Qwen advisory وEdge/ML2 والبيانات وBT2 والاستراتيجيات ثم Dashboard Pro.
- لا تعتبر النسخة مطابقة أو نهائية قبل اختبارات Android المعزولة والاختبار الفعلي على الهاتف.


## Android 7.2.1 — runtime recovery status (2026-12-19)
- **Current:** diagnosing runtime startup failure in `AI-QUANT-X-Android` 7.2.1; UI appears but engine/connections do not.
- **Verified:** Kotlin compile task succeeded after diagnostics/service changes.
- **Not verified:** APK build/install, Python engine startup, market/Spot/Futures connectivity, Telegram, Qwen inference, background persistence. Root cause is not yet known.
- **Next:** collect focused logcat + app diagnostics after reproducing; inspect first causal exception; make evidence-based fix; one final APK after targeted tests.
- **Constraints:** no duplicate copies/backups, preserve working-tree edits, no destructive Git operations, no speculative APKs, no Actions, no secrets.
- Detailed record: [docs/ANDROID_7_2_1_RUNTIME_RECOVERY_2026-12-19.md](./docs/ANDROID_7_2_1_RUNTIME_RECOVERY_2026-12-19.md).


## AI-QUANT-X Android 7.2.2 — لقطة 2026-12-20

**الحالة: مصدر GitHub وTermux متطابقان؛ APK المثبت غير مطابق لأصول المصدر؛ الإصلاح التشغيلي غير مكتمل التحقق.**

- فرع الإصلاح: `fix/android-7.2.2-repair`، HEAD: `751ba9f61e6386aff1db2921ffc1473bf3b4e826`.
- Tree SHA في GitHub وTermux: `26a83a85cb3a0a04d242b4d35da1429b2b23c3f3` — تطابق الملفات المتتبعة.
- APK المثبت metadata: versionName 7.2.2 / versionCode 7؛ لكن أصول dashboard الثلاثة التي فُحصت لا تطابق المصدر الحالي. SHA-256 للـ APK المثبت والمنسوخ إلى Downloads: `60bf3b1e0331608dac5c872fe60293773e4c77c4ce0a63222e1815b9ac5428d6`.
- تم حذف backup الجزئي القديم `AIQX-QWEN-5STATE-BACKUP-20261220-01/` فقط بناءً على طلب صريح؛ التحقق أكد اختفاءه وGit working tree نظيف.
- Qwen state wiring موجود في المصدر، لكن Qwen inference على APK الحالي غير مثبت. Telegram وWebSocket/reconnect لم يثبتا باختبار حي بعد هذا المصدر.
- لم يتم بناء أو تثبيت APK جديد. لا تعتبر 7.2.2 المثبتة نسخة الإصلاح الحالية.
- التفاصيل الكاملة والأخطاء والبصمات والقرارات وخطة الاستئناف: [سجل جلسة 20 ديسمبر](./docs/ANDROID_7_2_2_REPAIR_SESSION_2026-12-20.md).


## Android 7.2.3 — حالة مراجعة Qwen والاتصال (2026-12-20)
- **المرجع:** `AIQX-ANDROID-PUBLISH`، versionName 7.2.3 / versionCode 8، branch `fix/android-7.2.2-repair`، base `751ba9f61e6386aff1db2921ffc1473bf3b4e826`.
- **حالة المستخدم:** كوين يتأخر؛ الواجهة تفقد الاتصال مؤقتاً؛ عند عودة الاتصال تصل الإجابة المتأخرة. لا تعتبر هذه الحالة انقطاعاً نهائياً ولا دليلاً على سلامة الاتصال.
- **اشتباه فني:** مشاركة جلسة Qwen بين المحادثة والمحلل، Mutex، واحتمال حجب Python event loop عند فحص حالة النموذج عبر قفل C++؛ مع قصور الإلغاء والمهلات والبث. السبب الجذري غير مثبت بسجل جهاز حي.
- **اختبارات:** Python syntax وJS syntax وKotlin/Android compile و`git diff --check` اجتازت الفحوص المذكورة؛ اختبار Python واحد فشل بسبب توقع version 7.2.2 بدلاً من 7.2.3. لا إثبات لاختبار Qwen inference أو WebSocket أو engine end-to-end على الهاتف.
- **حماية:** توجد 12 تعديلاً محلياً يجب الحفاظ عليها. لا reset/clean أو حذف أو استبدال أو تثبيت APK أو بناء متكرر دون إذن وخطة.
- **الحالة:** تشخيص وخطة فقط؛ لم يبدأ الإصلاح ولم تثبت المعالجة. التفاصيل: [سجل مراجعة Qwen 7.2.3](./docs/ANDROID_7_2_3_QWEN_CONNECTION_REVIEW_2026-12-20.md).


## AI-QUANT-X Android — Dual-engine / MLC checkpoint (2026-12-21)

**الحالة: Debug APK بُنيت ووقّعت بنجاح؛ تشغيل المحركين على الهاتف ما زال غير مثبت.**

- مساحة العمل: `AIQX-ANDROID-PUBLISH` على Termux/Ubuntu؛ الفرع المسجل `fix/android-7.2.2-repair`، قاعدة المصدر `751ba9f61e6386aff1db2921ffc1473bf3b4e826`.
- تم تسجيل بنية المحركين: Qwen3.5-2B أساسي + Qwen3-0.6B MLC reviewer، مع `DualModelOrchestrator` و`MlcReviewerRuntime` وinstaller وواجهة حالتين.
- Android MLC runtime/model library وconfig أُدرجت في APK. وجود المكتبة لا يثبت نجاح OpenCL أو inference.
- Debug APK: 186,956,247 bytes؛ SHA-256 `55e6e3068cc0d8173a16fa189c03e2bb33b127bf969932ea313f59dfa6f587c7`؛ توقيع v2 تحقق. هذه ليست Release نهائية.
- نموذج 0.6B MLC موجود بحسب الجرد السابق، لكن مطابقة ZIP SHA مع installer الحالي ما زالت مطلوبة. ملف Qwen3.5-2B GGUF موجود؛ لا تعِد تنزيله. اكتمال مجلد MLC 2B غير مثبت.
- **غير مثبت:** تثبيت APK الحالية على الهاتف، primary inference، reviewer inference، OpenCL داخل التطبيق، التناوب بين المحركين، استعادة الأساسي عند وصول طلب جديد، واختبارات end-to-end.
- لا تعتمد 28/28 tests؛ راجع تقارير XML أولاً. Python سبق أن سجل 5 passed و1 failed بسبب توقع قديم، ولا يوجد هنا إثبات إعادة تشغيل ناجحة كاملة.
- التفاصيل والأوامر والبصمات وحدود الدليل وخطة الاستئناف: [تقرير Dual Engine / MLC بتاريخ 2026-12-21](./docs/ANDROID_DUAL_ENGINE_MLC_PROGRESS_2026-12-21.md).
- حافظ على جميع التعديلات الحالية؛ لا reset/clean أو إعادة تنزيل للنماذج أو بناء متكرر بلا داعٍ. لا تعلن الاكتمال قبل اختبار فعلي على الهاتف.

## AI-QUWEN-X identity and Android blockers — 2026-12-21
- User clarified AI-QUWEN-X is the original/main project name; AIQX-ANDROID-PUBLISH is its Android application workspace/branch.
- User reports four open defects: Qwen status chips are oversized and slightly low; UI allows only one model; second Qwen reviewer is not visible as a real second engine; UI no longer disconnects during inference but messages still get no model response.
- Source inspection: pro_core.js renders Qwen and Qwen 2 chips, but both use the same data-act= qwen action and open the same Compose workspace. Both share .sc.qwen-chip styling in pro.css. Status bridge getters are not proof of generation.
- Highest priority: reproduce one failed prompt and inspect privacy-safe app diagnostics plus filtered logcat; trace submit through controller/JNI/native token generation to rendered/persisted output. Root cause and successful inference remain unverified.
- Then implement paired primary/reviewer semantics (Qwen3.5-2B primary, Qwen3-0.6B MLC reviewer), automatic review after primary, primary priority on new messages, and truthful independent statuses. Finally resize/align the two chips with adjacent status chips.
- No source edits, build, install, or successful inference occurred in this checkpoint.
- Preserve Android working-tree edits and existing model files; no reset/clean, destructive overwrite, speculative APK builds, or model redownload. Do not restrict primary engine to two CPU cores.
- Preserved ~/downloads/AIQX-debug.apk SHA256 8135dbe4a727ca6c9e99c19467518f5e4bdfafa44276fdeb3e14e48c154c876e; previously observed installed package matched.
- Full checkpoint to be maintained in PROJECT_STATUS.md, AIQX_MASTER_CONTEXT.md, and SESSION_LOG.md.
