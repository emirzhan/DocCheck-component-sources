# Third-party component sources

Free source access and license notices for recipients of DocCheck 0.9.0-beta.1 and 0.9.0-beta.2. Each component remains under its own terms. This repository contains only companion materials. The application, its source code and its project documents are excluded.

| Download | Coverage |
| --- | --- |
| [Component notices](https://github.com/emirzhan/DocCheck-component-sources/releases/download/components-2026/Component-notices.zip) | Copyright and license texts, source locations, modification notices and library replacement instructions. Start with `THIRD_PARTY_NOTICES.md`. |
| [Linux libraries and build sources](https://github.com/emirzhan/DocCheck-component-sources/releases/download/components-2026/Linux-beta.1-component-sources.zip) | Beta 1 only. GNU Readline 8.2-4build1, CPython 3.13.18 and its extension, 62 Ubuntu source packages, patches, build recipes, notices and file checksums. |
| [AppImage runtime](https://github.com/emirzhan/DocCheck-component-sources/releases/download/components-2026/AppImage-runtime-source.zip) | Both Linux releases. Type-2 launcher, libfuse 3.15.0, squashfuse 0.5.2, patch and relinking instructions. |
| [GNU libiconv and libcharset 1.18](https://github.com/emirzhan/DocCheck-component-sources/releases/download/components-2026/libiconv-1.18-source.zip) | Both Windows releases. GNU source and the conda-forge build recipe and patches for the dynamic OCR libraries. |
| [SHA-256 checksums](https://github.com/emirzhan/DocCheck-component-sources/releases/download/components-2026/SHA256SUMS.txt) | Verify the four companion ZIP files with `sha256sum -c SHA256SUMS.txt`. |

All platforms use [Qt 6.12.1](https://download.qt.io/official_releases/qt/6.12/6.12.1/single/qt-everywhere-src-6.12.1.tar.xz) and [PySide6 and Shiboken6 6.12.1](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/pyside-setup-everywhere-src-6.12.1.tar.xz) under LGPLv3. These links download the complete upstream source archives. The companion notices describe how to replace compatible libraries, relink and debug modifications. The GNU licenses and component copyrights are included in the notices.

[Report an unavailable source](https://github.com/emirzhan/DocCheck-component-sources/issues/new?title=Source%20access) with the release, platform and library name.
