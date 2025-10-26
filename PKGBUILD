pkgname=fwupd-efi
pkgver=1.8
pkgrel=1
pkgdesc="EFI Application used by uefi-capsule plugin in fwupd"
arch=('x86_64')
url="https://github.com/fwupd/fwupd-efi"
license=('LGPL-2.1-or-later')
makedepends=(
    'git'
    'gnu-efi'
    'meson'
    'python-pefile'
)
source=(git+ssh://git@github.com/fwupd/fwupd-efi.git#tag=${pkgver})
sha256sums=(57d0a5e54179150fb923fcf86fd2c84fa7fb52fcdafbac1c9881954650afb0dd)

build() {
    cd ${pkgname}

    local meson_args=(
        -D efi_sbat_distro_id='flarebird'
        -D efi_sbat_distro_summary='Flarebird Linux'
        -D efi_sbat_distro_pkgname=${pkgname}
        -D efi_sbat_distro_version=${pkgver}
        -D efi_sbat_distro_url="https://flarebirdos.github.io"
        -D genpeimg=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}
}
