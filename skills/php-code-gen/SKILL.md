---
name: php-code-gen
description: "Написание, изменение и рефакторинг кода на PHP в проекте Rowan: стиль, типизация, безопасность, обработка ошибок, БД, миграции и проверка. ALWAYS load when writing, editing or reviewing any PHP file."
---

# Навык: Генерация кода на PHP

## 1. Контекст проекта и рабочий процесс

- Rowan — собственный PHP-фреймворк (не Laravel-приложение, хотя используются пакеты `illuminate/*`). Требования: PHP `>= 8.5`, PostgreSQL (`pdo_pgsql`), см. `Rowan/composer.json`.
- Точка входа: `public/index.php` → `Rowan\Sys\Kernel` (`init()` → `auth()` → `dispatch()`); поддерживаются HTTP и CLI.
- Раскладка:
    - `Rowan/Classes` — ядро (`System`, `Common`, `Db`, `Handler`, `Request`, `Response`, `Router`, `Validator`, `Table`, `Cache`, `Log`, `Config`, `Translate` и др.);
    - `Rowan/Sys` — `Kernel`, `Handler`, `Auth`, `Token`, `Error`;
    - `Rowan/Admin` — встроенный модуль `admin` (`Controller`, `Classes`, `Tables`, `Models`, `Cli`, `Worker`);
    - `Rowan/Exceptions`, `Rowan/Interfaces`, `Rowan/Install`, `Rowan/Migrate`, `Rowan/Lang`, `Rowan/Tests`;
    - `mod/<name>` — модули (актуальный пример раскладки — `mod/cron`).
- Автозагрузка: `Rowan/autoload.php` (свой `spl_autoload_register`) грузит только пространства `Rowan\{Sys,Classes,Interfaces,Exceptions,Admin}` по пути, совпадающему с namespace. Внешние библиотеки — через `Rowan/vendor/autoload.php`. Классы модулей лежат в `mod/<name>/...` с namespace `Mod\<CamelName>` (например, `Mod\Cron`) и подключаются через `Common::getModuleController()`; `mod/<name>/vendor/autoload.php` подключается автоматически. Не менять namespace-раскладку и не рассчитывать на PSR-4 Composer для классов Rowan.
- Этот скил задаёт базовый стиль PHP. Соглашения конкретного файла/модуля важнее; не менять несвязанный код, минимальный дифф, следовать окружающему стилю.
- Перед правкой изучить соседний код и переиспользовать сервисы `Common`: `$this->config`, `$this->db`, `$this->cache`, `$this->log`, `$this->auth`, `$this->worker`, `$this->modAdmin`, `$this->table<Name>`, `$this->model<Name>`. Не добавлять новую библиотеку без необходимости.
- Проверка: `php -l <файл>` (CI проверяет синтаксис всех PHP-файлов через `php -l`); PHPStan/Psalm в проекте не настроены.
- Установка и миграции (примеры из `Rowan\Classes\Cli::getHelp()`):
    - `php public/index.php --install [--module=<name>] [--pretend]`
    - `php public/index.php --migrate [--module=<name>] [--limit=N] [--file=<file>] [--pretend]`
    - `php public/index.php --migrate --rollback [--module=<name>] [--limit=N] [--file=<file>] [--pretend]`
    - `php public/index.php --migrate-all [--pretend]`
    - CLI-методы модулей: `php public/index.php --module=<name> --method=<name> [--param=<value>]`

## 2. Базовые правила PHP

- Типизировать параметры, свойства и возвращаемые типы. Использовать `void`, `mixed`, `self`, union-типы там, где это уместно.
- `declare(strict_types=1)` в проекте не используется — не добавлять его в новые и существующие файлы без отдельного решения.
- Целевая версия — PHP 8.5+ (`composer.json`): можно использовать `enum`, `match`, `readonly`, first-class callable, именованные аргументы (умеренно); не применять синтаксис новее версии проекта.
- Nullable-типы: в проекте встречаются и `?T`, и `T|null`; в пределах файла/класса придерживаться одного стиля, в union-типах `null` указывать последним (`string|null`).
- Не использовать устаревшее и опасное: `mysql_*`, `ereg*`, `each()`, `create_function()`, `eval()`, `extract()`, `@` для подавления ошибок, динамические свойства, `global`.
- Ключевые слова, `true`/`false`/`null` — в нижнем регистре; `new Foo()` — со скобками.
- Пустые классы и методы в одну строку не сжимать.
- Не оставлять `var_dump`, `print_r`, отладочный вывод, закомментированный код и секреты.
- Кодировка UTF-8 без BOM; отступы — 4 пробела; окончания строк и финальный перевод — как в изменяемом файле (в проекте встречаются и LF, и CRLF); максимальная длина строки — 120 символов.
- В проекте принято ставить пробел после унарного `!`: `if ( ! $value)`, `! empty($x)` — сохранять единообразие с файлом.

