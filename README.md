# TALKO Repair — сайт компанії з ремонту квартир

Готовий React/Vite сайт для Vercel з формою заявки та опційною відправкою в Telegram.

## Локальний запуск

```bash
npm install
npm run dev
```

## Збірка

```bash
npm run build
```

Vite створить production-збірку в папці `dist`.

## Публікація на Vercel через GitHub

1. Створіть новий репозиторій на GitHub.
2. Завантажте всі файли з цієї папки в репозиторій.
3. У Vercel натисніть **Add New → Project**.
4. Оберіть GitHub-репозиторій.
5. Framework Preset: **Vite**.
6. Build Command: `npm run build`.
7. Output Directory: `dist`.
8. Натисніть **Deploy**.

## Telegram-заявки

Щоб заявки приходили в Telegram:

1. Створіть бота через `@BotFather`.
2. Отримайте `TELEGRAM_BOT_TOKEN`.
3. Дізнайтесь `TELEGRAM_CHAT_ID`.
4. У Vercel відкрийте Project → Settings → Environment Variables.
5. Додайте:
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_CHAT_ID`
6. Зробіть redeploy.

## Що замінити перед запуском

У файлі `src/main.jsx` змініть блок `COMPANY`:

```js
const COMPANY = {
  name: "Назва компанії",
  city: "Місто",
  phone: "+38...",
  email: "email@example.com",
};
```

Також замініть блоки портфоліо на реальні фото та кейси.
