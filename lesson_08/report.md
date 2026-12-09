# Отчёт. Автоматизация маршрута проверки

Ссылки на записи в Битрикс24 заполнены, снимки лежат в `screenshots/`. Записи открываются только в закрытом портале, поэтому название и назначение каждой даны в таблице ниже.

Репозиторий: [https://github.com/yotoros/pr0ject-management](https://github.com/yotoros/pr0ject-management)

Проект: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/)

Источник требований: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/6/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/6/)

Задача Г: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/18/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/18/)

Тестовая задача: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/22/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/22/)

Подзадача, созданная роботом: [https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/24/](https://b24-ri9m2f.bitrix24.ru/workgroups/group/2/tasks/task/view/24/)

Отчёт в Документах: https://b24-ri9m2f.bitrix24.ru/doc/1hxDfP2t9ShB9IDGp5eu/edit

## Что где лежит

| Запись | Название и назначение |
|--------|-----------------------|
| Источник требований | Задача «Подготовить проверки последнего товара» с R1–R5 и P1–P5 |
| Задача Г | «Выполнить сквозную проверку резервирования»; в этой практике не менялась |
| Тестовая задача | «ЛР 8 — проверка робота уведомления»: отдельная задача только для проверки роботов |
| Подзадача | «ЛР 8 — устранить замечание по маршруту»: создана роботом при переходе тестовой задачи в «Сделаны» |
| Отчёт | Документ «Отчёт по ЛР 8 — роботы маршрута проверки» в разделе «Документы» |

## Что сделано

В проекте «СЕВЕР» настроены три робота: уведомление исполнителю в этапе «Новые», смена исполнителя на постановщика в этапе «Выполняются» и создание подзадачи в этапе «Сделаны». Тестовая задача прошла этапы «Новые → Выполняются → Новые → Выполняются → Сделаны», в чате задачи записаны переходы. После перехода в «Сделаны» робот создал подзадачу «ЛР 8 — устранить замечание по маршруту». Смена исполнителя сохранена, но имя в карточке не изменилось: постановщик и исполнитель в портале один и тот же пользователь.

## Итог проверки

- Уведомление: запускается при переходе в «Новые»; результат подтверждён запуском.
- Смена исполнителя: робот сохранён и запускается при переходе в «Выполняются»; наблюдаемого изменения нет, для проверки нужны две учётные записи.
- Создание подзадачи: подтверждено запуском, подзадача создана в проекте «СЕВЕР» и связана с тестовой задачей.
- Границы: результат относится только к автоматизации задач. Он не доказывает реализацию магазина и прохождение P1–P5. Задачи В и Г не двигались и не завершались.

## Скриншоты

- [Тестовая задача и история стадий](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/01-test-task.png)
- [Три робота проекта](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/02-robots.png)
- [Подзадача, созданная роботом](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/03-robot-subtask.png)
- [Канбан после прогона](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/04-kanban-result.png)
- [Отчёт по ЛР 8](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/05-report-doc.png)

## Галерея

### 1. Тестовая задача и история стадий

[![Тестовая задача и история стадий](https://github.com/yotoros/pr0ject-management/raw/main/lesson_08/screenshots/01-test-task.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/01-test-task.png)

Что на кадре: задача «ЛР 8 — проверка робота уведомления», описание и в чате переходы по стадиям «Выполняются → Новые → Выполняются → Сделаны».

### 2. Три робота проекта

[![Три робота проекта](https://github.com/yotoros/pr0ject-management/raw/main/lesson_08/screenshots/02-robots.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/02-robots.png)

Что на кадре: экран «Роботы» проекта «СЕВЕР»: уведомление в «Новые», смена исполнителя в «Выполняются», создание задачи в «Сделаны».

### 3. Подзадача, созданная роботом

[![Подзадача, созданная роботом](https://github.com/yotoros/pr0ject-management/raw/main/lesson_08/screenshots/03-robot-subtask.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/03-robot-subtask.png)

Что на кадре: задача «ЛР 8 — устранить замечание по маршруту»: название, описание, проект и родительская задача.

### 4. Канбан после прогона

[![Канбан после прогона](https://github.com/yotoros/pr0ject-management/raw/main/lesson_08/screenshots/04-kanban-result.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/04-kanban-result.png)

Что на кадре: тестовая задача в колонке «Сделаны», созданная роботом подзадача в колонке «Новые».

### 5. Отчёт по ЛР 8

[![Отчёт по ЛР 8](https://github.com/yotoros/pr0ject-management/raw/main/lesson_08/screenshots/05-report-doc.png)](https://github.com/yotoros/pr0ject-management/blob/main/lesson_08/screenshots/05-report-doc.png)

Что на кадре: документ «Отчёт по ЛР 8 — роботы маршрута проверки»: роботы, результаты запуска, вывод и ответы на вопросы.
