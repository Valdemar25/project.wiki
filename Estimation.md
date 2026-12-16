# Оценка трудоёмкости и календарное планирование

Эталон — [#9](https://github.com/Valdemar25/project/issues/9) (4 ч). Индивидуальная относительная оценка (Planning Poker), далее для M1 — PERT: E=(O+4M+P)/6; σ=(P−O)/6. В поле Estimate записана итоговая оценка в часах.

| Issue | O | M | P | E, ч | σ, ч |
|---|---:|---:|---:|---:|---:|
| [#5](https://github.com/Valdemar25/project/issues/5) | 8 | 12 | 16 | 12 | 1,33 |
| [#6](https://github.com/Valdemar25/project/issues/6) | 3 | 5 | 7 | 5 | 0,67 |
| [#7](https://github.com/Valdemar25/project/issues/7) | 3 | 4 | 7 | 4,33 | 0,67 |
| [#8](https://github.com/Valdemar25/project/issues/8) | 4 | 6 | 8 | 6 | 0,67 |
| [#9](https://github.com/Valdemar25/project/issues/9) | 2 | 4 | 6 | 4 | 0,67 |

Исполнитель — 1 человек, 5 ч/день; длительность = ceil(Estimate / 5). Учебный календарь: пн–пт, включая новогодние даты. Базовая трудоёмкость 73,33 чел.-ч; резерв 15% = 11 чел.-ч, всего 84,33 чел.-ч. 15% учитывают умеренную неопределённость интеграции и тестирования.

## Майлстоуны и календарь

- [M1 — MVP и базовый CRUD](https://github.com/Valdemar25/project/milestone/1): до 25.12.2026.
- [M2 — Полный набор функций](https://github.com/Valdemar25/project/milestone/2): до 05.01.2027.
- [M3 — Проверка и релиз 1.0](https://github.com/Valdemar25/project/milestone/3): до 12.01.2027.

Спринты: 16–29.12.2026 и 30.12.2026–12.01.2027. Технический CPM — 10 рабочих дней; критические цепочки: [#5](https://github.com/Valdemar25/project/issues/5) → [#6](https://github.com/Valdemar25/project/issues/6) → [#12](https://github.com/Valdemar25/project/issues/12) → [#13](https://github.com/Valdemar25/project/issues/13) → [#14](https://github.com/Valdemar25/project/issues/14) → [#15](https://github.com/Valdemar25/project/issues/15) и [#5](https://github.com/Valdemar25/project/issues/5) → [#8](https://github.com/Valdemar25/project/issues/8) → [#11](https://github.com/Valdemar25/project/issues/11) → [#14](https://github.com/Valdemar25/project/issues/14) → [#15](https://github.com/Valdemar25/project/issues/15). TF/FF критических задач = 0/0; #7 — 2/2, #9 — 3/3, #10 — 1/1, #16 и #17 — 2/2. При одном исполнителе календарь последовательный: 19 дней плюс 1 день временного буфера (12.01.2027).

Crashing: второй исполнитель для независимых ветвей после #5. Fast tracking: предварительная подготовка сценариев #14 параллельно разработке; итоговые тесты — после завершения функций. Риск — переделка сценариев.

[Доска проекта](https://github.com/users/Valdemar25/projects/1)
- [Estimates](https://github.com/users/Valdemar25/projects/1/views/2)
- [Blocked Tasks](https://github.com/users/Valdemar25/projects/1/views/3)
- [Road Map](https://github.com/users/Valdemar25/projects/1/views/4)
- [Текущий спринт](https://github.com/users/Valdemar25/projects/1/views/5)

Факт и отклонения записываются в комментариях [#6](https://github.com/Valdemar25/project/issues/6) и [#8](https://github.com/Valdemar25/project/issues/8) после реализации и ревью.
