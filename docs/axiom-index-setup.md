# Axiom для Rowan — индекс кода на dev-сервере

Документ описывает установку символьного индекса `ast-index-rowan` на dev-сервер Rowan и его
использование агентом Kilo при поиске, проверке и разработке. Индекс — только инструмент
разработки: на прод его ставить не нужно.

## Целевой dev-сервер

Конкретные адреса, логины и пути серверов в репозиторий не записываются: они задаются на
машине/сервере разработчика. В примерах ниже используется SSH-алиас `axiom` (или переменная
`ROWAN_INDEX_HOST`).

| Параметр | Значение |
|---|---|
| SSH-доступ | `ssh axiom` (алиас задаётся локально в `~/.ssh/config`; хост/логин — свои у каждого разработчика) |
| Корень проекта на сервере | `<путь к корню проекта>` (каталог с `Rowan/` и `mod/`) |
| Бинарник индекса | `/usr/local/bin/ast-index-rowan` |
| Конфиг | `/etc/axiom-rowan.env` |
| База SQLite | `/var/lib/axiom/rowan-index.db` |
| Cron | `/etc/cron.d/axiom-rowan` |
| Лог сборки | `/var/log/axiom-rowan-build.log` |

На dev-сервере нужен Python 3 со встроенным модулем `sqlite3`; отдельные пакеты не требуются.
Если на сервере уже установлены индексы других проектов, их файлы не затрагивать.

dev-копия Rowan на сервере синхронизируется с локальным клоном (например, через IDE
Deployment). Поэтому пути в индексе относительные и совпадают на сервере и в локальном клоне.

## Что это

`ast-index-rowan` — Python3-скрипт (только стандартная библиотека: `os.walk`, `re`, `hashlib`, `sqlite3`), который:

- обходит dev-копию проекта и индексирует `.php` (включая `.phtml`, `.inc`),
  `.js/.mjs/.cjs/.ts/.mts/.cts`, `.sql`, `.md`;
- пропускает `.git`, `node_modules`, `vendor`, `target`, `.idea`, `.vscode`, `cache`, `tmp`,
  `logs`, `dist`, `build`, `out`, `.cache`;
- разбирает символы: PHP — namespace/class/interface/trait/enum/function/method/const;
  JS — class/function/method; SQL — `CREATE TABLE`; MD — заголовки;
- складывает таблицы `files` (path, lang, sha1, mtime), `symbols`
  (kind, name, fqn, parent, line), `lines` (номера и текст строк) в SQLite;
- перестраивается инкрементально: перечитывает только файлы с изменившимся `sha1`, удаляет пропавшие файлы.

Команды:

```bash
ast-index-rowan search <query>     # символы и файлы по имени/FQN
ast-index-rowan outline <path>     # структура файла: классы/методы/константы по строкам
ast-index-rowan refs <symbol>      # все упоминания символа (файл:строка)
ast-index-rowan usages <symbol>    # упоминания, кроме определения
ast-index-rowan docs <query>       # поиск по markdown (AGENTS.md, skills, README)
ast-index-rowan status             # состояние индекса, root/db/generated_at
ast-index-rowan build              # перестроить сейчас (или cron */15)
```

Глобальные флаги: `--json` (машиночитаемый вывод), `--root <path>`, `--db <path>`.

## Конфигурация: откуда берутся пути

Скрипт не содержит зашитых путей сервера. Приоритет: флаг → переменная окружения → конфиг-файл → значение по умолчанию.

| Параметр | Флаг | Переменная | По умолчанию |
|---|---|---|---|
| Корень проекта | `--root <path>` | `ROWAN_ROOT` | автопоиск вверх от cwd: каталог с `Rowan/` и `mod/` |
| База индекса | `--db <path>` | `ROWAN_INDEX_DB` | `~/.local/state/axiom/rowan-index.db` (`$XDG_STATE_HOME`) |

Конфиг-файлы (`KEY=VALUE` по строке): `/etc/axiom-rowan.env`, затем `~/.config/axiom/rowan.env`. Для dev-сервера:

