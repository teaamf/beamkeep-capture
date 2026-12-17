# BeamKeep

Save selected web text as local Markdown files on Windows 11 (x64).

**Status: alpha, not yet runtime-verified.** This public version builds and packages cleanly, but it has not yet been installed and run end to end in a test environment. Expect rough edges. No installer is published yet; the one you build yourself is not code-signed.

## What it does
- Adds a **Save selection with BeamKeep** item to the browser's right-click menu (Brave and other Chromium-based browsers).
- Saves the selected text as Markdown in a folder you choose on your own computer.
- **Quick Capture** (optional, in Settings): an explicitly started desktop capture. BeamKeep does not monitor the clipboard.
- Everything stays local: BeamKeep has no account, no server and no telemetry.

## Requirements
- Windows 11 x64
- PowerShell 7.5 or later, and Node.js 24.16.0, to build
- A Chromium-based browser (Brave, Edge or Chrome) with developer mode for loading the extension

## Build and install
1. From the repository folder, run `.\bootstrap.ps1`. It downloads the pinned .NET SDK 10.0.405 into `.tools\` (about 250 MB) and checks its SHA-512.
2. Run `.\package.ps1`, then open `artifacts\release\BeamKeep-Setup.exe`. Windows will warn that the installer is unsigned.
3. In BeamKeep, open **Places** and add a **New note** folder: this is where saved text goes.
4. In the browser, open the extensions page (`brave://extensions`, `edge://extensions` or `chrome://extensions`). Turn on
   **Developer mode**, choose **Load unpacked**, and select `%LOCALAPPDATA%\Programs\BeamKeep\Extension`.

## Use
Select text on a web page, right-click, and choose **Save selection with BeamKeep**. The note is written to the folder you chose.

## Privacy
The browser extension passes the selected text, the page title and the page (and frame) address to the BeamKeep app on the same computer, through
the browser's native-messaging channel. The app writes them to your folder. Nothing is sent over the network.

BeamKeep also keeps its own files in `%LOCALAPPDATA%\BeamKeep`: your settings, an operation journal (protected with Windows
DPAPI for your account; it can briefly hold captured text until the note is written), and a diagnostics log that records
error codes, not captured text. Uninstalling removes the program and its browser registration but leaves this folder and
your notes; delete the folder yourself if you want them gone.

## Known limitations
- Alpha: tested by its developer on one Windows 11 machine; there are no automated tests yet.
- The installer is not code-signed, so Windows SmartScreen warns before running it.
- The installer registers the native-messaging host for Chrome and Edge. Other Chromium browsers (such as Brave) may need
  their own registration; reports are welcome.
- The extension is loaded unpacked in developer mode; it is not in a browser store.

## Licence and notices
BeamKeep's code is licensed under the [Apache License 2.0](LICENSE); see [NOTICE](NOTICE). Third-party components and their licences are listed in [docs/THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md); the installer ships those licence texts in its `Licenses` folder.

## Feedback
Use GitHub Issues for bugs and suggestions. Report security problems privately (see [SECURITY.md](SECURITY.md)).
