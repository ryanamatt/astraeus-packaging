# Maintainer: Ryan Mattson <ramattson5@gmail.com>

pkgname=astraeus
pkgver=0.1.0
pkgrel=1
pkgdesc='Wayland desktop shell for Hyprland, built with Qt 6, C++20 and QML'
arch=('x86_64')
url='https://github.com/ryanamatt/Astraeus'
license=('MIT')
depends=(
    'breeze-icons'
    'gcc-libs'
    'glibc'
    'hyprland>=0.57'
    'layer-shell-qt'
    'libpulse'
    'networkmanager'
    'networkmanager-qt'
    'qt6-base'
    'qt6-declarative'
    'qt6-wayland'
    'tomlplusplus'
    'wireplumber'
)
makedepends=('cmake' 'git')
source=("$pkgname::git+$url.git#tag=v$pkgver")
sha256sums=('SKIP')

build() {
    cmake -S "$pkgname" -B build \
        -DCMAKE_BUILD_TYPE=None \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DFETCHCONTENT_FULLY_DISCONNECTED=ON
    cmake --build build
}

check() {
    QT_QPA_PLATFORM=offscreen ctest --test-dir build --output-on-failure
}

package() {
    DESTDIR="$pkgdir" cmake --install build
}

