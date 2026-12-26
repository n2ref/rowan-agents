---
name: php-development
description: "Разработка функций и архитектуры PHP-приложения Rowan: слои, модули, события, БД и миграции, CLI, воркеры, тестирование и проверка. Load when designing or implementing PHP features, modules or refactoring in this project."
---

# Разработка на PHP (Rowan)

## 1. Назначение и приоритеты

- Скил описывает архитектуру и процесс разработки в проекте Rowan. Правила стиля, типизации, безопасности и обработки ошибок — в `php-code-gen` (загружать перед правкой PHP-кода).
- Приоритет правил: явные соглашения модуля/файла > `php-code-gen` > общие принципы ниже.
- Rowan — собственный фреймворк на PHP >= 8.5 и PostgreSQL; из `illuminate/*` используются Eloquent, Query Builder, Schema, Cache, Translation (подключаются через `Rowan/vendor`). Это не Laravel-приложение: не привносить Laravel-паттерны (ServiceProvider, artisan, PSR-4 автозагрузку приложения) без необходимости.
- Принципы: SOLID и DRY в пределах задачи, минимальный дифф, обратная совместимость с существующими модулями, переиспользование ядра вместо дублирования, понятные имена и явные контракты.
- Перед изменениями изучить соседний код и контракты: `Rowan/Sys/Kernel.php`, `Rowan/Classes/Common.php`, `Rowan/Classes/Handler.php`, `Rowan/Classes/Db/TableAbstract.php`, модуль-образец `mod/cron`. Проверить `Rowan/composer.json`; не добавлять зависимость без необходимости.

## 2. Жизненный цикл запроса

- `public/index.php`: `Rowan\Sys\Kernel::init(conf.ini)` → конфиг (секция по `SERVER_NAME` или `--section`), vendor autoload, `Registry::set('config'|'translate')`; `auth()` — JWT из заголовка `Access-Token` или cookie `Core-Access-Token`, проверка сессии в БД и ACL роли; `dispatch()`.
- HTTP: `Kernel::dispatchHttp()` строит маршруты ядра (`/sys/...`, `/{module}/{section}`) и вызывает метод роута. Результат: `array` → JSON (`JSON_UNESCAPED_UNICODE`), `string`/скаляр → HTML, `Response` → как есть; исключения преобразуются в JSON-ошибку.
- CLI: `Kernel::dispatchCli()` разбирает опции (`--module`, `--method`, `--param`, `--install`, `--migrate`, `--migrate-all`, `--rollback`, `--limit`, `--file`, `--pretend` и др.) и вызывает `Rowan\Classes\Cli`, `Cli\Migration` или CLI-метод модуля; результат печатается в stdout.
- Модули: `mod/<name>` с `module.json`; активность проверяется по `core_modules` и кэшируется. Контроллер подключается из `mod/<name>/Controller.php` (namespace `Mod\<CamelName>`), `Tables`/`Models` — из `mod/<name>/Tables/` и `mod/<name>/Models/` через магические свойства `Common`.

## 3. Слои и ответственность

- `Tables\*` — доступ к данным (Eloquent): `$table`, `$casts`, события в `booted()`, выборки (`getRowById`, `getRowBy*`, `fetchAll`, `fetchRow`, `fetchCol`, `fetchPairs`, `find`). Только запросы к своей таблице, без бизнес-логики и HTTP-деталей.
- `Models\*` — бизнес-логика над таблицами (`$this->modAdmin->table*` или `$this->table*`); бросает доменные исключения (`HttpException`/`AppException`/`Exception`), не знает о `Request`/`Response`.
- `Classes\<Section>\Handler` — HTTP-слой секции: проверка метода/прав/версии, `Validator`, вызов Model/Table, возврат `Response` или массива. Валидация и ответ — здесь, SQL — в таблицах/моделях.
- `Classes\<Section>\View` — сборка UI (CoreUI/HTML) без запросов к БД.
- `Controller` — секции и маршруты (`Router` + `runRouterMethod()`), делегирует в `Handler`; в ядре маршруты живут в `Kernel::getHandlerResponse()`.
- `Cli` — консольные методы (`Rowan/Classes/Cli*`, `mod/<name>/Cli.php`); результат — строка, параметры — `array $params`.
- `Worker` — фоновые задачи (`startWorkerJob()` из `Common`), без вывода в HTTP-ответ.
- Не создавать параллельные слои и «репозитории» без необходимости: используем `Tables` + `Models`.

## 4. Модули

- Структура: `mod/<name>/module.json` (`name`, `version`, `title`, `sections`, `privileges`, `dependencies`), `Controller.php`, при необходимости `Cli.php`, `Worker.php`, `Events.php`, `Install/Install.php`, `Migrate/`, `Tables/`, `Models/`, `conf.ini`. Ориентир — `mod/cron`; каталоги вида `mod/module/v1.0.0` — устаревший пример, не копировать.
- `Controller` модуля наследует `Rowan\Classes\Common`; реализует `Rowan\Interfaces\Events` (`events(string $module, string $event, array $data): void`) и/или `Rowan\Interfaces\Answer` (`answer(string $module, string $request_name, array $data = []): mixed`) при необходимости; может иметь `init()`.
- Установка и обновление схемы — только через `Install/Install.php` и `Migrate/*.php` (Illuminate Schema, PostgreSQL); таблицы модуля — с префиксом `mod_<name>_`; модуль должен быть зарегистрирован в `core_modules`.
- Межмодульное взаимодействие — события (`$this->event($event_name, $data)`) и запросы (`$this->ask($request_name, $data, $callback)`), а не прямые вызовы классов другого модуля. Не ломать существующие имена событий и контракты.
- Namespace модуля — `Mod\<CamelName>`; не подключать его классы в обход `Common`/автозагрузки.

