# HyperPaste and HyperText: downloads

🇬🇧 English &nbsp;·&nbsp; [🇹🇷 Türkçe](README.tr.md)

Windows downloads for two small, free apps. No ads, no account, nothing sent over the internet.

| App | What it does | Microsoft Store | Direct download |
|---|---|---|---|
| **HyperPaste** | Clipboard history manager: keeps the text, code, images and files you copy, finds them again, pastes with `Enter` | [Get it from the Store](https://apps.microsoft.com/detail/9P7M4SH63ZFV) | [HyperPaste v2.0.0 (.exe, 191 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hyperpaste-v2.0.0/HyperPaste-v2.0.0-win-x64.exe) |
| **HyperText** | Pastes as plain text with one shortcut: strips fonts, colours, links and hidden HTML from what you copied | [Get it from the Store](https://apps.microsoft.com/detail/9P511P8WWN4C) | [HyperText v1.0.7 (.exe, 54 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hypertext-v1.0.7/HyperText-v1.0.7-win-x64.exe) |
| **HyperShot** | Screenshot tool: capture, draw on it, redact what should stay private, copied to the clipboard automatically | Coming soon | Coming soon |

All versions are on the [Releases page](https://github.com/aykutern/Hyper-releases/releases).

## Which one should I get?

**The Microsoft Store version, if you can.** It is signed, installs without warnings and updates itself.

The direct download is the same app as a single `.exe`: nothing to install, no .NET needed, download it and double-click. It does not update itself; come back here for new versions.

Use one or the other, not both. If the Store version and the `.exe` of HyperPaste run at the same time, both record what you copy and every entry appears twice.

## Requirements

- Windows 10 or Windows 11, 64-bit.
- HyperPaste also needs the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). It is built into Windows 11 and comes with Microsoft Edge on up-to-date Windows 10.

## About the Windows warning

The `.exe` files are not signed with a code-signing certificate, so Windows warns twice: the browser may say the file is not commonly downloaded, and SmartScreen says "Windows protected your PC" on first run. Continue with **More info → Run anyway**. Every unsigned app gets this warning; it does not mean something is wrong with the file.

To check that a download arrived intact, run this in PowerShell and compare the result with the value on the release's page:

```powershell
Get-FileHash .\HyperPaste-v2.0.0-win-x64.exe -Algorithm SHA256
```

## macOS

Both apps are on their way to the Mac App Store. There is no Mac download here.

## More

- HyperPaste: [website](https://aykutern.github.io/HyperPaste/) · [privacy](https://aykutern.github.io/HyperPaste/privacy.html)
- HyperText: [website](https://aykutern.github.io/HyperText/) · [privacy](https://aykutern.github.io/HyperText/privacy.html)
- Found a problem? [Open an issue](https://github.com/aykutern/Hyper-releases/issues).

## License

© 2026 Aykut Eren. All rights reserved.

The apps are free to use. This repository holds downloads only; the source code is not published. No license is granted to modify, repackage, resell or redistribute the apps, or to publish them elsewhere, app stores included.
