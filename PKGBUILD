# Maintainer: cobra3282000 <cobra3282000@gmail.com>
pkgname=cinnamon-desklet-birth
pkgver=1.0.1
pkgrel=1
pkgdesc="Cinnamon desklet that shows your system's birth date and live uptime counter"
arch=('any')
license=('MIT')
depends=('cinnamon')
source=()

package() {
    local dest="$pkgdir/usr/share/cinnamon/desklets/birth@cobra3282000"
    install -dm755 "$dest"
    install -m644 "$startdir/birth@cobra3282000/desklet.js"          "$dest/"
    install -m644 "$startdir/birth@cobra3282000/metadata.json"        "$dest/"
    install -m644 "$startdir/birth@cobra3282000/stylesheet.css"       "$dest/"
    install -m644 "$startdir/birth@cobra3282000/settings-schema.json" "$dest/"
}
