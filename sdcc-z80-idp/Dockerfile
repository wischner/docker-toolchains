# syntax=docker/dockerfile:1

# Iskra Delta Partner (IDP) Z80 toolchain on Alpine:
# - Base: sdcc-z80 (Alpine, includes SDCC + uCsim)
# - Adds: cpmdisk for Partner-compatible CP/M disk image creation
# - Replaces SDCC default Z80 includes/libs with library bundles synced into ./libraries
ARG BASE_IMAGE=wischner/sdcc-z80:1.7.0
ARG IDP_EMU_VERSION=v1.3.0

# Build the complete idp-emu runtime against musl instead of copying the
# incompatible Ubuntu/glibc release tree into the Alpine image.
FROM alpine:3.20 AS idp-emu-builder

ARG IDP_EMU_VERSION

RUN apk add --no-cache \
    build-base cmake curl-dev git linux-headers make mesa-dev ninja patchelf \
    libpng-dev python3 sdl2-dev

# Upstream's Linux dependency copier queries glibc's ldconfig cache. Alpine has
# no such cache; final-image APKs provide the native shared libraries instead.
#
# idp-emu declares Dear ImGui with GIT_SHALLOW plus a commit hash. That only
# works while the hash is still a branch tip upstream, which it no longer is,
# so the pinned commit is fetched here by hash and handed to FetchContent.
RUN set -eux; \
    git clone --depth=1 --branch "${IDP_EMU_VERSION}" \
      https://github.com/iskra-delta/idp-emu.git /tmp/idp-emu; \
    make -C /tmp/idp-emu fetch; \
    imgui_ref="$(awk '/^FetchContent_Declare\(/ { getline; gsub(/^[[:space:]]+|[[:space:]]+$/, "", $0); name = $0; next } name == "imgui" && $1 == "GIT_TAG" { print $2; exit }' /tmp/idp-emu/CMakeLists.txt)"; \
    test -n "${imgui_ref}"; \
    git init -q /tmp/imgui; \
    git -C /tmp/imgui fetch -q --depth 1 https://github.com/ocornut/imgui.git "${imgui_ref}"; \
    git -C /tmp/imgui checkout -q FETCH_HEAD; \
    release="${IDP_EMU_VERSION#v}"; \
    cmake -S /tmp/idp-emu -B /tmp/idp-emu/build -G Ninja \
      -DCMAKE_BUILD_TYPE=Release \
      -DIDP_STATIC_RUNTIME=OFF \
      -DIDP_VERSION="${release}" \
      -DFETCHCONTENT_SOURCE_DIR_IMGUI=/tmp/imgui; \
    cmake --build /tmp/idp-emu/build --target idp-emu idp-mcp -j"$(nproc)"; \
    sed -i '1i return()' /tmp/idp-emu/build/fix-linux-rpaths.cmake; \
    cmake --install /tmp/idp-emu/build --prefix /opt/idp-emu; \
    printf '%s\n' "${IDP_EMU_VERSION}" > /opt/idp-emu/.version; \
    printf '%s\n' 'https://github.com/iskra-delta/idp-emu' > /opt/idp-emu/.source; \
    strip /opt/idp-emu/bin/idp-emu /opt/idp-emu/bin/idp-mcp; \
    test "$(/opt/idp-emu/bin/idp-mcp --version)" = "idp-mcp ${release}"; \
    /opt/idp-emu/bin/idp-mcp --list-tools >/dev/null; \
    /opt/idp-emu/bin/idp-emu --help >/dev/null; \
    test -f /opt/idp-emu/partner_cmos.bin; \
    test -f /opt/idp-emu/assets/fonts/Inter.ttf

FROM ${BASE_IMAGE}

ARG IMG_VERSION=1.13.0
ARG CPMDISK_VERSION=v1.2.0
ARG SNATCH_VERSION=latest
ARG IDP_EMU_VERSION

