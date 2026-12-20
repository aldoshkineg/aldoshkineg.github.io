---
title: "Hardening OpenCode: permissions + guard-плагин"
date: 2026-09-11
draft: false
description: "Минимальный харденинг OpenCode: permission-слой, удаление мертвого list, закрытие обхода .env и guard-плагин"
images: []
tags: ["OpenCode", "Security"]
lightgallery: true
---

Дефолтный OpenCode слишком доверчив: почти все `allow`. Ниже — минимум, который закрывает реальные риски без паранойи.

<!--more-->

## 1. Слои защиты

1. `permission` в `opencode.jsonc` — декларативный слой (`ask/allow/deny`).
2. Плагин `tool.execute.before` — жесткий `deny`, который не обходится через `always`.
3. `AGENTS.md` — инструкция модели не лезть в секреты.

## 2. Удаляем мертвый `list`

Тул `list` удален из кода (`packages/opencode/src/tool/ls.ts`, PR #22672), из `/docs/tools/` и `/docs/permissions/`. Листинг директорий теперь делает `read`. Секцию `list` из конфига удаляем — в схеме `https://opencode.ai/config.json` ключ пока терпится, но ни на что не влияет.

Проверка:

```bash
opencode debug config
```

Должен вернуть `EXIT:0` без `ConfigInvalidError`.

## 3. Правила: широкое первым, узкое последним

По `/docs/permissions/` побеждает **последнее совпавшее правило**. Поэтому:

```jsonc
"bash": {
  "*": "ask",
  "git *": "allow",
  "git push*": "ask",
  "git push --force*": "deny"
}
```

Обычный `push` спрашивает, `--force` всегда запрещен. Маски `*` — это ноль и более любых символов, `~/` в начале — home-expansion для `external_directory`.

## 4. Закрываем обход `.env`

`read/edit: .env deny` обходится через `cat .env` и `grep`. Поэтому:

- в `bash` добавляем `"*.env*": "deny"`,
- паттерн меняем с `.env*` на `*.env*` (ловит и `prod.env`),
- добавляем секцию `grep` с теми же `deny` что и в `read`.

Дефолт из доков для ориентира: `*.env`, `*.env.*` — `deny`, `*.env.example` — `allow`.

## 5. Guard-плагин

`~/.config/opencode/plugins/guard.js`:

```js
export const Guard = async () => {
  // 1. Секретные пути
  const SECRET_PATHS = [".env", ".ssh/", ".gnupg/", ".zshrc", ".config/"];
  // 2. Заблокированные бинарники
  const BLOCKED = [/(^|[;&|(\s])sudo(\s|$)/, /(^|[;&|(\s])gpg(\s|$)/];
  return {
    "tool.execute.before": async (input, output) => {
      const a = output.args || {};
      if (["read", "edit", "grep", "glob"].includes(input.tool)) {
        if (
          [a.filePath, a.path, a.pattern].some(
            (s) => typeof s === "string" && SECRET_PATHS.some((p) => s.includes(p)),
          )
        )
          throw new Error("guard: blocked secrets path");
      }
      if (input.tool === "bash" && BLOCKED.some((re) => re.test(String(a.command || ""))))
        throw new Error("guard: blocked bash");
    },
  };
};
```

Плагин видит только вызовы тулов моделью, а не ваш ручной ввод в zsh. Проверка: `node --check guard.js`, затем рестарт opencode (плагины грузятся только при старте).

## 6. Что дальше

- `share: "disabled"`, `webfetch: "ask"` — против эксфильтрации,
- `agent: { explore: { permission: { edit: "deny" } } }`,
- `experimental.policies` для ограничения провайдеров,
- `600` на конфиге, бэкап в приватный репо.
