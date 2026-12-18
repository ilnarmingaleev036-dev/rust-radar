# RUSTRADAR

Мониторинг Rust-серверов: онлайн и вайпы. Node.js 22+, без зависимостей.

## Локальный запуск
    node server.js        # http://127.0.0.1:3000

## Переменные окружения
- STEAM_API_KEY — ключ Steam Web API (бесплатно: steamcommunity.com/dev/apikey), обязателен
- PORT — порт (хостинг обычно задаёт сам)
- HOST — 127.0.0.1 локально, 0.0.0.0 на хостинге
- TRUST_PROXY=1 — если сайт стоит за прокси хостинга (нужно для лимитов по IP и редиректа на HTTPS)
- TRUST_PROXY_HOPS — сколько прокси стоит перед сайтом (по умолчанию 1). Если лимит срабатывает у всех сразу, поставь 2

## Деплой на Render (бесплатно)
1. Создай репозиторий на GitHub и залей туда содержимое этой папки.
2. render.com -> New -> Blueprint (или Web Service) -> выбери репозиторий.
3. Render сам прочитает render.yaml. Нажми Deploy.
4. Через пару минут сайт будет на https://rustradar.onrender.com (адрес покажет Render).

Бесплатный план засыпает после простоя, первый заход после паузы грузится дольше.


## Подключение GitHub Pages к API

GitHub Pages публикует только статические файлы из `public/`, поэтому маршрут `/api/servers` не может работать на домене Pages сам по себе.

1. Создай Web Service в Render из этого репозитория через Blueprint. Render прочитает `render.yaml`.
2. В Render добавь секрет `STEAM_API_KEY` со своим ключом Steam Web API. Не добавляй ключ в GitHub или HTML.
3. Дождись успешного деплоя и проверь адрес сервиса: открой `https://ТВОЙ-СЕРВИС.onrender.com/healthz`. Должен вернуться JSON `{"ok":true}`.
4. Проверь `https://ТВОЙ-СЕРВИС.onrender.com/api/servers?size=5`. Ответ должен содержать массив `servers`.
5. Скопируй реальный URL сервиса Render в атрибут `content` у `<meta name="api-base">` в `public/index.html`, например `content="https://твой-сервис.onrender.com"`, и отправь изменение в GitHub.

Backend разрешает CORS только для GitHub Pages домена проекта. При необходимости список можно переопределить переменной Render `CORS_ORIGINS` (через запятую).

Пока API URL не задан, интерфейс честно показывает статус OFFLINE и не подменяет отсутствие данных нулями. Это ожидаемо: live-данные не появятся до настройки Render и Steam API key.
