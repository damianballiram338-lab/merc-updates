# Merc updates

Release downloads and changelog for **Merc** (mercaiindustries.store).

This repo intentionally contains **no source code** — Merc's actual
source lives in a separate private repo. This one exists only so
`Merc.app` and the cross-platform installer can check
`https://api.github.com/repos/damianballiram338-lab/merc-updates/releases/latest`
for a newer version, and so anyone can download the latest release
without needing access to the private source repo.

**Latest release:** see the [Releases page](../../releases/latest).

## What "update" means today

Merc checks this repo's latest release on startup and shows a banner if
a newer version exists. Clicking it opens this repo's release page in
your browser — nothing downloads or installs automatically. Download
the new release archive and re-run the installer (`Install on Mac.command` /
`Install on Windows.bat` / `Install on Linux.sh`) the same way you did
the first time.
