# 🌙 العد التنازلي للإفطار — دليل التنزيل والنشر

## الملفات المطلوبة
```
iftar-app/
├── index.html        ← الملف الرئيسي
├── manifest.json     ← بيانات التطبيق للـ PWA
├── sw.js             ← Service Worker (للشغل offline)
└── icons/            ← أيقونات التطبيق
    ├── icon-72x72.png
    ├── icon-96x96.png
    ├── icon-128x128.png
    ├── icon-144x144.png
    ├── icon-152x152.png
    ├── icon-192x192.png
    ├── icon-384x384.png
    └── icon-512x512.png
```

---

## الطريقة ١: PWA (الأسهل والأسرع) ✅

### خطوات النشر على الإنترنت:

**GitHub Pages (مجاني):**
1. اعمل حساب على github.com
2. اضغط "New Repository" → سمّيه `iftar`
3. ارفع جميع الملفات
4. Settings → Pages → Source: main branch
5. رابط تطبيقك: `https://اسمك.github.io/iftar`

**Netlify (مجاني وأسهل):**
1. اذهب لـ netlify.com
2. اسحب وأفلت مجلد `iftar-app` كله على الموقع
3. بيعطيك رابط فوراً مثل: `https://random-name.netlify.app`

### كيف يحمّله الناس على جهازهم؟

**Android (Chrome):**
- يفتح الرابط في Chrome
- تظهر رسالة "إضافة إلى الشاشة الرئيسية" تلقائياً
- يضغط "تنزيل" → يشتغل كتطبيق كامل

**iPhone (Safari):**
- يفتح الرابط في Safari
- يضغط زر المشاركة ⬆
- يختار "أضف إلى الشاشة الرئيسية"
- يشتغل بشاشة كاملة بدون متصفح

---

## الطريقة ٢: APK حقيقي 📦

### باستخدام WebIntoApp (مجاني):
1. ارفع الملفات أولاً على netlify أو github
2. اذهب لـ https://www.webintoapp.com
3. أدخل رابط تطبيقك
4. اضبط اسم التطبيق: "موعد الإفطار"
5. اختر الأيقونة من مجلد icons/icon-512x512.png
6. اضغط "Build APK"
7. حمّل الـ APK وشارك رابطه

### باستخدام Median.co:
1. اذهب لـ https://median.co
2. أدخل رابط موقعك
3. عدّل الإعدادات
4. اشتري أو جرّب النسخة المجانية

### باستخدام Capacitor (للمطورين):
```bash
npm install -g @ionic/cli @capacitor/cli
npx cap init "موعد الإفطار" "com.ramadan.iftar"
npx cap add android
npx cap copy
npx cap open android
# ثم في Android Studio: Build → Generate APK
```

---

## نصيحة 💡
**الـ PWA هو الأفضل** لأن:
- لا يحتاج Google Play
- تقدر تشارك الرابط مباشرة على واتساب
- يشتغل على Android وiPhone
- يشتغل offline بعد أول زيارة
- مجاني تماماً

---

رمضان مبارك 🌙
