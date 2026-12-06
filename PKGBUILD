# Maintainer: emma
pkgname=xkb-usintl-slavic
pkgver=1.1
pkgrel=1
pkgdesc='XKB layout: English (US, intl., with dead keys) plus Polish and Serbo-Croatian letters and Central European dead keys'
arch=('any')
url='https://github.com/draumaz/xkb-usintl-slavic'
license=('MIT')
depends=('libxkbcommon>=1.11')
provides=('xkb-uspl')
conflicts=('xkb-uspl')
replaces=('xkb-uspl')
source=('usintl-slavic' 'evdev.xml')
sha256sums=('8e2457b6c05b822b88add57c9caf88921069c13861c077eca9750228d33a42c8'
            '1f89dada920342ac78f2f144cf56873e85579471301bd9ea426a7bdeb9f0c37c')

# Installed as a libxkbcommon "extension" tree, so no files owned by
# xkeyboard-config are touched and upgrades never clobber it.
package() {
    local ext="$pkgdir/usr/share/xkeyboard-config.d/usintl-slavic"
    install -Dm644 "$srcdir/usintl-slavic" "$ext/symbols/usintl-slavic"
    install -Dm644 "$srcdir/evdev.xml"     "$ext/rules/evdev.xml"
}
