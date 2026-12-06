# Maintainer: emma
pkgname=xkb-usintl-slavic
pkgver=1.0
pkgrel=1
pkgdesc='XKB layout: English (US, intl., with dead keys) plus Polish letters and Central European dead keys'
arch=('any')
url='https://github.com/draumaz/xkb-usintl-slavic'
license=('MIT')
depends=('libxkbcommon>=1.11')
provides=('xkb-uspl')
conflicts=('xkb-uspl')
replaces=('xkb-uspl')
source=('usintl-slavic' 'evdev.xml')
sha256sums=('90408678acf57b8df4e107fa6bc3ef90b1c554ca902f94cd3396c643014baff4'
            '2d1ef2fe21bfb122e94d2082803f8e88046d8345e24f745ec04dfd68a1ee873f')

# Installed as a libxkbcommon "extension" tree, so no files owned by
# xkeyboard-config are touched and upgrades never clobber it.
package() {
    local ext="$pkgdir/usr/share/xkeyboard-config.d/usintl-slavic"
    install -Dm644 "$srcdir/usintl-slavic" "$ext/symbols/usintl-slavic"
    install -Dm644 "$srcdir/evdev.xml"     "$ext/rules/evdev.xml"
}
