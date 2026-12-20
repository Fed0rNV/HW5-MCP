# Отчёт по ДЗ 5. Поиск аудитории клуба

Заявленная оценка — 8 баллов.

## 4. Готовый инструмент на localhost

Команды выполнялись из starter. Сначала запущена версия сервера с одним инструментом ping.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"clubs-client","version":"1.0"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:01 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
~~~

Сервер подтвердил версию протокола 2025-11-25.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 16:16:01 GMT
server: uvicorn
content-type: application/json
content-length: 0
~~~

Уведомление принято. Сервер вернул HTTP 202 с пустым телом.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/list","id":2}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:01 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
~~~

У ping в inputSchema нет обязательных параметров, поэтому в arguments передан пустой объект {}.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"ping","arguments":{}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:01 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
~~~

## 6. Поиск аудитории на localhost

В tools.py функция перебирает расписание и сравнивает club_id без изменения регистра. В server.py она зарегистрирована рядом с ping.

~~~console
$ .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
~~~

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"clubs-client","version":"1.0"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:02 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
~~~

Сервер подтвердил версию протокола 2025-11-25.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 16:16:02 GMT
server: uvicorn
content-type: application/json
content-length: 0
~~~

Уведомление принято. Сервер вернул HTTP 202 с пустым телом.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/list","id":2}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:02 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
~~~

По схеме lookup_club_room требуется строка club_id. Проверяю один идентификатор в двух регистрах.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:02 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
~~~

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:02 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
~~~

Для orbit получена аудитория Б-204. Для ORBIT совпадения нет, поэтому функция вернула «Клуб не найден». Оба вызова прошли без ошибки инструмента.

## 8. Контейнер Docker

Сервер запущен через Docker Desktop на локальном Mac. Внутри контейнера он слушает 0.0.0.0:8000. На Mac порт доступен только через 127.0.0.1:8000.

~~~dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN python -m pip install --no-cache-dir -r requirements.txt
COPY server.py tools.py schedule.json ./
EXPOSE 8000
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
~~~

~~~console
$ docker build -q -t clubs-hw5-19404 .
sha256:cd58390b55ac915159bb377f33505ca77046fcb0d2e0d219d8d9b2bf769258c5
~~~

~~~console
$ docker run --rm -d --name clubs-hw5-19404 -p 127.0.0.1:8000:8000 clubs-hw5-19404
b2932a73e2d8fa00db62ee320aaaf78060aed1c6ef2fde1caecf9ce01edd4cda
~~~

~~~console
$ docker ps --filter 'name=^/clubs-hw5-19404$'
CONTAINER ID   IMAGE             COMMAND                  CREATED        STATUS                  PORTS                      NAMES
b2932a73e2d8   clubs-hw5-19404   "python server.py --…"   1 second ago   Up Less than a second   127.0.0.1:8000->8000/tcp   clubs-hw5-19404
~~~

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"clubs-client","version":"1.0"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:29 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
~~~

Сервер подтвердил версию протокола 2025-11-25.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 16:16:29 GMT
server: uvicorn
content-type: application/json
content-length: 0
~~~

Уведомление принято. Сервер вернул HTTP 202 с пустым телом.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/list","id":2}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:29 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
~~~

По схеме lookup_club_room требуется строка club_id. Проверяю один идентификатор в двух регистрах.

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:29 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
~~~

~~~console
$ curl -sS -i --max-time 15 http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:16:29 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
~~~

~~~console
$ docker stop clubs-hw5-19404
clubs-hw5-19404
~~~

В контейнере список инструментов и результаты поиска совпали с локальными.
