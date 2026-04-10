# Maintainer: LeVraiKing <fabbroaugustin@gmail.com>

pkgname=altsendme-bin
pkgver=0.3.4
pkgrel=1
pkgdesc="Frictionless peer-to-peer file transfer, LocalSend alternative for the Internet"
arch=('x86_64')
url="https://github.com/tonyantony300/alt-sendme"
license=('AGPL-3.0-only')
source=("alt-sendme::https://github.com/LeVraiKing/altsendme-bin/releases/download/v${pkgver}/alt-sendme")
sha256sums=('b0ebc11fc54b393e316c4e83796d7e3ab1b47aa99601ca355b793c0d912e4684')

package() {
    install -Dm755 "${srcdir}/alt-sendme" "${pkgdir}/usr/bin/alt-sendme"
}