```ini
ROWAN_ROOT=<путь к корню проекта>
ROWAN_INDEX_DB=/var/lib/axiom/rowan-index.db
```

## Создание и установка на dev-сервере

Ниже — пошаговый сценарий для агента. Все изменения выполняются только на dev-сервере,
доступ к которому настроен через SSH-алиас `axiom` (или `$ROWAN_INDEX_HOST`).

### 1. Проверить доступ и окружение

```bash
ssh -o BatchMode=yes -o ConnectTimeout=5 axiom \
  "hostname; python3 -c 'import sqlite3,sys; print(sys.version.split()[0], sqlite3.sqlite_version)'"
```

Ожидается имя хоста, пользователь, Python 3.x и SQLite 3.x. Если SSH-алиаса `axiom` нет —
создать его в `~/.ssh/config` на машине разработчика:

```sshconfig
Host axiom
    HostName <адрес dev-сервера>
    User <логин>
```

### 2. Создать скрипт на сервере

Исходник лежит в репозитории: `.agents/scripts/ast-index-rowan`. Установить его на сервер в
`/usr/local/bin/ast-index-rowan`:

```bash
scp .agents/scripts/ast-index-rowan axiom:/usr/local/bin/ast-index-rowan
ssh axiom "chmod 0755 /usr/local/bin/ast-index-rowan && ast-index-rowan --help | head -5"
```

Альтернатива без `scp` — передать содержимое через `ssh axiom "cat > ..."` или установить
локально (`install -m 0755 .agents/scripts/ast-index-rowan /usr/local/bin/...`). Содержимое
должно быть в UTF-8 без BOM (BOM ломает shebang), с Unix-переводами строк (LF).

### 3. Задать конфиг сервера и каталог базы

```bash
ssh axiom "mkdir -p /var/lib/axiom && cat > /etc/axiom-rowan.env <<'EOF'
ROWAN_ROOT=<путь к корню проекта>
ROWAN_INDEX_DB=/var/lib/axiom/rowan-index.db
EOF
chmod 644 /etc/axiom-rowan.env"
```

### 4. Первый прогон и проверка

```bash
ssh axiom "ast-index-rowan build"
ssh axiom "ast-index-rowan status"
ssh axiom "ast-index-rowan search Kernel"
ssh axiom "ast-index-rowan outline Rowan/Sys/Kernel.php"
ssh axiom "ast-index-rowan refs startWorkerJob"
ssh axiom "ast-index-rowan docs 'php-development'"
```

`status` должен показать `root: <путь к корню проекта>`, путь к базе, `generated_at`, количество
файлов/символов/строк и разбивку по языкам/видам символов. Если `build` не находит файлы —
проверить `ROWAN_ROOT` (в каталоге должны быть `Rowan/` и `mod/`).

### 5. Автообновление каждые 15 минут

```bash
ssh axiom "cat > /etc/cron.d/axiom-rowan <<'EOF'
*/15 * * * * root /usr/local/bin/ast-index-rowan build >/var/log/axiom-rowan-build.log 2>&1
EOF
chmod 644 /etc/cron.d/axiom-rowan"
ssh axiom "systemctl is-active cron"
```

Cron запускает инкрементальную перестройку по `sha1`; при неизменных файлах она быстрая.

## Подключение агента на машине разработчика

1. Проверить доступ к индексу:

   ```bash
   ssh -o BatchMode=yes -o ConnectTimeout=5 axiom "ast-index-rowan status"
   ```

2. Хост задаётся на машине разработчика, а не в репозитории:
   - SSH-алиас `axiom` в `~/.ssh/config` (основной вариант);
   - или переменная окружения `ROWAN_INDEX_HOST=<user@host или ssh-alias>` для переопределения.

3. Использовать индекс в запросах:

   ```bash
   ssh axiom "ast-index-rowan search dispatch"
   ssh axiom "ast-index-rowan outline Rowan/Sys/Kernel.php"
   ssh axiom "ast-index-rowan refs Kernel::dispatch"
   ssh axiom "ast-index-rowan usages startWorkerJob"
   ssh axiom "ast-index-rowan docs 'worker job'"
   ssh axiom "ast-index-rowan search Row --json"
   ```

   Для парсинга результата агентом предпочтителен `--json`. Ключи SSH не коммитить в репозиторий.

