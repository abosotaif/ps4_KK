# نظام إدارة صالة الألعاب 🎮

[![GitHub Pages](https://img.shields.io/badge/deployment-GitHub%20Pages-blue)](https://github.com)
[![Vite](https://img.shields.io/badge/Vite-6.0-646CFF?logo=vite)](https://vitejs.dev)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://reactjs.org)

نظام إدارة شامل لصالّة ألعاب يحتوي على:
- إدارة الأجهزة (إضافة، تعديل، حذف)
- بدء وإنهاء الجلسات
- تقارير مفصلة بالإيرادات
- لوحة تحكم إدارية
- 3 أنماط مظهر (فاتح، داكن، نيون)
- دعم اللغة العربية الكامل

## طريقة التشغيل

### الخطوة 1: تثبيت Node.js

**Node.js غير مثبت على جهازك!**

1. حمّل Node.js من: https://nodejs.org
2. اختر النسخة LTS (النسخة المستقرّة مثل 20.x.x)
3. ثبت البرنامج (احرص على اختيار "Add to PATH" خلال التثبيت)
4. أعد تشغيل PowerShell أو CMD

### الخطوة 2: تشغيل المشروع

بعد تثبيت Node.js، افتح Terminal في مجلد المشروع واكتب:

```bash
npm install
npm run dev
```

ستظهر لك رسالة مثل:
```
VITE v6.2.0  ready in 500 ms

➜  Local:   http://localhost:3000/
➜  Network: use --host to expose
```

افتح المتصفح وادخل على: **http://localhost:3000/**

## معلومات الدخول

- اسم المستخدم: `admin`
- كلمة المرور: `admin`

## الميزات الرئيسية

- 📱 **لوحة التحكم**: عرض جميع الأجهزة وحالتها
- 📊 **التقارير**: عرض الإيرادات اليومية وقابلة للطباعة
- ⚙️ **لوحة الإدارة**: إدارة الأسعار، الأجهزة، والتسميات
- 🎨 **3 أنماط مظهر**: فاتح، داكن، نيون
- ⏰ **أنظمة توقيت**: وقت مفتوح أو محدود
- 💾 **حفظ تلقائي**: حفظ البيانات تلقائياً في المتصفح

## التقارير

يمكنك طباعة التقارير بصيغة HTML أو PDF مع جدول تفصيلي بجميع الجلسات والإيرادات.

## إدارة الأسعار

من لوحة الإدارة يمكنك:
- تحديث أسعار اللعب الزوجي والرباعي
- إضافة/حذف الأجهزة
- تغيير حالة الأجهزة (متاح، مشغول، صيانة)
- إدارة كلمات المرور
- تعديل التسميات

---

## 📤 النشر على GitHub Pages

### تشغيل سريع:
```bash
# 1. اعمل Fork للمستودع
git clone https://github.com/YOUR-USERNAME/gaming-lounge-system.git

# 2. انتقل للمجلد
cd gaming-lounge-system

# 3. ثبت المكتبات
npm install

# 4. شغّل المشروع
npm run dev
```

### النشر على GitHub Pages:
1. قم بإنشاء مستودع على GitHub
2. عدل `vite.config.ts` وغيّر اسم المستودع في السطر 9
3. قم برفع المشروع:
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR-USERNAME/gaming-lounge-system.git
git push -u origin main
```
4. اذهب إلى Settings → Pages → اختر "GitHub Actions"
5. انتظر حتى يتم البناء والنشر

📖 **للمزيد من التفاصيل**: اقرأ [DEPLOY.md](DEPLOY.md)

---

## 🛠️ التطوير

### تجميع المشروع للإنتاج:
```bash
npm run build
```

### معاينة الـ build:
```bash
npm run preview
```

---

## 📝 الترخيص

هذا المشروع متاح للاستخدام والتعديل بحرية.
