pkgname=(
    openpmix
    openpmix-docs
)
pkgbase=openpmix
pkgver=5.0.9
pkgrel=1
pkgdesc="Extended version of the PMI standard"
arch=('x86_64')
url="https://github.com/openpmix/openpmix"
license=('BSD-3-Clause')
makedepends=(
    'glibc'
    'hwloc'
    'perl'
    'libevent'
    'python'
    'zlib'
)
options=('!lto')
source=(https://github.com/openpmix/openpmix/releases/download/v${pkgver}/pmix-${pkgver}.tar.gz)
sha256sums=(11b9911aadaac590e5b02749caa618837de9fb644183c1bdc04378b54bf396bb)

prepare() {
    cd pmix-${pkgver}

    ./autogen.pl
}

build() {
    cd pmix-${pkgver}

    local configure_args=(
        --sysconfdir=/etc/openpmix
        ${configure_options}
    )

    # set environment variables for reproducible build
    # see https://docs.openpmix.org/en/latest/release-notes/general.html
    export HOSTNAME=buildhost
    export USER=builduser

    ./configure "${configure_args[@]}"

    make V=1
}

package_openpmix() {
    depends=(
        'glibc'
        'hwloc'
        'libevent'
        'zlib'
    )
    backup=(etc/openpmix/pmix-mca-params.conf)

    cd pmix-${pkgver}

    make DESTDIR=${pkgdir} install

     _pick ${pkgbase}-docs ${pkgdir}/usr/share/doc/
}

package_openpmix-docs() {
    pkgdesc+=" - documentation"

    mv -v ${pkgname}/* ${pkgdir}
}
