---
type: project
project: Минимальный coding-агент
work: Свои проекты
role: backend developer/AI developer
stack:
  - Python
  - Git
  - LLM
tags:
  - project
---
# Описание
Минимальный coding-агент, написанный с нуля без агентных фреймворков. Учебный проект: цель - разобраться в механике tool calling изнутри.

## Что реализовано
Агентный цикл: system prompt → вызов LLM → исполнение инструментов → возврат результата в историю.
Инструменты с JSON-схемами: bash (subprocess, таймаут 120 с), web_search (ddgs), system_os.
Лимит шагов max_steps против зацикливания, выход по отсутствию tool_calls.
Подтверждение человеком перед каждым вызовом инструмента (human-in-the-loop).
Ошибки инструмента возвращаются модели как результат, цикл не падает.
Локальная LLM через OpenAI-совместимый endpoint, ключи в .env.

# Код: [Simple agent](https://github.com/DaVinci113/simple_agent)
