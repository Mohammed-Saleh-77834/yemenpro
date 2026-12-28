# اليمنpro — لعبة موبايل ويب وتطبيق أندرويد

لعبة عربية تراثية متكاملة (`RTL`) خفيفة الحجم جداً وسريعة (`60 FPS`)، تعمل بالكامل **بدون إنترنت** وتضم طور **رحلة القلعة** (جري وقفز عبر صنعاء وشبام وسقطرى) وطور **تحدي الأذكياء** (45 سؤالاً عن تاريخ ومعالم وثقافة اليمن) مع التحدي اليومي، المتجر، الإنجازات، ولوحة الصدارة المحلية.

## بنية المشروع

```text
├── www/
│   ├── index.html          # اللعبة كاملة في ملف واحد self-contained
│   ├── manifest.json       # إعدادات التثبيت كـ PWA
│   └── sw.js               # دعم العمل دون إنترنت (Service Worker)
├── package.json            # حزم Capacitor
├── capacitor.config.json   # إعدادات تطبيق الأندرويد (com.yemenpro.game)
└── .github/workflows/
    └── build-apk.yml       # بناء APK تلقائياً عبر GitHub Actions
```

## خطوات الرفع على GitHub واستخراج ملف APK خلال دقائق

1. أنشئ مستودعاً (Repository) جديداً على حسابك في GitHub (مثلاً باسم `yemenpro`).
2. افتح الطرفية داخل مجلد المشروع ونفّذ الأوامر التالية:

```bash
git init
git branch -M main
git add .
git commit -m "إطلاق لعبة اليمنpro"
git remote add origin https://github.com/USERNAME/yemenpro.git
git push -u origin main
```

3. فور رفع الملفات إلى فرع `main`، سيبدأ **GitHub Actions** تلقائياً ببناء التطبيق (يستغرق نحو 2–4 دقائق).
4. لتحميل ملف التطبيق على هاتفك:
   - افتح تبويب **Releases** في صفحة المستودع وحمّل ملف **`yemenpro.apk`** مباشرة، **أو**
   - افتح تبويب **Actions** ← آخر عملية بناء ناجحة ← قسم **Artifacts** ← حمّل **`yemenpro-android-apk`**.
5. انقل ملف `yemenpro.apk` إلى هاتفك الأندرويد، فعّل خيار «التثبيت من مصادر غير معروفة» عند الطلب، واستمتع باللعب دون إنترنت!
