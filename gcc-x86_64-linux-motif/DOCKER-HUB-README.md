# GCC x86_64 Linux Open Motif Toolchain

**Support:** [wischner.co.uk/support](https://wischner.co.uk/support)

`wischner/gcc-x86_64-linux-motif` is a reusable Ubuntu 22.04 based Docker image for **native Linux desktop development with X11 and Open Motif**.

It is designed for legacy Motif applications, UIL-based workflows, and Motif/OpenGL desktop software that still targets classic X11 environments.

## What is included

- everything from `wischner/gcc-x86_64-linux-x11`
- all Open Motif public headers
- shared and static Xm, Mrm, Uil, and GLw libraries
- the `uil` User Interface Language compiler
- the `mwm` Motif Window Manager
- legacy X bitmap resources
- pkg-config modules for every shared and static component
- CMake imported targets for every shared and static component
- Xvfb, Xephyr, and a self-contained `motif-xephyr` test helper
- CDE 2.5.3 at `/usr/dt`, including the desktop, window manager, login and
  session tools, file manager, terminal, editor, mail, calendar, utilities,
  Application Builder, Information Manager, Desktop KornShell, development
  headers and libraries, and online help in English, German, Spanish,
  French, Italian, and Japanese
- `cde-xephyr` for a self-contained nested CDE session

## What this image is for

- native Open Motif application development
- compiling Motif projects that link against `libXm`
- building UIL resource files with `uil`
- maintaining legacy X11 desktop software on Linux
- Motif applications that also use OpenGL/GLw widgets

## Quick start

Compile a Motif application:

```bash
docker run --rm \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-motif:latest \
  bash -lc 'gcc -o app main.c $(pkg-config --cflags --libs xm)'
```

CMake consumers can use:

```cmake
find_package(Motif CONFIG REQUIRED)
target_link_libraries(app PRIVATE Motif::Xm)
```

Targets are provided for `Xm`, `Mrm`, `Uil`, `GLw`, and the aggregate
`Motif` SDK. Append `_static` for the static target, for example
`Motif::Mrm_static`.

Compile a CDE application:

```bash
docker run --rm \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-motif:latest \
  bash -lc 'gcc -o app main.c -I/usr/dt/include -L/usr/dt/lib -lDtSvc -lXm -lXt -lX11'
```

Start the CDE desktop in Xephyr:

```bash
docker run --rm \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v "$HOME/.Xauthority":/root/.Xauthority:ro \
  wischner/gcc-x86_64-linux-motif:latest \
  cde-xephyr
```

Compile a UIL file:

```bash
docker run --rm \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-motif:latest \
  uil layout.uil -o layout.uid
```

Interactive shell:

```bash
docker run --rm -it \
  -u $(id -u):$(id -g) \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-motif:latest \
  bash
```

## Running GUI applications

Run an application in a fully contained Xephyr session managed by `mwm`:

```bash
docker run --rm \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-motif:latest \
  motif-xephyr ./app
```

Or connect to the host X server:

```bash
docker run --rm -it \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v "$PWD":/work -w /work \
  wischner/gcc-x86_64-linux-motif:latest \
  ./app
```

## Related images

- `wischner/gcc-x86_64-linux-x11` for the general X11/OpenGL Linux desktop base
- `wischner/gcc-x86_64-linux-sdl` for SDL2 and SDL3 Linux desktop development

## CONTRIBUTE

Contributions are welcome. Please open an issue or pull request:
<https://github.com/wischner/docker-toolchains>

## Native C++ SDK

Image `1.6.0` includes [Native v1.1.5](https://github.com/wischner/native/releases/tag/v1.1.5)
for `linux-openmotif-x86_64` in `/opt/native/linux-openmotif-x86_64` (`$NATIVE_SDK`).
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
