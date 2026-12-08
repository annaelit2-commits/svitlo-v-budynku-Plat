# Світло в будинку
Браузерна гра (HTML + CSS + JS, один файл). Сайт лежить у `public/`.

## Деплой
1. GitHub: створи репозиторій і запуш цю папку (гілка `main`).
2. Cloudflare Pages: Create → Pages → Connect to Git → обери репозиторій.
   Build command — порожньо, Output directory — `public`.
   (Або використай `.github/workflows/deploy.yml` і додай секрети `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.)
3. Якщо адреса не `svitlo-v-budynku.pages.dev` — заміни її в `og:image` у `public/index.html`.
