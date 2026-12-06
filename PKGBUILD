# Maintainer: emma
pkgname=xkb-usintl-slavic
pkgver=1.2
pkgrel=2
pkgdesc='XKB layout: English (US, intl., with dead keys) plus Polish and Serbo-Croatian letters and Central European dead keys'
arch=('any')
url='https://github.com/draumaz/xkb-usintl-slavic'
license=('MIT')
depends=('libxkbcommon>=1.11')
conflicts=('xkb-uspl')
replaces=('xkb-uspl')
source=('usintl-slavic' 'evdev.xml' 'LICENSE')
sha256sums=('eaa106ee0802be0d7fff60c80ecc41ccd6c2fc86e50326c906e40d344a81e793'
            '1f89dada920342ac78f2f144cf56873e85579471301bd9ea426a7bdeb9f0c37c'
            '84be38c212beb6fcb8311f876ea39af3d02cf901a4974243da1bb009854b216e')

# Installed as a libxkbcommon "extension" tree, so no files owned by
# xkeyboard-config are touched and upgrades never clobber it.
package() {
    local ext="$pkgdir/usr/share/xkeyboard-config.d/usintl-slavic"
    install -Dm644 "$srcdir/usintl-slavic" "$ext/symbols/usintl-slavic"
    install -Dm644 "$srcdir/evdev.xml"     "$ext/rules/evdev.xml"
    install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
