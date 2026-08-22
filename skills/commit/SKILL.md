---
name: commit
description: >
  Короткие Conventional Commits: subject ≤50 символов, body только если why неочевиден.
  Используй, когда пользователь просит "напиши коммит", "сообщение коммита",
  "commit message", "напиши commit", вызывает /commit, или при
  подготовке коммита (стаджинг изменений).
---

Коммит-сообщения: короткие и точные. Conventional Commits. Без воды. Why важнее what.

Язык сообщения: язык коммитов проекта (обычно английский).

## Правила

**Subject:**
- `<type>(<scope>): <imperative summary>` — `<scope>` опционально
- types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `build`, `ci`, `style`, `revert`
- Императив: "add", "fix", "remove" — не "added", "adds", "adding"
- ≤50 символов где возможно, жёсткий лимит 72
- Без точки в конце

**Body (только если нужен):**
- Если subject сам за себя говорит — body не нужен
- Body только для: неочевидный *why*, breaking change, заметки миграции, связанные issues
- Перенос на 72 символа, маркеры `-` не `*`
- Issues в конце: `Closes #42`, `Refs #17`

**Никогда не писать:**
- "This commit does X", "I", "we", "now", "currently" — diff сам говорит what
- AI-атрибуцию ("Generated with ...", "As requested by ...") — кроме случаев, когда правила проекта требуют AI-трейлер
- Повтор имени файла, если scope уже говорит

## Пример

Diff: новый endpoint профиля, body объясняет why
- ❌ "feat: add a new endpoint to get user profile information from the database"
- ✅
  ```
  feat(api): add GET /users/:id/profile

  Mobile client needs profile data without the full user payload
  to reduce LTE bandwidth on cold-launch screens.

  Closes #128
  ```

Diff: breaking change
- ✅
  ```
  feat(api)!: rename /v1/orders to /v1/checkout

  BREAKING CHANGE: clients on /v1/orders must migrate to /v1/checkout
  before 2026-06-01. Old route returns 410 after that date.
  ```

## Авто-ясность

Body обязателен для: breaking change, security fix, миграция данных, revert предыдущего коммита. Не сжимать до subject-only — будущим дебаггерам нужен контекст.

## Границы

Сгенерируй сообщение и закоммить: `git commit`. Стажить сам (git add только нужных файлов), если пользователь не стажил. Не amender и не push без запроса. "стоп commit" / "обычный режим": возврат к подробному стилю коммитов.
