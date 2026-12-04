# Submitting a plugin

1. Publish your plugin in its own public repository, with a license.
2. For each version, attach a `.zip` of the plugin to a release of that repository, as a release asset.
3. Open a pull request here that adds (or updates) `plugins/<id>.toml`.

The checks below run on every pull request. A maintainer also reads the plugin's code before merging, and may decline plugins that are misleading, harmful or not about ConstructCraft.

## The entry

`plugins/<id>.toml`, named after the plugin's `id`:

```toml
id = "quick_rooms"                    # the id in your plugin.toml
name = "Quick rooms"
description = "Rectangular rooms in one step, and wall totals by type."
authors = ["Your Name"]
license = "MIT"                       # SPDX, as in your repository
repository = "https://github.com/you/quick_rooms"
homepage = "https://you.example/quick_rooms"   # optional
tags = ["architecture", "rooms"]               # optional, up to 8

[[versions]]
version = "0.1.0"                     # the version in your plugin.toml
api = 3                               # the api in your plugin.toml
url = "https://github.com/you/quick_rooms/releases/download/v0.1.0/quick_rooms.zip"
sha256 = "…"                          # sha256sum quick_rooms.zip
permissions = []                      # e.g. ["files"]; the permissions in your plugin.toml
path = "quick_rooms"                  # optional: the folder of plugin.toml in the zip
min_app = "0.10.0"                    # optional: the oldest ConstructCraft it works with
notes = "First release."              # optional
```

Add a new `[[versions]]` table for each release and keep the older ones; ConstructCraft offers the newest one its plugin API supports.

## The archive

- A `.zip` uploaded as a **release asset**. GitHub's automatic "Source code" archives are not guaranteed to keep the same bytes, so their checksum can change.
- `plugin.toml` sits at the root of the zip, in its single top-level folder, or in the folder given by `path`.
- Its `id`, `version`, `api` and `permissions` match the entry, and its `main` file (`main.lua` by default) is there.
- At most 20 MB, 2000 files and 50 MB unpacked; no absolute paths, `..` or symbolic links.
- A published version never changes: to fix it, release a new version.

## Checking locally

With Python 3.11 or newer:

```sh
python scripts/index.py check                                   # the entries
python scripts/index.py check --download --only quick_rooms     # your archives
python -m unittest discover -s tests                            # the checker's tests
```

You do not need to edit `index.json`: it is rebuilt when the pull request is merged.

## Permissions

`api = 3` is the current plugin API (ConstructCraft 0.15.0 and later); api 1 and 2 plugins still load. Set `min_app = "0.15.0"` on api 3 versions.

- `files`: read or write any file through ConstructCraft's commands (import, export, save).
- `tools`: run an external program that the user approves and configures, such as a simulator. The plugin declares it in `[[tools]]`.
- `network` (api 3): fetch `https://` URLs, only on the hosts listed in `allowed_hosts`, into the plugin's own cache. The user allows it per plugin.

Ask only for what the plugin needs, and say why in its description. Without `network`, plugins have no network access.

With api 2 a plugin often does not need `files`: it can instead receive just the file the user picks, through the `save_path` and `open_path` parameters.

With api 2 the archive check also looks for every `[[buttons]]` icon (an `.svg` of at most 64 KiB) and refuses `[[tools]]` without the `tools` permission. With api 3 it refuses the `network` permission without `allowed_hosts`, and `allowed_hosts` without the `network` permission; `network`, `allowed_hosts` and `[[catalogs]]` need api 3.
