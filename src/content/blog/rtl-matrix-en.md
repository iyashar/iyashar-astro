---
title: "RTL Matrix Custom Visual for Power BI (API 5.11 & PBIRS 4.7)"
description: "High-performance RTL/LTR Matrix visual (v1.1.3) with full hierarchies, Stepped/Tabular layouts, built-in conditional formatting, and virtualization."
pubDate: 2026-12-21
category: "Power BI"
lang: "en"
translationKey: "rtl-matrix"
draft: false
---

**RTL Matrix by iYashar** (`v1.1.3.0`) is a high-performance **Right-to-Left (RTL) & Left-to-Right (LTR) Matrix custom visual for Power BI**, built to deliver the familiar Microsoft Matrix experience with native RTL reading flow. Dedicated packages are provided for **Power BI Desktop/Service** (`API 5.11.0`) and **PBIRS** (`API 4.7.0`).

## Key Features

- **Full Hierarchies & Layouts:** Up to 10 Rows, 6 Columns, and 20 Measures; interactive `+/-` expand/collapse, native drill-down/drill-up, **Stepped** and **Tabular** layouts (with Repeat Row Headers), and **Switch Values to Rows**.
- **Subtotals & Grand Totals:** Independent Row/Column subtotals with per-level toggles, configurable position (`Bottom` or `Top`), and custom labels and colors.
- **Built-in Per-Measure Conditional Formatting:** `Background Color Scale`, `Font Color Scale`, RTL-aware **Data Bars** (zero-baseline for negatives), and 5 crisp SVG icon sets across `Entire Matrix`, `Per Column`, or `Per Row` scopes.
- **7 Style Presets & 20 Fonts:** Includes standard Microsoft fonts plus 9 Persian webfonts (`Vazirmatn`, `IRANSans`, `IRANYekan`, `B Yekan`, `B Nazanin`, `Sahel`, `Shabnam`, `Samim`, `Estedad`).
- **Interactivity & Scale:** Cross-filtering, context menu, Report-Page Tooltips, hierarchy-preserving sorting, manual RTL-aware resizing, sticky headers, lazy loading, and automatic **Row Virtualization** (> 400 rows).
- **Optional Regional Extras:** Quick search bar, Gregorian-to-Shamsi date conversion (for real `Date`/`DateTime` columns), and Persian digits (`۱۲۳`).

## Known Limitations

1. Native Power BI `fx` conditional formatting dialogs are not exposed by the custom-visual matrix API; use the built-in **Specific Value Formatting** card instead.
2. Shamsi date conversion applies only to real `Date`/`DateTime` values, not split text hierarchy columns.

## Links

- **Direct Download:** [Power BI Tools](/tools)
- **GitHub Repository:** [RTL-PowerBI-Matirx](https://github.com/iyashar/RTL-PowerBI-Matirx)
