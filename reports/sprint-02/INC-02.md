# INC-02 · Отчёт компании — вариант 2.4 (LogiTrans / Склад №4, LT-24)

## 1. Компания, участники, варианты и роли
- Компания / подразделение: LogiTrans / Склад №4
- Вариант: 2.4, код: LT-24
- Ветка: sprint-02/incident-02; исполнитель: @ye8ah2
- Роль: Исправление; объект: `s2_lt.shipments`
- Роли БД: `labuser` (владелец), `s2_reader`, `s2_editor`

## 2. Обращение: время, политика, факт
- Время фиксации (UTC): Sun Dec 27 09:45:20 UTC 2026
- Ожидаемая политика: `s2_reader` — только `SELECT`; `s2_editor` — `SELECT/INSERT/UPDATE` без `DELETE`; `labuser` — владелец.
- Фактическое поведение: у `s2_reader` была избыточная привилегия `INSERT`, вставка `LT-24-UNAUTH` проходила успешно.

## 3. Масштаб и исходные проверки (до изменения)
- БД `labdb`: схема `s2_lt`, таблица `shipments`; схема `s2_ts` отсутствует.
- `\dp s2_lt.shipments` до исправления:
  - `labuser=arwdDxt/labuser+`
  - `s2_reader=ar/labuser+` (`INSERT` избыточен)
  - `s2_editor=arw/labuser+`

## 4. Расследование: гипотезы, команды, факты, выводы
| Гипотеза | Команда / действие | Наблюдение | Вывод |
|---|---|---|---|
| `s2_reader` имеет лишний `INSERT` | `\dp s2_lt.shipments` | `s2_reader=ar/labuser+` | Привилегия избыточна |
| Вставка от `s2_reader` разрешена | `BEGIN; SET ROLE s2_reader; INSERT ...; ROLLBACK;` | `INSERT 0 1` | Нарушение подтверждено |
| После `REVOKE` запись запрещена | `REVOKE INSERT ...; SET ROLE s2_reader; INSERT ...` | `ERROR: permission denied for table shipments` | Исправление работает |
| Штатные роли и API не сломаны | `SELECT` от `s2_reader`; `s2_editor` INSERT/UPDATE/DELETE; `curl /api/health` | SELECT/INSERT/UPDATE ок, DELETE denied, `HTTP 200`, `"status":"ok"` | Сервис и роли в норме |

## 5. Установленная причина и доказательство
- Причина: сценарий подготовки INC-02 выдал `GRANT INSERT ON s2_lt.shipments TO s2_reader`.
- Доказательство: `\dp` (`s2_reader=ar/labuser+`) и успешный `INSERT 0 1` от `s2_reader` с последующим `ROLLBACK`.

## 6. Минимальное исправление и обоснование
- Время исправления (UTC): Sun Dec 27 09:45:20 UTC 2026
- Команда: `REVOKE INSERT ON s2_lt.shipments FROM s2_reader;`
- Обоснование минимальности: отозвана одна избыточная привилегия (`INSERT`) у одной роли (`s2_reader`) на одной таблице (`s2_lt.shipments`); структура БД, `labuser`, `s2_editor` и сервис не затронуты.

## 7. Повторные проверки, API, итог
- `\dp` после исправления: `s2_reader=r/labuser+` (только `SELECT`).
- `s2_reader`: `SELECT` работает; `INSERT` → `ERROR: permission denied for table shipments`.
- `s2_editor`: `INSERT/UPDATE` работают; `DELETE` → `ERROR: permission denied for table shipments`.
- `curl -i http://127.0.0.1:8080/api/health`: `HTTP/1.1 200 OK`, `{"status":"ok","database":"connected","service":"pm01-tickets"}`.
- Итог: избыточное право устранено, чтение и сервис сохранены.

## 8. Рекомендации и личный вклад
- Рекомендации: не выдавать read-only ролям права записи; проверять `\dp` и `information_schema.role_table_grants`; тестовые DML выполнять в транзакции с `ROLLBACK`.
- Личный вклад (@ye8ah2, LT-24): фиксация нарушения, `REVOKE INSERT`, повторные проверки `s2_reader`/`s2_editor` и `/api/health`, внесение отчёта в `reports/sprint-02/INC-02.md`. Доказательства — скриншоты/выводы команд в индивидуальной карточке.
