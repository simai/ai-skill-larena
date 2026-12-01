# Canonical Larena Package Portfolio

> Источник: larena-specs `specs/registry.json`, larena `composer.json`, `composer.distribution.json` и `composer.lock`, larena-workspace `packages/*/composer.json` · Проверено: 2026-12-01 · Версия: larena-specs 0085ed9dc, larena 78b525e7, larena-workspace a150bc5

## Состав на 01.12.2026

| Источник | Что посчитано | Результат |
| --- | --- | --- |
| Specs | Уникальные записи в реестре пакетов | 44 (31 `pilot`, 13 `draft`), включая прежние записи `content`, `docara`, `update-registration` |
| Root | Прямые зависимости `larena/*` в `composer.json` | 27 (8 в `require`, 19 в `require-dev`). Все 27 есть в зафиксированном `composer.lock` |
| Distribution | Прямые зависимости `larena/*` в `composer.distribution.json` | 25. По сравнению с Root отсутствуют `backup-remote` и `cockpit` |
| Workspace | Каталоги пакетов со своим `composer.json` | 43. Есть `env`, отсутствующий в Specs. Для записей Specs `security` и `update-registration` каталоги отсутствуют |

Root требует PHP `^8.3` и Laravel `^13.8`. В `composer.lock` версия
`laravel/framework` — `v13.43.0`. Composer-имя корневого приложения —
`simai/larena`. Репозитории Larena находятся в организации GitHub `simai-dev`.

**27 пакетов в Root**

```text
access admin audit auth backup backup-remote cockpit core dataview file-manager
filesystem lang layout licensing link monitoring notification property queue
rest scheduler search secret setting storage ui update
```

**17 записей Specs вне Root**

```text
ai ai-provider automation chat content docara mcp security telephony
update-registration visibility workflow workflow-amocrm workflow-bitrix24
workflow-email workflow-github workflow-messenger
```

Список включает историю переходов. Запись со статусом `pilot` сама по себе
не подтверждает действующего владельца функций или готовность к выпуску.

### Как повторить подсчёт

Выполнить из каталога, в котором рядом лежат три репозитория.

```python
import json
from collections import Counter
from pathlib import Path

def load(path):
    return json.loads(Path(path).read_text())

def required(manifest):
    return {key for group in ("require", "require-dev")
            for key in manifest.get(group, {}) if key.startswith("larena/")}

entries = load("larena-specs/specs/registry.json")["packages"]
specs = {"larena/" + entry["slug"] for entry in entries}
root = required(load("larena/composer.json"))
dist = required(load("larena/composer.distribution.json"))
lock = load("larena/composer.lock")
locked = {entry["name"] for group in ("packages", "packages-dev")
          for entry in lock[group] if entry["name"].startswith("larena/")}
workspace = {load(path)["name"] for path in
             Path("larena-workspace/packages").glob("*/composer.json")}

print(len(specs), Counter(entry["status"] for entry in entries))
print(len(root), sorted(root), "расхождения с lock", sorted(root ^ locked))
print(len(dist), "только в Root", sorted(root - dist))
print(len(workspace), "только в Workspace", sorted(workspace - specs),
      "только в Specs", sorted(specs - workspace))
```

## MFA ownership

`larena/auth` is the sole package owner of authentication methods, sessions,
MFA/TOTP, recovery codes, challenges and assurance state. Root may provide a
Laravel adapter for an Auth-owned cryptographic secret-protection contract; it
does not create another domain owner.

`larena/two-fa` and the local alias `larena-2fa` are retired. They may appear in
historical changelog, recovery bundle, migration evidence or a deliberately
bounded legacy service compatibility record only. Never add either identity to
Specs, Workspace packages, Root requirements, Composer lock, a new worktree or
a new product track.

## Переходы и архивные имена

- 24.11 клиент `update-client` вошёл в пакет `larena/update`.
  `larena-server-update` и `larena-server-registration` — отдельные серверные
  продукты. `larena/update-registration` архивирован. Ссылки на `larena/upserv`
  относятся к прежней совместимости.
- Веха В1 реализует Docara как решение на общих пакетах. Паспорта прежних
  `larena/docara`, `larena/docara-core`, `larena/docara-admin` хранятся
  [в архиве](../knowledge/archive/packages/). Текущее направление описано в
  [заметке о В1](../knowledge/docara-proof.md).
- `larena/content` выведен 23.09.2026. Записи, ревизии, структура сайта и
  публикация принадлежат `larena/storage`.
- Для прежних имён `larena/rest-doc`, `larena/rest_doc` и `larena/logs`
  текущие владельцы — `larena/rest` и `larena/audit` соответственно.

## Выбор источника

Для предметных границ пакета сверяйтесь с актуальными решениями в Specs,
реестром и контрактом пакета. Наличие исходников проверяйте по Workspace,
состав сборки — по соответствующему манифесту Composer и lock-файлу.
Паспорт навыка фиксирует датированный срез, ранние заметки и changelog
сохраняют контекст миграций.
