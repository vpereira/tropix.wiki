This is a short, practical guide for rebuilding the Tropix kernel and
boot stages. It is based on install.txt and the in-tree Makefiles.

## What needs a rebuild

- Kernel changes (drivers, syscalls, core code) require rebuilding
  `kernel/kernel`.
- Boot loader changes require rebuilding the stage you modified:
  `kernel/boot/boot0`, `kernel/boot/boot1`, or `kernel/boot/boot2`.

## Build steps (on Tropix)

1) Boot stages (only if you modified them):
```
cd kernel/boot/boot0 && make
cd kernel/boot/boot1 && make
cd kernel/boot/boot2 && make
```

2) Kernel:
```
cd kernel/kernel && make
```

The kernel build uses `kernel/kernel/scbfile.v` for configuration
parameters. You can edit them with `edscb` (cmd).

## Install

After building, copy the new kernel to the boot path and update the SCB:
```
cp kernel/kernel/tropix /tropix
edscb /tropix
```

Reboot to use the new kernel.

## Notes

- Each directory has its own Makefile.
- If you only changed kernel code, you do not need to rebuild boot0/1/2.
- Install/activation steps depend on your system setup. See install.txt
  for the full install procedure.
