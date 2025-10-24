pkgname=ksvg
pkgver=6.19.0
pkgrel=1
pkgdesc="Components for handling SVGs"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'gcc-libs'
    'glibc'
    'karchive'
    'kcolorscheme'
    'kconfig'
    'kcoreaddons'
    'kguiaddons'
    'qt6-qtbase'
    'qt6-qtsvg'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'kirigami'
    'qt6-qtdeclarative'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(92a2cbc4604a3ea86d9b8ad921adff93646156017bc8fa5c75958ef324b5e9ef)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
