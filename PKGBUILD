pkgname=libksba
pkgver=1.6.7
pkgrel=1
pkgdesc="Library for working with X.509 certificates, CMS data and related objects"
arch=('x86_64')
url="https://www.gnupg.org/related_software/libksba/"
license=(
    'GPL-2.0-only'
    'GPL-3.0-only'
    'LGPL-3.0-only'
)
depends=(
    'bash'
    'glibc'
    'libgpg-error'
)
source=(https://www.gnupg.org/ftp/gcrypt/${pkgname}/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(cf72510b8ebb4eb6693eef765749d83677a03c79291a311040a5bfd79baab763)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
