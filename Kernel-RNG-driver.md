# /dev/urandom (Tropix)

This document describes the minimal kernel RNG driver that provides
`/dev/urandom`.

## Kernel module

Files:
- `kernel/kernel/dev/rng.c`
- `kernel/kernel/conf/c.c`
- `kernel/kernel/etc/cmos.clock.c`

Summary:
- A small xorshift PRNG (`rng_state`) generates bytes.
- It is seeded once at boot using CMOS time and the computed epoch time.
- Each read mixes the current `time` into the state, then emits bytes.
- Writes are ignored.

This is a lightweight, non-blocking PRNG. It is not cryptographically
strong and should be treated as a simple entropy source.

The main idea is to make it as much "cryptographically strong" as possible. But to develop the kernel drive was already a hard task, so i went with a basic approach invented by George Marsaglia, [Xorshift RNG](https://en.wikipedia.org/wiki/Xorshift). That is not the goal, but it was a good start, and it opens a new research area for us hobbyists :)


## Create the device node

The driver is registered as major 34, minor 0:
```
mknod /dev/urandom c 34 0
```

## Test

Read 16 bytes and display them:
```
dd if=/dev/urandom bs=16 count=1 | xd
```

Discard a small read:
```
dd if=/dev/urandom of=/dev/null bs=32 count=1
```

Repeated runs should show different output. We still have to build it in the Tropix build process. For now I just build the kernel new, and reloaded it as described in the Kernel hacking document
