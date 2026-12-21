---
title: "Hardening OpenCode: permissions + guard plugin"
date: 2026-09-11
draft: false
description: "A minimal OpenCode hardening guide: permission rules, removing the obsolete list tool, closing .env bypasses and a guard plugin"
images: []
tags: ["OpenCode", "Security"]
lightgallery: true
---

Default OpenCode is too trusting: almost everything is `allow`. Below is the minimum that closes real risks without going overboard.

<!--more-->

## 1. Layers of protection

1. `permission` in `opencode.jsonc` — a declarative layer (`ask/allow/deny`).
2. The `tool.execute.before` plugin — a hard `deny` that cannot be bypassed with `always`.
3. `AGENTS.md` — an instruction telling the model not to touch secrets.

## 2. Remove the dead `list` tool

The `list` tool was removed from the code (`packages/opencode/src/tool/ls.ts`, PR #22672), from `/docs/tools/` and `/docs/permissions/`. Directory listings are now handled by `read`. Remove the `list` section from your config — the schema at `https://opencode.ai/config.json` still tolerates the key, but it has no effect.

Check:

```bash
opencode debug config
```

It should return `EXIT:0` without `ConfigInvalidError`.

## 3. Rules: broad first, narrow last

According to `/docs/permissions/`, the **last matching rule wins**. Therefore:

```jsonc
"bash": {
  "*": "ask",
  "git *": "allow",
  "git push*": "ask",
  "git push --force*": "deny"
}
```

A regular `push` asks for confirmation, `--force` is always denied. `*` masks match zero or more arbitrary characters, and a leading `~/` is home-expanded for `external_directory`.

## 4. Closing the `.env` bypass

`read/edit: .env deny` can be bypassed via `cat .env` and `grep`. Therefore:

- add `"*.env*": "deny"` to `bash`,
- change the pattern from `.env*` to `*.env*` (this also catches `prod.env`),
- add a `grep` section with the same `deny` rules as in `read`.

For reference, the docs default is: `*.env`, `*.env.*` — `deny`, `*.env.example` — `allow`.

## 5. Guard plugin

`~/.config/opencode/plugins/guard.js`:

```js
export const Guard = async () => {
  // 1. Secret paths
  const SECRET_PATHS = [".env", ".ssh/", ".gnupg/", ".zshrc", ".config/"];
  // 2. Blocked binaries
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

The plugin only sees tool calls made by the model, not your manual input in zsh. Check: `node --check guard.js`, then restart opencode (plugins are loaded only at startup).

## 6. What next

- `share: "disabled"`, `webfetch: "ask"` — against exfiltration,
- `agent: { explore: { permission: { edit: "deny" } } }`,
- `experimental.policies` to restrict providers,
- `600` permissions on the config, and a backup in a private repo.
