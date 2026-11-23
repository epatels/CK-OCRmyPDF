# Third-party notices: CK OCRmyPDF

CK OCRmyPDF is a graphical wrapper around the open-source OCRmyPDF engine and ships with the programs and libraries below. Each keeps its own copyright and license. Full license texts are in the `licenses\` folder of the installed app (created by `fetch_licenses.ps1` during the build).

> This file was prepared from the build scripts and from general knowledge of each project's license. It is not legal advice. Before release, confirm every row against the license files that actually sit inside the versions you ship (see "How to verify" at the end), and have a lawyer review the GPL/AGPL/LGPL items if you distribute commercially.

## 1. Programs run as separate processes

| Component | What it does here | License | Source code |
|---|---|---|---|
| Tesseract OCR (Windows build by UB Mannheim) | Text recognition | Apache-2.0 | https://github.com/tesseract-ocr/tesseract |
| Tesseract language and script models (`tessdata_best`, or `tessdata_fast`/`tessdata` if you build with `fast`/`standard`) | Trained models | Apache-2.0 | https://github.com/tesseract-ocr/tessdata_best |
| Ghostscript (Artifex) | PDF/A conversion, rasterizing | **AGPL-3.0-or-later** | https://ghostscript.com/releases/ and https://github.com/ArtifexSoftware/ghostpdl |
| pngquant | PNG optimization (level 3) | **GPL-3.0-or-later** | https://github.com/kornelski/pngquant |
| unpaper (only if you put it in `extras\`) | `--clean` options | **GPL-2.0** (check the COPYING file of the version you copy) | https://github.com/unpaper/unpaper |
| jbig2enc (only if you put it in `extras\`) | JBIG2 compression | Apache-2.0 | https://github.com/agl/jbig2enc |
| Leptonica, FFmpeg and other DLLs shipped next to the programs above | Image and media libraries | Leptonica BSD-2-Clause; FFmpeg LGPL-2.1-or-later (or GPL-2.0-or-later, depending on the build you copied) | https://github.com/DanBloomberg/leptonica, https://ffmpeg.org |

The programs above are started by CK OCRmyPDF through their command lines. They are separate programs, not linked into CK OCRmyPDF.

## 2. Libraries compiled into `ocrmypdf.exe` (command line)

| Component | License | Source |
|---|---|---|
| OCRmyPDF | MPL-2.0 | https://github.com/ocrmypdf/OCRmyPDF |
| pikepdf | MPL-2.0 | https://github.com/pikepdf/pikepdf |
| qpdf (inside pikepdf) | Apache-2.0 | https://github.com/qpdf/qpdf |
| Pillow | MIT-CMU (HPND) | https://github.com/python-pillow/Pillow |
| pillow-heif (HEIC support) | BSD-3-Clause | https://github.com/bigcat88/pillow_heif |
| libheif, libde265, aom, x265 (bundled in pillow-heif wheels) | libheif LGPL-3.0-or-later; libde265 LGPL-3.0-or-later; aom BSD-2-Clause; **x265 GPL-2.0-or-later** | https://github.com/strukturag/libheif, https://github.com/strukturag/libde265, https://aomedia.googlesource.com/aom, https://bitbucket.org/multicoreware/x265_git |
| img2pdf | LGPL-3.0 | https://gitlab.mister-muffin.de/josch/img2pdf |
| fpdf2 | LGPL-3.0 | https://github.com/py-pdf/fpdf2 |
| pydantic, pluggy, rich | MIT | on PyPI / GitHub |
| packaging, deprecation | Apache-2.0 / BSD | on PyPI |
| cryptography (service-account sign-in for Google Cloud Vision) | Apache-2.0 OR BSD-3-Clause | https://github.com/pyca/cryptography |
| RapidOCR | Apache-2.0 | https://github.com/RapidAI/RapidOCR |
| ONNX Runtime | MIT | https://github.com/microsoft/onnxruntime |
| RapidOCR / PaddleOCR models | Apache-2.0 | https://github.com/PaddlePaddle/PaddleOCR |
| python-bidi | LGPL-3.0 | https://github.com/MeirKriheli/python-bidi |
| NumPy, OpenCV (headless), Shapely, PyYAML, OmegaConf, tqdm and other transitive dependencies | BSD / Apache-2.0 / MIT / MPL-2.0 (see the generated list) | PyPI |
| CK OCRmyPDF launcher and Google Cloud Vision plugin | MIT (see `LICENSE`) | included in the installed app or on request |

## 3. Libraries in `ocrmypdf-gui.exe` (window)

| Component | License | Source |
|---|---|---|
| Qt 6 and Qt for Python (PySide6) | LGPL-3.0 (Qt also offers GPL and commercial licenses) | https://code.qt.io/cgit/pyside/pyside-setup.git, https://download.qt.io/official_releases/qt/ |
| CK OCRmyPDF GUI | MIT (see `LICENSE`) | |

Qt is used as dynamic libraries (DLLs) that sit next to the executable, as the LGPL requires, so you may replace them with your own build of the same Qt version. Qt is a trademark of The Qt Company.

## 4. Build and runtime tools

| Component | License | Notes |
|---|---|---|
| Python | PSF-2.0 | Included by the Nuitka compile. https://docs.python.org/3/license.html |
| Nuitka | Apache-2.0 | Compiler only. The compiled output is not covered by the Nuitka license. |
| Microsoft Visual C++ Redistributable DLLs (`vcruntime140*.dll`, `msvcp140*.dll`) | Microsoft Software License Terms for the Visual C++ Redistributable | Redistributable with applications under those terms. https://visualstudio.microsoft.com/license-terms/ |
| Inno Setup | Inno Setup License (free for commercial use) | Installer builder only. |

## 5. Optional external service
Google Cloud Vision is **not** included. If the user selects it, they use their own Google Cloud account under Google's terms (https://cloud.google.com/terms). No API key is shipped.

## 6. What the copyleft licenses mean for this distribution
- **Combined work.** `ocrmypdf.exe` is one compiled program that contains the OCRmyPDF libraries together with CK launcher code and, because HEIC is enabled, pillow-heif with x265 (GPL-2.0-or-later). When x265 is present in that program, the program as a whole is distributed under terms that satisfy the GPL: you must make the corresponding source of that program (including the CK launcher and plugin source) available to recipients. All CK code is MIT-licensed, which is compatible. **If you would rather not carry GPL code in `ocrmypdf.exe`, set `WITH_HEIC=0` in `build.bat`.** HEIC input is then removed and the GPL footprint of that program disappears.
- **Ghostscript (AGPL), pngquant (GPL), unpaper (GPL).** These run as separate programs, so CK code is not affected, but you must pass on their license and offer their source (section 7).
- **LGPL libraries** (PySide6/Qt, img2pdf, fpdf2, python-bidi, libheif, libde265): keep the license text and notices, state that the libraries are used, and make the source available (section 7). Because the compiled program loads the Qt DLLs dynamically, users can replace them.
- **Microsoft Store caveat.** Store packages are signed and sandboxed by Microsoft, which means the end user cannot swap in their own Qt or other LGPL/GPL libraries. Some rights holders consider that a conflict with the "replace the library" and anti-"tivoization" clauses (GPL-3.0 section 6 for installation information, LGPL-3.0 section 4). This is a known grey area for Store distribution; it is the main item to take to a lawyer. The Setup.exe download from GitHub does not have this problem.
- **MPL-2.0 (OCRmyPDF, pikepdf).** You must keep the license, say where the source is (the project URLs above), and make source available for any MPL-covered file you modified. This build does not modify them.
- **Apache-2.0, MIT, BSD.** Keep the copyright notices and license texts (`licenses\`).

## 7. Source code offer
CK OCRmyPDF is published as compiled programs only. For every component in this file whose license requires source to be provided (GPL, AGPL, LGPL, MPL-2.0), the exact source version used in this release is available:

1. from the upstream project links in the tables above (use the version number shown in the app's `licenses\VERSIONS.txt`, which the build writes), or
2. **on request, free of charge except for the cost of copying**, for at least three years after this release: open an issue at `https://github.com/epatels/CK-OCRmyPDF/issues` with the app version (shown in the window, "Version x.y.z"), and a download link or physical copy will be provided.

This also covers the CK launcher and Google Cloud Vision plugin source.

## 8. How to verify before each release
Run on the build PC (inside `build\venv`):
```
pip install pip-licenses
pip-licenses --format=markdown --with-urls --with-system > build\layout\licenses\PYTHON_PACKAGES.md
```
Then check the license files of the binaries copied from outside Python:
- Tesseract: `C:\Program Files\Tesseract-OCR\` (look for `*license*`, `NOTICE`, `COPYING` files)
- Ghostscript: `C:\Program Files\gs\gs<version>\doc\` and `...\LICENSE` (AGPL)
- pngquant: the `COPYRIGHT` / `LICENSE` files in the downloaded zip
- unpaper / jbig2enc: the license files from the MSYS2 or source folders you copied
Write the exact versions into `build\layout\licenses\VERSIONS.txt`. `fetch_licenses.ps1` does this automatically for what it can find.
