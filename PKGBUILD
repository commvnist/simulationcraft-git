# Maintainer: Naek <naek@localhost>

pkgname=simulationcraft-git
pkgver=1205.01.r70050.g594c403b20
pkgrel=1
pkgdesc="Tool to explore World of Warcraft combat mechanics"
arch=('x86_64')
url="https://github.com/simulationcraft/simc"
license=(
  'GPL-3.0-only'
  'LGPL-3.0-only'
  'MIT'
  'BSD-2-Clause'
  'BSD-3-Clause'
  'BSL-1.0'
  'Unlicense'
)
depends=(
  'curl'
  'gcc-libs'
  'glibc'
  'qt6-base'
  'qt6-webengine'
)
makedepends=(
  'cmake'
  'git'
  'ninja'
)
optdepends=(
  'qt6-wayland: native Wayland support for the Qt GUI'
)
provides=(
  'simulationcraft'
  'simulationcraft-gui'
)
conflicts=(
  'simulationcraft'
  'simulationcraft-gui'
)
options=('!lto')
_gitname=simc
_branch=midnight
source=(
  "git+${url}.git#branch=${_branch}"
  'SimulationCraft.desktop'
)
sha256sums=(
  'SKIP'
  'b06b8dbb44122d37e558241cce48d2050d428030acf2aa68f34ed49544997614'
)

pkgver() {
  cd "${_gitname}"

  local _major _minor _rev _commit
  _major="$(sed -n 's/^#define SC_MAJOR_VERSION "\([0-9]\+\)"/\1/p' engine/config.hpp)"
  _minor="$(sed -n 's/^#define SC_MINOR_VERSION "\([0-9]\+\)"/\1/p' engine/config.hpp)"
  _rev="$(git rev-list --count HEAD)"
  _commit="$(git rev-parse --short=10 HEAD)"

  printf '%s.%s.r%s.g%s' "${_major}" "${_minor}" "${_rev}" "${_commit}"
}

build() {
  cmake -S "${_gitname}" -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=None \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DSC_USE_FLAT_INSTALL=OFF \
    -DBUILD_GUI=ON \
    -DBUILD_TESTING=OFF

  cmake --build build
}

package() {
  DESTDIR="${pkgdir}" cmake --install build

  install -Dm644 SimulationCraft.desktop \
    "${pkgdir}/usr/share/applications/SimulationCraft.desktop"
  install -Dm644 "${_gitname}/qt/icon/SimulationCraft.xpm" \
    "${pkgdir}/usr/share/pixmaps/SimulationCraft.xpm"
}
