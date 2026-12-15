---
title: "arcsecond license"
visibility: public
audience: operator
tier: reference
source: generated
cli: "4.7.1"
---

# `arcsecond license`

```
arcsecond license [OPTIONS] [COMMAND] [ARGS]...
```

Is this installation licensed, and if not, why not.

Checks the license the way the backend does, with the backend's own code,
inside the running container: which license it holds, whether the owner
address is verified, and what the licensing service says about each license
for this machine. Nothing is changed.

```
arcsecond license          check, and ask the licensing service
arcsecond license sync     run the backend's license sync now, and show its answer
```

Exit code: 0 when the license is valid, 1 on a warning, 2 when it is not.

**Options**

| Option | Description |
| --- | --- |
| `--offline` | Read what the installation holds without asking the licensing service. |
| `--json` | Print the whole report as JSON, for a support conversation. |

**Subcommands**

- [`arcsecond license sync`](#arcsecond-license-sync) — Run the backend's license sync now, and show its answer.

## `arcsecond license sync`

```
arcsecond license sync [OPTIONS]
```

Run the backend's license sync now, here rather than on the worker.

The same task the boot and the nightly beat queue: re-validate every
license and update its status and expiry, then, if the verified owner
address still has no license, ask the licensing service to issue it. What
the service answers is printed, instead of only reaching the worker's log.

**Options**

| Option | Description |
| --- | --- |
| `--json` | Print the whole report as JSON, for a support conversation. |
| `-v, --verbose` | Increases verbosity. |
