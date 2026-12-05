# Third-party components

Freebeam is closed source, but it is built from open-source parts. Their own licenses apply
to them. This list covers the release builds for macOS and Windows.

| Component | Version | License | Source |
|---|---|---|---|
| Qt (Core, Gui, Widgets, Network, Svg, DBus on macOS) | 6.9.3 | GNU LGPL v3 | https://www.qt.io/download-open-source |
| Qt for Python: PySide6, Shiboken6 | 6.9.3 | GNU LGPL v3 | https://code.qt.io/cgit/pyside/pyside-setup.git |
| Python | 3.13 | PSF License | https://www.python.org |
| cryptography | 48.0.1 (macOS), 51.0.1 (Windows) | Apache 2.0 or BSD 3-Clause | https://github.com/pyca/cryptography |
| cffi | 2.x | MIT | https://github.com/python-cffi/cffi |
| OpenSSL | 3.x | Apache 2.0 | https://www.openssl.org |
| hidapi (Python package and C library) | 0.15.0 | BSD 3-Clause (one of its three licenses) | https://github.com/trezor/cython-hidapi |
| tzdata | 2026.6 | Apache 2.0 (zone data: public domain) | https://github.com/python/tzdata |
| truststore | 0.10.5 | MIT | https://github.com/sethmlarson/truststore |
| SQLite | bundled with Python | public domain | https://sqlite.org |
| zlib, bzip2, xz (liblzma), expat, libffi, mpdecimal | bundled with Python | zlib, bzip2, 0BSD, MIT, MIT, BSD 2-Clause | https://www.python.org/download/ |
| Nuitka runtime | 4.4.1 | Apache 2.0 | https://nuitka.net |
| Noto Sans (letter shapes in the app's artwork) | | SIL Open Font License 1.1 | https://notofonts.github.io |

## Qt and PySide6 (LGPL v3)

Qt and Qt for Python are free software under the GNU Lesser General Public License version 3
(https://www.gnu.org/licenses/lgpl-3.0.html). Freebeam uses them as unmodified shared
libraries: in the macOS app they sit in `Freebeam.app/Contents/MacOS/` (the `Qt*` libraries,
`libpyside6*`, `libshiboken6*` and the `PySide6/` folder), in the Windows folder next to
`Freebeam.exe`. You may replace them with your own build of the same version. Ask in the
[issues](https://github.com/freebeamremote/freebeam/issues) if you need help with that.

The app carries the full license texts in its `licenses` folder: on macOS in
`Freebeam.app/Contents/Resources/licenses/`, on Windows in `Freebeam\licenses\` next to
`Freebeam.exe`.

Logitech, Logi and Harmony are trademarks or registered trademarks of Logitech Europe S.A.
and/or its affiliates. Freebeam contains no Logitech software, firmware or images.
