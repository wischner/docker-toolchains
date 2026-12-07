# GCC x86_64 Linux OpenLook / XView development toolchain (Ubuntu 22.04)
ARG BASE_IMAGE=wischner/gcc-x86_64-linux-x11:1.8.0
FROM ${BASE_IMAGE}

ARG IMG_VERSION=1.7.1
ARG OPENLOOK_REPOSITORY=https://github.com/retro-vault/open-look.git
ARG OPENLOOK_REVISION=ae905ff0ac711ffa2597107a89a768a58aa39830

LABEL org.opencontainers.image.title="gcc-x86_64-linux-openlook" \
      org.opencontainers.image.description="Complete GCC x86_64 Linux OpenLook/XView development toolchain layered on the Linux X11 base image." \
      org.opencontainers.image.vendor="Wischner Ltd." \
      org.opencontainers.image.licenses="See component licenses" \
      org.opencontainers.image.source="https://github.com/wischner/docker-toolchains" \
      org.opencontainers.image.version="${IMG_VERSION}" \
      org.opencontainers.image.openlook.source="${OPENLOOK_REPOSITORY}" \
      org.opencontainers.image.openlook.revision="${OPENLOOK_REVISION}"

ENV DEBIAN_FRONTEND=noninteractive
ENV OPENWINHOME=/usr/openwin
ENV OPENLOOK_CONFIG_DIR=/etc/openlook
ENV PATH=/usr/openwin/bin:${PATH}
ENV LD_LIBRARY_PATH=/usr/openwin/lib
ENV PKG_CONFIG_PATH=/usr/openwin/lib/pkgconfig
ENV CMAKE_PREFIX_PATH=/usr/openwin
ENV MANPATH=/usr/openwin/share/man:

COPY sdk/ /opt/openlook-sdk/

