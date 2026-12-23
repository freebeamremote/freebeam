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
| harmony-explorations (Harmony One and 300/350 USB protocols, ported parts; the config compiler, bundled) | 2026, commit 9c6a54b | MIT | https://github.com/dannybloe/harmony-explorations |
| mini-racer (embedded V8 JavaScript engine) | 0.14.1 | ISC; V8: BSD 3-Clause; ICU data: Unicode License v3 | https://github.com/bpcreech/PyMiniRacer |
| opentype.js (in the config compiler) | 2.0.0 | MIT | https://github.com/opentypejs/opentype.js |
| Material Design Icons font (in the config compiler) | 7.4.47 | Apache 2.0 (Pictogrammers Free License) | https://github.com/Templarian/MaterialDesign-Webfont |
| Oxanium (letters on the Harmony One's screens) | | SIL Open Font License 1.1 | https://github.com/sevmeyer/oxanium |
| Droid Sans (letters on the Harmony One's screens, picture set "standard") | 1.00 | Apache 2.0 | https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/data/fonts/ |

## Qt and PySide6 (LGPL v3)

Qt and Qt for Python are free software under the GNU Lesser General Public License version 3
(https://www.gnu.org/licenses/lgpl-3.0.html). Freebeam uses them as unmodified shared
libraries: in the macOS app they sit in `Freebeam.app/Contents/MacOS/` (the `Qt*` libraries,
`libpyside6*`, `libshiboken6*` and the `PySide6/` folder), in the Windows folder next to
`Freebeam.exe`. You may replace them with your own build of the same version. Ask in the
[issues](https://github.com/freebeamremote/freebeam/issues) if you need help with that.

Version 6.9.3 sources are available in the [Qt source archive](https://download.qt.io/archive/qt/6.9/6.9.3/submodules/)
and the [PySide6 and Shiboken source archive](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.9.3-src/).
The LGPL permits reverse engineering to debug modifications to the LGPL components.

The app carries the full license texts in its `licenses` folder: on macOS in
`Freebeam.app/Contents/Resources/licenses/`, on Windows in `Freebeam\licenses\` next to
`Freebeam.exe`.

Logitech, Logi and Harmony are trademarks or registered trademarks of Logitech Europe S.A.
and/or its affiliates. Freebeam contains no Logitech software, firmware or images.

## harmony-explorations (MIT)

Freebeam's Harmony One transport (`core/hid_one.py`) and its Harmony 300/350 transport
(`core/file_remote.py`) are ported from parts of harmony-explorations by Danny Bloemendaal, and the configuration
compiler for the Harmony One, 300/350 and 600-700 (`data/compiler/freebeam-config.js`) is its codec, bundled
unchanged from commit 9c6a54b.

```text
MIT License

Copyright (c) 2026 Danny Bloemendaal

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