## 3. Архитектура Rowan: куда и как писать код

- `Tables\*` (`Rowan/Admin/Tables`, `mod/<name>/Tables`) — Eloquent-модели, наследуют `Rowan\Classes\Db\Table` (`TableAbstract extends Model`): `$table`, `$casts`, `booted()` для событий, методы `getRowById()`, `getRowByLogin()`, `fetchAll()`, `fetchRow()`, `fetchCol()`, `fetchPairs()`, `find()`; над классом — PHPDoc с `@property`.
- `Models\*` (`Rowan/Admin/Models`, `mod/<name>/Models`) — бизнес-логика поверх таблиц (`$this->modAdmin->tableUsers`), без HTTP-деталей.
- HTTP-обработчики — `Handler extends Rowan\Classes\Handler` (или `Common`): получают `Request` в конструкторе; проверяют метод `checkHttpMethod(...)`, версию записи `checkVersion(...)`, входные данные через `Validator`/`validateFields()`; возвращают `getResponseSuccess([...])`, `getResponseError([$errors])` или `Response`.
- `Controller` — секции и маршруты (`new Router('/admin/...', [...])` + `runRouterMethod($router, $request)`); контроллер возвращает `array` (ядро отдаст JSON), `string` (HTML) или `Response`. Не делать `echo`/`exit` в обработчиках.
- События и запросы между модулями: `$this->event($event_name, $data)` (модуль реализует `Rowan\Interfaces\Events::events($module, $event, $data)`) и `$this->ask($request_name, $data, $callback)` (`Rowan\Interfaces\Answer::answer($module, $request_name, $data)`). Имена событий — `<ресурс>_<pre|post>_<действие>` (например, `core_users_pre_update`).
- Долгие задачи — через `$this->startWorkerJob($job_name, $arguments)` и класс `Worker` модуля, а не внутри HTTP-запроса.
- Конфиг: `conf.ini` с секциями (`[production]`), читается `Config` и после `Kernel::init()` становится read-only; доступ — `$this->config?->system?->...`. Пути и секреты не хардкодить, использовать `$this->config->system->root/tmp`.
- Локализация: `$this->_('Текст %s', [$value])` (русский текст — ключ, `%s` — плейсхолдеры `sprintf`); переводы ядра — `Rowan/Lang/en.json` (плоский JSON «русский текст»: «перевод»), модулей — через `Translate::addTranslation($path, $category)`.
- Права: `$this->auth?->isAllowed("{$module}_{$section}", 'edit')` (привилегии `access`, `edit`, `delete` и `privileges` из `module.json`), администратор — `$this->auth?->isAdmin()`.

## 4. Стиль кода

### 4.1. Отступы, скобки, пустые строки

- Отступ — 4 пробела (существующие файлы с табами не переформатировать без необходимости); continuation indent — 4 пробела.
- Фигурные скобки классов, интерфейсов, трейтов, enum, методов и конструкций (`if`, `for`, `foreach`, `while`, `switch`, `try/catch/finally`) — на той же строке; `else`/`finally` — на той же строке после `}`, без переноса.
- `namespace Foo;` — без фигурных скобок; `use` — сразу после `namespace` без пустой строки, по одному импорту на строку, сортировка по алфавиту.
- Пустые строки: максимум 2 подряд; между методами — 2; вокруг класса — 1; после блока `use` — 1–2; перед `return` — 1; после открывающей `{` и перед закрывающей `}` — не более 1.
- `switch`: `case` с отступом от `switch`, тело `case` — ещё на уровень.

### 4.2. Пробелы и операторы

- Вокруг бинарных операторов и конкатенации `.` — пробелы; после запятой — пробел, перед запятой — нет; внутри скобок — без лишних пробелов.
- Вокруг `->` — без пробелов; вокруг `=>` — пробелы.
- Тернарный оператор — пробелы вокруг `?` и `:`.
- Приведение типов — без пробела после: `(int)$x`, `(bool)$value`, `(string)$x`.
- Тип возврата: `function foo(): string` — без пробела перед `:`, один пробел после.
- `new Foo()` — со скобками; вызовы — `foo($a, $b)` без пробела перед `(`.

