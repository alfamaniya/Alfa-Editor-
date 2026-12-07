# دستورالعمل‌های Claude

قبل از هر تغییر بخوان: `AGENTS.md`، `ARCHITECTURE.md`، `docs/01-stack.md`.

## نکات مخصوص

### CodeMirror
- برای تغییر زبان از `Compartment` استفاده کن، نه بازسازی ادیتور
- هر زبان جدید در `languageRegistry` ثبت شود
- در `useEffect` یک‌بار بساز، در cleanup `view.destroy()` کن

### GrapesJS
- فقط در `VisualEditorPage` و با lazy import
- init در `useEffect`، با cleanup کامل
- برای خواندن/نوشتن HTML از API خود GrapesJS استفاده کن

### State
- Zustand، بدون middleware اضافه مگر `persist`
- state صفحه در store همان صفحه، نه سراسری
- selectors با `useShallow` برای چند مقدار

### روتینگ
- صفحات با `React.lazy` lazy-load شوند
- همهٔ routeها زیر `AppLayout`
- مسیر نامعتبر → redirect به `/`

## کارهایی که نکن
- ❌ `class` component
- ❌ `useEffect` برای محاسبات مشتق‌شده (از `useMemo`)
- ❌ کامیت `node_modules` یا `dist`
- ❌ خاموش کردن `strict` در `tsconfig`

## اگر مطمئن نیستی
به جای حدس، در تسک مربوطه در `tasks/` کامنت بگذار یا PR را Draft باز کن.
