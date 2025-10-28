# دليل نشر المشروع على GitHub Pages

## الخطوات المطلوبة

### 1. إنشاء مستودع على GitHub

1. اذهب إلى [GitHub](https://github.com)
2. أنشئ مستودع جديد (New Repository)
3. اسم المستودع: `gaming-lounge-system` (أو اسم آخر حسب تفضيلك)
4. لا تحدد "Initialize this repository with a README"

### 2. تعديل إعدادات Vite (إذا استخدمت اسم مختلف)

افتح `vite.config.ts` وقم بتعديل السطر 9:

```typescript
base: process.env.NODE_ENV === 'production' ? '/اسم-المستودع/' : '/',
```

استبدل `اسم-المستودع` باسم المستودع الفعلي على GitHub.

### 3. رفع المشروع إلى GitHub

```bash
# تهيئة Git (إذا لم تكن مُهيأ)
git init

# إضافة جميع الملفات
git add .

# عمل commit
git commit -m "Initial commit"

# إضافة الـ remote
git remote add origin https://github.com/YOUR-USERNAME/gaming-lounge-system.git

# رفع المشروع
git push -u origin main
```

### 4. تفعيل GitHub Pages

1. اذهب إلى المستودع على GitHub
2. اذهب إلى Settings → Pages
3. تحت "Source" اختر "GitHub Actions"
4. احفظ التغييرات

### 5. الانتظار

GitHub Actions سيقوم تلقائياً ببناء ونشر المشروع. انتظر حتى يظهر ✅ بجوار "deploy"

### 6. الوصول للموقع

الموقع سيكون متاحاً على:
```
https://YOUR-USERNAME.github.io/gaming-lounge-system/
```

---

## ملاحظات مهمة

### لوحة الإدارة
للدخول إلى لوحة الإدارة:
1. اضغط على زر "الإدارة"
2. أدخل كلمة المرور: `12` (أو الكلمة التي قمت بتحديثها)

### تحديث الموقع
عندما تريد تحديث الموقع:
```bash
git add .
git commit -m "Update"
git push
```

سيتم تحديث الموقع تلقائياً في غضون بضع دقائق.

---

## استكشاف الأخطاء

### إذا لم يظهر الموقع:
1. تحقق من الـ URL (يجب أن يكون صحيحاً)
2. تحقق من "Actions" في GitHub إذا كان هناك أخطاء
3. تأكد من أن قمت بتفعيل GitHub Pages من Settings → Pages

### إذا ظهرت صفحة فارغة:
- تأكد من تحديث `base` في `vite.config.ts` ليطابق اسم المستودع

---

## البدائل

### طريقة يدوية (بدون GitHub Actions)

1. قم بعمل build:
```bash
npm run build
```

2. قم بتثبيت gh-pages:
```bash
npm install --save-dev gh-pages
```

3. نشر:
```bash
npm run deploy
```

---

## معلومات الدخول للتطبيق

- **اسم المستخدم**: admin
- **كلمة المرور**: admin
- **كلمة سر لوحة الإدارة**: 12

