# bloodls

A tiny [eza](https://github.com/eza-community/eza) clone written in [Blood](https://blood-lang.org/),
the pre-alpha systems language. Built on 2026-12-30 against **Blood
0.0.28**. Blood is early pre-alpha with no backward compatibility, so
expect this code to need changes as the language moves.

## Usage

```
bloodls [OPTIONS] [PATH...]
  -a            show hidden entries (names starting with .)
  -l            long format: permissions, size, modified (UTC), name
  --sort KEY    name (default, dirs first), size (largest first),
                or date (newest first)
  -r            reverse the sort order
  --plain       no colors
  -h, --help    this help
  -V, --version version
```

```sh
bloodls
bloodls -la ~/workspace
bloodls -l --sort=size .
bloodls --sort=date -r src/
```

Entries get a text icon (▸ directory, ↪ symlink, ◧ image, ♪ audio,
▶ video, ▦ archive, ≡ document, </> code, * executable, • other) and
a color by type/extension when stdout is a terminal (honoring
`NO_COLOR`). Sizes are human-readable; directories show their own
`st_size`, not a recursive total.

## Limits

- One entry per line — no grid/column layout, no `--tree`, no git
  status column, no extended attributes.
- Modified times in `-l` are **UTC**, not local time.
- Symlink targets are not shown.

## Build

```sh
blood check && blood test && blood build   # produces ./bloodls
```

MIT licensed; see `LICENSE`.
