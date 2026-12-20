# ДЗ 5. Поиск аудитории клуба

[Отчёт с командами и результатами](report.md) · [Исходный код](starter/) · [Dockerfile](starter/Dockerfile)

Сервер поддерживает два инструмента MCP. `ping` возвращает `pong`. Функция `lookup_club_room` ищет клуб по точному идентификатору в [расписании](starter/schedule.json). Для `orbit` она возвращает «Б-204», для `ORBIT` — «Клуб не найден».

## Запуск в Docker

```bash
cd starter
docker build -t hw5-mcp .
docker run --rm -p 127.0.0.1:8000:8000 hw5-mcp
```

Адрес MCP — `http://127.0.0.1:8000/mcp`. Проверка доступности — `curl http://127.0.0.1:8000/healthz`.

## Тесты из корня репозитория

```bash
cd starter
python3.14 -m unittest discover -s tests -v
```
