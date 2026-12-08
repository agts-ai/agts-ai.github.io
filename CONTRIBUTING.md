# Как опубликовать или исправить статью

Материалы живут в этом репозитории. Публикация = один Markdown-файл и
один коммит в `main`. Через пару минут сайт обновится сам.

## Куда класть файл

| Язык | Каталог | Адрес |
|---|---|---|
| English (по умолчанию) | `content/en/articles/<год>/` | `https://agts-ai.github.io/articles/...` |
| Русский | `content/ru/articles/<год>/` | `https://agts-ai.github.io/ru/articles/...` |

Имя файла — латиницей, через дефис: `ai-agents-in-support.md`. Оно
становится адресом страницы.

Если статья есть на обоих языках — это **два файла с одинаковым именем**
в `content/en/...` и `content/ru/...`. Hugo свяжет их как переводы, и
переключатель языка будет вести на нужную версию.

## Способ 1 — через сайт GitHub (без терминала)

1. Откройте https://github.com/agts-ai/agts-ai.github.io
2. Перейдите в `content/en/articles/2026/` (или `content/ru/...`).
3. **Add file** → **Create new file** (или откройте существующий файл →
   карандаш **Edit**).
4. Вставьте шаблон ниже, заполните шапку и текст.
5. Внизу: **Commit changes** → ветка `main`.
6. Дождитесь зелёной галочки в **Actions** — сайт обновился.

## Способ 2 — через терминал

```bash
git clone git@github.com:agts-ai/agts-ai.github.io.git
cd agts-ai.github.io
hugo new content en/articles/2026/my-article.md
# отредактировать файл, затем:
git add content/en/articles/2026/my-article.md
git commit -m "article: my article"
git push
```

## Шаблон шапки

```yaml
---
title: "Article title"
date: 2026-12-08T12:00:00+03:00
authors: ["Author name"]
teams: ["creative"]         # creative | research | engineering
sources: ["internal"]       # internal | telegram | site | youtube | manual
source_url: ""              # link to the original, if any
tags: ["process", "publishing"]
summary: "One sentence: what the article is about."
draft: true                 # remove after review
---
```

### Поля

| Поле | Обязательно | Что значит |
|---|---|---|
| `title` | да | Заголовок для карточки и страницы |
| `date` | да | Дата публикации, ISO 8601 с часовым поясом |
| `teams` | да | Команда-автор, ключ из `data/teams.yaml` (список) |
| `sources` | да | Откуда материал, ключ из `data/sources.yaml` (список) |
| `source_url` | нет | Ссылка на оригинал |
| `tags` | нет | 2–4 тега |
| `summary` | да | Одно предложение для карточки и соцсетей |
| `draft` | да | `true` — не публикуется, `false` — публикуется |

## Исправление статьи

Любая правка — это тот же файл: откройте его в GitHub, нажмите
карандаш, измените текст и закоммитьте. История правок сохраняется в
Git, ошибочную версию всегда можно вернуть.

## Правила

- Одна статья — один файл. Картинки — в `static/images/<слаг>/`.
- Ссылки на источники обязательны, если материал не полностью авторский.
- Никаких паролей, токенов, персональных данных, внутренних адресов и
  скриншотов с секретами.
- Черновик живёт с `draft: true`, пока его не посмотрел редактор.

## Новая команда или источник

Добавьте запись в `data/teams.yaml`:

```yaml
marketing:
  name: "Marketing"
  desc_en: "Cases, channels, analytics."
  desc_ru: "Кейсы, каналы, аналитика."
  color: "#c084fc"
```

Или в `data/sources.yaml`:

```yaml
partner:
  name_en: "Partner"
  name_ru: "Партнёр"
```

После этого ключ можно использовать в шапке статьи.
