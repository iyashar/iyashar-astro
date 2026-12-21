---
title: "ماتریس راست‌به‌چپ (RTL Matrix) حرفه‌ای برای Power BI و PBIRS"
description: "معرفی RTL Matrix by iYashar نسخه 1.1.3 با سلسله‌مراتب کامل، چیدمان Stepped/Tabular، قالب‌بندی شرطی و مجازی‌سازی سطرها."
pubDate: 2026-12-21
category: "Power BI"
lang: "fa"
translationKey: "rtl-matrix"
draft: false
---

**RTL Matrix by iYashar** (نسخه `1.1.3.0`) یک ویژوال ماتریس حرفه‌ای و پرسرعت برای **Power BI** با پشتیبانی کامل از جهت **راست‌به‌چپ (RTL)** و **چپ‌به‌راست (LTR)** است. این ویژوال در دو بسته مجزا برای **Power BI Desktop/Service** (`API 5.11.0`) و **Power BI Report Server / PBIRS** (`API 4.7.0`) ارائه می‌شود.

## ویژگی‌های کلیدی

- **سلسله‌مراتب و چیدمان کامل:** پشتیبانی از حداکثر ۱۰ فیلد در سطر، ۶ فیلد در ستون و ۲۰ Measure، باز و بسته کردن گره‌ها با `+/-`، کنترل‌های Drill-down/Drill-up، چیدمان **Stepped** و **Tabular** (با Repeat Row Headers) و گزینه **Switch Values to Rows**.
- **جمع‌های فرعی و کلی:** کنترل مستقل جمع‌های سطر و ستون در سطح هر لِوِل، انتخاب موقعیت (`Bottom` یا `Top`) و شخصی‌سازی عنوان و رنگ جمع‌ها.
- **قالب‌بندی شرطی داخلی (به ازای هر Measure):** شامل `Background Color Scale`، `Font Color Scale`، **Data Bars** راست‌به‌چپ (با خط مبنای صفر برای اعداد منفی) و ۵ مجموعه آیکن SVG (فلش، چراغ راهنما، دایره، اشکال و نمادها).
- **۲۰ فونت استاندارد و فارسی:** شامل ۱۱ فونت مایکروسافت/Power BI و ۹ فونت فارسی (`Vazirmatn`، `IRANSans`، `IRANYekan`، `B Yekan`، `B Nazanin`، `Sahel`، `Shabnam`، `Samim` و `Estedad`).
- **عملکرد بالا و امکانات تعاملی:** Cross-Filtering (با `Ctrl`)، منوی کلیک راست، Tooltip معمولی و Report-Page، مرتب‌سازی سلسله‌مراتبی، تغییر عرض ستون، لینک وب/تصویر، **Lazy Loading** و **Row Virtualization** برای ماتریس‌های بالای ۴۰۰ سطر.
- **امکانات منطقه‌ای اختیاری (پیش‌فرض خاموش):** جست‌وجوی سریع، تبدیل تاریخ میلادی واقعی (`Date`/`DateTime`) به شمسی و تبدیل اعداد به ارقام فارسی (`۱۲۳`).

## محدودیت‌های شناخته‌شده

1. دیالوگ `fx` بومی Power BI در API ماتریس‌های سفارشی در دسترس نیست؛ برای قالب‌بندی شرطی از کارت داخلی **Specific Value Formatting** استفاده کنید.
2. تبدیل تاریخ شمسی فقط روی فیلدهای واقعی `Date`/`DateTime` اعمال می‌شود.

## لینک‌های مرتبط

- **دانلود مستقیم:** [صفحه ابزارهای Power BI](/tools)
- **مخزن گیت‌هاب:** [RTL-PowerBI-Matirx](https://github.com/iyashar/RTL-PowerBI-Matirx)