### 4.3. Переносы, массивы, выравнивание

- Если конструкция помещается в 120 символов — не переносить. Иначе: параметры и аргументы — по одному на строку, цепочки — перенос перед `->`, длинные условия — по одной части на строку с выравниванием.
- Массивы — короткий синтаксис `[]` (не `array()`); многострочные — по элементу на строку, с висячей запятой после последнего элемента. Многострочные вызовы/объявления методов также завершать висячей запятой.
- Вертикальное выравнивание принято в проекте: присваивания (`=`), ключи массивов (`=>`), константы и свойства класса, параметры в многострочных вызовах — по колонкам, как в окружающем коде.
- Атрибуты PHP 8+ — каждый на новой строке; group use — каждый элемент на новой строке.

### 4.4. Комментарии и PHPDoc

- Строковые комментарии `//` — с пробелом после `//`, с отступа кода (не с первого столбца).
- Для классов, методов и свойств — PHPDoc `/** ... */`: `@param {type} $name`, `@return {type}`, `@throws {Class}`; в проекте часто указывают скалярные типы — следовать стилю файла.
- В PHPDoc не использовать FQCN, если класс импортирован через `use`; перед тегами пустую строку не добавлять.
- Не комментировать очевидное.

### 4.5. Именование

- Классы, интерфейсы, трейты, enum — `PascalCase`; файл соответствует имени класса.
- Методы — `camelCase` (`getModuleController`, `isModuleActive`).
- Переменные и свойства — `snake_case` (`$config_file`, `$user_id`, `$this->modAdmin`), без транслита; ключи данных БД и API — `snake_case`.
- Константы — `UPPER_SNAKE_CASE` (`FORMAT_JSON`); enum-кейсы — `PascalCase`.
- Булевы свойства/поля — `is_*`/`has_*`; булевы методы — `is*`/`has*`.
- Свойства по умолчанию `private`/`protected`; геттеры/сеттеры — `getX()`/`setX()`.

## 5. База данных и миграции

- Работа с БД — PostgreSQL через `$this->db` (`Rowan\Classes\Db\Adapter` поверх Illuminate Capsule/Eloquent): `fetchAll($sql, $params)`, `fetchRow`, `fetchOne`, `fetchCol`, `fetchPairs`, `query($sql, $bindings)`, `beginTransaction()`/`commit()`/`rollback()`; альтернатива — Query Builder/Eloquent.
- Только параметризованные запросы (`?` + bindings) или Eloquent/Query Builder. Не конкатенировать пользовательские данные в SQL; в старом коде встречаются небезопасные подстановки — не повторять.
- Миграции:
    - ядро — `Rowan/Install/Install.php` (установка) и `Rowan/Migrate/*.php`;
    - модуль — `mod/<name>/Install/Install.php` и `mod/<name>/Migrate/*.php`;
    - имя файла: `YYYY-MM-DD_HHMMSS_<name>.php` (в имени должна быть `_`; файлы сортируются по basename);
    - файл обязан возвращать объект с `up()` и `down()`: `return new class extends Illuminate\Database\Migrations\Migration { ... };` — иначе CLI выдаст «Некорректный файл миграции». Пример `Rowan/Migrate/2026-07-01_000000_example.php` устарел (класс без `return`); ориентир — `mod/cron/Migrate/` и `Rowan/Install/Install.php`;
    - схема — через Illuminate `Schema`/`Blueprint` (только PostgreSQL); явно задавать `primary`, индексы, FK; имена таблиц ядра — `core_*`, модуля — `mod_<name>_*`; `created_at`/`updated_at` — `useCurrent()`; в `down()` удалять/откатывать созданное;
    - учёт — таблица `core_migrations` (`migration`, `batch`, `module`); `--pretend` показывает SQL без выполнения.
- Установка/миграции модуля выполняются только для зарегистрированного в `core_modules` модуля (кроме `--migrate-all`, который проходит по всем).

## 6. Безопасность

