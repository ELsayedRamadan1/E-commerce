# القلم - Elqalam v3

تطبيق تجارة إلكترونية لبيع الأدوات المكتبية مبني بـ Flutter + Supabase.

## المتطلبات
- Flutter SDK ^3.10.0
- حساب Supabase مع قاعدة بيانات مُعدّة

## التشغيل

```bash
flutter run \
  --dart-define=SUPABASE_URL=https://xxxx.supabase.co \
  --dart-define=SUPABASE_ANON_KEY=eyJhbGciOiJ...
```

## VS Code (launch.json)

```json
{
  "configurations": [
    {
      "name": "elqalam",
      "request": "launch",
      "type": "dart",
      "args": [
        "--dart-define=SUPABASE_URL=https://xxxx.supabase.co",
        "--dart-define=SUPABASE_ANON_KEY=eyJ..."
      ]
    }
  ]
}
```

## البنية

```
lib/
├── config/          # Service Locator (DI)
├── core/
│   ├── constants/   # AppConstants + validate()
│   ├── errors/      # Failures
│   └── themes/      # AppTheme (Material 3 + RTL)
├── data/
│   ├── datasources/ # Supabase queries
│   ├── models/      # JSON parsing
│   └── repositories/
├── domain/
│   ├── entities/    # Pure Dart entities
│   ├── repositories/# Abstract interfaces
│   └── usecases/    # Business logic
└── presentation/
    ├── blocs/       # AuthBloc, ProductBloc, CartBloc, OrderBloc
    ├── pages/       # Home, Cart, Orders, Profile, Login, ProductDetail
    └── widgets/     # ProductCard, CategoryChip
```

## جداول Supabase المطلوبة

```sql
-- profiles
create table profiles (
  id uuid primary key references auth.users,
  email text not null,
  name text,
  phone text,
  address text
);

-- categories
create table categories (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  image_url text
);

-- products
create table products (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  description text,
  price numeric not null,
  image_url text,
  category_id uuid references categories(id),
  stock int default 0,
  is_available boolean default true
);

-- cart_items
create table cart_items (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references profiles(id) on delete cascade,
  product_id uuid references products(id),
  quantity int not null default 1
);

-- orders
create table orders (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references profiles(id),
  items jsonb not null,
  total numeric not null,
  status text default 'pending',
  created_at timestamptz default now()
);
```

## التحديثات في v3

### إصلاحات
- ✅ `assert` → `throw StateError` يعمل في debug و release معاً
- ✅ RTL كامل للتطبيق
- ✅ إزالة `debugShowCheckedModeBanner`

### تحسينات UI
- ✅ Material 3 مع ألوان احترافية
- ✅ شريط بحث في الصفحة الرئيسية
- ✅ Chips فلترة مع حالة "مختار"
- ✅ Pull-to-refresh في كل الصفحات
- ✅ Sliver AppBar مع صورة المنتج
- ✅ Dismissible (سحب لحذف) في السلة
- ✅ تأكيد الطلب بـ Dialog
- ✅ Badge عدد المنتجات في السلة
- ✅ SnackBar مع زر "عرض السلة"
- ✅ صفحة الملف الشخصي مع إحصائيات
- ✅ Expandable cards في الطلبات
- ✅ تاريخ مُنسَّق بالعربية
- ✅ تأكيد تسجيل الخروج بـ Dialog
- ✅ أيقونات الحالات في الطلبات
- ✅ إغلاق رأسي فقط (portrait)
