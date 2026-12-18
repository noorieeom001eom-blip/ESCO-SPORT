ESCO SPORT — مشروع Android
==========================

هذا مشروع تأسيسي لتحويل نسخة ESCO SPORT التجريبية إلى تطبيق Android باستخدام Capacitor.
المتجر الحالي يحتوي على منتجات وأسعار تجريبية، والطلب يفتح محادثة WhatsApp مع الرقم الأول فقط.
ليس هذا ملف APK جاهزاً، ولم يتم بناء APK أو اختباره على جهاز فعلي بعد.

المتطلبات:
- كمبيوتر Windows أو macOS أو Linux
- Node.js إصدار LTS
- Android Studio بإعداد Android SDK
- اتصال إنترنت أثناء تثبيت الحزم

خطوات البناء:
1) فك ضغط الملف.
2) افتح مجلد ESCO_SPORT_Android في Terminal / PowerShell.
3) نفّذ:
   npm install
4) أضف مشروع Android:
   npx cap add android
5) انسخ ملفات المتجر إلى مشروع Android:
   npx cap sync android
6) افتح Android Studio:
   npx cap open android
7) في Android Studio انتظر اكتمال Gradle Sync، ثم من القائمة Build اختر:
   Build Bundle(s) / APK(s) > Build APK(s)
8) بعد نجاح البناء سيظهر خيار Locate للوصول إلى ملف APK.

معلومات التطبيق:
- الاسم: ESCO SPORT
- Application ID: com.escosport.store
- لغة الواجهة: العربية والإنجليزية
- التوصيل التجريبي: أم درمان
- الدفع: الطلب عبر WhatsApp

قبل النشر:
- استبدال المنتجات والأسعار التجريبية بالمنتجات الحقيقية.
- إضافة صور المنتجات وبيانات المخزون والمقاسات والألوان.
- إضافة خادم وقاعدة بيانات ولوحة تحكم آمنة للإدارة.
- إعداد سياسة الخصوصية وشروط الاستخدام.
- إعداد WhatsApp Business Platform إذا كان مطلوباً إرسال الطلب إلى الأرقام الثلاثة تلقائياً.
- إعداد توقيع إصدار Release واختبار التطبيق قبل النشر.


تحديث ربط Supabase:
- تمت إضافة تسجيل دخول المدير ولوحة إدارة المنتجات والطلبات.
- استخدم حساباً تم تعيين role له إلى admin في public.profiles.
- لا تضع Secret/service_role key في التطبيق؛ يستخدم التطبيق Publishable key فقط مع RLS.
- منتجات المتجر الحالية تبقى كبيانات تجريبية حتى إضافة منتجات فعلية من لوحة الإدارة.
