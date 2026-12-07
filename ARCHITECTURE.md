# معماری

## چیدمان

```
┌─────────────────────────────────────────┐
│              Header                     │
├─────────┬─────────────────┬─────────────┤
│  Left   │   Main Area     │    Right    │
│ Sidebar │   (Outlet)      │   Sidebar   │
├─────────┴─────────────────┴─────────────┤
│              Footer                     │
└─────────────────────────────────────────┘
```

layout ثابت است؛ فقط `Main Area` با تغییر route عوض می‌شود.

## لایه‌ها

1. **Presentation** — `components/`، `pages/`، `layouts/`
2. **State** — `store/` (Zustand)
3. **Domain** — `languages/`، `utils/`
4. **Types** — `types/`

## جریان داده

```
User Action → Component → Store Action → State Update → Re-render
```

کامپوننت‌ها با store حرف می‌زنند، نه مستقیم با هم.

## تصمیم‌های کلیدی

| تصمیم | انتخاب | دلیل | جایگزین‌ها |
|---|---|---|---|
| فریم‌ورک | React | اکوسیستم، انعطاف | Vue، Svelte |
| ادیتور | CodeMirror 6 | سبک، ماژولار | Monaco، Ace |
| بصری | GrapesJS | بارگذاری HTML موجود | Craft.js، Puck |
| State | Zustand | ساده | Redux، Jotai |
| Build | Vite | سرعت | Webpack |
| Routing | React Router 6 | استاندارد | TanStack |

## نقاط توسعه

| افزودن | فایل‌های درگیر |
|---|---|
| زبان جدید | `src/languages/index.ts`، `src/types/index.ts` |
| صفحهٔ جدید | `src/pages/`، `src/router/index.tsx` |
| پنل جدید | `src/layouts/AppLayout.tsx`، `src/index.css` |
| قابلیت بصری | `src/components/visual/VisualEditor.tsx` |
