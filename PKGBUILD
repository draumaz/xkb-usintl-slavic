# Maintainer: emma
pkgname=xkb-uspl
pkgver=1.0
pkgrel=1
pkgdesc='XKB layout: English (US, intl., with dead keys) plus Polish diacritics on AltGr'
arch=('any')
license=('MIT')
depends=('libxkbcommon>=1.11')
source=('uspl' 'evdev.xml')
sha256sums=('0f2a495f15a81d9c5d93986d55049ac2d1f08ec0e005f5a5a41d9758684655a5'
            'f1abfaba3404fb9cec25bcb3c2bf8b484d4bd7c192931c3ed53154a67e921331')

# Installed as a libxkbcommon "extension" tree, so no files owned by
# xkeyboard-config are touched and upgrades never clobber it.
package() {
    local ext="$pkgdir/usr/share/xkeyboard-config.d/uspl"
    install -Dm644 "$srcdir/uspl"      "$ext/symbols/uspl"
    install -Dm644 "$srcdir/evdev.xml" "$ext/rules/evdev.xml"
}
