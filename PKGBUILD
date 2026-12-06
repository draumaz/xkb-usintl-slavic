# Maintainer: emma
pkgname=xkb-usintl-slavic
pkgver=1.2
pkgrel=1
pkgdesc='XKB layout: English (US, intl., with dead keys) plus Polish and Serbo-Croatian letters and Central European dead keys'
arch=('any')
url='https://github.com/draumaz/xkb-usintl-slavic'
license=('MIT')
depends=('libxkbcommon>=1.11')
conflicts=('xkb-uspl')
replaces=('xkb-uspl')
source=('usintl-slavic' 'evdev.xml')
sha256sums=('eaa106ee0802be0d7fff60c80ecc41ccd6c2fc86e50326c906e40d344a81e793'
            '1f89dada920342ac78f2f144cf56873e85579471301bd9ea426a7bdeb9f0c37c')

# Installed as a libxkbcommon "extension" tree, so no files owned by
# xkeyboard-config are touched and upgrades never clobber it.
package() {
    local ext="$pkgdir/usr/share/xkeyboard-config.d/usintl-slavic"
    install -Dm644 "$srcdir/usintl-slavic" "$ext/symbols/usintl-slavic"
    install -Dm644 "$srcdir/evdev.xml"     "$ext/rules/evdev.xml"
}
