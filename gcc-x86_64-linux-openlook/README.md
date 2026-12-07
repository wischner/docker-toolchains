# GCC x86_64 Linux OpenLook / XView toolchain

This image is part of **Wischner Ltd. Toolchains**.

## What it is

A reusable **Linux x86_64 OpenLook and XView development base** on Ubuntu 22.04.
It extends the X11 toolchain with the CMake-native
[`retro-vault/open-look`](https://github.com/retro-vault/open-look) SDK.

Image **1.7.1** builds [OpenLook v0.7.0](https://github.com/retro-vault/open-look/releases/tag/v0.7.0)
from pinned commit `ae905ff0ac711ffa2597107a89a768a58aa39830`.
The SDK and runtime remain under `/usr/openwin`; configuration now lives in
`/etc/openlook` and runtime assets in `/usr/openwin/share/openlook`.
Both the runtime and upstream's separate Development component are installed.

OpenLook v0.7.0 adds a UTF-8/image-capable terminal, regional and timezone
settings, and an aligned OLGX button API. The image includes the terminal's
dependencies and fallback fonts, plus UTF-8 locales for all seven regional presets.

## Installed components

- Everything from **`gcc-x86_64-linux-x11`**
- Shared and static **XView** libraries (`libxview.so` and `libxview.a`)
- Shared and static **OLGX** libraries (`libolgx.so` and `libolgx.a`)
- Every exported header from `include/olgx`, `include/pixrect`,
  `include/xview`, and `include/xview_private`
- `olwm` plus the OpenLook application set from the source tree, including
  File Manager (`filemgr`), `cmdtool`, `textedit`, `clock`, `props`,
  `xtoolplaces`, `olwmslave`, the MosaiX browser (with its private CEF runtime),
  Calculator (`xcalc`), and Virtual Desktops (`vwm`)
- Runtime fonts, images, bitmaps, menus, File Manager help, locales,
  manuals, and the `sun-cmd` terminfo entry
- `pkg-config` modules for `xview` and `olgx`
- CMake targets `OpenLook::xview`, `OpenLook::xview_static`,
  `OpenLook::olgx`, and `OpenLook::olgx_static`
- `openlook-xephyr`, a self-contained nested/headless OpenLook test session

## Using this image as your compiler

Compile an XView application:

```bash
docker run --rm \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-openlook:latest \
  bash -lc 'gcc -o app app.c $(pkg-config --cflags --libs xview)'
```

CMake projects can use:

```cmake
find_package(OpenLook CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE OpenLook::xview)
```

## Running OpenLook applications

Run an application in a self-contained Xephyr session. If the container has no
parent X display, the helper automatically supplies one with Xvfb:

```bash
docker run --rm \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-openlook:latest \
  openlook-xephyr ./app
```

The installed environment helper is `/usr/openwin/share/openlook/environment.sh`;
`openlook-xephyr` loads the fonts and `/etc/openlook/Olwm` automatically.
MosaiX may require `-e MOSAIX_DISABLE_SANDBOX=1` with Docker's default seccomp
policy; use that option only for trusted development content because it disables
Chromium's process sandbox.

In v0.7.0, several applications crash during SIGTERM cleanup. Close applications
through the window manager for a normal shutdown.

To use an existing host X server instead:

```bash
docker run --rm -it \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-openlook:latest \
  ./app
```

## Relationship to other images

`wischner/gcc-x86_64-linux-openlook` extends `wischner/gcc-x86_64-linux-x11` and complements the Motif and GNUstep images for another classic Unix desktop toolkit family.

## Native C++ SDK

Image `1.7.1` includes [Native v1.1.6](https://github.com/wischner/native/releases/tag/v1.1.6)
for `linux-openlook-x86_64` in `/opt/native/linux-openlook-x86_64` (`$NATIVE_SDK`).
The release archive is SHA-256 pinned and includes `libnative.a`, public headers,
dependency libraries, `manifest.json`, licenses, and the `Native::Native` CMake target.
The image build compiles and links a consumer against this installed SDK.
Native v1.1.6 fixes OpenLook button captions, keyboard focus traversal, and
window teardown.
`LD_LIBRARY_PATH` prefers the SDK's bundled libraries so its XView fixes are
also used at runtime.

Configure consumers with `-DNative_DIR="$NATIVE_SDK/lib/cmake/Native"`, then
use `find_package(Native CONFIG REQUIRED)` and link `Native::Native`.

## Packaging

Archive tools: `zip`, `unzip`, `tar`, `gzip`, `bzip2`, `xz`, `zstd`, and `7z`.
Linux packages: `dpkg-deb`, `dpkg-shlibdeps`, `fakeroot`, `rpmbuild`, `nfpm` 2.49.0, `patchelf`, `chrpath`, `desktop-file-validate`, `appstreamcli`, `lintian`, and `rpmlint`.

```bash
nfpm pkg -p deb -t app.deb -f nfpm.yaml
```
