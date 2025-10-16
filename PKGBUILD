pkgname=re2
pkgver=2025_08_12
pkgrel=1
pkgdesc="Fast, safe, thread-friendly regular expression engine"
arch=('x86_64')
url="https://github.com/google/re2"
license=('BSD-3-Clause')
depends=(
    'abseil-cpp'
    'gcc-libs'
    'icu'
)
makedepends=(
    'cmake'
    'ninja'
)
source=(https://github.com/google/re2/releases/download/${pkgver//_/-}/${pkgname}-${pkgver//_/-}.tar.gz)
sha256sums=(2f3bec634c3e51ea1faf0d441e0a8718b73ef758d7020175ed7e352df3f6ae12)

build() {
    cd ${pkgname}-${pkgver//_/-}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D RE2_TEST=ON
        -D RE2_BENCHMARK=OFF
        -D RE2_USE_ICU=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver//_/-}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
