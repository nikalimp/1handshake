# 1handshake — приложение

Начни с `README.md` и `SETUP.md`. Данные участников, фотографии и секреты не включай в репозиторий.

- Исходные дизайн-токены хранятся в `design/tokens.json`. После изменений выполни `npm run tokens`.
- Изменения кода проверь через `npm run lint` и `npm run build`.

## Работа агента

- Используй часовой пояс `Europe/Moscow` для сроков, расписаний и отчётов.
- Задачи читай только через Студию. Не создавай, не редактируй и не закрывай задачи. Итог проверки передай в ответе.
- Свои идеи помечай «Предложение агента». Решения по MVP принимает Ник.

## Публикация

1. Проверь обновления через `git fetch origin main`. Создай ветку `claude/<задача>` от свежей `origin/main`.
2. Проверь состав изменений. Включай в коммит только свои правки.
3. Любые изменения, включая документацию, публикуй по `website-publish` только через PR в `main`. Отправляй только свою ветку.
4. Прямой push и запись через API в `main` и `master` запрещены. Не публикуй напрямую на хостинг.
5. Проверь результаты CI для последнего коммита PR. Не обходи проверки. После слияния проверь выкладку.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
