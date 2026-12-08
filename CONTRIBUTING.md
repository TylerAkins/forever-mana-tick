# Contributing

Forever Mana Tick is a World of Warcraft Forever addon written for WoW's Lua 5.1 environment. The installed addon has no external runtime dependencies. Go tools build and validate the package.

## Prerequisites

Install Go (the version declared in `go.mod`), LuaJIT or Lua 5.1, and Git. Git is used for the local version stamp in the built TOC.

## Run the checks

From the repository root:

```sh
luajit -b ForeverManaTick.lua /dev/null
luajit tests/runtime.lua
go test ./...
```

On Windows PowerShell, use `NUL` instead of `/dev/null`.

The runtime fixture models the client API and restricted-value behavior. It does not prove in-game visual placement or WoW's full taint behavior. Follow the checklist in [development notes](docs/DEVELOPMENT.md) before release.

## Build and install

Build a clean addon tree in `.compiled/ForeverManaTick`:

```sh
go run ./cmd/fmt compile-addon
```

Install it into the Forever client:

```sh
go run ./cmd/fmt compile-addon --install
```

The default install path is `/Applications/World of Warcraft/_forever_/Interface/AddOns` on macOS. Use `--addons-dir /path/to/Interface/AddOns` or the `WOW_FOREVER_ADDONS` environment variable for another client. Add `--dry-run` to list the build files without writing them.

## Package a release

```sh
bash tools/package.sh
```

The script validates the version and `RELEASE_NOTES.md`, then writes `.release/ForeverManaTick-<version>.zip` with a matching `.manifest.txt`. It requires `bash`, `zip`, and `shasum`; on Windows, run it in WSL or an environment that provides them.

Follow [release setup](docs/RELEASING.md) for versioning, tag publication, and CurseForge setup. Do not publish, push, or change release automation without explicit authorization.

## Attribution and license

Keep the original MIT attribution and license intact. The installed addon is distributed under the [MIT license](LICENSE). Go development tooling adapted from forever-quest-markers is GPL-3.0-or-later. See [ATTRIBUTION.md](ATTRIBUTION.md).
