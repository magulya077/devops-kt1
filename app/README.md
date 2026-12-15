# КТ 2: API сервиса онлайн-записи к врачу в Docker

Автор: Сулейманов Магомед, группа 3П3

Команды выполняются из папки `~/devops-kt1/app`.

## Сборка

```bash
docker build --progress=plain -t kt2-api .
```

## Запуск

```bash
docker run -d --name kt2 -p 8080:3000 --env-file config/app.env kt2-api
```

## Проверка

```bash
curl http://localhost:8080/health
curl http://localhost:8080/errors
curl http://localhost:8080/appointments
docker ps
docker logs kt2
docker exec kt2 ls -la config
docker run --rm kt2-api ./check.sh
```
