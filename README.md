# Давид Агасян — Frontend / AI-разработчик

React / TypeScript + LLM-инженерия: RAG, агенты, MCP.

**Основные проекты** — [rag-chat](https://github.com/Hakkee94/rag-chat): чат с ответами по вашим документам, и [telegram-chat](https://github.com/Hakkee94/telegram-chat): веб-клиент Telegram с ИИ-резюме переписки.

Четыре связанных проекта образуют одну систему — базу знаний, к которой можно обращаться тремя способами: через веб-чат, через MCP-инструмент в Claude Desktop или Cursor и через Python-агента с вызовом инструментов.

Пятый проект — отдельное приложение: AI Flashcards превращает конспект во флеш-карточки силами локальной модели.

## Проекты

| Проект | Что внутри |
|---|---|
| [rag-chat](https://github.com/Hakkee94/rag-chat) | RAG-чат на Next.js 16: чанкование, эмбеддинги, векторный поиск, SSE-стриминг ответов со ссылками на источники. 54 теста, CI |
| [telegram-chat](https://github.com/Hakkee94/telegram-chat) · [демо](https://hakkee94.github.io/telegram-chat/) | Веб-клиент Telegram: React 19, серверный прокси GREEN-API с белым списком адресов, AI-резюме переписки, демо-режим без регистрации. 24 теста, CI |
| [rag-mcp](https://github.com/Hakkee94/rag-mcp) | MCP-сервер: та же база знаний как инструмент для Claude Desktop и Cursor. TypeScript, @modelcontextprotocol/sdk |
| [rag-agent](https://github.com/Hakkee94/rag-agent) | Python-агент с вызовом инструментов: FastAPI, SSE, цикл агента с нуля. pytest, ruff, CI |
| [ai-flashcards](https://github.com/Hakkee94/ai-flashcards) | Флеш-карточки из конспекта: Next.js 16, React 19, локальная модель через Ollama, занятие с переворотом карточек и повтором сложного. 11 тестов, CI |

В каждом проекте — тесты и CI на каждый коммит.

## Контакты

Telegram: [@Dave994](https://t.me/Dave994) · Email: agasyandavid94@gmail.com · [Резюме](https://github.com/Hakkee94/Hakkee94#resume)
