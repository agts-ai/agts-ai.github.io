# AGTS AI — публикационная площадка

Статический сайт на Hugo для материалов команд. Собирается и публикуется
через GitHub Actions на GitHub Pages.

- Сайт: https://agts-ai.github.io (EN по умолчанию)
- Русская версия: https://agts-ai.github.io/ru/
- Репозиторий: https://github.com/agts-ai/agts-ai.github.io

## Как это устроено

- `content/en/` — английские страницы (корень сайта);
- `content/ru/` — русские страницы (`/ru/`);
- `i18n/en.yaml`, `i18n/ru.yaml` — все строки интерфейса;
- `data/teams.yaml` — команды (название, описание EN/RU, цвет);
- `data/sources.yaml` — источники материалов;
- `layouts/` и `assets/css/main.css` — оформление без внешних зависимостей;
- `.github/workflows/hugo.yml` — сборка и деплой на Pages.

Таксономии заданы в `hugo.toml`: `team = "teams"`, `source = "sources"`,
`tag = "tags"`. В шапке статьи используются **множественные** ключи:
`teams: ["creative"]`, `sources: ["internal"]`, `tags: [...]` — так Hugo
строит страницы `/teams/creative/`, `/sources/internal/` и `/tags/<тег>/`.

## Локальная сборка

Нужен Hugo Extended (версия из workflow — 0.128.0).

```bash
hugo server -D          # предпросмотр с черновиками
hugo --minify --gc      # production-сборка в public/
```

## Публикация материала

См. `CONTRIBUTING.md`: один Markdown-файл + корректная шапка.

## Деплой

Push в `main` → GitHub Actions собирает сайт и публикует его на Pages.
Отдельный сервер не нужен.