- SQL-инъекции: только prepared statements/биндинги (см. п. 5).
- XSS: экранировать вывод по контексту; HTML — `htmlspecialchars($value, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')` (в проекте также используется `ENT_QUOTES, 'UTF-8'`); не подставлять пользовательские данные в HTML, атрибуты и `onClick` без экранирования.
- Пароли: `password_hash($pass, PASSWORD_ARGON2ID, ...)` (см. `Rowan\Classes\Tools`) и `password_verify()`; не MD5/SHA1.
- Токены: JWT через `Rowan\Sys\Token`; секрет (`token_sign`) и алгоритм — из конфига; не логировать токены, пароли и персональные данные.
- Входные данные: `Validator` / `validateFields([...], $data)` (правила вида `'req,string'`, `'string(0-255)'`, `'int'`), очистка `clearData()`, проверка типов и прав (`$this->auth`), проверка HTTP-методов.
- Файлы: не доверять имени/пути/типу; использовать `Handler::uploadFile()` и `system.tmp`, проверять права на запись; не использовать пользовательское имя как путь без очистки.
- Запрещено: `eval()`, `exec`/`shell_exec` с пользовательскими данными, SSRF по пользовательским URL, `unserialize()` для недоверенных данных (в проекте `serialize`/`unserialize` применяются только к внутренним данным), раскрытие трейсов и внутренних ошибок пользователю.
- CSRF и аутентификация — по существующему механизму проекта, не придумывать свой.

## 7. Ошибки и исключения

- Иерархия `Rowan\Exceptions`: `Exception` (базовое), `AppException`, `DbException`, `HttpException`.
- `HttpException::__construct(int $http_code, string $message, string|null $error_code = null)`: HTTP-статус сохраняется в `getCode()` (используется в `Common::runRouterMethod()`), строковый код — в `getErrorCode()`. Пример: `throw new HttpException(400, $this->_('Пользователь не найден'), 'user_not_found');`
- `AppException` — прикладные ошибки; `DbException` — ошибки БД; `Rowan\Exceptions\Exception` — прочие ожидаемые ошибки. Не возвращать `false`/`null` без причины.
- HTTP-слой (`Kernel::dispatchHttp()`, `Common::runRouterMethod()`) сам ловит `HttpException`/`AppException`/`DbException`/`\Exception` и формирует JSON `{error_code, error_message}` (трейс — только в debug или для администратора). В обработчиках не дублировать этот `try/catch` без необходимости.
- Ловить только конкретные исключения; пустой `catch` запрещён; не подавлять ошибки через `@`.
- Транзакции — `$this->db->beginTransaction()`, `commit()`, `rollback()` с корректным `catch`/`finally`; при ошибке откатывать.
- Логирование — `$this->log->error($message, $e)` / `info()` (Monolog через `Rowan\Classes\Log`), с контекстом, без секретов.
- Сообщения пользователю — только через `$this->_('...')` и `Response::errorJson()`/`getResponseError()`; внутренние детали не показывать.
- В CLI ошибки логировать и возвращать понятный текст (см. `Kernel::dispatchCli()`).

## 8. Пример

```php
<?php
namespace Rowan\Admin\Classes\Example;
use Rowan\Exceptions\HttpException;


/**
 *
 */
class Handler extends \Rowan\Classes\Handler {

    /**
     * @param int $record_id
     * @return array
     * @throws HttpException
     */
    public function getRecord(int $record_id): array {

        $record = $this->modAdmin->tableUsers->getRowById($record_id);

        if (empty($record)) {
            throw new HttpException(404, $this->_('Запись не найдена'), 'record_not_found');
        }

        return [
            'id'        => (int)$record->id,
            'is_active' => (bool)$record->is_active,
        ];
    }
}
```

## 9. Чек-лист

- PHP 8.5+, типизированные параметры/свойства/возвраты; без `declare(strict_types=1)`.
- Стиль: 4 пробела, 120 символов, скобки на той же строке, вертикальное выравнивание, `snake_case` для переменных/свойств, `camelCase` для методов.
- Массивы `[]`; многострочные — с висячей запятой; PHPDoc с `@param`/`@return`/`@throws`.
- SQL — только биндинги/ORM; XSS — экранирование; пароли — `password_hash`/`password_verify`; без `eval`, `@`, утечки трейсов и секретов.
- Ошибки — через `HttpException`/`AppException`/`DbException`; в лог с контекстом, пользователю — локализованное сообщение.
- Схема БД — миграцией, которая возвращает anonymous-класс `Migration` с `up()`/`down()`; новые изменения не вносить правкой старого `Install.php`.
- Не редактировать сгенерированные/чужие участки без необходимости; не менять namespace-раскладку Rowan.
- Перед завершением: `php -l <изменённые файлы>`, при наличии стенда — прогнать затронутые миграции/CLI-команды; при конфликте с правилами проекта/модуля приоритет у проекта.
