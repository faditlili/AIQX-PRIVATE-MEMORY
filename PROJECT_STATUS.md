# Project Status Dashboard — لوحة حالة المشاريع

آخر تجميع موثق: 2026-12-18

> هذه لوحة تنقل سريعة وليست بديلاً عن التحقق الحي. كل حالة أدناه مؤرخة، ولا تُعامل اللقطة التاريخية كحالة حالية.

## نظرة عامة

| المسار | آخر حالة موثقة | المرجع التفصيلي | شرط الاستئناف |
|---|---|---|---|
| AI-QUANT-X Trading Bot | Railway كان Online في فحص 2026-12-17؛ حالة Termux تحتاج تحققاً عند الاستئناف | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md)، [INFRASTRUCTURE_INVENTORY.md](./INFRASTRUCTURE_INVENTORY.md) | افحص Git والفرع والاختبارات قبل التعديل |
| Android App (Stage 0–7) | المخطط الكامل وسجل الأخطاء/الأدلة موثقان؛ لا يوجد APK نهائي مثبت ومختبر مؤكداً | [المخطط الهندسي](./docs/ANDROID_PROJECT_MASTER_PLAN.md)، [سجل الأخطاء والاختبارات](./docs/ANDROID_FAILURES_AND_TEST_EVIDENCE.md)، [السياق الرئيسي](./AIQX_MASTER_CONTEXT.md) | لا تنزيلات؛ افحص Gradle والـ branch والـ working tree أولاً، ثم Stage 0 وStage 1a |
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

- **مخطط:** المنتج النهائي ومعماريته ومراحله موثقة في docs/ANDROID_PROJECT_MASTER_PLAN.md.
- **أدلة تاريخية:** الاختبارات والنجاحات الجزئية والإخفاقات موثقة في docs/ANDROID_FAILURES_AND_TEST_EVIDENCE.md.
- **غير مثبت:** APK نهائي موقع ومثبت، inference من داخل APK، نقل Trading Core، التخزين الكامل، والاختبارات الشاملة على الهاتف.
- **متوقف بقيد المستخدم:** تنزيل SDK Platform/Build Tools/NDK/Gradle dependencies حتى إذن جديد.


### Clipboard bridge checkpoint — 2026-12-18
نتيجة اختبار Termux:X11: خيار Clipboard sharing مضبوط ON. النسخ من Ubuntu/X11 إلى Android نجح وتأكد بلصق النص في تطبيق Android. النسخ من Android إلى Ubuntu لم ينجح؛ قراءة X11 بقيت على النص القديم. لا تعتبر الحافظة ثنائية الاتجاه جاهزة. تفاصيل الاختبار والخطوة التشخيصية التالية في [سجل Linux-X6870](./docs/LINUX_X6870_PROGRESS.md).
