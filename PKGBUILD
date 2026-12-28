pkgname=sudo-doas-shim
pkgver=1.0
pkgrel=1
pkgdesc="Dummy package to replace sudo with opendoas and prevent installation of the original sudo"
arch=('any')
license=('GPL-3.0-or-later')
depends=('opendoas')
provides=('sudo')
conflicts=('sudo')

package() {
    install -dm755 "$pkgdir/usr/bin"
    ln -s /usr/bin/doas "$pkgdir/usr/bin/sudo"
}
