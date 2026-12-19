# HyperPaste, HyperText, HyperShot and HyperNote: downloads

🇬🇧 English &nbsp;·&nbsp; [🇹🇷 Türkçe](README.tr.md)

Downloads for four small, free apps, for Windows and Mac. No ads. HyperPaste, HyperText and HyperShot need no account and send nothing over the internet; HyperNote keeps your notes on your computer, and its sync between devices is optional, end-to-end encrypted and by invitation for now.

| App | What it does | Microsoft Store | Windows | Mac |
|---|---|---|---|---|
| **HyperPaste** | Clipboard history manager: keeps the text, code, images and files you copy, finds them again, pastes with `Enter` | [Get it from the Store](https://apps.microsoft.com/detail/9P7M4SH63ZFV) | [HyperPaste v2.0.0 (.exe, 191 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hyperpaste-v2.0.0/HyperPaste-v2.0.0-win-x64.exe) | [HyperPaste v1.1.0 (.zip, 676 KB)](https://github.com/aykutern/Hyper-releases/releases/download/hyperpaste-mac-v1.1.0/HyperPaste-v1.1.0-mac.zip) |
| **HyperText** | Pastes as plain text with one shortcut: strips fonts, colours, links and hidden HTML from what you copied | [Get it from the Store](https://apps.microsoft.com/detail/9P511P8WWN4C) | [HyperText v1.0.7 (.exe, 54 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hypertext-v1.0.7/HyperText-v1.0.7-win-x64.exe) | [HyperText v1.0.0 (.zip, 361 KB)](https://github.com/aykutern/Hyper-releases/releases/download/hypertext-mac-v1.0.0/HyperText-v1.0.0-mac.zip) |
| **HyperShot** | Screenshot tool: capture, draw on it, redact what should stay private, copied to the clipboard automatically | Coming soon | [HyperShot v1.1.0 (.exe, 79 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hypershot-v1.1.0/HyperShot-v1.1.0-win-x64.exe) | [HyperShot v1.1.0 (.zip, 810 KB)](https://github.com/aykutern/Hyper-releases/releases/download/hypershot-v1.1.0/HyperShot-v1.1.0-mac.zip) |
| **HyperNote** | Notes with notebooks, tables, checklists and drawings; optional end-to-end encrypted sync with Mac and iPhone (by invitation for now) | Coming soon | [HyperNote v1.0.5 (.exe, 81 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hypernote-v1.0.5/HyperNote-v1.0.5-win-x64.exe) | Coming soon on the Mac App Store |

All versions are on the [Releases page](https://github.com/aykutern/Hyper-releases/releases).

## Which one should I get?

**The Microsoft Store version, if you can.** It is signed, installs without warnings and updates itself.

The direct download is the same app as a single `.exe`: nothing to install, no .NET needed, download it and double-click. It does not update itself; come back here for new versions.

HyperShot and HyperNote are not on the Store yet. Their `.exe` installs itself the first time you run it, for your user account and without an administrator prompt; remove it from **Settings → Apps**.

Use one or the other, not both. If the Store version and the `.exe` of HyperPaste run at the same time, both record what you copy and every entry appears twice.

## Requirements

- Windows 10 or Windows 11, 64-bit (HyperShot and HyperNote: Windows 10 version 2004 or later).
- Mac: macOS 13 Ventura or later (HyperShot: macOS 14 Sonoma or later), on Apple silicon or Intel.
- HyperPaste, HyperShot and HyperNote also need the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). It is built into Windows 11 and comes with Microsoft Edge on up-to-date Windows 10.

## About the Windows warning

The `.exe` files are not signed with a code-signing certificate, so Windows warns twice: the browser may say the file is not commonly downloaded, and SmartScreen says "Windows protected your PC" on first run. Continue with **More info → Run anyway**. Every unsigned app gets this warning; it does not mean something is wrong with the file.

To check that a download arrived intact, run this in PowerShell and compare the result with the value on the release's page:

```powershell
Get-FileHash .\HyperPaste-v2.0.0-win-x64.exe -Algorithm SHA256
```

## macOS

HyperPaste, HyperText and HyperShot can be downloaded here as a `.zip`; HyperNote for Mac and iPhone is coming to the App Store. Unzip it and move the app to the Applications folder. They live in the menu bar and have no Dock icon.

The Mac versions are not yet signed by Apple, so macOS will not open them the first time and says Apple could not verify the app. Allow each app once:

1. Double-click the app and close the message with **Done**.
2. Open **System Settings → Privacy & Security**, scroll down to the message about the app and click **Open Anyway**, then confirm with your password.
3. On macOS 13 Ventura or 14 Sonoma you can instead Control-click the app, choose **Open** and confirm.

After that it opens normally. Each app then asks for one permission, which you turn on in **System Settings → Privacy & Security**:

| App | Permission | What for |
|---|---|---|
| HyperPaste | Accessibility | Pasting the chosen entry into the app you were in |
| HyperText | Accessibility | Pasting the plain text with the shortcut |
| HyperShot | Screen & System Audio Recording | Taking the screenshot |

HyperPaste and HyperText are also on their way to the Mac App Store. Once they are there, use the store version or the download, not both: two copies of HyperPaste would record everything twice.

## More

- HyperPaste: [website](https://aykutern.github.io/HyperPaste/) · [privacy](https://aykutern.github.io/HyperPaste/privacy.html)
- HyperText: [website](https://aykutern.github.io/HyperText/) · [privacy](https://aykutern.github.io/HyperText/privacy.html)
- HyperShot: [website](https://aykutern.github.io/HyperShot/) · [privacy](https://aykutern.github.io/HyperShot/privacy.html)
- Found a problem? [Open an issue](https://github.com/aykutern/Hyper-releases/issues).

## License

© 2026 Aykut Eren. All rights reserved.

The apps are free to use. This repository holds downloads only; the source code is not published. No license is granted to modify, repackage, resell or redistribute the apps, or to publish them elsewhere, app stores included.
