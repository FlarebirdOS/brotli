pkgname=(brotli python-brotli)
pkgbase=brotli
pkgver=1.1.0
pkgrel=1
pkgdesc="Generic-purpose lossless compression algorithm"
arch=('x86_64')
url="https://github.com/google/brotli"
license=('MIT')
makedepends=(
    'cmake'
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/google/brotli/archive/v${pkgver}/${pkgbase}-${pkgver}.tar.gz)
sha256sums=(e720a6ca29428b803f4ad165371771f5398faba397edf6778837a18599ea13ff)

build() {
    cd ${pkgbase}-${pkgver}

    python3 -m build --wheel --no-isolation

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=True
        -D CMAKE_C_COMPILER=${CHOST}-gcc
        -D CMAKE_CXX_COMPILER=${CHOST}-g++
        -D CMAKE_C_FLAGS="${CFLAGS} -ffat-lto-objects"
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build -v
}

package_brotli() {
    depends=('glibc')

    cd ${pkgbase}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    local man
    for man in docs/*.?; do
        install -Dm 644 ${man} ${pkgdir}/usr/share/man/man${man##*.}/${man##*/}
    done
}

package_python-brotli() {
    pkgdesc+=" - python library"
    depends=('python')

    cd ${pkgbase}-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
