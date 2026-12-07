# راهنمای مشارکت

## پیش‌نیاز
- Node.js ≥ 18
- npm ≥ 9

## راه‌اندازی

```bash
git clone <repo-url>
cd my-editor
npm install
npm run dev
```

## Branch

```
main          پایدار
develop       توسعهٔ جاری
feat/<name>   فیچر
fix/<name>    رفع باگ
docs/<name>   مستندات
```

## قبل از کامیت

```bash
npm run typecheck
npm run lint
npm run build
```

## Commit Message

فرمت: `<type>(<scope>): <subject>`

انواع: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`

مثال:
```
feat(editor): افزودن پشتیبانی از Python
fix(tabs): رفع باگ بسته‌شدن تب فعال
docs(agents): به‌روزرسانی قواعد CodeMirror
```

## PR
- از قالب `.github/PULL_REQUEST_TEMPLATE.md` استفاده کن
- به `develop` بزن، نه `main`
- حداقل یک بازبین لازم است

## قواعد کد
به `AGENTS.md` و `docs/03-conventions.md` مراجعه کن.
