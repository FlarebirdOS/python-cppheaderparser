pkgname=python-cppheaderparser
pkgver=2.7.4
pkgrel=1
pkgdesc="Parse C++ header files and generate a data structure representing the class"
arch=('x86_64')
url="http://senexcanis.com/open-source/cppheaderparser"
license=('BSD-3-Clause')
depends=(
    'python'
    'python-ply'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://pypi.org/packages/source/c/CppHeaderParser/CppHeaderParser-${pkgver}.tar.gz)
sha256sums=(382b30416d95b0a5e8502b214810dcac2a56432917e2651447d3abe253e3cc42)

build() {
    cd CppHeaderParser-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd CppHeaderParser-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}

