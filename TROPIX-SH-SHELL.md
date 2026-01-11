## Overview

The Tropix `sh` is a small, interactive shell with a custom parser and
an in-memory command history. The main sources are in `cmd/sh/src/`.

Notable points from the code:
- PS1/PS2, PATH and startup files (`.profile`, `/etc/.profile`, `.logout`).
- Built-in history subsystem with configurable size via `HIST`.
- External commands executed through `execvp`.

## History

The shell has a built-in history (no readline). Quick usage:
- Up arrow: previous command (down arrow goes forward).
- Internal commands: `h` (list), `eh` (edit), `gh` (select), `xh` (execute).
- History size: `HIST` variable.

## Terminal and stty

Tropix can pause output after N lines when `page` is set. That can look
like the shell has hung after commands with long output.

**Recommendation:** disable paging:
```sh
stty page 0
```

This prevents apparent hangs in commands like `ls -la`, `ps`, or `dmesg`.

Other useful commands:
```sh
stty -a      # show current settings
stty std     # restore Tropix defaults
stty sane    # restore safe defaults
```

If output pauses, use `^Q` to continue and `^S` to pause.

## Future work

Ideas that are on the table:
- integrate `readline` into `sh`;
- check the status of the `bash` 1.x port;
- rewrite the `sh` as a learning exercise.
