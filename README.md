# Интенсив «ИМПУЛЬС» — лендинг (Vercel)

Готовый однофайловый сайт. Развёртывание на Vercel занимает ~1 минуту.

## Быстрый старт
1) Создайте пустой репозиторий на GitHub, например `impulse-landing`.
2) Загрузите сюда файлы `index.html` и `vercel.json`.
3) Зайдите в Vercel → **Add New Project** → **Import Git Repository** → выберите этот репозиторий.
4) Framework preset: **Other**. Build Command: оставьте пустым. Output directory: `/`.
5) Нажмите **Deploy**.

После деплоя вы получите адрес вида `https://<project>.vercel.app`.

## Локальная проверка (не обязательно)
Дважды кликните по `index.html` — страница откроется в браузере. React и Tailwind подключены через CDN.

## Настройка
- В файле `index.html` в объекте `CONFIG` можно указать:
  - `startISO`: ISO-время старта, чтобы включить таймер (например, `2025-08-10T19:00:00+01:00`).
  - `logoUrl`: ссылку на SVG/PNG логотип на чёрном.
  - `telegramLink`, `whatsappLink` и т.д.
- `vercel.json` содержит правило переписывания всех путей на `index.html` (режим SPA).

## Домены
В Vercel → Project → Settings → Domains можно прикрепить свой домен. Vercel подскажет DNS-записи.

Удачного запуска!