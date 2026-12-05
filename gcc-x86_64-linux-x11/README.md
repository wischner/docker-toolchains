# GCC x86_64 Linux X11 toolchain

This image is part of **Wischner Ltd. Toolchains**.

## What it is

A reusable **Linux x86_64 X11 development base** on Ubuntu 22.04.
It is intended for native X11/OpenGL development and also serves as the base image for the SDL2 toolchain.

## Installed components

- **GCC / G++** (Ubuntu 22.04 default toolchain)
- **Autoconf**, **Automake**, **libtool**, **CMake**, **Make**, **pkg-config**
- **GDB** and **Valgrind**
- **Git**
- **Python 3**
- **X11** development libraries and common X11 runtime tools
- Original **Athena Widget Set (libXaw 1.0.16)** built from source, including
  ABI 6/7 shared and static libraries, public/private headers, manuals, and
  `xaw`, `xaw6`, and `xaw7` pkg-config metadata
- Athena development dependencies: X11/Xext protocols and libraries, Xt,
  **Xmu** (`libxmu-dev`), and Xpm
- **Xephyr** and **Xvfb** for nested/headless X11 integration tests
- **twm** window manager
- X11 bitmap-font indexing tools (`mkfontdir`, `mkfontscale`)
- X11 bitmap fonts on the server font path: **xfonts-base** (misc-fixed),
  **xfonts-75dpi** and **xfonts-100dpi** (Helvetica, Courier, Times, Lucida,
  Lucida Typewriter, and New Century Schoolbook, including the 25px 100dpi
  size), and **xfonts-terminus** (fixed-width, 12px to 32px)
- **OpenGL** (Mesa), GLU, EGL, and `mesa-utils`
- Image development libraries: libpng, libjpeg, libtiff, libwebp, librsvg
- Image tools: **ImageMagick**, **Netpbm**, **librsvg2-bin**, **Ghostscript**
- Font/text libraries: **FreeType**, **Fontconfig**
- Font tools and sample fonts: **fonttools**, DejaVu, FreeFont
- **PAM** (`libpam0g-dev`, `libpam-modules`) for login authentication
- Parser generators: **Bison** and **Flex**
- **ksh** Korn shell
- **Tcl** (`tcl-dev`) development headers and library
- **LMDB** (`liblmdb-dev`) for the help database
- Documentation tooling: **onsgmls** (OpenSP) and **compress**
- **rpcbind** RPC port mapper

## Using this image as your compiler

```bash
docker run --rm \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-x11:latest \
  bash -lc 'gcc -o app main.c $(pkg-config --cflags --libs x11 xft gl)'
```

Compile an Athena widget application against the current ABI:

```bash
docker run --rm \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-x11:latest \
  bash -lc 'gcc -o app main.c $(pkg-config --cflags --libs xaw)'
```

## Running X11 applications

```bash
docker run --rm -it \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-x11:latest \
  ./app
```

## Building the image

The source snapshot is bundled at `packages/libXaw-1.0.16.tar.xz`, so normal
builds require neither the original checkout nor network access:

```bash
make build-gcc-x86_64-linux-x11
```

To explicitly refresh the bundled archive from the original local checkout:

```bash
make -C gcc-x86_64-linux-x11 -f Makefile.toolchain refresh-libxaw
```

To refresh it from another checkout:

```bash
make -C gcc-x86_64-linux-x11 -f Makefile.toolchain \
  refresh-libxaw LIBXAW_ROOT=/path/to/libxaw
```

## Relationship to SDL2 image

`wischner/gcc-x86_64-linux-sdl` extends this image and adds SDL2, SDL2_image, SDL2_mixer, SDL2_ttf, SDL3, audio backends, and Wayland-related packages.

## Native C++ SDK

Image `1.8.0` includes [Native v1.1.5](https://github.com/wischner/native/releases/tag/v1.1.5)
for `linux-x11-x86_64` in `/opt/native/linux-x11-x86_64` (`$NATIVE_SDK`).
The release archive is SHA-256 pinned and includes `libnative.a`, public headers,
dependency libraries, `manifest.json`, licenses, and the `Native::Native` CMake target.
The image build compiles and links a consumer against this installed SDK.

Configure consumers with `-DNative_DIR="$NATIVE_SDK/lib/cmake/Native"`, then
use `find_package(Native CONFIG REQUIRED)` and link `Native::Native`.

## Packaging

Archive tools: `zip`, `unzip`, `tar`, `gzip`, `bzip2`, `xz`, `zstd`, and `7z`.
Linux packages: `dpkg-deb`, `dpkg-shlibdeps`, `fakeroot`, `rpmbuild`, `nfpm` 2.49.0, `patchelf`, `chrpath`, `desktop-file-validate`, `appstreamcli`, `lintian`, and `rpmlint`.

```bash
nfpm pkg -p deb -t app.deb -f nfpm.yaml
```