# libtirpc, libnsl, and Boost are development dependencies this port needs beyond
# the X11 base. XView headers include <rpc/rpc.h> and <boost/preprocessor.hpp>.
# cmdtool needs libvterm, Pango and libsixel for its UTF-8/image-capable terminal.
# File Manager links libXpm, which the base already provides. MosaiX needs the
# Chromium/CEF runtime dependencies below. OpenLook itself
# is the CMake-native retro-vault port; no imake toolchain is required.
#
# The font set, File Manager help, menus, manuals, locale data, and the
# sun-cmd terminfo entry ship with the source tree. CMake install places
# them under OPENWINHOME. The defaults name both the Adobe Helvetica and
# B&H Lucida families, and XView falls back to the server's wide fixed font
# when either is absent, which mis-sizes every control. The build check
# near the end of this file asserts both are present, so a source revision
# that drops them fails here rather than on screen.
RUN apt-get update && apt-get install -y \
    ca-certificates \
    libboost-dev \
    libnsl-dev \
    libtirpc-dev \
    libvterm-dev libpango1.0-dev libsixel-dev \
    locales tzdata ncurses-term \
    fonts-firacode fonts-noto-color-emoji fonts-noto-cjk \
    libnss3 libnspr4 libatk1.0-0 libatk-bridge2.0-0 libatspi2.0-0 \
    libxcomposite1 libxdamage1 libxkbcommon0 libasound2 libgbm1 libcups2 \
    libgtk-3-0 \
    && rm -rf /var/lib/apt/lists/*

# Supply all seven regional presets without changing the default UI language.
RUN set -eu; \
    for locale in en_US en_GB de_DE fr_FR it_IT es_ES sl_SI; do \
      localedef -i "$locale" -f UTF-8 "$locale.UTF-8"; \
    done

# Install the complete OPENWINHOME tree from the upstream CMake rules:
# libraries, headers (including xview_private), applications, fonts, images,
# bitmaps, help, manuals, locales, and terminfo. Configuration lives in
# /etc/openlook. Install the separate Development component for SDK consumers.
# The compiled default OPENWINHOME matches the image prefix.
# GCC 11 diagnoses the calculator's bounded strlcpy shim at -O3; retain that
# warning without letting upstream's -Werror reject the optimized build.
RUN set -eux; \
    srcdir="$(mktemp -d)"; \
    git -C "$srcdir" init; \
    git -C "$srcdir" remote add origin "$OPENLOOK_REPOSITORY"; \
    git -C "$srcdir" fetch --depth 1 origin "$OPENLOOK_REVISION"; \
    git -C "$srcdir" checkout --detach FETCH_HEAD; \
    test "$(git -C "$srcdir" rev-parse HEAD)" = "$OPENLOOK_REVISION"; \
    cmake -S "$srcdir" -B "$srcdir/build" \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_C_FLAGS=-Wno-error=stringop-truncation \
      -DCMAKE_INSTALL_PREFIX="$OPENWINHOME" \
      -DOPENLOOK_SYSCONFDIR="$OPENLOOK_CONFIG_DIR"; \
    cmake --build "$srcdir/build" --parallel "$(nproc)"; \
    cmake --install "$srcdir/build"; \
    cmake --install "$srcdir/build" --component Development; \
    cp -a "$srcdir/resources/images" "$srcdir/resources/bitmaps" "$OPENWINHOME/include/"; \
    install -d "$OPENWINHOME/include/X11"; \
    cp -a "$srcdir/resources/bitmaps" "$OPENWINHOME/include/X11/"; \
    find "$srcdir/include" -type f -printf '%P\n' | while IFS= read -r header; do \
      test -f "$OPENWINHOME/include/$header"; \
    done; \
    install -d \
      "$OPENWINHOME/bin" \
      "$OPENWINHOME/lib/pkgconfig" \
      "$OPENWINHOME/lib/cmake/OpenLook" \
      "$OPENWINHOME/share/doc/open-look"; \
    install -m 0755 /opt/openlook-sdk/bin/openlook-xephyr "$OPENWINHOME/bin/"; \
    install -m 0644 /opt/openlook-sdk/pkgconfig/*.pc "$OPENWINHOME/lib/pkgconfig/"; \
    install -m 0644 /opt/openlook-sdk/cmake/OpenLookConfig.cmake \
      "$OPENWINHOME/lib/cmake/OpenLook/OpenLookConfig.cmake"; \
    printf '%s\n' "$OPENWINHOME/lib" > /etc/ld.so.conf.d/openlook.conf; \
    printf '%s\n' \
      "repository=$OPENLOOK_REPOSITORY" \
      "revision=$OPENLOOK_REVISION" \
      > "$OPENWINHOME/share/doc/open-look/SOURCE"; \
    ldconfig; \
    rm -rf "$srcdir" /opt/openlook-sdk

WORKDIR /work

# Build-time checks cover the compiler tools, all SDK families, pkg-config,
# and the CMake imported target. Runtime GUI behavior is tested after build
# with a generated application under Xephyr.
RUN set -eux; \
    echo "=== Compiler and build tools ==="; \
      gcc --version; g++ --version; cmake --version; make --version; \
      git --version; pkg-config --version; gdb --version | head -1; \
    echo "=== X11 and test servers ==="; \
      pkg-config --modversion x11; command -v Xvfb; command -v Xephyr; \
    echo "=== OpenLook headers ==="; \
      test -f /usr/openwin/include/olgx/olgx.h; \
      test -f /usr/openwin/include/pixrect/pixrect.h; \
      test -f /usr/openwin/include/xview/xview.h; \
      test -f /usr/openwin/include/xview_private/attr_impl.h; \
    echo "=== OpenLook fonts ==="; \
      for leaf in misc 75dpi 100dpi; do \
        test -s "/usr/openwin/share/fonts/openlook/bdf/$leaf/fonts.dir"; \
      done; \
      grep -qi -- '-adobe-helvetica-' \
        /usr/openwin/share/fonts/openlook/bdf/75dpi/fonts.dir; \
      grep -qi -- '-b&h-lucida-' \
        /usr/openwin/share/fonts/openlook/bdf/75dpi/fonts.dir; \
      test -d /usr/openwin/include/images; \
      test -d /usr/openwin/include/bitmaps; \
      test -d /usr/openwin/include/X11/bitmaps; \
    echo "=== OpenLook libraries and applications ==="; \
      test -f /usr/openwin/lib/libxview.so; test -f /usr/openwin/lib/libxview.a; \
      test -f /usr/openwin/lib/libolgx.so; test -f /usr/openwin/lib/libolgx.a; \
      test -f /etc/openlook/openwin-menu; \
      test -f /etc/openlook/openwin-menu-programs; \
      test -f /etc/openlook/Olwm; \
      test -f /etc/openlook/text_extras_menu; \
      test -f /usr/openwin/share/openlook/help/filemgr.info; \
      test -f /usr/openwin/share/man/man1/filemgr.1; \
      test -d /usr/openwin/share/locale/C/props; \
      TERMINFO=/usr/openwin/share/terminfo infocmp sun-cmd >/dev/null; \
      test -f /usr/openwin/share/openlook/environment.sh; \
      test -s /usr/openwin/share/fonts/openlook/terminal/SymbolsNerdFontMono-Regular.ttf; \
      command -v openlook-regional; command -v shelltool; \
      infocmp xterm-256color >/dev/null; \
      test -s /usr/openwin/lib/mosaix/cef/libcef.so; \
      test -s /usr/openwin/lib/mosaix/cef/icudtl.dat; \
      command -v olwm; command -v openlook-xephyr; command -v filemgr; command -v clock; \
      command -v cmdtool; command -v textedit; command -v props; \
      command -v olwmslave; command -v xtoolplaces; \
      command -v mosaix; command -v vwm; \
      test -x /usr/openwin/bin/xcalc; command -v openlook-session; \
      pkg-config --exists xview olgx; \
    echo "=== pkg-config compile test ==="; \
    printf '#include <xview/xview.h>\nint main(int argc, char **argv){xv_init(XV_INIT_ARGC_PTR_ARGV, &argc, argv, 0); return 0;}\n' > /tmp/test-xview.c; \
    gcc -o /tmp/test-xview /tmp/test-xview.c $(pkg-config --cflags --libs xview); \
    gcc -o /tmp/test-xview-static /tmp/test-xview.c $(pkg-config --cflags xview) \
      /usr/openwin/lib/libxview.a /usr/openwin/lib/libolgx.a \
      $(pkg-config --static --libs xview); \
    echo "=== CMake compile test ==="; \
    mkdir -p /tmp/test-openlook-cmake; \
    cp /tmp/test-xview.c /tmp/test-openlook-cmake/main.c; \
    printf 'cmake_minimum_required(VERSION 3.16)\nproject(test_openlook C)\nfind_package(OpenLook CONFIG REQUIRED)\nadd_executable(test-openlook main.c)\ntarget_link_libraries(test-openlook PRIVATE OpenLook::xview)\nadd_executable(test-openlook-static main.c)\ntarget_link_libraries(test-openlook-static PRIVATE OpenLook::xview_static)\n' > /tmp/test-openlook-cmake/CMakeLists.txt; \
    cmake -S /tmp/test-openlook-cmake -B /tmp/test-openlook-cmake/build; \
    cmake --build /tmp/test-openlook-cmake/build --parallel; \
    rm -rf /tmp/test-xview /tmp/test-xview-static /tmp/test-xview.c /tmp/test-openlook-cmake; \
    echo "All checks passed."


# Pinned Native release SDK: public headers, libraries, CMake package and notices.
ARG NATIVE_VERSION=v1.1.6
ARG NATIVE_SHA256=7d0c54b2f731bfaa69f669e39485efa0962e84a305c46119aa6e9da127683eea
ENV NATIVE_SDK=/opt/native/linux-openlook-x86_64
ADD --checksum=sha256:${NATIVE_SHA256} https://github.com/wischner/native/releases/download/${NATIVE_VERSION}/native-${NATIVE_VERSION}-linux-openlook-x86_64-sdk.tar.gz /tmp/native-sdk.tar.gz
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

# Native bundles XView fixes beyond the base OpenLook release. Prefer those
# libraries at runtime as well as when linking SDK consumers.
ENV LD_LIBRARY_PATH=${NATIVE_SDK}/lib:/usr/openwin/lib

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
    grep -F "libxview.so.1 => ${NATIVE_SDK}/lib/libxview.so.1" /tmp/native-consumer/ldd.txt; \
    rm -rf /tmp/native-consumer

LABEL org.opencontainers.image.native.version="${NATIVE_VERSION}" \
      org.opencontainers.image.native.sdk="linux-openlook-x86_64" \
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
