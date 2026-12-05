# GCC x86_64 Linux X11 development toolchain (Ubuntu 22.04)
FROM ubuntu:22.04

ARG IMG_VERSION=1.8.0
ARG LIBXAW_VERSION=1.0.16
ARG LIBXAW_REVISION=0877699c1fb9ef29a2a1e4429b5f77fd5c3adc5c
ARG NFPM_VERSION=2.49.0
ARG NFPM_SHA256=2afaa5ffb5e3493402e31e7c67a5a1fb42133e3f66fc315ca0051934125561c7

LABEL org.opencontainers.image.title="gcc-x86_64-linux-x11" \
      org.opencontainers.image.description="GCC x86_64 Linux X11 development base with original Athena widgets, Mesa/OpenGL, and image/font tooling." \
      org.opencontainers.image.vendor="Wischner Ltd." \
      org.opencontainers.image.licenses="GPL-2.0-or-later; see component licenses" \
      org.opencontainers.image.source="https://github.com/wischner/docker-toolchains" \
      org.opencontainers.image.version="${IMG_VERSION}" \
      org.opencontainers.image.libxaw.version="${LIBXAW_VERSION}" \
      org.opencontainers.image.libxaw.revision="${LIBXAW_REVISION}"

ENV DEBIAN_FRONTEND=noninteractive

