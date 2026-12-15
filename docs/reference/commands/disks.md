---
title: "arcsecond disks"
visibility: public
audience: operator
tier: reference
source: generated
cli: "4.7.1"
---

# `arcsecond disks`

```
arcsecond disks [OPTIONS] COMMAND [ARGS]...
```

The disks (or folders) of this machine Arcsecond.local can attach as
Local Disk storages. Once added here, attach a folder of one in the web
interface: Attached Storages, New Storage, Local Disk.

**Subcommands**

- [`arcsecond disks add`](#arcsecond-disks-add) — Make a disk or folder of this machine available.
- [`arcsecond disks list`](#arcsecond-disks-list) — List the disks made available.
- [`arcsecond disks remove`](#arcsecond-disks-remove) — Stop making a disk available.

## `arcsecond disks add`

```
arcsecond disks add [OPTIONS] PATH
```

Make a disk or folder of this machine available.

**Arguments**

- `PATH` — required

**Options**

| Option | Description |
| --- | --- |
| `--name TEXT` | The name it is listed under. Default: the folder's name. |
| `--dir FOLDER` | The Arcsecond.local folder (the one holding docker-compose.yml). Default: the current folder, else the one `arcsecond setup` last ran in. |
| `--no-restart` | Change the configuration only; restart later. |
| `-v, --verbose` | Increases verbosity. |

## `arcsecond disks list`

```
arcsecond disks list [OPTIONS]
```

List the disks made available.

**Options**

| Option | Description |
| --- | --- |
| `--dir FOLDER` | The Arcsecond.local folder (the one holding docker-compose.yml). Default: the current folder, else the one `arcsecond setup` last ran in. |
| `-v, --verbose` | Increases verbosity. |

## `arcsecond disks remove`

```
arcsecond disks remove [OPTIONS] NAME
```

Stop making a disk available.

**Arguments**

- `NAME` — required

**Options**

| Option | Description |
| --- | --- |
| `--dir FOLDER` | The Arcsecond.local folder (the one holding docker-compose.yml). Default: the current folder, else the one `arcsecond setup` last ran in. |
| `--no-restart` | Change the configuration only; restart later. |
| `-v, --verbose` | Increases verbosity. |
