# قاعدة المعرفة الضريبية العقارية 🏛️

بحث ذكي في قاعدة معرفة الضرائب العقارية المصرية — يفهم العامية المصرية والفصحى.

---

## خطوات الرفع على Vercel

### 1. افتح المجلد وثبّت الحزم

```bash
npm install
```

### 2. جرّب محلياً (اختياري)

أنشئ ملف `.env.local` وضع فيه:

```
ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxxxxxxx
```

ثم شغّل:

```bash
npm run dev
```

افتح المتصفح على: http://localhost:3000

---

### 3. ارفع على GitHub

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/tax-kb.git
git push -u origin main
```

---

### 4. اربط بـ Vercel

1. روح [vercel.com](https://vercel.com) وسجّل دخول بـ GitHub
2. اضغط **Add New Project**
3. اختار الـ repo اللي رفعته
4. قبل الـ Deploy، روح **Environment Variables** وأضف:
   - `ANTHROPIC_API_KEY` = مفتاحك من [console.anthropic.com](https://console.anthropic.com)
5. اضغط **Deploy**

---

## هيكل المشروع

```
tax-kb/
├── pages/
│   ├── index.js          ← الصفحة الرئيسية
│   ├── _app.js           ← إعدادات التطبيق
│   └── api/
│       └── search.js     ← API Route (المفتاح مخفي هنا)
├── lib/
│   └── kb.js             ← قاعدة البيانات + Fallback search
├── styles/
│   └── globals.css       ← الأنيميشن والـ RTL
├── .env.local.example    ← نموذج ملف المفتاح
├── .gitignore
├── next.config.js
└── package.json
```

---

## مميزات النظام

- ✅ بحث ذكي يفهم العامية المصرية والفصحى
- ✅ Fallback تلقائي لو الـ API وقفت
- ✅ المفتاح مخفي على السيرفر (مش في المتصفح)
- ✅ Dark / Light Mode
- ✅ RTL كامل
- ✅ Responsive (موبايل + لاب)
- ✅ نسخ وطباعة الإجابات
- ✅ سجل البحث
- ✅ أسئلة مقترحة
