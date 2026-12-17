# Infrastructure Inventory — جرد Railway وCloudflare

آخر تحقق مباشر: 2026-12-17 (UTC)
الغرض: حفظ نتائج الجرد المقروء فقط من الحسابات المتصلة. هذه ليست نسخة احتياطية من الشيفرة أو الأسرار.

## Railway

- الحساب المصادق: faditlili (البريد غير مطلوب لتشغيل المشروع؛ لا تحفظ بيانات اعتماد).
- مساحة العمل: `faditlili's Projects` (شخصية).
- المشروع الوحيد الظاهر: `accomplished-possibility`
- Project ID: `299d8958-e540-4e98-b159-cd8eb7bafc9c`
- البيئة: `production` — ID `3f4f125e-8d41-4723-a84c-1e007cfdd8b6`
- لم توجد تغييرات staged عند الفحص.

### خدمة AI-QUANT-X
- Service ID: `12d01e88-9858-4a6c-b672-4aad36000fe9`
- الحالة وقت الفحص: Online، replica واحدة تعمل، صفر crashed، لا تحذيرات أو تنبيهات حرجة، ولا فشل حديث ضمن نافذة الحالة.
- المصدر: GitHub `faditlili/AI-QUANT-X`, branch `main`.
- آخر نشر: `SUCCESS`, deployment `b274c154-cea7-47d5-a158-0ab5f763fca5`.
- Commit: `4b438ab9d24514a51bfbd5e9e09dc905a3848dd8`
- رسالة commit: `tests: fix Linux-only preflight test`
- تاريخ النشر: `2026-12-17T09:33:11.844Z`.
- نطاق Railway: `ai-quant-x-production-af7d4c30.up.railway.app`, target port 8080.
- Private endpoint: `ai-quant-x`.
- المنطقة: `europe-west4-drams3a`.
- Volume: `ai-quant-x-volume`, 500 MB، mount `/data`.
- Bucket: `ai-quant-x-offsite-backups`, region `ams`.
- لا custom domains ولا TCP proxies في Railway لهذه الخدمة.
- tracing غير مفعل.
- أسماء متغيرات البيئة ظاهرة في لوحة Railway، لكن قيمها لم تُقرأ ولم تُحفظ. تتضمن أسماء حساسة مثل Telegram token وGitHub token ومفاتيح S3 والتشفير؛ لا تطلب طباعتها أو تخزين قيمها في مستودع الذاكرة.

### الخدمة الثانية
- الاسم: `hearty-consideration`
- Service ID: `9e6fdd21-d4fc-4882-a6a8-57fe965bb94b`
- الحالة وقت الفحص: Offline، لا deployment، ولا متغيرات أو volumes أو domains مسجلة.

### تاريخ النشر القريب
- النشر الحالي أعلاه هو commit `4b438ab`.
- النشر السابق المسجل في 16 ديسمبر كان commit `aa71d61a51f6ca792120aef1151abdb7a8accc1b` برسالة deduplicate concurrent price/ticker requests، وأصبح REMOVED بعد نشر الأحدث.
- سجل Railway يعرض تاريخ deploys السابقة كـ REMOVED؛ لا يعني ذلك فشلها.

## Cloudflare

- الحساب الظاهر: `Faditlili10@gmail.com's Account`
- Account ID: `5540376b39425667beaf5f7f0bbed8c6`
- لا Zones ظاهرة في هذا الحساب وقت الفحص.
- لا Cloudflare Tunnels ظاهرة.
- لا Pages projects ظاهرة.
- لا Worker Domains مخصصة ظاهرة؛ Workers.dev متاح للعناصر أدناه.

### Workers
1. `cloudflare-mcp-server`
   - Worker.dev: `cloudflare-mcp-server.cotg-secure-bridge.workers.dev`
   - Secret binding اسمه `Cloudflare`؛ القيمة لم تُقرأ ولم تُحفظ.
   - لا schedules ظاهرة.
   - deployment version ID `327a66e8-9ba7-4fc2-8c75-5a118abe29ed` بنسبة 100%.
   - preview مفعّل.

