تعليمات تطبيق تحديث Try-On في Lillo Store:
==========================================
1. افتح ملف index.html في الريبو (lillostore.github.io).
2. أضف كود HTML و CSS و JavaScript الموجود في ملف tryon-home-and-product-patch.html:
   - ضع .lillo-top-actions مكان زر "مساعد ليلو" في الصفحة الرئيسية.
   - ضع تنسيق CSS داخل <style>.
   - ضع دوال openHomeTryOn و openTryOnForProduct داخل <script>.
   - تأكد أن زر "جربي على موديل" داخل كارت المنتج يستدعي openTryOnForProduct(currentProduct).
3. وحّد أسماء صور الموديلات في جذر الريبو لتطابق الكود:
   - tryon-deep.jpg (بدلاً من tryon-deep_3.jpg أو عدّل المسار في الكود)
   - tryon-fair.jpg (بدلاً من tryon-fair_3.jpg أو عدّل المسار في الكود)
   - tryon-fair-hijab.jpg
4. في قسم الفرع (.shop-sec) داخل CSS، بدّل var(--card) إلى var(--surface) و var(--line) إلى var(--border).
5. ارفع التعديلات على GitHub Pages واختبر في وضع Incognito مع مراقبة تبويب Network للتأكد من عدم وجود 404.
