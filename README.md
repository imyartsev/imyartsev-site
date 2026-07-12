# imyartsev-site

Личная страница-визитка Ивана Ярцева.

- **Живёт по адресу:** https://imyartsev.ru
- **Тип:** статический сайт (один `index.html` + `assets/`)
- **Хостинг:** собственный сервер sophy (nginx), деплой из GitHub

## Как обновить

1. Правишь `index.html` локально.
2. Коммит и пуш:
   ```
   git add .
   git commit -m "Что изменил"
   git push
   ```
3. На сервере обновляешь через @sysadmin (из окна `infra/`):
   > @sysadmin обнови сайт imyartsev.ru — забери последнюю версию из main.

Он делает `git pull` в `/opt/apps/imyartsev-site/`. Для статики reload nginx не нужен.

## Структура

- `index.html` — вся страница (вёрстка + стили инлайн)
- `assets/ivan.jpg` — портрет