LABEL org.opencontainers.image.title="sdcc-z80-idp" \
      org.opencontainers.image.description="SDCC Z80 toolchain for Iskra Delta Partner with wrapped runtime, host tools, and Partner MCP" \
      org.opencontainers.image.vendor="Wischner Ltd." \
      org.opencontainers.image.licenses="GPL-2.0-or-later; see component licenses" \
      org.opencontainers.image.source="https://github.com/wischner/docker-toolchains" \
      org.opencontainers.image.version="${IMG_VERSION}"

# Install dependencies for cpmdisk, snatch, library sync, and the native MCP.
RUN apk add --no-cache \
    git build-base curl gcompat libpng libstdc++ mesa-gl sdl2

COPY --from=idp-emu-builder /opt/idp-emu/ /opt/idp-emu/

RUN set -eux; \
    ln -s /opt/idp-emu/bin/idp-emu /usr/local/bin/idp-emu; \
    ln -s /opt/idp-emu/bin/idp-mcp /usr/local/bin/idp-mcp; \
    ln -s /opt/idp-emu/bin/partnerp /usr/local/bin/partnerp; \
    ln -s /opt/idp-emu/bin/partnerg /usr/local/bin/partnerg

# Build and install cpmdisk from the pinned GitHub release tag (or latest)
RUN set -e; \
    if [ "${CPMDISK_VERSION}" = "latest" ]; then \
      rel_url="https://api.github.com/repos/iskra-delta/cpmdisk/releases/latest"; \
    else \
      rel_url="https://api.github.com/repos/iskra-delta/cpmdisk/releases/tags/${CPMDISK_VERSION}"; \
    fi; \
    rel_json="$(curl -fsSL "${rel_url}")"; \
    tag="$(printf '%s\n' "${rel_json}" | sed -n 's/.*"tag_name":[[:space:]]*"\([^"]*\)".*/\1/p' | head -n1)"; \
    [ -n "${tag}" ] || { echo "Could not resolve cpmdisk release tag"; exit 1; }; \
    apk add --no-cache cmake; \
    git clone --depth=1 --branch "${tag}" https://github.com/iskra-delta/cpmdisk.git /tmp/cpmdisk; \
    cmake -S /tmp/cpmdisk -B /tmp/cpmdisk/build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr; \
    cmake --build /tmp/cpmdisk/build -j"$(nproc)"; \
    install -m 0755 /tmp/cpmdisk/bin/cpmdisk /usr/local/bin/cpmdisk; \
    install -m 0755 /tmp/cpmdisk/bin/libcpmdisk.so /usr/lib/libcpmdisk.so; \
    rm -rf /tmp/cpmdisk

# Install snatch from latest (or pinned) GitHub release into /opt/snatch
RUN set -e; \
    if [ "${SNATCH_VERSION}" = "latest" ]; then \
      rel_url="https://api.github.com/repos/retro-vault/snatch/releases/latest"; \
    else \
      rel_url="https://api.github.com/repos/retro-vault/snatch/releases/tags/${SNATCH_VERSION}"; \
    fi; \
    rel_json="$(curl -fsSL "${rel_url}")"; \
    tag="$(printf '%s\n' "${rel_json}" | sed -n 's/.*"tag_name":[[:space:]]*"\([^"]*\)".*/\1/p' | head -n1)"; \
    asset_url="$(printf '%s\n' "${rel_json}" | sed -n 's/.*"browser_download_url":[[:space:]]*"\([^"]*snatch-linux-x86_64[^"]*\.tar\.gz\)".*/\1/p' | head -n1)"; \
    [ -n "${tag}" ] || { echo "Could not resolve snatch release tag"; exit 1; }; \
    [ -n "${asset_url}" ] || { echo "Could not resolve snatch Linux release asset"; exit 1; }; \
    tmp_dir="$(mktemp -d)"; \
    curl -fsSL -o "${tmp_dir}/snatch.tar.gz" "${asset_url}"; \
    mkdir -p /opt/snatch; \
    tar -xzf "${tmp_dir}/snatch.tar.gz" -C "${tmp_dir}"; \
    src_dir="$(find "${tmp_dir}" -mindepth 1 -maxdepth 1 -type d -name 'snatch-*-linux-x86_64' | head -n1)"; \
    [ -n "${src_dir}" ] || { echo "Could not locate extracted snatch payload"; rm -rf "${tmp_dir}"; exit 1; }; \
    cp -a "${src_dir}/." /opt/snatch/; \
    ln -sf /opt/snatch/snatch /usr/local/bin/snatch; \
    printf '%s\n' "${tag}" > /opt/snatch/.version; \
    rm -rf "${tmp_dir}"

ENV PATH="/opt/sdcc/bin:/opt/snatch:${PATH}" \
    SNATCH_PLUGIN_DIR="/opt/snatch/plugins" \
    IDP_EMU_ROOT="/opt/idp-emu" \
    IDP_MCP_ROOT="/opt/idp-emu" \
    IDP_MCP_CRT_ROM="/opt/idp-emu/roms/partner_crt.rom" \
    IDP_MCP_GDP_ROM="/opt/idp-emu/roms/partner_gdp.rom" \
    IDP_MCP_CRT_HDD_SEED="/opt/idp-emu/disks/hdd-partner-p-system.img" \
    IDP_MCP_GDP_HDD_SEED="/opt/idp-emu/disks/hdd-partner-g-system.img"

# Copy synced library bundles payload
COPY libraries/ /opt/libraries/

# idp-sdk releases ship only the XCC-built archive since v1.1.0, so the
# bundle carries the release's source tree instead. Run upstream's own SDCC
# build: it clones and builds libsdcc-z80 and the Partner build of
# libcpm3-z80 (PLATFORM=partner drops the generic _libinit/_msleep so the
# SDK's versions take over), then builds libsdk.lib against them. The result
# is laid out as an ordinary include/ + lib/ bundle for the merge below.
RUN set -eux; \
    src=/opt/libraries/idp-sdk/source; \
    test -f "${src}/Makefile"; \
    mkdir -p "${src}/third_party/cpmdisk" "${src}/third_party/CLI11"; \
    make -C "${src}" _build \
      TOOLCHAIN=sdcc \
      DOCKER=off \
      INSIDE_DOCKER=1 \
      BUILD_DIR=/tmp/idp-sdk-build \
      BIN_DIR=/tmp/idp-sdk-bin; \
    mkdir -p /opt/libraries/idp-sdk/lib /opt/libraries/idp-sdk/include; \
    install -m 0644 /tmp/idp-sdk-bin/libsdk.lib /opt/libraries/idp-sdk/lib/libsdk.lib; \
    install -m 0644 /tmp/idp-sdk-bin/libcpm3-z80.lib /opt/libraries/idp-sdk/lib/libcpm3-z80.lib; \
    install -m 0644 /tmp/idp-sdk-bin/libsdcc-z80.lib /opt/libraries/idp-sdk/lib/libsdcc-z80.lib; \
    install -m 0644 /tmp/idp-sdk-bin/crt0cpm3-z80.rel /opt/libraries/idp-sdk/lib/crt0.rel; \
    cp -a /tmp/idp-sdk-bin/include/. /opt/libraries/idp-sdk/include/; \
    git -C "${src}/third_party/libsdcc-z80" rev-parse HEAD > /opt/libraries/idp-sdk/.libsdcc-z80.version; \
    git -C "${src}/third_party/libcpm3-z80" rev-parse HEAD > /opt/libraries/idp-sdk/.libcpm3-z80.version; \
    test -f /opt/libraries/idp-sdk/include/partner/conio.h; \
    test -f /opt/libraries/idp-sdk/include/stdio.h; \
    sdar -t /opt/libraries/idp-sdk/lib/libsdk.lib | grep -qx '_libinit.rel'; \
    rm -rf "${src}" /tmp/idp-sdk-build /tmp/idp-sdk-bin

# Build any source-based bundles, then replace SDCC default Z80 include/lib directories
RUN set -e; \
    SDCC_BASE=/opt/sdcc/share/sdcc; \
    INC_DIR=${SDCC_BASE}/include; \
    LIB_DIR=${SDCC_BASE}/lib/z80; \
    TMP_DIR=/tmp/merge-z80-lib; \
    mkdir -p "${INC_DIR}" "${LIB_DIR}" "${TMP_DIR}/obj"; \
    for bundle in /opt/libraries/*; do \
      [ -d "${bundle}" ] || continue; \
      [ -d "${bundle}/src" ] || continue; \
      lib_name="$(basename "${bundle}")"; \
      build_dir="${TMP_DIR}/build-${lib_name}"; \
      mkdir -p "${build_dir}" "${bundle}/lib"; \
      make -C "${bundle}/src" \
        ROOT="${bundle}" \
        BUILD_DIR="${build_dir}" \
        CC=sdcc \
        CFLAGS="--std-c11 -mz80 --debug --no-std-crt0 --nostdinc --nostdlib -I${SDCC_BASE}/include -I${bundle}/include/gpx -I${bundle}/src" \
        AS=sdasz80 \
        ASFLAGS="-xlos -g" \
        AR=sdar \
        ARFLAGS="-rc"; \
      install -m 0644 "${build_dir}/${lib_name}.lib" "${bundle}/lib/${lib_name}.lib"; \
    done; \
    find "${INC_DIR}" -mindepth 1 -delete; \
    find "${LIB_DIR}" -mindepth 1 -delete; \
    bundle_count=0; \
    lib_count=0; \
    for root in /opt/libraries; do \
      [ -d "${root}" ] || continue; \
      for bundle in "${root}"/*; do \
        [ -d "${bundle}" ] || continue; \
        bundle_count=$((bundle_count + 1)); \
        if [ -d "${bundle}/include" ]; then \
          cp -a "${bundle}/include/." "${INC_DIR}/"; \
        fi; \
        merge_policy="$(cat "${bundle}/.merge_policy" 2>/dev/null || printf '%s' merge)"; \
        for lib in "${bundle}"/lib/*.lib; do \
          [ -f "${lib}" ] || continue; \
          if [ "${merge_policy}" = "separate" ]; then \
            cp "${lib}" "${LIB_DIR}/"; \
            continue; \
          fi; \
          lib_count=$((lib_count + 1)); \
          extract_dir="${TMP_DIR}/extract-${lib_count}"; \
          mkdir -p "${extract_dir}"; \
          ( cd "${extract_dir}" && sdar -x "${lib}" ); \
          find "${extract_dir}" -type f -name '*.rel' -exec cp {} "${TMP_DIR}/obj/" \; ; \
        done; \
      done; \
    done; \
    [ "${bundle_count}" -gt 0 ] || { echo "No bundles found in /opt/libraries"; exit 1; }; \
    CRT0="$(find /opt/libraries -type f -name 'crt0.rel' | sort | head -n1 || true)"; \
    if [ -z "${CRT0}" ]; then \
      CRT0="$(find /opt/libraries -type f -name 'crt0*.rel' | sort | head -n1 || true)"; \
    fi; \
    [ -n "${CRT0}" ] || { echo "No crt0.rel found in synced bundles"; exit 1; }; \
    cp "${CRT0}" "${LIB_DIR}/crt0.rel"; \
    if find "${TMP_DIR}/obj" -type f -name '*.rel' | grep -q .; then \
      sdar -rc "${LIB_DIR}/z80.lib" "${TMP_DIR}"/obj/*.rel; \
    else \
      echo "No .rel members extracted from bundled .lib files"; \
      exit 1; \
    fi; \
    rm -rf "${TMP_DIR}"

# Set work dir
WORKDIR /work

# Sanity checks
RUN set -e; \
    echo "== Iskra Delta Partner (IDP) Z80 Toolchain =="; \
    sdcc --version | head -n1; \
    echo "cpmdisk:"; \
    cpmdisk --help 2>&1 | head -n2; \
    echo "snatch:"; \
    snatch --help 2>&1 | head -n4; \
    echo "Partner MCP:"; \
    idp-mcp --version; \
    idp-mcp --list-tools >/dev/null; \
    echo "Wrapped SDCC include dir:"; \
    ls -lh /opt/sdcc/share/sdcc/include | head -n 20; \
    echo "Wrapped SDCC lib dir:"; \
    ls -lh /opt/sdcc/share/sdcc/lib/z80 | grep -E 'crt0.rel|z80.lib|ugpx.lib|^total'; \
    test -x /opt/snatch/snatch; \
    test -d /opt/snatch/plugins; \
    test "$(idp-mcp --version)" = "idp-mcp ${IDP_EMU_VERSION#v}"; \
    test -f "${IDP_MCP_CRT_ROM}"; \
    test -f "${IDP_MCP_GDP_ROM}"; \
    test -f "${IDP_MCP_CRT_HDD_SEED}"; \
    test -f "${IDP_MCP_GDP_HDD_SEED}"; \
    test -f "${IDP_EMU_ROOT}/partner_cmos.bin"; \
    test -f "${IDP_EMU_ROOT}/assets/fonts/Inter.ttf"; \
    test -f "${IDP_EMU_ROOT}/assets/icons/mcp.png"; \
    test -f "${IDP_EMU_ROOT}/docs/COMMAND-LINE.md"; \
    test -f "${IDP_EMU_ROOT}/docs/PACKAGING.md"; \
    test -f "${IDP_EMU_ROOT}/docs/release-manifest.txt"; \
    test -f "${IDP_EMU_ROOT}/.version"; \
    test -f "${IDP_EMU_ROOT}/.source"; \
    test -d "${IDP_EMU_ROOT}/shared"; \
    idp-emu --help >/dev/null; \
    test -f /opt/sdcc/share/sdcc/include/gpx/ugpx.h; \
    test -f /opt/sdcc/share/sdcc/lib/z80/ugpx.lib; \
    test -f /opt/sdcc/share/sdcc/include/partner/conio.h; \
    test -f /opt/sdcc/share/sdcc/include/stdio.h; \
    test -f /opt/libraries/idp-sdk/.version; \
    test -f /opt/libraries/idp-sdk/.libsdcc-z80.version; \
    test -f /opt/libraries/idp-sdk/.libcpm3-z80.version; \
    printf '%s\n' \
      '#include <stdio.h>' \
      '#include <partner/conio.h>' \
      'int main(void) {' \
      '    cputs("SDCC IDP");' \
      '    printf("%d\n", 42);' \
      '    return 0;' \
      '}' \
      > /tmp/smoke.c; \
    sdcc -o /tmp/smoke.ihx /tmp/smoke.c; \
    sdobjcopy -I ihex -O binary /tmp/smoke.ihx /tmp/smoke.com; \
    test -s /tmp/smoke.com; \
    cpmdisk create /tmp/smoke.img fdd:p >/dev/null; \
    cpmdisk add /tmp/smoke.img -u 0 /tmp/smoke.com; \
    cpmdisk list /tmp/smoke.img -u 0 | grep -i -F SMOKE.COM; \
    rm -f /tmp/smoke.c /tmp/smoke.ihx /tmp/smoke.com /tmp/smoke.img


# Packaging self-check: create and list a zip and a 7z, then remove them.
RUN set -eu; \
    tmp="$(mktemp -d)"; \
    printf 'pkgcheck\n' > "${tmp}/payload.txt"; \
    zip -q "${tmp}/payload.zip" "${tmp}/payload.txt"; \
    unzip -l "${tmp}/payload.zip"; \
    if command -v 7z >/dev/null 2>&1; then seven=7z; else seven=7zz; fi; \
    "$seven" a -bd -bso0 "${tmp}/payload.7z" "${tmp}/payload.txt"; \
    "$seven" l -bd "${tmp}/payload.7z"; \
    tar -cf "${tmp}/payload.tar" -C "${tmp}" payload.txt; \
    gzip -c "${tmp}/payload.txt" > "${tmp}/payload.txt.gz"; \
    bzip2 -c "${tmp}/payload.txt" > "${tmp}/payload.txt.bz2"; \
    xz -c "${tmp}/payload.txt" > "${tmp}/payload.txt.xz"; \
    zstd -q -c "${tmp}/payload.txt" > "${tmp}/payload.txt.zst"; \
    file "${tmp}/payload.zip" "${tmp}/payload.7z"; \
    sha256sum "${tmp}/payload.zip" "${tmp}/payload.7z"; \
    rm -rf "${tmp}"; \
    echo "Packaging checks passed."