2. `cotg-secure-bridge` (النسخة الأساسية)
   - Worker.dev: `cotg-secure-bridge.cotg-secure-bridge.workers.dev`
   - D1 binding `DB` → database `cotg-command-queue` (ID `652ba5e7-1617-4292-ac9c-847ed7f549de`).
   - KV binding `OAUTH_KV` → namespace `cotg-secure-bridge-oauth` (ID `23c57b7dddd3458c9c05870cd935462a`).
   - Secret binding names: `MCP_OWNER_CODE`, `PAIRING_CODE`; لا تحفظ قيمها.
   - logs وtraces مفعلة، traces sampling 10%، لكن persist=false.
   - preview معطل.
   - deployment version ID `b5ab9925-28da-4d66-aa45-e9c5cb0e07f3` بنسبة 100%.

3. `cotg-secure-bridge-staging`
   - Worker.dev: `cotg-secure-bridge-staging.cotg-secure-bridge.workers.dev`
   - D1 binding `DB` → database `cotg-secure-bridge-staging` (ID `4bf229ab-e868-4bce-8475-792ba394a8c3`).
   - KV binding `OAUTH_KV` → namespace `cotg-secure-bridge-staging-oauth` (ID `72fb14c2b14d4ea2a6fa4d1f433e9bd9`).
   - Secret binding names: `MCP_OWNER_CODE`, `PAIRING_CODE`; لا تحفظ قيمها.
   - logs مفعلة، traces غير مفعلة، preview مفعّل.
   - deployment version ID `f7aeff4a-5c36-45b8-8004-ec727b825b93` بنسبة 100%.

4. `web-service-monitor`
   - Worker.dev: `web-service-monitor.cotg-secure-bridge.workers.dev`
   - D1 binding `MONITOR_DB` → database `web_service_monitor_db` (ID `1b2c0440-4a4c-4592-9174-55039b1484cb`).
   - logs مفعلة ومخزنة (persist=true)، traces غير مفعلة.
   - deployment version ID `4f3f3ba4-c5d5-492c-ae68-d204351a0395` بنسبة 100%.

### موارد Cloudflare
- D1 databases الظاهرة: `cotg-secure-bridge-staging`, `cotg-command-queue`, `web_service_monitor_db`. أظهر API أن num_tables=0 لكل قاعدة عند هذا الفحص؛ يجب إعادة التحقق قبل الاستنتاج بأن قواعد البيانات غير مستخدمة أو فارغة فعلياً.
- KV namespaces: `cotg-secure-bridge-oauth`, `cotg-secure-bridge-staging-oauth`.
- Queues API أعاد قائمة فارغة.
- لا تحفظ قيم أي secrets، pairing codes، owner codes، tokens، أو مفاتيح.

## الاستنتاجات والقيود

- تم التأكد أن Railway ما زال يحتوي خدمة AI-QUANT-X Online وقت الفحص، رغم أن تشغيل Termux المحلي كان مساراً آخر في تاريخ المستخدم. لا تفترض أن المستخدم أوقف Railway نهائياً.
- Cloudflare لديه بنية Workers حقيقية مرتبطة بجسر آمن ونسخة staging ومراقبة خدمة، وليس مجرد DNS.
- لم يتم العثور على Tunnel أو Zone أو custom domain في حساب Cloudflare المتصل؛ قد توجد بنية في حساب آخر أو مزود آخر، ولا نستنتج عدم وجودها على الإطلاق.
- كل العمليات في هذا الجرد كانت قراءة فقط. لم يحدث تعديل أو حذف أو نشر أو restart أو تغيير إعدادات.
- Worker diagrams أظهرت العلاقات والموارد؛ التغطية API bounded scan وليست دليلاً على حركة مرور فعلية.
- أعد الفحص قبل أي تغيير أو استنتاج تشغيلي؛ هذه لقطة بتاريخ 2026-12-17.
