# xkb-usintl-slavic

An XKB keyboard layout: **English (US, international, with dead keys)** with
Polish and Serbo-Croatian letters on AltGr and the dead keys rearranged for
Czech, Slovak and other Central European languages.

It is `us(intl)` with a few keys overridden. Everything not listed below
behaves exactly as in `us(intl)`. That includes the apostrophe, quote, grave,
tilde and circumflex dead keys on the base level, and every AltGr symbol on the
number row.

## Differences from us(intl)

### Letters (AltGr)

The Polish letters sit where the Polish "programmer" layout puts them, and
Serbo-Croatian đ follows the same pattern on AltGr+`d`. Shift+AltGr gives the
capital.

| Key       | us(intl)      | This layout |
|-----------|---------------|-------------|
| AltGr+`a` | á Á           | **ą Ą**     |
| AltGr+`c` | © ¢           | **ć Ć**     |
| AltGr+`d` | ð Ð           | **đ Đ**     |
| AltGr+`e` | é É           | **ę Ę**     |
| AltGr+`l` | ø Ø           | **ł Ł**     |
| AltGr+`n` | ñ Ñ           | **ń Ń**     |
| AltGr+`o` | ó Ó           | ó Ó (same)  |
| AltGr+`s` | ß §           | **ś Ś**     |
| AltGr+`x` | · and dead stroke | **ź Ź** |
| AltGr+`z` | æ Æ           | **ż Ż**     |

### Displaced symbols (AltGr)

The us(intl) symbols pushed off those keys were moved to AltGr slots that
us(intl) leaves empty:

| Symbols | us(intl)  | This layout |
|---------|-----------|-------------|
| ß §     | AltGr+`s` | AltGr+`g`   |
| © ¢     | AltGr+`c` | AltGr+`h`   |
| æ Æ     | AltGr+`z` | AltGr+`v`   |
| ø Ø     | AltGr+`l` | AltGr+`b`   |

### Dead keys on `,` and `.`

| Key             | us(intl)        | This layout              |
|-----------------|-----------------|--------------------------|
| AltGr+`,`       | ç               | **dead circumflex** (ˆ)  |
| Shift+AltGr+`,` | Ç               | **ð**                    |
| AltGr+`.`       | dead dot above (˙) | **dead caron** (ˇ)    |
| Shift+AltGr+`.` | dead caron (ˇ)  | **dead dot above** (˙)   |

The caron moves to the unshifted position because Czech and Slovak use it far
more than any language uses the dot above. AltGr+`,` gives a second circumflex
next to it, the same as Shift+`6`. Shift+AltGr+`,` takes the ð that đ pushed
off AltGr+`d`.

### What you lose

These us(intl) direct keys are gone. Most are still reachable through dead
keys:

| Character | Now typed with                                |
|-----------|-----------------------------------------------|
| á é       | `'` then the letter                           |
| ñ         | `~` then `n`                                  |
| ç Ç       | Shift+AltGr+`5` (dead cedilla) then `c` / `C` |
| ð         | Shift+AltGr+`,`                               |
| Ð         | not available                                 |
| ·         | not available                                 |
| dead stroke (ħ, ƶ, …) | not available                     |

With a `en_US.UTF-8` locale, `'` then `c` gives **ć**, not ç. Use the dead
cedilla for ç.

## Typing other languages

Dead keys are pressed and released, then followed by the letter.

| Mark      | Dead key                       | Examples          |
|-----------|--------------------------------|-------------------|
| acute     | `'`                            | á é í ó ú ý ĺ ŕ ć |
| caron     | AltGr+`.`                      | č ď ě ľ ň ř š ť ž |
| dot above | Shift+AltGr+`.`                | ė ż               |
| ring      | Shift+AltGr+`0`                | ů å               |
| circumflex| Shift+`6` or AltGr+`,`         | ô â               |
| diaeresis | `"`                            | ä ö ü             |
| ogonek    | Shift+AltGr+`8`                | į ų               |
| macron    | Shift+AltGr+`3`                | ā ē ī ū           |
| cedilla   | Shift+AltGr+`5`                | ç ģ ķ ļ ņ         |
| double acute | Shift+AltGr+`2`             | ő ű               |

Together with ć and đ on AltGr, that covers Polish, Czech, Slovak, Slovenian,
Croatian, Bosnian, Serbian Latin, Montenegrin, Lithuanian and Latvian.

## Install

The layout installs as a libxkbcommon extension under
`/usr/share/xkeyboard-config.d/`, so no files owned by `xkeyboard-config` are
touched and its upgrades never overwrite it. This needs libxkbcommon 1.11 or
newer. Programs that compile keymaps with `xkbcomp` instead, such as
`setxkbmap` on a plain X11 session, do not see the layout.

### Arch Linux

```sh
makepkg -si
```

### Other distributions

```sh
sudo install -Dm644 usintl-slavic /usr/share/xkeyboard-config.d/usintl-slavic/symbols/usintl-slavic
sudo install -Dm644 evdev.xml     /usr/share/xkeyboard-config.d/usintl-slavic/rules/evdev.xml
```

### Selecting it

Choose **English (US, intl., with dead keys, Slavic)** in your desktop's
keyboard settings, or set the XKB layout to `usintl-slavic` in your compositor's config.

On KDE Plasma (Wayland), to apply changes after reinstalling without logging
out:

```sh
dbus-send --session --type=signal /Layouts org.kde.keyboard.reloadConfig
```

To check the keymap compiles before installing:

```sh
mkdir -p /tmp/xkbtest/symbols && cp usintl-slavic /tmp/xkbtest/symbols/
xkbcli compile-keymap --include /tmp/xkbtest --include-defaults --layout usintl-slavic
```

## License

MIT
