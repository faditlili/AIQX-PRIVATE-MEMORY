# Linux-X6870 — سجل تقدم مشروع Linux الكامل

آخر تحديث موثق: 2026-12-18

## الهدف والنطاق

استكشاف إمكانية تشغيل Linux بإقلاع مستقل على هاتف Infinix X6870، مع الحفاظ على Android الأصلي واستقرار الجهاز. Ubuntu الحالية داخل PRoot هي بيئة userspace فوق نواة Android، وليست Linux full boot.

المشروع مستقل عن AI-QUANT-X وعن تطبيق Android Stage 0. مساحة العمل المحلية:
`~/Linux-X6870`

## الحالة الحالية

- الجهاز: Infinix X6870، ARM64، Android 16، SoC/board platform المبلغ عنهما MT6878.
- Bootloader مقفل: `ro.boot.flash.locked=1`، Verified Boot green، الجهاز يعمل على slot `_b`.
- Termux غير مروّت؛ صلاحيات التطبيق لا تسمح بقراءة بعض معلومات bootconfig وsysfs و/proc.
- لم يُفتح bootloader، ولم يتم تفليش أي صورة، ولم تُعدّل أقسام الجهاز.
- لم يُنتج أو يُختبر Linux image قابل للإقلاع على X6870.

## مصادر النواة والمرجع

### Infinix MT6878 kernel source

- المستودع: https://github.com/infinix-note50xs/android_kernel_infinix_mt6878
- المسار المحلي: `~/Linux-X6870/sources/infinix-kernel`
- الفرع: `15`
- commit: `23fa422a03fe3cf108fee376be4b827708f39497`
- المصدر يشير إلى Kernel 6.1.157، المطابق لإصدار النواة الذي ظهر على الهاتف.
- بوابة Infinix الرسمية تسرد حزمة `android15_kernel_MT6878` لأجهزة GT 30 وNOTE 50S 5G وNOTE 50X 5G: https://opensource.dev.infinixmobility.com/
- فحص الشجرة المتاحة لم يجد X6870-specific device tree أو defconfig أو DTB/DTBO خاصاً باللوحة؛ لذلك لا تكفي الشجرة الحالية وحدها لعملية bring-up على هذا الهاتف.
- يجب عدم وصف مستودع GitHub بأنه رابط رسمي مباشر من البوابة دون إثبات الربط.

### CMF Phone 1 MT6878 reference

- المستودع: https://github.com/rajmahavir/cmf-mainline
- المسار المحلي: `~/Linux-X6870/references/cmf-mainline`
- commit: `7aa0cfd967e0e729b0ca43b76517d564d52fa1ee`
- مرجع تقني مفيد لمعمارية MT6878، لكنه يستهدف CMF Phone 1 وليس X6870.
- وثائق المشروع تسجل ميزات عاملة ومشكلات متبقية في Wi-Fi/modem cold boot وsuspend والكاميرا وغيرها.
- لا يجوز نسخ DTS/DTB/DTBO أو firmware من CMF إلى X6870 لمجرد اشتراكهما في SoC؛ اختلاف اللوحة والشاشة واللمس والطاقة والتوصيلات قد يمنع الإقلاع أو يسبب ضرراً.

## بيئة البناء

- Ubuntu 24.04.5 LTS ARM64 داخل PRoot.
- تم تثبيت أدوات بناء النواة: `bc`, `bison`, `flex`, `libelf-dev`, `libssl-dev`, `dwarves`, `device-tree-compiler`.
- الأدوات الأساسية الأخرى المثبتة سابقاً تشمل GCC/G++ وClang/LLD 18 وCMake وNinja وGit وPython وJava 21.
- Android SDK command-line tools موجودة في `/opt/android-sdk/cmdline-tools/latest`. لا تفترض أن جميع SDK/NDK/Build Tools مكتملة أو أن التراخيص مقبولة دون فحص جديد.

## تجارب البناء ونتائجها

1. تجربة Generic GKI من مصدر Infinix على إعداد `gki-6.1.157`:
   - محاولة NDK Clang 23 توقفت بسبب تحذير أصبح خطأ `-Werror` في `arch/arm64/kvm/sys_regs.c`.
   - محاولة Ubuntu Clang/LLD 18.1.3 تجاوزت موضع الخطأ السابق وبدأت تجميع مكونات ARM64 متعددة.
   - أُوقف البناء عمداً قبل إنتاج ملف `Image` لتقليل الحرارة والحمل على الهاتف.
   - مخرجات البناء الجزئية في `/root/Linux-X6870-build/gki-6.1.157-clang18`.
   - النتيجة: تحقق جزئي من toolchain وإمكانية تجميع أجزاء GKI فقط؛ ليس بناء نواة مكتملاً، وليس kernel مخصصاً للهاتف.
2. لا توجد صورة boot صالحة أو تجربة إقلاع Linux على X6870 حتى تاريخ هذا السجل.

## بوابات الاستقرار — شروط إلزامية قبل أي محاولة إقلاع

1. تحديد نسخة/لوحة X6870 الدقيقة والمنطقة والبناء، والشاشة ومتحكم اللمس والتخزين وPMIC والمودم والاتصال.
2. الحصول على stock firmware مطابق تماماً لنسخة الجهاز والبناء، بما يشمل DTB/DTBO وvendor firmware اللازمة.
3. نسخ احتياطي كامل وموثّق للأقسام ذات الصلة، مع SHA-256 ونسختين خارج الهاتف وخطة استعادة مجرّبة.
4. إعداد X6870 DTS/DTB حقيقي؛ لا تستخدم CMF DTS مباشرة.
5. بناء قابل للتكرار على host مناسب وفحص config وDTB/DTBO وmodules وABI وImage والتحذيرات.
6. وجود rescue path وخطة rollback مثبتتين قبل أي تغيير لقسم قابل للإقلاع.
7. اختبارات مرحلية قابلة للتراجع تشمل الشاشة واللمس والتخزين والشحن والحرارة والشبكات والاتصال الخلوي والصوت والسكون وإعادة التشغيل.

## حدود الصلاحية والسلامة

- لا فتح bootloader، لا root، لا تفليش، لا تعديل partitions، ولا مسح بيانات دون إذن منفصل وصريح.
- الإذن العام بالتطوير لا يشمل هذه الإجراءات عالية المخاطر.
- لا تستخدم firmware أو OTA لمنطقة/نسخة مختلفة كأنها نسخة احتياطية مطابقة.
- لا تعتبر نجاح Generic GKI أو نجاح PRoot دليلاً على دعم الإقلاع المستقل.
- الأولوية لاستقرار Android الأصلي وإمكانية الاسترجاع، لا لإثبات الإقلاع بأي ثمن.

## الخطوة التالية

التركيز على جمع أدلة read-only تخص X6870 نفسه: exact build/variant، ومصدر DTB/DTBO المطابق، ومطابقة ملفات firmware. افحص الحالة المحلية وسجل التقدم قبل أي تنزيل أو بناء إضافي، ولا تكرر Generic GKI ما لم يظهر سبب تقني جديد.

## مراجع

- Infinix Open Source Portal: https://opensource.dev.infinixmobility.com/
- Infinix MT6878 kernel source: https://github.com/infinix-note50xs/android_kernel_infinix_mt6878
- CMF Mainline reference: https://github.com/rajmahavir/cmf-mainline
