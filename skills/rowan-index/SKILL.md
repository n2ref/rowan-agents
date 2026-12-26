---
name: rowan-index
description: "ОБЯЗАТЕЛЬНО загрузи перед любым поиском по коду, проверкой или разработкой Rowan — используй символьный индекс ast-index-rowan на dev-сервере по SSH (search, outline, refs, usages, docs) вместо полного grep. Полная инструкция: .agents/docs/axiom-index-setup.md."
---

# rowan-index — символьный индекс Rowan

Индекс установлен на dev-сервере (`ast-index-rowan`), доступен по SSH и обновляется cron `*/15`.
Исходник: `.agents/scripts/ast-index-rowan`. Полная инструкция по установке и использованию:
`.agents/docs/axiom-index-setup.md`.

## Хост

- Использовать `$ROWAN_INDEX_HOST`, если задан, иначе SSH-алиас `axiom`.
- Адреса и логины в репозитории не хранить.
- Проверить доступ: `ssh -o BatchMode=yes -o ConnectTimeout=5 axiom "ast-index-rowan status"`.

## Команды

```bash
ast-index-rowan search <query>     # символы и файлы по имени/FQN
ast-index-rowan outline <path>     # классы/методы/константы файла по строкам
ast-index-rowan refs <symbol>      # все упоминания символа
ast-index-rowan usages <symbol>    # упоминания, кроме определения
ast-index-rowan docs <query>       # поиск по markdown (AGENTS.md, skills, README)
ast-index-rowan status             # состояние индекса, generated_at
ast-index-rowan build              # перестроить сейчас
```

В удалённом режиме: `ssh axiom "ast-index-rowan search Kernel"`.
Для разбора агентом добавлять `--json`.
Пути в выдаче относительные от корня проекта (`Rowan/...`, `mod/...`).

## Правила

1. Сначала искать через индекс: `search`, `outline`, `refs`, `usages`, `docs`.
2. Индекс — только указатель `path:line` + символ. Читать и править файл в локальном клоне.
3. Если индекс не помог или символ динамический — fallback на `grep`/`rg` по локальному клону.
4. Перед изменением контракта проверять `refs`/`usages`, чтобы найти потребителей в модулях.
5. Правки попадают в индекс после `build` (cron `*/15`). Если индекс мог отставать —
   выполнить `ssh axiom "ast-index-rowan build"` и проверить `status` (`generated_at`).
6. Если доступа к серверу нет — работать через `grep`/`rg`, не создавать локальных
   копий индекса без необходимости.
7. Не изменять конфиги, cron, бинарники и базы индексов других проектов на сервере.

## Ограничения

- Статический анализ: не видит динамические вызовы (callbacks, DI, события/запросы между
  модулями).
- В индекс попадают строки кода и документации; секреты не индексировать и не выводить.
