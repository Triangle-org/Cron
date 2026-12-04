# Contributing / Внесение изменений

## English

Triangle Cron is a Composer library for scheduling work in Triangle applications. Keep the public API and supported PHP, Engine, and Server ranges compatible. Read the [detailed contribution guide](.github/CONTRIBUTING.md) and [Code of Conduct](.github/CODE_OF_CONDUCT.md) before opening a pull request.

Before submitting a change, run the checks defined by the package:

```sh
composer validate --strict
composer audit --locked --no-interaction
composer run check
```

The check script runs PHP syntax checks and the Engine 9 / Server 7 compatibility test. Add regression coverage when behavior changes; use synthetic data and do not include credentials or production logs. Update the README and compatibility notes when a public contract changes.

## Русский

Triangle Cron — Composer-библиотека для планирования задач в приложениях Triangle. Сохраняйте совместимость публичного API и объявленных диапазонов PHP, Engine и Server. Перед pull request прочитайте [подробные правила участия](.github/CONTRIBUTING.md) и [Кодекс поведения](.github/CODE_OF_CONDUCT.md).

Перед отправкой изменений выполните проверки пакета:

```sh
composer validate --strict
composer audit --locked --no-interaction
composer run check
```

Скрипт проверяет синтаксис PHP и совместимость с Engine 9 / Server 7. При изменении поведения добавляйте регрессионную проверку; используйте синтетические данные, не включайте credentials или production-логи. При изменении публичного контракта обновите README и заметки о совместимости.
