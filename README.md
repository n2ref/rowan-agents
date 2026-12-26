# rowan-agents

Навыки (skills) для AI-агентов, работающих с проектом Rowan. Подключаются через `AGENTS.md` в корне репозитория.

## Skills

- `skills/php-code-gen/SKILL.md` — базовый стиль и правила PHP-кода: типизация, безопасность, ошибки, БД, миграции, проверка.
- `skills/php-development/SKILL.md` — архитектура и разработка: жизненный цикл запроса, слои, модули, события, кэш, тестирование.
- `skills/js-code-gen/SKILL.md` — клиентский JavaScript (`public/core`): ES-модули, DOM, `fetch`, стиль и сборка.
- `skills/rowan-index/SKILL.md` — поиск по коду через символьный индекс `ast-index-rowan` на dev-сервере (SSH).

## Использование

- Перед правкой файла загрузить профильный skill: PHP — `php-code-gen` (+ `php-development` для архитектуры), JS — `js-code-gen`.
- В skills держать только проверенные факты о проекте, актуальные команды и примеры; при изменении структуры или команд проекта обновлять затронутые skills.
- Перед каждым `SKILL.md` — YAML frontmatter с полями `name` и `description`; `description` должен содержать условие загрузки (например, «ALWAYS load when…»).
- Кодировка: UTF-8 без BOM.
