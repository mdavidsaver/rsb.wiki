# Notes on invoking rtems-source-builder

## Off-line build

Add `--source-only-download` to pre-download all source tars and patches.
Then repeat with `--no-download` when building.

## Misc. options

`--log build.log` and/or `--prefix /...`.

## Building toolchain

```
../source-builder/sb-set-builder 5/rtems-$ARCH
```

## Building BSP(s)

```
../source-builder/sb-set-builder \
--host=$ARCH-rtems5 --target=$ARCH-rtems5 --with-rtems-bsp="$BSP" \
5/rtems-kernel
```

Append `5/rtems-libbsd` for supported BSPs, or add `--with-rtems-legacy-network` for others.

See `rtems/config/tools/rtems-kernel-common.cfg` for various `--with-rtems-*`.
