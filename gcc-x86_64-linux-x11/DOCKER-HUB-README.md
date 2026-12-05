# GCC x86_64 Linux X11 Toolchain

**Support:** [wischner.co.uk/support](https://wischner.co.uk/support)

`wischner/gcc-x86_64-linux-x11` is a reusable Ubuntu 22.04 based Docker image for **native Linux desktop development with X11 and OpenGL**.

It is designed both as a practical end-user image for X11 projects and as the base image for the SDL desktop toolchain.

## What is included

- GCC and G++
- Autoconf, Automake, libtool, CMake, Make, and pkg-config
- GDB and Valgrind
- Git
- Python 3
- X11 development libraries
- original Athena widgets (libXaw 1.0.16), with ABI 6/7 shared and static
  libraries, headers, manuals, and pkg-config metadata
- Athena development dependencies, including X11/Xext, Xt, Xmu, and Xpm
- common X11 runtime tools
- Xephyr and Xvfb for nested/headless X11 integration tests
- twm window manager
- X11 bitmap-font indexing tools
- X11 bitmap fonts on the server font path: misc-fixed, the 75dpi and 100dpi
  Adobe and B&H families (Helvetica, Courier, Times, Lucida, Lucida
  Typewriter, and New Century Schoolbook), and Terminus
- Mesa OpenGL, GLU, EGL, and `mesa-utils`
- image libraries for PNG, JPEG, TIFF, WebP, and SVG
- image tools such as ImageMagick, Netpbm, Ghostscript, and librsvg
- font libraries such as FreeType and Fontconfig
- font tools and bundled fonts
- PAM for login authentication
- Bison and Flex parser generators
- ksh Korn shell
- Tcl development headers and library (`tcl-dev`)
- LMDB for the help database
- onsgmls and compress for documentation tooling
- rpcbind RPC port mapper

## What this image is for

- native X11 application development
- OpenGL desktop applications on Linux
- image and font processing pipelines that target Linux desktop applications
- reusable desktop build environments in CI

## Quick start

Compile an X11 application:

```bash
docker run --rm \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-x11:latest \
  bash -lc 'gcc -o app main.c $(pkg-config --cflags --libs x11 xft gl)'
```

Compile an Athena widget application:

```bash
docker run --rm \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-x11:latest \
  bash -lc 'gcc -o app main.c $(pkg-config --cflags --libs xaw)'
```

Interactive shell:

```bash
docker run --rm -it \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-x11:latest \
  bash
```

## Running GUI applications

```bash
docker run --rm -it \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-x11:latest \
  ./app
```

## Related images

- `wischner/gcc-x86_64-linux-sdl` for SDL2 and SDL3 Linux desktop development

## CONTRIBUTE

Contributions are welcome. Please open an issue or pull request:
<https://github.com/wischner/docker-toolchains>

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
