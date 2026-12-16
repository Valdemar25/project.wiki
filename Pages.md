# Пользовательская документация TaskList

[Открыть сайт на GitHub Pages](https://valdemar25.github.io/project/)

Публичный сайт содержит руководство пользователя текущей версии TaskList, а не запущенное Flask-приложение. Требования, архитектура, WBS, план и бюджет остаются в Wiki.

## Страницы

| Файл в docs/ | Назначение |
| --- | --- |
| [index.md](https://valdemar25.github.io/project/) | Что делает TaskList; ссылки на разделы и пример использования. |
| [quick-start.md](https://valdemar25.github.io/project/quick-start.html) | Установка, запуск и создание первой задачи. |
| [user-guide.md](https://valdemar25.github.io/project/user-guide.html) | Добавление, просмотр, смена статуса и редактирование. |
| [faq.md](https://valdemar25.github.io/project/faq.html) | Типичные ошибки, восстановление работы, сохранение списка. |

## Автоматизация

Workflow: [pages.yml](https://github.com/Valdemar25/project/blob/main/.github/workflows/pages.yml). Источник публикации в Settings → Pages — GitHub Actions. При push в main или ручном запуске job build собирает docs/ с помощью Jekyll и передаёт артефакт job deploy; публикация выполняется в окружении github-pages. Сборки самого приложения в этом workflow нет.

- [Первый успешный прогон](https://github.com/Valdemar25/project/actions/runs/49799805136) — коммит [1e5a225](https://github.com/Valdemar25/project/commit/1e5a2252647cac2173fbab1ed197c99e51533807); опубликованы четыре страницы.
- [Успешный автоматический прогон после изменения](https://github.com/Valdemar25/project/actions/runs/49800299038) — событие push, коммит [e7f84cd](https://github.com/Valdemar25/project/commit/e7f84cd1badb43659ca402b4f1d26b5fd22a78da); в docs/index.md добавлен раздел «Пример на каждый день».

В обоих прогонах jobs build и deploy завершились успешно. После второго деплоя новый раздел появился на публичной главной странице; остальные страницы открываются по относительным ссылкам. Исходники старой HLD-диаграммы сохранены в репозитории для Wiki, но исключены из сборки пользовательского сайта.
