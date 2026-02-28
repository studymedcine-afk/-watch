# الجمعية العراقية لهواة الساعات

## Iraqi Watch Enthusiasts Association

منصة رسمية لعرض الساعات الأصلية الفاخرة - منصة احترافية متعددة التجار

---

## 🚀 المميزات

- **🏠 صفحة رئيسية فاخرة** - تصميم أنيق يعكس قيمة الساعات الفاخرة
- **🔐 نظام مصادقة** - تسجيل دخول آمن للتجار المعتمدين
- **📊 لوحة تحكم التاجر** - إدارة كاملة للساعات المعروضة
- **➕ إضافة ساعات** - نموذج شامل لإضافة تفاصيل الساعة
- **⌚ عرض الساعات** - تصفح مع خيارات تصفية متقدمة
- **🔍 تفاصيل الساعة** - صفحة تفاصيل كاملة مع فيديوهات
- **👥 صفحة التجار** - عرض معلومات التجار المعتمدين
- **📱 تصميم متجاوب** - يعمل على جميع الأجهزة
- **⚡ تحديثات فورية** - Realtime مع Supabase

---

## 🛠️ التقنيات المستخدمة

- **Next.js 14** - إطار عمل React المتقدم
- **TypeScript** - لغة برمجة آمنة
- **Tailwind CSS** - إطار عمل CSS
- **Supabase** - قاعدة بيانات ومصادقة وتخزين
- **Lucide React** - أيقونات حديثة

---

## 📁 هيكل المشروع

```
iraqi-watch-association/
├── app/
│   ├── actions.ts              # Server Actions
│   ├── globals.css             # الأنماط العامة
│   ├── layout.tsx              # التخطيط الرئيسي
│   ├── page.tsx                # الصفحة الرئيسية
│   ├── login/page.tsx          # صفحة تسجيل الدخول
│   ├── dashboard/page.tsx      # لوحة تحكم التاجر
│   ├── dashboard/watches/new/  # إضافة ساعة جديدة
│   ├── watches/page.tsx        # قائمة الساعات
│   ├── watches/[id]/page.tsx   # تفاصيل الساعة
│   └── traders/page.tsx        # صفحة التجار
├── components/
│   └── Navigation.tsx          # شريط التنقل
├── hooks/
│   └── useRealtime.ts          # Realtime hooks
├── lib/
│   ├── supabase.ts             # إعدادات Supabase
│   └── schema.sql              # هيكل قاعدة البيانات
├── types/
│   └── index.ts                # أنواع TypeScript
├── middleware.ts               # Middleware للمصادقة
├── tailwind.config.ts          # إعدادات Tailwind
├── postcss.config.js           # إعدادات PostCSS
├── tsconfig.json               # إعدادات TypeScript
├── package.json                # تبعيات المشروع
└── .env.local                  # متغيرات البيئة
```

---

## ⚙️ الإعداد

### 1. تثبيت التبعيات

```bash
npm install
```

### 2. إعداد Supabase

1. أنشئ مشروع جديد في [Supabase](https://supabase.com)
2. انسخ `Project URL` و `Anon Key`
3. أضفهم في ملف `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
NEXT_PUBLIC_APP_URL=http://localhost:3000
ADMIN_EMAIL=admin@iraqiwatches.com
```

### 3. إنشاء الجداول

افتح SQL Editor في Supabase ونفذ محتوى `lib/schema.sql`

### 4. إنشاء Storage Buckets

- `watch-images` - لتخزين صور الساعات
- `watch-videos` - لتخزين فيديوهات الساعات

### 5. تشغيل المشروع

```bash
npm run dev
```

افتح [http://localhost:3000](http://localhost:3000)

---

## 🔐 إعداد التجار

1. أنشئ مستخدمين في Supabase Authentication
2. أضف بياناتهم في جدول `traders`:

```sql
INSERT INTO traders (id, name, email, role, phone, whatsapp, facebook, instagram, tiktok)
VALUES (
  'uuid-from-auth',
  'اسم التاجر',
  'email@example.com',
  'trader',
  '+964...',
  '+964...',
  'https://facebook.com/...',
  'https://instagram.com/...',
  'https://tiktok.com/@...'
);
```

---

## 📱 الصفحات

| الصفحة | الوصف |
|--------|-------|
| `/` | الصفحة الرئيسية |
| `/watches` | قائمة الساعات مع تصفية |
| `/watches/[id]` | تفاصيل الساعة |
| `/traders` | قائمة التجار |
| `/login` | تسجيل دخول التجار |
| `/dashboard` | لوحة تحكم التاجر |
| `/dashboard/watches/new` | إضافة ساعة جديدة |

---

## 🎨 نظام الألوان

| اللون | الكود | الاستخدام |
|-------|-------|-----------|
| كريمي | `#FAF8F5` | خلفية رئيسية |
| بيج | `#F5F1EB` | خلفية ثانوية |
| ذهبي | `#C9A962` | أزرار وعناصر بارزة |
| ذهبي فاتح | `#D4B87A` | تأثيرات hover |
| داكن | `#1A1A1A` | النصوص الرئيسية |
| رمادي | `#6B6B6B` | النصوص الثانوية |

---

## 📞 التواصل

للاستفسارات والدعم:
- واتساب: +964...
- فيسبوك: [الجمعية العراقية لهواة الساعات]
- إنستغرام: [@iraqiwatches]

---

## 📄 الترخيص

جميع الحقوق محفوظة © 2024 الجمعية العراقية لهواة الساعات
