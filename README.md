Templates for AMP. Straight vibe coding over here. If stuff broke, ask for fix and AI overlord will answer.

## Templates

| Files | Server target | Notes |
|---|---|---|
| `tarkov-fika-4-1.*` | SPT 4.1.x + Fika 2.4 | "Tarkov (Fika Mod) 4.1.0+" — Windows/Linux, x86_64 only |
| `tarkov-fika-5-0.*` | SPT 5.0.x + Fika 3.0 | "Tarkov (Fika Mod) 5.0.0+" — Windows/Linux, x86_64 + ARM64 |

## Version separation

Each SPT major version gets its own file set so you can tell at a glance which template
matches which server version:

- `tarkov-fika-4-1` = SPT 4.1 line (Fika 2.x)
- `tarkov-fika-5-0` = SPT 5.0 line (Fika 3.x)

Both sets coexist in this repo with separate `Meta.AppConfigId` GUIDs, so they can be
installed side by side or on separate instances.

## SPT 5.0 install notes

- 5.0 needs a **fresh install** — do not extract over an existing 4.1 install.
- Requires EFT client **1.3.5.1** (build 48982) and .NET 10.0.9+.
- Server is HTTPS-only with a self-signed certificate — clients will see a cert warning.
- All mods at 4.1.x or older are incompatible; reinstall client mods against SPT 5.0.