# Core build, X11, OpenGL, image, and font tooling.
RUN apt-get update && apt-get install -y \
    build-essential \
    autoconf \
    automake \
    libtool \
    cmake \
    pkg-config \
    make \
    git \
    python3 \
    gdb \
    valgrind \
    file \
    # X11 development libraries
    x11proto-dev \
    xutils-dev \
    libx11-dev \
    libxext-dev \
    libxrandr-dev \
    libxcursor-dev \
    libxi-dev \
    libxinerama-dev \
    libxxf86vm-dev \
    libxss-dev \
    libxrender-dev \
    libxft-dev \
    libxmu-dev \
    libxpm-dev \
    libxt-dev \
    # X11 runtime utilities
    x11-apps \
    x11-utils \
    x11-xserver-utils \
    xauth \
    # Headless and nested X servers for integration testing
    xvfb \
    xserver-xephyr \
    twm \
    xfonts-utils \
    # Bitmap fonts on the X server font path. Xephyr loads these from the
    # image; TrueType fonts below are for fontconfig and are not on that path.
    # 75dpi and 100dpi are the hand-drawn Adobe and B&H sizes (Helvetica,
    # Courier, Times, Lucida, Lucida Typewriter, New Century Schoolbook).
    # Terminus is a fixed-width bitmap font from 12px to 32px, installed
    # into misc alongside xfonts-base.
    xfonts-base \
    xfonts-75dpi \
    xfonts-100dpi \
    xfonts-terminus \
    # OpenGL (Mesa)
    libgl1-mesa-dev \
    libglu1-mesa-dev \
    libegl1-mesa-dev \
    mesa-utils \
    # Image format development libraries
    libpng-dev \
    libjpeg-dev \
    libtiff-dev \
    libwebp-dev \
    librsvg2-dev \
    # Image and vector tooling
    imagemagick \
    netpbm \
    librsvg2-bin \
    ghostscript \
    # Font / text rendering libraries
    libfreetype6-dev \
    libfontconfig1-dev \
    # Font inspection and conversion tooling
    fontconfig \
    fonttools \
    fonts-dejavu-core \
    fonts-dejavu-extra \
    fonts-freefont-ttf \
    # PAM for login authentication
    libpam0g-dev \
    libpam-modules \
    # Parser generators
    bison \
    flex \
    # Korn shell
    ksh \
    # Tcl development headers and library
    tcl-dev \
    # LMDB for the help database
    liblmdb-dev \
    # Documentation tooling: OpenSP's onsgmls and traditional compress
    opensp \
    ncompress \
    # RPC port mapper
    rpcbind \
    # Archives and Linux desktop packaging. Derived desktop images
    # inherit this set.
    zip \
    unzip \
    tar \
    gzip \
    bzip2 \
    xz-utils \
    zstd \
    p7zip-full \
    dpkg-dev \
    fakeroot \
    rpm \
    patchelf \
    chrpath \
    desktop-file-utils \
    appstream \
    lintian \
    rpmlint \
    && rm -rf /var/lib/apt/lists/*

# Pinned nFPM release used to build .deb and .rpm packages.
ADD --checksum=sha256:${NFPM_SHA256} https://github.com/goreleaser/nfpm/releases/download/v${NFPM_VERSION}/nfpm_${NFPM_VERSION}_Linux_x86_64.tar.gz /tmp/nfpm.tar.gz
RUN tar -xzf /tmp/nfpm.tar.gz -C /usr/local/bin nfpm \
 && rm -f /tmp/nfpm.tar.gz \
 && test -x /usr/local/bin/nfpm

COPY packages/libXaw-1.0.16.tar.xz packages/libXaw-1.0.16.tar.xz.sha256 /tmp/libxaw-source/

# Build the original X.Org Athena Widget Set from the supplied source. Both
# supported ABIs, shared/static libraries, headers, manuals, and pkg-config
# metadata are installed. Generic libXaw compatibility links select ABI 7.
RUN set -eux; \
    srcdir="$(mktemp -d)"; \
    cd /tmp/libxaw-source; \
    sha256sum --check libXaw-1.0.16.tar.xz.sha256; \
    tar -xJf libXaw-1.0.16.tar.xz -C "$srcdir"; \
    cd "$srcdir"; \
    autoreconf --force --install; \
    ./configure \
      --prefix=/usr/local \
      --enable-xaw6 \
      --enable-xaw7 \
      --disable-specs \
      --disable-unit-tests; \
    make --jobs="$(nproc)"; \
    make install; \
    ln -sfn libXaw7.so /usr/local/lib/libXaw.so; \
    ln -sfn libXaw7.a /usr/local/lib/libXaw.a; \
    ln -sfn xaw7.pc /usr/local/lib/pkgconfig/xaw.pc; \
    install -d /usr/local/share/doc/libXaw; \
    install -m 0644 COPYING README.md /usr/local/share/doc/libXaw/; \
    printf '%s\n' \
      "version=${LIBXAW_VERSION}" \
      "revision=${LIBXAW_REVISION}" \
      > /usr/local/share/doc/libXaw/SOURCE; \
    ldconfig; \
    cd /; \
    rm -rf "$srcdir" /tmp/libxaw-source

WORKDIR /work

# Sanity checks
RUN echo "=== Compiler ===" && gcc --version && g++ --version \
 && echo "=== CMake ===" && cmake --version \
 && echo "=== pkg-config ===" && pkg-config --version \
 && echo "=== GDB ===" && gdb --version | head -1 \
 && echo "=== X11 ===" && pkg-config --modversion x11 \
 && echo "=== X11 test servers ===" && command -v Xvfb && command -v Xephyr && command -v twm \
 && echo "=== X11 font tools ===" && command -v mkfontdir \
 && echo "=== X11 bitmap fonts ===" \
 && dpkg-query -W xfonts-base xfonts-75dpi xfonts-100dpi xfonts-terminus \
 && test -s /usr/share/fonts/X11/misc/fonts.dir \
 && test -s /usr/share/fonts/X11/75dpi/fonts.dir \
 && test -s /usr/share/fonts/X11/100dpi/fonts.dir \
 && grep -q -- '-misc-fixed-medium-r-' /usr/share/fonts/X11/misc/fonts.dir \
 && grep -q -- '-adobe-helvetica-medium-r-normal--' /usr/share/fonts/X11/75dpi/fonts.dir \
 && grep -q -- '-adobe-helvetica-medium-r-normal--25-' /usr/share/fonts/X11/100dpi/fonts.dir \
 && grep -q -- '-xos4-terminus-medium-r-normal--' /usr/share/fonts/X11/misc/fonts.dir \
 && echo "=== Xrender ===" && pkg-config --modversion xrender \
 && echo "=== Xft ===" && pkg-config --modversion xft \
 && echo "=== Athena widgets ===" \
 && dpkg-query -W x11proto-dev libx11-dev libxext-dev libxt-dev libxmu-dev libxpm-dev \
 && pkg-config --exists xproto xextproto x11 xext xt xmu xpm \
 && test "$(pkg-config --modversion xaw6)" = "${LIBXAW_VERSION}" \
 && test "$(pkg-config --modversion xaw7)" = "${LIBXAW_VERSION}" \
 && test "$(pkg-config --modversion xaw)" = "${LIBXAW_VERSION}" \
 && test -f /usr/local/lib/libXaw6.a \
 && test -f /usr/local/lib/libXaw7.a \
 && test -L /usr/local/lib/libXaw.so \
 && test -L /usr/local/lib/libXaw.a \
 && test -f /usr/local/include/X11/Xaw/Form.h \
 && test -f /usr/local/include/X11/Xaw/FormP.h \
 && echo "=== OpenGL ===" && pkg-config --modversion gl \
 && echo "=== Fontconfig ===" && pkg-config --modversion fontconfig \
 && echo "=== FreeType ===" && pkg-config --modversion freetype2 \
 && echo "=== PAM ===" && dpkg-query -W libpam0g-dev libpam-modules \
 && test -f /usr/include/security/pam_appl.h \
 && printf '#include <security/pam_appl.h>\nint main(void){return pam_start==0;}\n' > /tmp/test-pam.c \
 && gcc -o /tmp/test-pam /tmp/test-pam.c -lpam \
 && echo "=== Parser generators ===" && bison --version && flex --version \
 && echo "=== Korn shell ===" && ksh -c 'print ok' \
 && echo "=== Tcl ===" && dpkg-query -W tcl-dev tcl8.6-dev libtcl8.6 \
 && pkg-config --modversion tcl8.6 \
 && test -f /usr/include/tcl8.6/tcl.h \
 && tcl_libdir="$(pkg-config --variable=libdir tcl8.6)" \
 && test -f "${tcl_libdir}/libtcl8.6.a" \
 && test -e "${tcl_libdir}/libtcl8.6.so" \
 && printf '#include <tcl.h>\nint main(void){return Tcl_CreateInterp==0;}\n' > /tmp/test-tcl.c \
 && gcc -o /tmp/test-tcl /tmp/test-tcl.c $(pkg-config --cflags --libs tcl8.6) \
 && echo 'puts ok' | tclsh \
 && echo "=== LMDB ===" && pkg-config --modversion lmdb \
 && test -f /usr/include/lmdb.h \
 && printf '#include <lmdb.h>\nint main(void){MDB_env *e=0; return mdb_env_create(&e);}\n' > /tmp/test-lmdb.c \
 && gcc -o /tmp/test-lmdb /tmp/test-lmdb.c $(pkg-config --cflags --libs lmdb) \
 && echo "=== Documentation tools ===" && command -v onsgmls && command -v compress \
 && echo "=== RPC bind ===" && dpkg-query -W rpcbind && command -v rpcbind && command -v rpcinfo \
 && echo "--- Compile test ---" \
 && printf '#include <X11/Xlib.h>\nint main(void){Display *d=XOpenDisplay(0); if(d) XCloseDisplay(d); return 0;}\n' > /tmp/test.c \
 && gcc -o /tmp/test /tmp/test.c $(pkg-config --cflags --libs x11) \
 && printf '#include <X11/Intrinsic.h>\n#include <X11/Xaw/Form.h>\nint main(void){WidgetClass c = formWidgetClass; return c == 0;}\n' > /tmp/test-xaw.c \
 && gcc -o /tmp/test-xaw /tmp/test-xaw.c $(pkg-config --cflags --libs xaw7) \
 && gcc -o /tmp/test-xaw-classic /tmp/test-xaw.c -L/usr/local/lib -lXaw -lXt -lX11 \
 && rm -f /tmp/test /tmp/test.c /tmp/test-xaw /tmp/test-xaw.c /tmp/test-xaw-classic \
          /tmp/test-pam /tmp/test-pam.c /tmp/test-lmdb /tmp/test-lmdb.c \
          /tmp/test-tcl /tmp/test-tcl.c \
 && echo "All checks passed."


# Pinned Native release SDK: public headers, libraries, CMake package and notices.
ARG NATIVE_VERSION=v1.1.5
ARG NATIVE_SHA256=0cd227630af8c67e6c071909bb19393f59456ae2f6623c42d7c57f4d049fe792
ENV NATIVE_SDK=/opt/native/linux-x11-x86_64
ADD --checksum=sha256:${NATIVE_SHA256} https://github.com/wischner/native/releases/download/${NATIVE_VERSION}/native-${NATIVE_VERSION}-linux-x11-x86_64-sdk.tar.gz /tmp/native-sdk.tar.gz
RUN set -eux; \
    install -d "${NATIVE_SDK}"; \
    tar -xzf /tmp/native-sdk.tar.gz -C "${NATIVE_SDK}" --strip-components=1; \
    rm /tmp/native-sdk.tar.gz; \
    test -s "${NATIVE_SDK}/include/native.h"; \
    test -s "${NATIVE_SDK}/lib/libnative.a"; \
    test -s "${NATIVE_SDK}/lib/cmake/Native/NativeConfig.cmake"; \
    test -s "${NATIVE_SDK}/manifest.json"; \
    printf '%s\n' "${NATIVE_VERSION}" > "${NATIVE_SDK}/.version"; \
    printf '%s\n' "${NATIVE_SHA256}" > "${NATIVE_SDK}/.sha256"

# Compile and link a consumer using only the installed SDK's public interface.
RUN set -eux; \
    install -d /tmp/native-consumer; \
    printf '%s\n' \
      '#include <native.h>' \
      'int program(int, char **) {' \
      '  native::app_wnd window("Native SDK check");' \
      '  return 0;' \
      '}' > /tmp/native-consumer/main.cpp; \
    printf '%s\n' \
      'cmake_minimum_required(VERSION 3.20)' \
      'project(native_consumer LANGUAGES CXX)' \
      'find_package(Native CONFIG REQUIRED)' \
      'add_executable(native_consumer main.cpp)' \
      'target_link_libraries(native_consumer PRIVATE Native::Native)' \
      > /tmp/native-consumer/CMakeLists.txt; \
    cmake -S /tmp/native-consumer -B /tmp/native-consumer/build \
      -DCMAKE_BUILD_TYPE=Release \
      -DNative_DIR="${NATIVE_SDK}/lib/cmake/Native"; \
    cmake --build /tmp/native-consumer/build; \
    ldd /tmp/native-consumer/build/native_consumer > /tmp/native-consumer/ldd.txt; \
    cat /tmp/native-consumer/ldd.txt; \
    ! grep -q "not found" /tmp/native-consumer/ldd.txt; \
    rm -rf /tmp/native-consumer

LABEL org.opencontainers.image.native.version="${NATIVE_VERSION}" \
      org.opencontainers.image.native.sdk="linux-x11-x86_64" \
      org.opencontainers.image.native.sha256="${NATIVE_SHA256}"


# Packaging self-check: one-file deb and rpm, plus zip and 7z.
RUN set -eu; \
    tmp="$(mktemp -d)"; \
    printf 'pkgcheck\n' > "${tmp}/payload.txt"; \
    printf '%s\n' \
      'name: pkgcheck' \
      'arch: amd64' \
      'platform: linux' \
      'version: 1.0.0' \
      'maintainer: Wischner <nobody@wischner.co.uk>' \
      'description: packaging self-check' \
      'contents:' \
      '  - src: '"${tmp}"'/payload.txt' \
      '    dst: /usr/share/pkgcheck/payload.txt' \
      > "${tmp}/nfpm.yaml"; \
    nfpm --version; \
    nfpm pkg -p deb -f "${tmp}/nfpm.yaml" -t "${tmp}/pkgcheck.deb"; \
    nfpm pkg -p rpm -f "${tmp}/nfpm.yaml" -t "${tmp}/pkgcheck.rpm"; \
    dpkg-deb -I "${tmp}/pkgcheck.deb"; \
    rpm -qip "${tmp}/pkgcheck.rpm"; \
    command -v dpkg-shlibdeps >/dev/null; \
    command -v fakeroot >/dev/null; \
    rpmbuild --version; \
    patchelf --version; \
    command -v chrpath >/dev/null; \
    command -v desktop-file-validate >/dev/null; \
    command -v appstreamcli >/dev/null; \
    command -v lintian >/dev/null; \
    command -v rpmlint >/dev/null; \
    zip -q "${tmp}/payload.zip" "${tmp}/payload.txt"; \
    unzip -l "${tmp}/payload.zip"; \
    7z a -bd -bso0 "${tmp}/payload.7z" "${tmp}/payload.txt"; \
    7z l -bd "${tmp}/payload.7z"; \
    tar -cf "${tmp}/payload.tar" -C "${tmp}" payload.txt; \
    gzip -c "${tmp}/payload.txt" > "${tmp}/payload.txt.gz"; \
    bzip2 -c "${tmp}/payload.txt" > "${tmp}/payload.txt.bz2"; \
    xz -c "${tmp}/payload.txt" > "${tmp}/payload.txt.xz"; \
    zstd -q -c "${tmp}/payload.txt" > "${tmp}/payload.txt.zst"; \
    file "${tmp}/payload.zip" "${tmp}/payload.7z" "${tmp}/pkgcheck.deb" "${tmp}/pkgcheck.rpm"; \
    sha256sum "${tmp}/payload.zip" "${tmp}/payload.7z"; \
    rm -rf "${tmp}"; \
    echo "Packaging checks passed."
