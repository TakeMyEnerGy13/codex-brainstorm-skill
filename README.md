# Codex Brainstorm

`codex-brainstorm` — skill для Codex, который помогает не начинать сложную разработку с кода, а сначала быстро собрать контекст, сравнить подходы, согласовать дизайн и подготовить execution-ready plan.

## Когда использовать

- Нужно спланировать нетривиальную feature/refactor.
- Требуется сравнить архитектурные варианты и trade-offs.
- Есть риск, что кодинг без уточнения требований приведет к неверной реализации.
- Нужно передать задачу другому Codex run с понятными шагами, проверками и contract snippets.

## Что усиливает skill

- Vertical slicing вместо задач по слоям вроде `repository -> service -> routes`.
- Per-task verification с точными командами и ожидаемым сигналом.
- Dependency graph для планов больше 4 задач.
- Assertion-level test plan: setup, action, asserts, mock targets.
- Явные contract snippets для data model, repository/store, service/use-case, routes/controllers и external providers.
- Проверку interactive/network/version-sensitive команд перед handoff.
- Chunked execution prompts для длинных реализаций.

## Установка

Скопируйте папку `codex-brainstorm` в директорию skills вашего Codex:

```powershell
Copy-Item -Recurse .\codex-brainstorm $env:USERPROFILE\.codex\skills\
```

После этого skill будет доступен как `$codex-brainstorm`.

## Структура

```text
codex-brainstorm/
  SKILL.md
  README.md
  agents/
    openai.yaml
```

## Основной файл

Вся логика skill находится в `SKILL.md`. Файл описывает workflow: task onboarding, scope triage, context pass, clarify, compare approaches, design approval, implementation plan, self-review и execution handoff.
