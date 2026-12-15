# КТ 2. Docker и API записи к врачу

Код и [команды сборки, запуска и проверки](app/README.md) находятся в папке `app`. API отвечает на `GET /health`, `GET /errors` и `GET /appointments`.

Для запуска разместите проект по пути `~/devops-kt1`. В папке `app/config` восстановите локальный `app.env` из КТ 1 и задайте ему права `600`. Для этого задания нужны `APP_PORT=3000` и `APP_ENV=production`. Файл исключён из Git и контекста сборки Docker.
