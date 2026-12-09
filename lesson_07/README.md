# Отчёт. Автоматизация, контроль и маршрут согласования

Ссылки на записи в Битрикс24 заполнены, снимки лежат в `screenshots/`. Записи открываются только в закрытом портале, поэтому название и назначение каждой даны в таблице ниже.

Репозиторий: [https://github.com/yotoros/pr0ject-management](https://github.com/yotoros/pr0ject-management)

Проект: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/)

Источник требований: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/6/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/6/)

Задача В: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/16/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/16/)

Задача Г: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/18/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/18/)

Бриф: (https://b24-ri9m2f.bitrix24.ru/doc/NvT2R12HBbAHOPyimJ5p/edit)

Настройка напоминания или ручной контроль: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/18/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/18/) (пункт «Напоминания» в задаче Г)

Замечание или сценарий: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/18/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/18/) (сообщение в чате задачи Г)

Контрольная точка: (https://b24-ri9m2f.bitrix24.ru/doc/NvT2R12HBbAHOPyimJ5p/edit)

Решение или передача на доработку: (https://b24-ri9m2f.bitrix24.ru/doc/1u3uNIQzSbb1yTAruX1D/edit)

## Что где лежит

| Запись | Название и назначение |
|--------|-----------------------|
| Задача Г | «Выполнить сквозную проверку резервирования»: напоминание, замечание и контрольная точка в чате |
| Бриф | Документ «Бриф проверки резервирования — подготовка данных» из практики 6 |
| Маршрут | Документ «Маршрут проверки резервирования»: роли, переходы, три правила, контрольная точка, трассировка |

## Итог маршрута

- Передача на проверку: исполнитель передаёт Г на проверку, проверяющий получает уведомление (ручной шаг: комментарий с упоминанием), сверяет материал с P3.
- Возврат на доработку: замечание по P3 сохранено в чате задачи Г, следующее действие у исполнителя.
- Контрольная точка: задача Г остаётся в работе без материала проверки; координатор проверяет ссылку на результат и P3.
- Решение человека: проверка R3 и P3, срок и приёмка остаются за человеком, роботу не переданы.
- Проверенный путь: `R3 → P3 → В → бриф → Г → замечание или решение`

Фактическая проверка работающего магазина не выполнялась, фактический дефект не зафиксирован. Задача Г не завершалась.

## Скриншоты

- [Контекст задачи Г](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/01-task-g-context.png)
- [Маршрут и роли](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/02-route-roles.png)
- [Автоматизация или ограничение](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/03-automation-section.png)
- [Передача на проверку](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/04-transfer-rule.png)
- [Возврат с замечанием](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/05-return-rule.png)
- [Контрольная точка](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/06-control-point.png)
- [Замечание или сценарий](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/07-comment-or-scenario.png)
- [Трассировка](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/08-traceability.png)

## Галерея

### 1. Контекст задачи Г

[![Контекст задачи Г](https://github.com/yotoros/pr0ject-management/raw/main/lesson_07/screenshots/01-task-g-context.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/01-task-g-context.png)

Что на кадре: существующая задача Г и её связь с проектом.

### 2. Маршрут и роли

[![Маршрут и роли](https://github.com/yotoros/pr0ject-management/raw/main/lesson_07/screenshots/02-route-roles.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/02-route-roles.png)

Что на кадре: маршрут переходов и роли в документе «Маршрут проверки резервирования».

### 3. Раздел «Напоминания»

[![Автоматизация или ограничение](https://github.com/yotoros/pr0ject-management/raw/main/lesson_07/screenshots/03-automation-section.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/03-automation-section.png)

Что на кадре: открытый пункт «Напоминания» в задаче Г.

### 4. Форма напоминания

[![Передача на проверку](https://github.com/yotoros/pr0ject-management/raw/main/lesson_07/screenshots/04-transfer-rule.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/04-transfer-rule.png)

Что на кадре: адресат и поле «Когда напомнить», форма не сохранялась повторно.

### 5. Возврат с замечанием

[![Возврат с замечанием](https://github.com/yotoros/pr0ject-management/raw/main/lesson_07/screenshots/05-return-rule.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/05-return-rule.png)

Что на кадре: сохранённое напоминание и комментарий в задаче Г со следующим действием.

### 6. Контрольная точка

[![Контрольная точка](https://github.com/yotoros/pr0ject-management/raw/main/lesson_07/screenshots/06-control-point.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/06-control-point.png)

Что на кадре: сигнал контроля в задаче Г и ручная запись решения.

### 7. Замечание по P3

[![Замечание или сценарий](https://github.com/yotoros/pr0ject-management/raw/main/lesson_07/screenshots/07-comment-or-scenario.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/07-comment-or-scenario.png)

Что на кадре: шаблон проверочного сценария, фактический дефект не зафиксирован.

### 8. Трассировка

[![Трассировка](https://github.com/yotoros/pr0ject-management/raw/main/lesson_07/screenshots/08-traceability.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_07/screenshots/08-traceability.png)

Что на кадре: путь R3 → P3 → В → бриф → Г → замечание или решение.
