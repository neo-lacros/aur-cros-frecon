# Maintainer: ChromiumOS Arch Decoupling Project

pkgname=cros-frecon
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS KMS console (frecon)'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform/frecon'
license=('BSD-3-Clause')
depends=('libdrm' 'libpng' 'dbus' 'systemd-libs' 'libtsm')
makedepends=('git' 'python' 'pkgconf')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform/frecon" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/platform/frecon"
    elif [[ -d "${CROS_LOCAL_SRC}/platform/frecon" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/platform/frecon"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform/frecon" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/platform/frecon"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    '0001-fix-font-to-c-invocation.patch'
    '0002-fix-drmModeAddFB2-array-args.patch'
    '0003-fix-libtsm4-callback-signatures.patch'
    'cros-frecon.service'
  )
  sha256sums=(
    '7167f2e0f3a97bac9e6b23f7e955b45f7d5ecce1fe10494a6bfa180e76ed486c'
    '4ee8b2b46afb592607935950a2a53390d178602a1e111f69c6a7775183af7f81'
    '93287d4701ce3ae5af4d78c78ca5d288fbee829ba7c4ee1eed97b09521e0fa95'
    'b6f3a6964d7cb431e20fc1309e857943c1a7dc789e5c55b41e5fc6e32bf88296'
  )
else
  source=(
    'frecon::git+https://chromium.googlesource.com/chromiumos/platform/frecon#branch=main'
    '0001-fix-font-to-c-invocation.patch'
    '0002-fix-drmModeAddFB2-array-args.patch'
    '0003-fix-libtsm4-callback-signatures.patch'
    'cros-frecon.service'
  )
  sha256sums=(
    'SKIP'
    '7167f2e0f3a97bac9e6b23f7e955b45f7d5ecce1fe10494a6bfa180e76ed486c'
    '4ee8b2b46afb592607935950a2a53390d178602a1e111f69c6a7775183af7f81'
    '93287d4701ce3ae5af4d78c78ca5d288fbee829ba7c4ee1eed97b09521e0fa95'
    'b6f3a6964d7cb431e20fc1309e857943c1a7dc789e5c55b41e5fc6e32bf88296'
  )
fi

prepare() {
  local src_dir="${srcdir}/frecon"

  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work" "${srcdir}/out"
  mkdir -p "${srcdir}/work" "${srcdir}/out"

  tar -C "${src_dir}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work" -xf -

  cd "${srcdir}/work"
  patch -Np1 -i "${srcdir}/0001-fix-font-to-c-invocation.patch"
  patch -Np1 -i "${srcdir}/0002-fix-drmModeAddFB2-array-args.patch"
  patch -Np1 -i "${srcdir}/0003-fix-libtsm4-callback-signatures.patch"
}

build() {
  cd "${srcdir}/work"

  make -j"$(nproc)" \
    OUT="${srcdir}/out" \
    FRECON_LITE=0 \
    all
}

package() {
  install -Dm755 "${srcdir}/out/frecon" "${pkgdir}/usr/bin/frecon"
  install -Dm644 "${srcdir}/cros-frecon.service" "${pkgdir}/usr/lib/systemd/system/cros-frecon.service"
  install -Dm644 "${srcdir}/work/dbus/org.chromium.frecon.conf" "${pkgdir}/etc/dbus-1/system.d/org.chromium.frecon.conf"
  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
