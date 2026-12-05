# XCC Z80 toolchain

This image is part of **Wischner Ltd. Toolchains**.

## What it is

A lightweight **Ubuntu-based Z80 toolchain** that builds the medium-model
toolchain from the pinned `retro-vault/xyz` Git tag.

In practice this gives you:

- `xcc` as the medium-model C23 compiler driver (`float` and 32-bit `long`,
  without `double`, `long long`, or floating-point stdio)
- `xas`, `xld`, `xar`, and `xobjcopy`
- `xprog` for XL process/service images, ZX Spectrum TAP/TZX packaging,
  esxDOS FAT16 IDE disk images, and Amstrad CPC CDT tape and DSK disk packaging
- `xgdb` and `xemu` for debugging, plus an `xgdb-z80` compatibility alias
- a staged Z80 target runtime under `z80/include` and `z80/lib`, including the
  `cpm3`, `zx-ram`, `zx-rom`, `zx-esxdos`, `zx-esxdos-rom`, `yos`, `cpc-464`,
  `cpc-664`, and `cpc-6128` platforms

## Installed components

- Upstream package prefix under `/opt/x`
- Tool binaries in `/opt/x/bin`
- Host SDK headers and libs in `/opt/x/include` and `/opt/x/lib`
- Target headers and runtime in `/opt/x/z80/include` and `/opt/x/z80/lib`
- Python 3 for build and project scripting

The image just adds `/opt/x/bin` to `PATH`. No extra environment variables are
required. It runs as a non-root user by default. For compatibility with older
revisions of this image, `/opt/xtools` is also available as a symlink to
`/opt/x`, and `/opt/x/bin/xgdb-z80` is kept as an alias to upstream `xemu`.

If you want files created on a bind mount to match your host UID/GID
exactly, add `-u $(id -u):$(id -g)` to `docker run`.

## Using this image

Compile a simple C program into a relocatable `XL` image:

```bash
docker run --rm -it \
  -v "$PWD":/work -w /work \
  wischner/xcc-z80:latest \
  xcc hello.c -o hello.xl
```

Compile only, emitting a `.rel` object:

```bash
docker run --rm -it \
  -v "$PWD":/work -w /work \
  wischner/xcc-z80:latest \
  xcc -c hello.c -o hello.rel
```

Build a fixed-address flat binary:

```bash
docker run --rm -it \
  -v "$PWD":/work -w /work \
  wischner/xcc-z80:latest \
  xcc --oformat=binary -Ttext=0x8000 hello.c -o hello.bin
```

Build an Amstrad CPC cassette program and wrap it as a `.cdt`:

```bash
docker run --rm -it \
  -v "$PWD":/work -w /work \
  wischner/xcc-z80:latest \
  sh -c 'xcc -Os --platform=cpc-464 --oformat=binary hello.c -o hello.bin \
         && xprog --cdt hello.bin --name HELLO -o hello.cdt'
```

For a complete Amstrad CPC environment with libgpx, an emulator/MCP server,
and the standard disk, graphics, and compression tools, use
[`wischner/xcc-z80-cpc`](../xcc-z80-cpc) instead.

## Upstream source

The Dockerfile compiles `retro-vault/xyz` in a builder stage and copies only
the resulting toolchain prefix into the final image. This lets dependent images
build before an equivalent release bundle or Docker image has been published.

For this image we intentionally build the **medium** model requested for the
Z80 toolchains. It keeps `float` and 32-bit `long` support while omitting the
larger `double`, `long long`, and floating-point stdio payloads:

```text
IMG_VERSION=2.11.0
XYZ_VERSION=2.5.1
```

Those defaults live in [`build.args`](./build.args), alongside `IMG_VERSION`,
and can be overridden with normal Docker build arguments if you need to test a
different upstream tag later. `XYZ_VERSION` names the X Compiler Suite release
that is built into the image, while `IMG_VERSION` versions the image itself, so
the image tag can advance when its contents change without a new compiler
release.

## Packaging

Archive tools on `PATH`: `zip`, `unzip`, `tar`, `gzip`, `bzip2`, `xz`, `zstd`, 7-Zip (`7z` or `7zz`), `file`, and `sha256sum`.

```bash
zip app.zip app.bin
```
