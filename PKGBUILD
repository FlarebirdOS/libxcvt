pkgname=libxcvt
pkgver=0.1.3
pkgrel=1
pkgdesc="library providing a standalone version of the X server implementation of the VESA CVT standard timing modelines generator"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/lib/libxcvt"
license=(
    'MIT'
    'HPND-sell-variant'
)
depends=('glibc')
makedepends=('meson')
source=(https://www.x.org/pub/individual/lib/${pkgname}-${pkgver}.tar.xz)
sha256sums=(a929998a8767de7dfa36d6da4751cdbeef34ed630714f2f4a767b351f2442e01)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}

