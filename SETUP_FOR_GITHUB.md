# ⚙️ إعداد سريع للنشر على GitHub Pages

## 🔧 التعديلات المطلوبة قبل النشر

### 1️⃣ تحديد اسم المستودع على GitHub

**قبل رفع المشروع، تحتاج لتعديل اسم المستودع في التكوين:**

📝 **افتح**: `vite.config.ts`

🔍 **ابحث عن السطر 9:**
```typescript
base: process.env.NODE_ENV === 'production' ? '/gaming-lounge-system/' : '/',
```

✏️ **غير** `gaming-lounge-system` **إلى اسم المستودع الذي ستستخدمه على GitHub**

مثال:
- إذا كان اسم المستودع: `my-gaming-system`
- عدلها إلى: `'/my-gaming-system/'`

---

## 📤 خطوات الرفع إلى GitHub

### الخطوة 1: إنشاء مستودع على GitHub
1. اذهب إلى https://github.com/new
2. أدخل اسم المستودع (مثلاً: `gaming-lounge-system`)
3. اختر Public أو Private
4. **لا تضع** ✅ Initialize this repository with a README

### الخطوة 2: رفع المشروع

افتح Terminal في مجلد المشروع واكتب:

```bash
git init
git add .
git commit -m "نظام إدارة صالة ألعاب"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/gaming-lounge-system.git
git push -u origin main
```

> **استبدل** `YOUR-USERNAME` و `gaming-lounge-system` بقيمك الخاصة

### الخطوة 3: تفعيل GitHub Pages

1. اذهب إلى المشروع على GitHub
2. اضغط على Settings (الإعدادات)
3. في القائمة الجانبية، اضغط على Pages
4. تحت "Source" اختر: **GitHub Actions**
5. احفظ التغييرات

### الخطوة 4: انتظر

GitHub سيقوم ببناء المشروع تلقائياً. انتظر حتى يظهر ✅ في تبويب Actions

### الخطوة 5: افتح الموقع

الموقع سيكون متاحاً على:
```
https://YOUR-USERNAME.github.io/gaming-lounge-system/
```

---

## ✅ التحقق من أن كل شيء يعمل

### تحقق من:
- ✅ تم تعديل اسم المستودع في `vite.config.ts`
- ✅ تم رفع الملفات إلى GitHub
- ✅ تم تفعيل GitHub Pages في Settings
- ✅ ظهرت علامة ✅ في تبويب Actions

---

## 🐛 إذا لم يعمل الموقع

### المشكلة: صفحة فارغة
**الحل**: تأكد من تعديل `base` في `vite.config.ts`

### المشكلة: أخطاء في Actions
**الحل**: 
1. افتح تبويب Actions
2. اضغط على آخر workflow
3. انظر للأخطاء وكن حذراً عند رؤية مواد سرية

### المشكلة: "404 Not Found"
**الحل**: 
1. انتظر بضع دقائق (قد يستغرق الأمر وقتاً)
2. تأكد من أن اسم المستودع صحيح
3. تأكد من أنك رفعت الملفات بنجاح

---

## 📝 ملاحظات مهمة

1. **اسم المستودع**: يجب أن يطابق اسم المستودع الفعلي على GitHub
2. **البيانات**: البيانات تُحفظ في LocalStorage في المتصفح
3. **التحديثات**: عند تحديث المشروع على GitHub، سيتم تحديث الموقع تلقائياً

---

## 🎯 معلومات الدخول

- **المستخدم**: admin
- **كلمة المرور**: admin  
- **كلمة سر لوحة الإدارة**: 12

---

## 🚀 بعد النشر

بعد النشر بنجاح، يمكنك:
- مشاركة رابط الموقع مع أي شخص
- استخدامه على أي جهاز
- التحديث من أي مكان

**لا تنسى**: رابط الموقع سيكون:
```
https://YOUR-USERNAME.github.io/gaming-lounge-system/
```

استمتع باستخدام النظام! 🎮

