جيبلي — نسخة اختبار خاصة
public/index.html العميل، admin.html (إدارة المناديب والملاحة) المندوب، admin.html الإدارة.
يمكن فتح الملفات محلياً للتجربة. على استضافة واحدة تتشارك التخزين المحلي في نفس المتصفح.
للربط الحقيقي: انشر المشروع كاملاً على Cloudflare Workers (ليس GitHub Pages وحده).
1. أنشئ قاعدة Turso جديدة مخصصة للتجربة واحصل على URL وToken.
2. ثبت Wrangler أو استخدم Cloudflare CLI. نفذ:
   npx wrangler secret put TURSO_DATABASE_URL
   npx wrangler secret put TURSO_AUTH_TOKEN
3. احمِ رابط المشروع كاملاً عبر Cloudflare Access بحيث لا يصل إليه إلا المختبرون المصرح لهم، وعطل أي روابط عامة بديلة. ثم غيّر ENABLE_PRIVATE_DEMO إلى yes في wrangler.toml وانشر بواسطة npx wrangler deploy.
4. افتح الرابط؛ أول اتصال يرفع البيانات المحلية إلى جدول jibli_state إذا كان فارغاً. بعدها تصبح البيانات مشتركة بين الأجهزة.
مهم: هذا نموذج اختبار خاص، وليس صلاحيات حقيقية لكل عميل ومندوب. كل مختبر قادر على رؤية وتعديل الحالة المشتركة. لا تستخدم بيانات عملاء حقيقية. قاعدة البيانات تحفظ لقطة JSON بإصدار متزايد؛ عند التعارض لا يتم الدمج تلقائياً. احفظ نسخة محلية قبل معالجة التعارض. لا يوجد ضمان مزامنة التعديلات التي تمت قبل الاتصال الأول إذا كانت القاعدة تحتوي بيانات مسبقاً. لا تضع مفتاح Turso داخل HTML. الخرائط تحتاج الإنترنت. لم يتم اختبار اتصال Turso فعلياً لعدم وجود بيانات اعتماد.

Telegram receipts: Admin > Settings > Telegram accepts a bot token in sessionStorage for same-tab local testing. For automatic sending from all devices, configure `npx wrangler secret put TELEGRAM_BOT_TOKEN` on the Worker, enable private demo and protect all routes with Cloudflare Access. The destination chat ID is 6764610810. The recipient must start the bot first. Never embed the token in HTML. Sending requires network; failed sends can be retried from the order card. Receipt PNG includes map tiles if CORS/network allows, otherwise a labelled approximate diagram. Browser may block automatic downloads; manual button is available. Location and phone information is sent to Telegram; use only with consent and authorized access. No live bot credentials provided or tested.

Update: Telegram test token is retained in localStorage for private same-origin browser testing (not suitable for production). Old session token is still recognized. The test button saves a valid token before testing. For other devices use the Worker secret as above. Errors from Telegram now appear in the interface. Receipt redesigned with a header, table, and map. Respect recipient privacy; do not use real personal data in this private pilot.

PWA: ارفع مجلد public كاملاً عبر HTTPS أو localhost. بانر التثبيت يظهر فقط عند توفر beforeinstallprompt في المتصفح، ولا يظهر في الوضع المثبت. لا يتم تخزين طلبات API أو صفحات الحسابات بواسطة service worker. لا يدعم هذا البانر التثبيت اليدوي في Safari.

نطاق التوصيل: coveragePolygon في ملفات الواجهات، حدود تقريبية تحتاج مراجعة إحداثيات مسجد معاوية وخط صلاح الدين والساحل قبل التشغيل التجاري.

تسعير المدن: لكل مسار حد مسافة (افتراضياً 5 كم للأسعار القديمة والجديدة). حتى الحد يحتسب بالكيلومتر، وفوقه يعتمد السعر الثابت، مع الحد الأدنى والأعلى.

خرائط المندوب بدون إنترنت:
افتح admin.html (إدارة المناديب والملاحة) عبر HTTPS أو localhost أثناء الاتصال، وانتظر تسجيل Service Worker. احفظ نطاق التغطية في الإدارة ثم انتظر مزامنته، واضغط تنزيل / تحديث المناطق المتاحة في واجهة المندوب. يتم تخزين بيانات الطرق المتجهة من OpenStreetMap (Overpass) داخل حدود المضلع فقط في IndexedDB. لا يتم تنزيل بلاطات الخرائط العامة مسبقاً. افتح طلباً واضغط عرض الطلب على الخريطة ثم موقعي الحالي. GPS يتطلب إذن الجهاز وقد يحتاج وقتاً للحصول على إشارة. المسار المعروض هو المسار المحفوظ مع الطلب، لا توجد ملاحة صوتية أو إعادة حساب مسار دون الإنترنت. بعد تغيير الحدود يلزم تحديث الخريطة. الطلبات المحفوظة تُقرأ محلياً؛ قبول طلب جديد يحتاج الإنترنت، وتحديث الحالات المحلية يحفظ في قائمة المزامنة مع كشف التعارض. لا تحذف بيانات الموقع من المتصفح. خرائط الشوارع قد لا تعكس الإغلاقات الحالية.


التحديث: واجهتان فقط index.html و admin.html. الملاحة وإدارة المناديب داخل الإدارة. نزّل بيانات OSM داخل النطاق من الرئيسية في الإدارة قبل انقطاع الإنترنت. تظهر الطرق والمباني المتاحة ومسار الطلب؛ حساب المسار المحلي تقديري ولا يشمل جميع قيود الانعطاف أو الإغلاقات. GPS والبوصلة يتطلبان صلاحيات ومتصفحاً داعماً وHTTPS أو localhost. لا يتم تنزيل صور القمر الصناعي.

تحديث الخرائط والمشاركة:
- الخريطة المباشرة تستخدم عرض البلاطات عند الاتصال فقط، ولا يتم تنزيلها جماعياً. الحدود العامة المبسطة مرفقة من Natural Earth (public domain)، وحدود غزة المعروضة تقريبية وليست حدود تشغيل أو مرجعاً قانونياً. التفاصيل المحلية من OpenStreetMap.
- استمرار التنزيل من الأجزاء المحفوظة مع ثلاث دورات محاولات تلقائية. الإلغاء يبقي الأجزاء المكتملة.
- تدوير بإصبعين وتحريك في كل الاتجاهات. عرض كامل المنطقة يعيد الاتجاه للشمال.
- نسخ رابط الطلب من لوحة الإدارة ينشر لقطة لبيانات الطلب في جدول jibli_share برمز عشوائي. صفحة s.html تعرض اللقطة فقط، وتحتاج اتصالاً. الرابط لا يعمل على جهاز آخر عند استخدام localhost. أعد نسخ الرابط لتحديث اللقطة.
- تحذير: بيانات الاتصال المباشرة في النسخة التجريبية مكشوفة في المتصفح؛ لا تستخدم بيانات عملاء حقيقية أو تنشرها للعامة قبل نقل الاتصال إلى وسيط محمي وصلاحيات وصول. رابط المشاركة يسمح لأي حامل له بالاطلاع على التفاصيل.
