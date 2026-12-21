# AI-QUANT-X Android — Dual-engine / MLC progress (2026-12-21)

> هذا checkpoint توثيقي للعمل الذي ظهر في جلسة 21 ديسمبر. يفرّق بين نجاح البناء وتجهيز المكتبات وبين التشغيل الحقيقي على الهاتف. لا يُعد هذا التقرير إعلان إصدار نهائي.

## 1. نطاق العمل

- مشروع Android الجاري: `AIQX-ANDROID-PUBLISH` على الهاتف، ضمن بيئة Termux + Ubuntu PRoot.
- المسار المحلي: `/data/data/com.termux/files/home/AIQX-ANDROID-PUBLISH`.
- الفرع الذي كان مستخدماً في نقطة العمل: `fix/android-7.2.2-repair`، والقاعدة المسجلة `751ba9f61e6386aff1db2921ffc1473bf3b4e826`.
- لا تخلط هذا المشروع مع بوت التداول Python `AI-QUANT-X` أو مستودع الذاكرة الحالي.
- الهدف المحدد: Qwen3.5-2B أساسي للمحادثة، وQwen3-0.6B عبر MLC كمراجع يعمل تلقائياً بعد رد الأساسي، مع أولوية فورية للمحادثة الجديدة.

## 2. تغييرات المصدر المسجلة في مساحة العمل

- إضافة/تطوير `DualModelOrchestrator.kt` لإدارة دورة الأساسي والمراجع، والحالات IDLE / WAITING / LOADING / REVIEWING / COMPLETE / UNAVAILABLE / DEFERRED / ERROR.
- إضافة `MlcReviewerRuntime.kt` لتشغيل MLC reviewer من مسار نموذج خارجي، مع تحميل المكتبة المولدة وتشغيل المراجعة ثم تحرير/إيقاف المحرك.
- إضافة `MlcReviewerModelInstaller.kt` لاستيراد حزمة النموذج والتحقق من ملفاتها.
- إضافة وحدة `mlc4j/` وربط Android runtime وملفات TVM/MLC.
- تعديل واجهة `AppRoot.kt` لإظهار بطاقتي المحركين مع حالات منفصلة، بما فيها التفريق بين وجود حزمة النموذج وجاهزية runtime.
- ضبط عامل MLC الخلفي إلى `Thread.NORM_PRIORITY` بدلاً من `Thread.MAX_PRIORITY` لتقليل منافسته للمحادثة الأساسية.
- إدارة الجلسة native مصممة لتكون single-resident: الأساسي أولاً، ثم المراجع، ثم استعادة الأساسي. الطلب الجديد يفترض أن يوقف/يؤجل المراجعة ويعطي الأساسي الأولوية.
- توجد تعديلات متعددة غير ملتزمة في مساحة العمل؛ لا تفترض أنها رُفعت إلى مستودع تطبيق Android، ولا تنفذ reset/clean أو حذفاً أو استبدالاً لها.

## 3. النماذج والملفات — ما هو موجود وما هو غير محسوم

### Qwen3-0.6B MLC reviewer
- مجلد النموذج المحلي المسجل: `/root/mlc-models/Qwen3-0.6B-q4f16_1-MLC`.
- ملفات الأوزان التسعة وملفات tokenizer/config كانت موجودة، بإجمالي يقارب 351.5 MB.
- الأرشيف في Android Downloads: `/storage/emulated/0/Download/Qwen3-0.6B-q4f16_1-MLC.zip`.
- الحجم المسجل: 351,519,788 bytes.
- SHA-256 للأرشيف المسجل: `f0771c270eaebc6ae06e6d559b05fb538b2aaa3185a8edb85e0eb4e4dd1709ee`.
- يجب إعادة مطابقة هذه البصمة مع قيمة installer الحالية وملف manifest قبل اعتبار مسار الاستيراد سليماً؛ ظهر في سجل سابق اختلاف بصمة بين قيمة مضمّنة وقيمة الأرشيف، ولم يُحسم هنا بفحص جديد.

### Qwen3.5-2B primary
- ملف GGUF المسجل: `/storage/emulated/0/Download/Qwen3.5-2B-Q4_K_M.gguf`؛ الحجم والبصمة كانا مطابقين للقيمة المعتمدة في المشروع بحسب فحص سابق. لا تعِد تنزيله.
- مجلد MLC المحتمل: `/root/mlc-models/Qwen3.5-2B-q4f16_1-MLC`، لكن اكتمال جميع shards وملفات tokenizer لم يُثبت. توجد ملفات `.incomplete` في Hugging Face cache؛ لا تحذفها أو تعِد تسميتها دون ربطها بالـ shard الصحيح عبر metadata/logs.
- وجود GGUF لا يثبت أن نموذج MLC 2B جاهز أو أن مسار التطبيق يستخدمه.

## 4. MLC Android runtime — دليل الدمج

