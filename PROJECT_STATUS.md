# Project Status Dashboard — لوحة حالة المشاريع

آخر تجميع موثق: 2026-12-17

> هذه لوحة تنقل سريعة وليست بديلاً عن التحقق الحي. كل حالة أدناه مؤرخة، ولا تُعامل اللقطة التاريخية كحالة حالية.

## نظرة عامة

| المسار | آخر حالة موثقة | المرجع التفصيلي | شرط الاستئناف |
|---|---|---|---|
| AI-QUANT-X Trading Bot | Railway كان Online في فحص 2026-12-17؛ حالة Termux تحتاج تحققاً عند الاستئناف | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md)، [INFRASTRUCTURE_INVENTORY.md](./INFRASTRUCTURE_INVENTORY.md) | افحص Git والفرع والاختبارات قبل التعديل |
| Android App (Stage 0–7) | المخطط الكامل وسجل الأخطاء/الأدلة موثقان؛ لا يوجد APK نهائي مثبت ومختبر مؤكداً | [المخطط الهندسي](./docs/ANDROID_PROJECT_MASTER_PLAN.md)، [سجل الأخطاء والاختبارات](./docs/ANDROID_FAILURES_AND_TEST_EVIDENCE.md)، [السياق الرئيسي](./AIQX_MASTER_CONTEXT.md) | لا تنزيلات؛ افحص Gradle والـ branch والـ working tree أولاً، ثم Stage 0 وStage 1a |
| Qwen المحلي | المستخدم أكد نجاح التكامل في Termux | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md) | لا تخلط نجاح Termux مع تشغيل مستقل داخل APK |
| Linux Full Boot على X6870 | تدقيق حي عبر RDC؛ مرجع GKI يحدد X6870 codename x6870_h781، وbaseline vendor_dlkm 301600037 يطابق الجهاز. stock config قُبل عبر olddefconfig مع 9 اختلافات toolchain/debug. لا توجد Image مكتملة أو DTS/DTB مطابق أو تجربة إقلاع. bootloader مقفل | [سجل Linux-X6870](./docs/LINUX_X6870_PROGRESS.md)، [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md) | استخرج X6870-OP DTS/DTB/DTBO وstock assets، وثبّت Android Clang r487747c؛ لا unlock/flash قبل backups وrollback مثبتين وإذن منفصل |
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
