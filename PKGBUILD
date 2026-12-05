# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Andreas Radke <andyrtr@archlinux.org>

pkgbase=libinput
pkgname=(
  libinput
  libinput-tools
)
pkgver=1.32.0
pkgrel=1.8
pkgdesc="Input device management and event handling library"
url="https://wayland.freedesktop.org/libinput/doc/latest/"
arch=(x86_64)
license=(MIT)
depends=(
  glibc
  libevdev
  libgcc
  libwacom
  lua54
  mtdev
  systemd-libs
)
makedepends=(
  cairo
  check
  git
  glib2
  gtk4
  libx11
  meson
  python
  python-libevdev
  python-pyudev
  python-yaml
  wayland
  wayland-protocols
)
checkdepends=(python-pytest)
source=(
  "git+https://gitlab.freedesktop.org/libinput/libinput.git?signed#tag=$pkgver"
  "hold-and-tap.patch"
  "pinch-recontact.patch"
  "hot-edges.patch"
)
b2sums=(
  '0282e8b3c5b1cd1ac68c0b5d9dba67f60c69e747d28bef5eb911e60687238b0beb7ceb2dac6cad80ad511f8eb8ee461cc58964cbbd529c57b28872ed7666dd71'
  'SKIP'
  '655ca00e1e4d3d59b83244947b877702117c24a559aa078f90476c3f801d3398fa7a580050b5a7b960fcd47bdfe48fd4dcf8302a4bd35d8f1dc7299e3b2da1c2'
  '0d68c878b0c93afca70838889d37114e61e3f1b2817a27da8fb3d28699bca33bfa15d15923729e23e31c8bb97010c57c66489ffe9bc5dddcbe26ec3772e25970'
)
validpgpkeys=(
  3C2C43D9447D5938EF4551EBE23B7E70B467F0BF # Peter Hutterer (Who-T) <office@who-t.net>
)

prepare() {
  cd libinput
  patch -Np1 -i "$srcdir/hold-and-tap.patch"
  patch -Np1 -i "$srcdir/pinch-recontact.patch"
  patch -Np1 -i "$srcdir/hot-edges.patch"
}

build() {
  local meson_options=(
    # upstream recommends not building docs
    -D documentation=false
    -D tests=false
  )

  arch-meson libinput build "${meson_options[@]}"
  meson compile -C build
}

check() {
  : # litest requires root / uinput permissions
}

_pick() {
  local p="$1" f d; shift
  for f; do
    d="$srcdir/$p/${f#$pkgdir/}"
    mkdir -p "$(dirname "$d")"
    mv "$f" "$d"
    rmdir -p --ignore-fail-on-non-empty "$(dirname "$f")"
  done
}

package_libinput() {
  optdepends=('libinput-tools: debug utilities')
  provides=(libinput.so)

  meson install -C build --destdir "$pkgdir"

  (
    cd "$pkgdir"

    _pick tools usr/bin
    _pick tools usr/lib/libinput
    _pick tools usr/share/man
    _pick tools usr/share/zsh
  )

  install -Dm644 libinput/COPYING -t "$pkgdir/usr/share/licenses/$pkgname"
}

package_libinput-tools() {
  pkgdesc+=" (debug utilities)"
  depends=(
    cairo
    glib2
    glibc
    gtk4
    libevdev
    libgcc
    libinput
    libx11
    python
    python-libevdev
    python-pyudev
    python-yaml
    systemd-libs
    wayland
  )

  mv tools/* "$pkgdir"

  install -Dm644 libinput/COPYING -t "$pkgdir/usr/share/licenses/$pkgname"
}

# vim:set sw=2 sts=-1 et:
