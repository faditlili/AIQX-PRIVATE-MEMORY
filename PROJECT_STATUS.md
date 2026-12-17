# Project Status Dashboard — لوحة حالة المشاريع

آخر تجميع موثق: 2026-12-17

> هذه لوحة تنقل سريعة وليست بديلاً عن التحقق الحي. كل حالة أدناه مؤرخة، ولا تُعامل اللقطة التاريخية كحالة حالية.

## نظرة عامة

| المسار | آخر حالة موثقة | المرجع التفصيلي | شرط الاستئناف |
|---|---|---|---|
| AI-QUANT-X Trading Bot | Railway كان Online في فحص 2026-12-17؛ حالة Termux تحتاج تحققاً عند الاستئناف | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md)، [INFRASTRUCTURE_INVENTORY.md](./INFRASTRUCTURE_INVENTORY.md) | افحص Git والفرع والاختبارات قبل التعديل |
| Android Stage 0 | لا يوجد APK نهائي مثبت ومختبر مؤكداً في السجل | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md) | احترام قيد الإنترنت وفحص Gradle/SDK قبل البناء |
| Qwen المحلي | المستخدم أكد نجاح التكامل في Termux | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md) | لا تخلط نجاح Termux مع تشغيل مستقل داخل APK |
| Linux Full Boot | هدف استكشافي؛ لا يوجد إقلاع Linux مستقل مثبت لهذا الطراز في السجل | [AIQX_MASTER_CONTEXT.md](./AIQX_MASTER_CONTEXT.md) | لا تفليش أو فتح bootloader دون إذن |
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
