# Privacy Policy: CK OCRmyPDF

Last updated: 23 November 2026 (v2.5.0)

CK OCRmyPDF ("the app") is a Windows program that adds a searchable text layer to PDF files and images. This policy explains what happens to your data.

## Summary
- The app does **not** collect, transmit or sell personal data. There are no accounts, ads or analytics.
- The installer version (Setup.exe, not the Microsoft Store version) looks for a newer release on GitHub when it starts; this can be switched off (see "Other network use").
- Your documents are processed **on your own PC**.
- The one exception is the optional **Google Cloud Vision** engine, which you must choose yourself. When selected, the page images of the files you process are sent to Google.

## What the app processes
The app reads the PDF and image files you choose (or that appear in a folder you ask it to watch) and writes new PDF files to the folder you choose. Recognition with Tesseract or RapidOCR, PDF/A conversion and optimization all run locally using programs bundled with the app.

## What the app stores on your PC
- Your settings (selected options, theme, output suffix and folder, and last-used window state) are stored locally in your Windows user profile so they are remembered next time.
- **API keys are not saved.** A Google Cloud Vision API key typed into the app is kept in memory only while the app is open and is handed to the engine through an environment variable.
- The activity log is shown in the window and is not written to a file or sent anywhere.
- Presets you save are ordinary files that you choose where to put; they never contain API keys.

## Google Cloud Vision (optional)
If, and only if, you select "google-vision" as the OCR engine and supply your own API key or service-account file:
- images of the pages being processed are uploaded to Google's Cloud Vision service over HTTPS, using **your** Google Cloud project;
- Google processes that data under its own terms and privacy policy, and bills your project; see https://cloud.google.com/terms and https://policies.google.com/privacy;
- we (the publisher) do not receive these images, the results or your credentials.
If your documents are confidential, keep the default offline engines.

## Other network use
- **Update check (Setup.exe version only).** When the app starts it makes one request to `api.github.com` to read the version number of the latest release, and shows a message if a newer version exists. The request carries only the app name and version in the standard User-Agent header, plus the technical data every internet connection involves (such as your IP address, seen by GitHub under its own privacy policy). No document, file name or personal information is sent. Nothing is downloaded or installed automatically; the **Download** button just opens the release page in your browser. Turn it off in **About & tools > Updates**.
- **Microsoft Store version.** It makes no update check; the Microsoft Store delivers updates.
- The app does not download models or contact any other server (except Google Cloud Vision when you choose it). All language and recognition models are included in the installation.

## Children
The app does not knowingly collect any information from anyone, including children.

## Third-party software
The app includes open-source components. They run locally and do not send data anywhere.

## Changes
If this policy changes, the updated version will be posted at this address with a new date.

## Contact
Publisher: `epatels`. For questions about this policy, open an issue at `https://github.com/epatels/CK-OCRmyPDF/issues` (please do not post personal or confidential information there).