### Локальный режим без SSH (опционально)

Если скрипт скопирован в репозиторий (например, `.agents/scripts/ast-index-rowan`) или взят с сервера:

```bash
scp axiom:/usr/local/bin/ast-index-rowan .agents/scripts/ast-index-rowan
python3 .agents/scripts/ast-index-rowan --root . --db ~/.local/state/axiom/rowan-index.db build
python3 .agents/scripts/ast-index-rowan --db ~/.local/state/axiom/rowan-index.db search dispatch
```

Из корня локального клона Rowan (`Rowan/` + `mod/`) корень определяется автоматически, индекс
всегда соответствует локальным правкам. Формат вывода и относительные пути те же.

## Как агенту использовать индекс

1. Сначала искать через индекс (`search`, `outline`, `refs`, `usages`, `docs`), а не полным `grep` по дереву.
2. Индекс — только указатель `path:line` + символ. Читать и править файл нужно в локальном клоне Rowan.
3. Если индекс ничего не нашёл или символ динамический — fallback на `grep`/`rg` по локальному клону.
4. Правки уезжают на dev-сервер синхронизацией и попадают в индекс при следующем `build`
   (cron `*/15`). Удалённый индекс может отставать: ориентироваться на имя символа, а не только
   на номер строки; при сомнении выполнить `ssh axiom "ast-index-rowan build"` и проверить
   `status` (`generated_at`).
5. Перед изменением контракта (метод, класс, событие, миграция) проверять `refs`/`usages`,
   чтобы найти всех потребителей в Rowan и модулях.

## Соответствие путей

Индекс хранит пути относительными от корня проекта:

- сервер: `<корень проекта на сервере>/<path>`;
- локально: `<локальный корень клона>/<path>`;
- пример: `Rowan/Sys/Kernel.php`, `Rowan/Classes/Common.php`, `mod/cron/Controller.php`.

## Ограничения и безопасность

- Статический анализ: не видит динамические вызовы (callbacks, DI, события/запросы между
  модулями, HTTP между репозиториями).
- Не заменяет проверку прав/архитектуры и тесты; только ускоряет навигацию по коду.
- В индекс попадают имена, строки кода и документация. Не индексировать секреты; `conf.ini`
  в индекс не входит (`.ini` не парсится), но его содержимое не выводить в запросах.
- IP, логины, ключи и пароли не коммитить в репозиторий; конкретные пути живут в
  `/etc/axiom-rowan.env` на сервере и `~/.ssh/config` на машине разработчика.
- Не удалять и не изменять конфиги, cron, бинарники и базы индексов других проектов на том же
  сервере — они относятся к другим проектам.

## Обновление скрипта

Исходник скрипта — `.agents/scripts/ast-index-rowan`. После его изменения повторить установку
на сервер (`scp .agents/scripts/ast-index-rowan axiom:/usr/local/bin/ast-index-rowan`,
`chmod 0755`) и выполнить `ssh axiom "ast-index-rowan build"`. При изменении формата таблиц
удалить базу (`/var/lib/axiom/rowan-index.db` и `-wal`/`-shm`) и собрать индекс заново.

## Чек-лист агента (создание с нуля)

- [ ] `ssh axiom` отвечает, Python 3 и `sqlite3` доступны.
- [ ] Скрипт из `.agents/scripts/ast-index-rowan` установлен в `/usr/local/bin/ast-index-rowan`
  (0755, UTF-8 без BOM) и `--help` работает.
- [ ] `/etc/axiom-rowan.env` содержит `ROWAN_ROOT` и `ROWAN_INDEX_DB`.
- [ ] `ast-index-rowan build` и `status` успешны; `search`/`outline`/`refs`/`docs` возвращают результаты.
- [ ] `/etc/cron.d/axiom-rowan` создан, `cron` активен.
- [ ] Агент может выполнять `ssh axiom "ast-index-rowan ..."` без пароля.
- [ ] Файлы индексов других проектов не затронуты.
