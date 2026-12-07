<p align="center">
  <img src="docs/logo.png" width="120" alt="CK OCRmyPDF logo">
</p>

<h1 align="center">CK OCRmyPDF</h1>

<p align="center">
  Make scanned PDFs searchable. A Windows app with everything bundled, nothing else to install.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download for Windows</b></a>
  &nbsp;|&nbsp;
  <a href="#install">Install</a>
  &nbsp;|&nbsp;
  <a href="#command-line">Command line</a>
  &nbsp;|&nbsp;
  <a href="#licenses-and-source-code">Licenses</a>
</p>

![CK OCRmyPDF main window](docs/screenshot-files.png)

CK OCRmyPDF adds an invisible text layer to scanned PDFs and photos of documents, so you can search them, select text and copy from them. The page looks exactly as before.

It is a graphical wrapper for the open-source [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) engine, packaged with Tesseract, Ghostscript and the other tools it needs. This repository hosts the **compiled releases**; get the installer from the [Releases page](../../releases/latest).

## Features
- **Drag and drop batches:** PDFs, images (PNG, JPEG, TIFF, BMP, GIF, WebP, JPEG 2000, HEIC/HEIF) or whole folders.
- **Works offline.** Your files stay on your PC by default.
- **Update notice.** The Setup.exe version shows a message when a new release is published on GitHub (one small version check at start-up; can be switched off under *About & tools*). One click on *Download and install* fetches the installer, checks its SHA-256 and updates the app. The Store version is updated by the Store.
- **More than 100 languages** plus script models (Latin, Arabic, Devanagari and others), best-quality Tesseract models included.
- **All OCRmyPDF options** in a searchable window, each with its command-line flag and explanation. Beginners press Start; experts tune everything.
- **Cleaner scans:** deskew, rotate, remove background; **PDF/A** output; three optimization levels.
- **Watch folder:** new files are recognized automatically.
- **Presets**, a live "command line equivalent" box, dark and light themes.
- **Three OCR engines:** Tesseract (default), RapidOCR, and optionally Google Cloud Vision.
- The **`ocrmypdf` command** for terminals and scripts.

<details>
<summary>More screenshots</summary>

![Options page](docs/screenshot-options.png)
![Light theme](docs/screenshot-light.png)

</details>

## Install
Pick one:

**Windows installer (recommended)**
1. Download `CK_OCRmyPDF_Setup_<version>_x64.exe` from the [latest release](../../releases/latest).
2. Run it and choose **Install for all users** (needs administrator rights) or **Install for me only** (no administrator needed). It can also add the `ocrmypdf` command to PATH (optional tick box). Silent installs: add `/ALLUSERS` or `/CURRENTUSER`.
3. Start **CK OCRmyPDF** from the Start menu, or right-click a PDF or image and choose **CK Utilities > OCR with CK OCRmyPDF** (optional tick box in the installer; on Windows 11 it is under *Show more options*).

**Microsoft Store**
[Get CK OCRmyPDF from the Microsoft Store](https://apps.microsoft.com/detail/9PLS5GFJXD7Q) (Store ID 9PLS5GFJXD7Q), or search for "CK OCRmyPDF" in the Store app.

> The installer is large (over 1 GB) because all best-quality language models and fonts for every script are inside. Nothing is downloaded after installation unless you ask for it with the *Download and install* button for an update.

**Windows SmartScreen:** if Windows shows "Windows protected your PC", the installer is not yet signed with a code-signing certificate that Windows already trusts. Check the SHA-256 (below), then choose *More info > Run anyway*.

### Check your download
GitHub shows a SHA-256 next to each file on the release page. In PowerShell:
```powershell
Get-FileHash .\CK_OCRmyPDF_Setup_<version>_x64.exe -Algorithm SHA256
```
The value must match the one on the release page.

### Requirements
Windows 10 (1809 or later) or Windows 11, 64-bit. 4 GB RAM (8 GB recommended for large scans). Several GB of free disk space for installation.

## Quick start
1. Open the app and drag PDFs or images onto the **Files** page.
2. Open **Basics** and choose the language(s) in your documents.
3. Press **Start**. Results are saved next to the originals with `_ocr` added to the name.

If a page already contains text, OCRmyPDF skips the file and says so. Use the **Mode** option (skip text, redo OCR, force OCR) to choose what to do.

## Command line
The installer can add `ocrmypdf` to your PATH (Microsoft Store installs get it automatically).
```
ocrmypdf --language eng scan.pdf scan_ocr.pdf
ocrmypdf --deskew --rotate-pages --optimize 1 input.pdf output.pdf
ocrmypdf --ocr-engine rapidocr -l rus+eng input.pdf output.pdf
ocrmypdf --help
```
The window's "Command line equivalent" box shows the exact command for whatever you have set up.

## OCR engines
| Engine | Offline | Notes |
|---|---|---|
| Tesseract (default) | Yes | Most languages, best-quality models bundled |
| RapidOCR | Yes | English, Chinese, Japanese, Korean, Cyrillic, Arabic-script, Devanagari, Thai, Greek, Tamil, Telugu, Georgian and many Latin-script languages |
| Google Cloud Vision | **No** | Optional. Needs your own Google Cloud project, Vision API and API key. **Page images are uploaded to Google, which bills your project.** |

Optional extras: `unpaper` (the `--clean` options) and `jbig2enc` (JBIG2 compression) are included only in builds where they were added. The **About & tools** page shows what is present.

## Privacy
No account, no ads, no telemetry. The only connection the app makes by itself is the optional update check against GitHub (Setup.exe version; sends no personal data and can be turned off). Details in [PRIVACY.md](PRIVACY.md).

## Licenses and source code
- CK OCRmyPDF's own code is under the [MIT License](LICENSE). Only compiled releases are published in this repository.
- The package contains third-party software under other licenses, including **Ghostscript (AGPL-3.0)**, **pngquant (GPL-3.0)**, **Tesseract (Apache-2.0)**, **OCRmyPDF (MPL-2.0)** and **Qt for Python (LGPL-3.0)**. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full list, license summaries and where to get each component's source.
- **Source code offer:** for the components that require it, upstream source links are in the notices file, and the corresponding source is also available on request; see section 7 of [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- The installed app contains a `licenses` folder with the full license texts.

## Support
Questions and bug reports: [open an issue](../../issues/new/choose). Please include the app version (shown in the window), your Windows version and the "Activity log" text. Do not attach confidential documents.

## Disclaimer
CK OCRmyPDF is an independent project. It is not affiliated with or endorsed by the OCRmyPDF project, the Tesseract project, Artifex Software (Ghostscript) or Google. OCRmyPDF, Tesseract, Ghostscript, Google Cloud and Windows are trademarks of their respective owners. The software is provided "as is", without warranty; always keep your original files.
