# anima v1.0.6-cache — ملاحظات الإصدار

## ما غُيّر
- ربط المشغل الأصلي بالسيرفر: ProviderRepository.getStreamFlow يجلب من https://euthopiar-scraper.onrender.com عندما لا توجد مصادر مثبتة.
- فيلم عبر /resolve مباشرة، مسلسل/أنمي عبر حلقة محددة.
- انتقال تلقائي للمصدر التالي عند الفشل.
- تشفير Referer بـ percent-encoding.
- إلغاء فحص تحديثات Euthopiar.