## 5. Данные, кэш, локализация

- БД: PostgreSQL; запросы — `$this->db` с биндингами `?`, Query Builder или Eloquent; транзакции — `beginTransaction()`/`commit()`/`rollback()`. Не выполнять запросы в цикле (N+1): выбирать пачками через `whereIn`/`fetchAll`.
- Миграции: формат файлов, CLI-флаги и требования к `up()`/`down()` описаны в `php-code-gen`; после изменения схемы обновлять и `down()`, проверять идемпотентность повторной установки/отката.
- Кэш: `$this->cache->test($key)`, `load($key)`, `save($key, $value, [$tags], $ttl)`; ключи с префиксом `rowan_*`; данные, зависящие от пользователя/роли, включать в ключ; сброс — по тегам; секреты не кэшировать.
- Конфиг: `conf.ini` (`system.*`), доступ `$this->config?->system?->...`; после `Kernel::init()` конфиг read-only; не хардкодить пути/секреты, использовать `system.root`/`system.tmp`.
- Локализация: `$this->_('Текст %s', [$param])`; переводы ядра — `Rowan/Lang/en.json` (RU→EN), модулей — через `Translate::addTranslation()`; новые строки добавлять вместе с переводом.
- Реестры и кэш в памяти: `Registry::set/get/has` (`config`, `translate`, `auth`, `db`), `Common::setStaticCache()/getStaticCache()` для переиспользуемых объектов; не плодить глобальные переменные.

## 6. Ошибки, ответы, логирование

- Контракт ошибок API: `Response::errorJson($http_code, $error_code, $error_message, $error_trace = null)` → JSON `{error_code, error_message[, error_trace]}`. Трейс отдавать только при `system.debug.on` или администратору (как в `Common::runRouterMethod()`).
- В Handler/Model бросать `HttpException($http_code, $message, $error_code)` для ошибок запроса/доступа, `AppException` — прикладные, `DbException` — БД. Не глотать исключения и не возвращать «пустой» успех.
- Логи: `$this->log->info/error($message, $context)` (Monolog) с контекстом, без паролей, токенов и персональных данных.
- Не смешивать `echo` с `Response`; не отдавать пользователю внутренние сообщения БД и трейсы.

## 7. Безопасность и права

- Авторизация: `$this->auth` (`getUserId()`, `getUserLogin()`, `isAdmin()`, `getRoleId()`, `getSessionId()`, `isAllowed($resource, $privilege)`). Ресурсы ACL — `<module>` и `<module>_<section>`; привилегии по умолчанию — `access`, `edit`, `delete` плюс `privileges` из `module.json`; ACL роли кэшируется (`rowan_acl_<role_id>`).
- Проверять права на каждое изменяющее действие, HTTP-метод (`checkHttpMethod()`) и версию изменяемой записи (`checkVersion()`), где это принято в проекте.
- Ввод: `Validator`/`validateFields()`, `clearData()`, явные касты; не доверять `$_GET`, `$_POST`, JSON-телу и заголовкам.
- Вывод: экранирование по контексту (`htmlspecialchars(..., ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')`); не собирать HTML из пользовательских данных конкатенацией.
- Секреты — только в `conf.ini`/окружении, не в коде и не в логах; пароли — `password_hash()` (Argon2id, см. `Tools`) / `password_verify()`.
- Аутентификация API — по токену; отдельного CSRF-механизма в ядре нет — не придумывать свой без необходимости, следовать существующим проверкам.

## 8. Производительность и надёжность

- Изменяющие операции с несколькими таблицами — в транзакции с `rollback` при ошибке.
- Тяжёлые операции — в CLI/воркер, а не в HTTP-запросе; учитывать кэш и статический кэш.
- Не делать запросов в цикле; использовать индексы, `limit` и выборку только нужных колонок.
- Схема и данные модуля должны переживать `--migrate --rollback` и повторную установку.

## 9. Тестирование и проверка

- Тесты — PHPUnit 13 (`require-dev` в `Rowan/composer.json`), каталог `Rowan/Tests`; примеры HTTP-тестов — `Rowan/Tests/api` с клиентом `ApiGateway` (Guzzle). Готового `phpunit.xml` в репозитории нет (только настройка IDE и скрипт `test:api` в `Rowan/composer.json`) — перед запуском уточнить/настроить конфигурацию, не выдумывать команду.
- Новый функционал покрывать тестами моделей/таблиц или API-тестами (при наличии стенда); Arrange–Act–Assert, изоляция от внешних сервисов, без зависимости от реальных данных.
- Минимальная проверка после правок: `php -l <файлы>`; миграции — на стенде (`--pretend`, затем реальный накат); CLI-команды — вручную. PHPStan/Psalm в проекте не настроены.
- При изменении контракта API, событий или схемы — проверить затронутые модули и обновить миграции/переводы.