- بناء Android runtime موجود في `/root/mlc-llm/android/mlc4j/build/output/arm64-v8a/libtvm4j_runtime_packed.so`.
- مكتبة نموذج Qwen3-0.6B المولدة: `/root/mlc-models/qwen3-reviewer-package/lib/libmodel_android.a`، وتم ربطها في runtime.
- رمز النموذج المولد الذي تم العثور عليه: `qwen3_0_6b_q4f16_1___tvm_ffi__library_bin`.
- ملف config المولد: `/root/mlc-models/qwen3-reviewer-package/bundle/mlc-app-config.json`.
- نُسخت مكتبة runtime إلى وحدة المشروع `mlc4j/output/arm64-v8a/libtvm4j_runtime_packed.so`، وملف `tvm4j_core.jar`، وملف config إلى assets.
- حجم `libtvm4j_runtime_packed.so` المسجل في APK: 24,542,816 bytes.
- Manifest يصرّح اختيارياً بـ `libOpenCL.so` عبر `uses-native-library`. هذا لا يثبت أن OpenCL يعمل من داخل process التطبيق.
- ما زال مطلوباً التحقق من أن أصناف `tvm4j_core.jar` موجودة فعلياً ضمن AAR/APK، ثم اختبار تهيئة OpenCL وMLC من داخل process التطبيق نفسه.

## 5. بناء APK — نتيجة مثبتة

- الأمر: `./gradlew --no-daemon --max-workers=2 :app:assembleDebug`.
- النتيجة: `BUILD SUCCESSFUL in 1m 34s`.
- الملف: `app/build/outputs/apk/debug/app-debug.apk`.
- الحجم: 186,956,247 bytes.
- SHA-256: `55e6e3068cc0d8173a16fa189c03e2bb33b127bf969932ea313f59dfa6f587c7`.
- تم التحقق من توقيع APK (v2). شهادة debug SHA-256: `10726e3d8a9b0ff01fe912fdfa2baff4ba6c679e88e6e8feff117c04e107a0d3`.
- APK تحتوي `lib/arm64-v8a/libtvm4j_runtime_packed.so` و`assets/mlc-app-config.json`. أوزان النماذج خارج APK ويُفترض استيرادها محلياً.
- هذه APK Debug اختبارية وليست إصداراً نهائياً. لا يوجد في هذا checkpoint إثبات موثوق على تثبيتها وتشغيلها فعلياً على الهاتف؛ رسالة فتح شاشة المثبّت في المحادثة لا تكفي وحدها لإثبات اكتمال التثبيت.

## 6. الاختبارات وحدود الدليل

- `git diff --check` نجح بعد تعديلات واجهة/أولوية العامل الخلفي بحسب سجل العمل.
- توجد نتيجة سابقة 24/24 لاختبارات Kotlin، لكن لا تُنسب إلى هذه الجولة دون إعادة قراءة تقارير XML.
- لا تعتمد رقم 28/28؛ لم يُثبت تجميع XML النهائي لهذا الرقم.
- فحوص Python السابقة تضمنت 5 passed و1 failed بسبب mismatch قديم في توقع إصدار/حالة؛ لم يثبت في هذا checkpoint أن المجموعة أصبحت كلها ناجحة.
- بناء APK ناجح لا يثبت تثبيت التطبيق، ولا تشغيل المحرك الأساسي، ولا توليد المراجع، ولا عمل OpenCL، ولا تناوب المحركين.

## 7. ما لم يتم إثباته بعد

1. نجاح تثبيت APK الحالية فوق التطبيق الموجود مع الحفاظ على بياناته.
2. تشغيل التطبيق وجمع logcat من النسخة الجديدة.
3. تحميل Qwen3.5-2B وإنتاج إجابة حقيقية من داخل التطبيق.
4. استيراد Qwen3-0.6B MLC من ZIP والتحقق من manifest/checksums.
5. نجاح تهيئة MLC وOpenCL وتوليد reviewer فعلياً داخل التطبيق.
6. صحة الإلغاء/التأجيل عند وصول رسالة جديدة أثناء المراجعة، واستعادة primary دون تعليق أو سباق.
7. دقة مؤشرات UI في التمييز بين installed / loaded / generating / reviewing / error.
8. نتائج الاختبارات النهائية الكاملة وتوقيع إصدار release.

## 8. خطة الاستئناف المرتبة

1. افحص حالة الجهاز والتطبيق المثبت وشهادة التوقيع والمساحة قبل أي تثبيت؛ لا تحذف التطبيق ولا تمسح بياناته.
2. تحقق من اكتمال النموذجين محلياً دون إعادة تنزيل أو تعديل ملفات الأوزان.
3. راجع installer checksum مقابل ZIP وmanifest، ثم تحقق من تكامل MLC jar/AAR وmodel symbol/config.
4. ثبت نسخة Debug الحالية فقط إذا ثبت توافق التوقيع وإمكانية التحديث الآمن.
5. اختبر primary inference أولاً، ثم reviewer inference، ثم دورة primary → reviewer → primary.
6. أرسل رسالة جديدة أثناء المراجعة وتحقق أن الأولوية تعود إلى الأساسي، مع تسجيل الحالات والأزمنة والأخطاء.
7. اجمع نتائج Gradle/Python من تقارير الاختبار الفعلية، ثم قرر إن كان يلزم إصلاح قبل إصدار APK.
8. لا تعلن اكتمال المنتج ولا تبنِ/تسلّم Release نهائياً قبل اجتياز اختبارات الجهاز الحقيقية.

## 9. قواعد مستمرة

- لا تعِد تنزيل النماذج الموجودة ولا تبدأ من الصفر.
- لا تخلط MLC model package مع GGUF أو بين وجود الملفات وجاهزية runtime.
- لا تقيّد المعالج بنواتين؛ حافظ على ضبط موارد المحركين دون خنق الأساسي.
- لا تغيّر التصميم أو الأيقونات خارج المطلوب.
- لا تضف ادعاءات نجاح دون سجل أو اختبار.
- احفظ كل التعديلات القائمة ولا تستخدم أوامر Git مدمرة.
