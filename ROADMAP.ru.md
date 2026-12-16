[English](ROADMAP.md) · [Русский](ROADMAP.ru.md) · [Все планы](https://github.com/MaxRust-Labs/.github/blob/main/ROADMAP.ru.md) · [Milestone 0.2.0](https://github.com/MaxRust-Labs/.github/milestone/1)

# MaxRust Labs · 0.2.0

Семь независимых планов, 54 задачи и общий этап 0.2.0.

MaxRust и MaxWeb развиваются как независимые библиотеки Rust. MaxCLI и MaxGram работают напрямую через Mobile. MaxServer объединит два протокола за единым HTTP API для шести языковых SDK.

## Планы проектов

| Проект | Результат | Плановые версии | Задачи |
|---|---|---|---|
| [max-rust](https://github.com/MaxRust-Labs/max-rust/blob/main/ROADMAP.ru.md) | Rust SDK для Mobile | 0.1.2 – 0.1.9 → 0.2.0 | [9](https://github.com/MaxRust-Labs/max-rust/milestone/1) |
| [max-cli](https://github.com/MaxRust-Labs/max-cli/blob/main/ROADMAP.ru.md) | Терминальный клиент на Ratatui | 0.1.0 – 0.1.6 → 0.2.0 | [8](https://github.com/MaxRust-Labs/max-cli/milestone/1) |
| [max-android](https://github.com/MaxRust-Labs/max-android/blob/main/ROADMAP.ru.md) | MaxGram и мост UniFFI | 0.1.1 – 0.1.7 → 0.2.0 | [8](https://github.com/MaxRust-Labs/max-android/milestone/1) |
| [max-web](https://github.com/MaxRust-Labs/max-web/blob/main/ROADMAP.ru.md) | Независимая библиотека Web MAX | 0.1.0 – 0.1.6 → 0.2.0 | [8](https://github.com/MaxRust-Labs/max-web/milestone/1) |
| [max-server](https://github.com/MaxRust-Labs/max-server/blob/main/ROADMAP.ru.md) | Адаптеры Mobile и Web, REST API | 0.1.0 – 0.1.8 → 0.2.0 | [10](https://github.com/MaxRust-Labs/max-server/milestone/1) |
| [max-sdks](https://github.com/MaxRust-Labs/max-sdks/blob/main/ROADMAP.ru.md) | Инструменты для шести HTTP-клиентов | 0.1.0 – 0.1.4 → 0.2.0 | [6](https://github.com/MaxRust-Labs/max-sdks/milestone/1) |
| [.github](https://github.com/MaxRust-Labs/.github/blob/main/ROADMAP.ru.md) | Координация и MAX Watch | 0.1.0 – 0.1.3 → 0.2.0 | [5](https://github.com/MaxRust-Labs/.github/milestone/1) |

Ссылки в таблице ведут к задачам GitHub. Номера обозначают плановые версии до выпуска тегов.

| Версия | Работа | Критерии готовности |
|---|---|---|
| [0.1.0](https://github.com/MaxRust-Labs/.github/issues/1) | Обновить профиль, добавить MaxCLI и указатель планов семи проектов | В обеих языковых версиях доступны карточки, дорожные карты, задачи и этапы |
| [0.1.1](https://github.com/MaxRust-Labs/.github/issues/2) | Описать версии компонентов, внешних клиентов, API и хранилищ в общем реестре | Markdown соответствует данным реестра. Для каждой проверки есть дата, сценарии и результат |
| [0.1.2](https://github.com/MaxRust-Labs/.github/issues/3) | Ежедневно сверять публичные версии Mobile и Web, запускать офлайн-тесты и поддержать ручной запуск | Новое значение создаёт одну задачу, повтор её не дублирует. Недоступный источник виден отдельно. Проверка с аккаунтом только вручную |
| [0.1.3](https://github.com/MaxRust-Labs/.github/issues/4) | Свести версии, открытые проблемы совместимости и прогресс Milestones | Сверить сводку с GitHub для семи проектов, включая проекты без тегов |
| [0.2.0](https://github.com/MaxRust-Labs/.github/issues/5) | Проверить готовность экосистемы к переходу на 0.3 | У шести продуктов закрыты этапы 0.2.0, нет блокирующих регрессий P0 и P1, ссылки RU и EN работают |

## Если MAX изменился

Планируем ежедневно проверять публичные версии Mobile и Web и запускать офлайн-тесты через [MAX Watch](https://github.com/MaxRust-Labs/.github/issues/3). Сервер может измениться без обновления клиента. Перед релизом и после сообщений о сбоях проверяем работу с аккаунтом вручную. Данные аккаунта в CI не передаём.

Каждый подтверждённый сбой закрепляем регрессионным тестом. Срочное исправление получает ближайший свободный номер патча затронутого проекта. Сдвигаем плановые номера в обеих версиях документа и в задачах, переносим исправление в main. Теги не переиспользуем.

P0 — потеря доступа или риск потери данных. Приостанавливаем работу над затронутым компонентом и выпускаем исправление. P1 — сбой основной функции, блокирующий следующий выпуск. P2 — регрессия дополнительной функции. P3 — необязательное улучшение.
