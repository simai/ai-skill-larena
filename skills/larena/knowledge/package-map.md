# Карта пакетов Larena

> Источник: larena-specs `specs/registry.json`, larena `composer.json` и `composer.lock`, larena-workspace `packages/` · Проверено: 2026-12-01 · Версия: larena-specs 0085ed9dc, larena 78b525e7, larena-workspace a150bc5

В реестре Specs 44 записи. Корневое приложение подключает 27 пакетов, в
манифесте дистрибутива их 25. В Workspace 43 каталога с Composer-манифестом.
[Портфель и способ пересчёта](../references/canonical-package-portfolio.md).

## Сборка Root

- platform and administration: `larena/core`, `larena/admin`,
  `larena/cockpit`, `larena/ui`, `larena/dataview`, `larena/layout`;
- identity and governance: `larena/auth`, `larena/access`, `larena/audit`,
  `larena/licensing`, `larena/secret`;
- data and content: `larena/storage`, `larena/property`, `larena/setting`,
  `larena/search`, `larena/lang`;
- files and links: `larena/filesystem`, `larena/file-manager`, `larena/link`;
- runtime services: `larena/queue`, `larena/scheduler`,
  `larena/monitoring`, `larena/notification`;
- integration and operations: `larena/rest`, `larena/backup`, `larena/backup-remote`, `larena/update`.

## Другие области и прежние имена

- В реестре вне Root представлены AI, автоматизация, коммуникации, безопасность
  и Workflow с адаптерами. Перечень и расхождения Workspace с реестром
  приведены в портфеле.
- Веха В1 — Docara на общих пакетах. Прежний пакет `larena/docara` и его
  разделение на `docara-core` / `docara-admin` относятся к истории.
- После вывода `larena/content` записи и публикацию ведёт `larena/storage`.
- С 24.11 клиент обновлений входит в `larena/update`. За обновления и регистрации
  отвечают отдельные продукты `larena-server-update` и `larena-server-registration`.
  Старый пакет `larena/update-registration` архивирован.
- MFA/2FA ведёт `larena/auth`. Имя `larena/two-fa` осталось в материалах миграции.
- Composer-имя Root — `simai/larena`, репозитории — в GitHub-организации `simai-dev`.
- Старые имена `larena/upserv`, `Simai\Upserv`, `simai_upserv` и команды
  `simai:upserv:*` встречаются на границах совместимости.
- Перед работой проверьте основную ветку нужного репозитория.

When diagnosing packages, inspect:

- `composer.json`;
- service provider;
- `module.yaml`;
- config `config/larena-<package>.php` (older SIMAI-era packages: `simai_*.php`);
- commands `larena:*` (installer: `php artisan larena:install`; older: `simai:install-*`);
- migrations;
- routes;
- resources/lang parity;
- tests and docs.
