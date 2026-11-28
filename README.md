# Давид Агасян — Frontend / AI-разработчик

React / TypeScript + LLM-инженерия: RAG, агенты, MCP.

Четыре связанных проекта образуют одну систему — базу знаний, к которой можно обращаться тремя способами: через веб-чат, через MCP-инструмент в Claude/ZCode и через Python-агента с вызовом инструментов.

## Проекты

| Проект | Что внутри |
|---|---|
| [rag-chat](https://github.com/Hakkee94/rag-chat) | RAG-чат на Next.js 16: чанкование, эмбеддинги, векторный поиск, SSE-стриминг ответов со ссылками на источники. 39 тестов, CI |
| [rag-mcp](https://github.com/Hakkee94/rag-mcp) | MCP-сервер: та же база знаний как инструмент для Claude Desktop и ZCode. TypeScript, @modelcontextprotocol/sdk |
| [rag-agent](https://github.com/Hakkee94/rag-agent) | Python-агент с вызовом инструментов: FastAPI, SSE, цикл агента с нуля. pytest, ruff, CI |
| [telegram-chat](https://github.com/Hakkee94/telegram-chat) | Веб-клиент Telegram: React 19, SSRF-защищённый серверный прокси GREEN-API, AI-резюме переписки |

Все проекты: тесты на каждую ступень, CI на каждый коммит, честные README.

## Как я работаю

Код пишет AI-агент — я проектирую архитектуру, направляю итерациями и проверяю результат через тесты и CI. Такой процесс виден в истории коммитов каждого репозитория: маленькие шаги, каждый с зелёным CI.

## Контакты

Telegram: [@Dave994](https://t.me/Dave994) · Email: agasyandavid94@gmail.com · [Резюме](https://github.com/Hakkee94/Hakkee94#resume)
