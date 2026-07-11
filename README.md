# alansynn/scoop

Scoop bucket for [AlanSynn](https://github.com/AlanSynn)'s tools.

## Apps

| App | Install |
| --- | ------- |
| [onote](https://github.com/AlanSynn/onote) — terminal-native Obsidian-compatible Markdown vault client | `scoop install onote` |

## Usage

```pwsh
scoop bucket add alansynn https://github.com/alansynn/scoop
scoop install onote
```

Manifests live under `bucket/`. Each app's version/hash track its upstream
release via `checkver` + `autoupdate`, and the onote release workflow bumps
this bucket on each `v*` tag.
