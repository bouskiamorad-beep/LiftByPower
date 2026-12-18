Lift by Power — مشروع Android جاهز للفتح في Android Studio

ملاحظة: هذا مشروع يحوّل ملف HTML المرفق إلى تطبيق Android مستقل باستخدام WebView.
ملف التطبيق موجود محلياً داخل app/src/main/assets/index.html، ويحافظ على البيانات عبر localStorage.

لإنشاء APK:
1) ثبّت Android Studio على الكمبيوتر.
2) افتح Android Studio ثم اختر Open وحدد مجلد LiftByPower_Android بعد فك الضغط.
3) انتظر انتهاء Gradle Sync، وثبّت Android SDK Platform 35 إذا طلبه البرنامج.
4) من القائمة Build اختر Build Bundle(s) / APK(s) ثم Build APK(s).
5) بعد النجاح اختر Locate، وستجد الملف غالباً في:
   app/build/outputs/apk/debug/app-debug.apk

مهم:
- التطبيق يفتح دون استضافة خارجية، لكن Tailwind CSS وخط Cairo في صفحة HTML يتم تحميلهما من الإنترنت؛ لذلك يلزم اتصال إنترنت لظهور التنسيق والخط كما صُمما.
- قسم المقارنة/الأونلاين في HTML الحالي يعتمد على بيانات تجريبية مدمجة، وليس خادماً حقيقياً أو ترتيباً عالمياً مباشراً.
- لم أتمكن من تجميع APK ثنائي داخل بيئة العمل الحالية لعدم توفر Android SDK وGradle؛ هذا المشروع جاهز للبناء في Android Studio.
