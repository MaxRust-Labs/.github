<img width="100%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/banner-ru.svg" alt="MaxRust Labs" />

[English](https://github.com/MaxRust-Labs) · **Русский** · [Rust SDK](https://github.com/MaxRust-Labs/max-rust) · [Дорожная карта](#roadmap)

Мы создаём открытые инструменты для MAX. Уже сейчас можно встроить Rust SDK в своё приложение или переписываться из терминала. Параллельно мы разрабатываем MaxGram, клиент для Android с прямым подключением к MAX.

## С чего начать

- **Встроить MAX в приложение на Rust:** [Быстрый старт MaxRust](https://github.com/MaxRust-Labs/max-rust/blob/main/docs/README.md#быстрый-старт-за-60-секунд).
- **Переписываться из терминала:** [Сборка и запуск MaxCLI](https://github.com/MaxRust-Labs/max-cli#maxcli).
- **Попробовать прототип для Android:** [Сборка MaxGram](https://github.com/MaxRust-Labs/max-android#build-maxgram).

MaxWeb, MaxServer и шесть HTTP SDK пока на этапе планирования. В их репозиториях сейчас только документация.

## Проекты

<a href="https://github.com/MaxRust-Labs/max-rust"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-rust-ru.svg" alt="max-rust · Rust SDK для Mobile" /></a> <a href="https://github.com/MaxRust-Labs/max-web"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-web-ru.svg" alt="max-web · Независимая библиотека Web MAX" /></a>

<a href="https://github.com/MaxRust-Labs/max-cli"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-cli-ru.svg" alt="max-cli · Терминальный клиент на Ratatui" /></a> <a href="https://github.com/MaxRust-Labs/max-android"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-android-ru.svg" alt="max-android · MaxGram и мост UniFFI" /></a>

<a href="https://github.com/MaxRust-Labs/max-server"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-server-ru.svg" alt="max-server · Адаптеры Mobile и Web, REST API" /></a> <a href="https://github.com/MaxRust-Labs/max-sdks"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-sdks-ru.svg" alt="max-sdks · Инструменты для шести HTTP-клиентов" /></a>

**Попробовать MaxRust** · [Быстрый старт](https://github.com/MaxRust-Labs/max-rust/blob/main/docs/README.md) · [Примеры](https://github.com/MaxRust-Labs/max-rust/tree/main/crates/max-client/examples) · [Архитектура](https://github.com/MaxRust-Labs/max-rust/blob/main/docs/architecture.md)

MaxRust и MaxWeb развиваются как независимые библиотеки Rust. MaxCLI и MaxGram работают напрямую через Mobile. MaxServer объединит два протокола за единым HTTP API для шести языковых SDK.

**[Дорожные карты семи проектов до 0.2.0](https://github.com/MaxRust-Labs/.github/blob/main/ROADMAP.ru.md)** · [MaxCLI](https://github.com/MaxRust-Labs/max-cli) · [MaxRust v0.1.2](https://github.com/MaxRust-Labs/max-rust/releases/tag/v0.1.2)

<a name="roadmap"></a>

## Дорожная карта до 1.0.0

**MaxRust · 0.1.2**   /   **Следующий этап · 0.2**. Проекты развиваются параллельно. Для каждого этапа указано, что нужно проверить перед переходом к следующему.

| Версия | Этап | Критерии готовности |
| --- | --- | --- |
| `0.1.2` | **Мобильный SDK** | В MaxRust осталось пять библиотечных крейтов. MaxCLI и MaxGram собираются в своих репозиториях. |
| `0.2` | **Архитектура** | Вынести CLI и UniFFI из мобильного SDK. Проверить MaxWeb отдельно, собрать MaxGram в CI и сверить тестовый API MaxServer с OpenAPI. |
| `0.3` | **Подключение** | Проверить вход, восстановление сессии и выход через Mobile и Web. Запустить несколько независимых подключений в Docker. |
| `0.4` | **Переписка** | Проверить историю, отправку, ответы, правку и удаление в обоих клиентах. Добавить события WebSocket и проверить SDK для TypeScript и Python. |
| `0.5` | **Медиа и синхронизация** | Передавать файлы и голосовые сообщения. Восстанавливать историю и очередь отправки после перезапуска. Проверить повторную доставку подписанных вебхуков и SDK для Go и PHP. |
| `0.6` | **Контакты и группы** | Управлять контактами, группами и сессиями. Искать чаты и сообщения. Добавить Java и C# и прогнать общий тест на всех шести SDK. |
| `0.7` | **Оптимизация** | Сравнить задержку, память, трафик и расход батареи Android. Проверить сбалансированный, быстрый, экономные и ручной режимы, а также комбинации Cargo features. |
| `0.8` | **Полный набор функций** | Опубликовать матрицу возможностей, завершить экраны Android, сверить SDK с OpenAPI и проверить резервное копирование и восстановление сервера. |
| `0.9` | **Открытая бета** | Зафиксировать публичные интерфейсы. Проверить миграции, изоляцию аккаунтов и работу под нагрузкой. Провести 72-часовой тест с обрывами связи и устранить блокирующие ошибки. |
| `1.0.0-rc` | **Релиз-кандидат** | Проверить чистую установку, обновление, подписанный APK, контейнеры, пакеты, контрольные суммы и руководства на двух языках. |
| `1.0.0` | **Общий релиз** | Одновременно выпустить MaxRust, MaxWeb, MaxCLI, MaxGram, MaxServer и шесть SDK с таблицей совместимости. |

---

MaxRust Labs — независимый проект сообщества. Мы не связаны с MAX или VK.
