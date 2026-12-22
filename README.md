# Fumikiri Toybox

An offline toy for small children: snap parts together into silly, flashing, musical railway-crossing creatures, then press PLAY and watch them perform. No reading needed, and nothing to win or lose.

It has no ads, no accounts and no in-app purchases, and it works without the internet. This is an early version, and it's still growing.

## Download

| | Newest version |
|---|---|
| **Android** phone or tablet | [Fumikiri-Toybox.apk](https://github.com/jsolutions/fumikiri-toybox-download/releases/latest/download/Fumikiri-Toybox.apk) |
| **Windows** PC | [Fumikiri-Toybox.exe](https://github.com/jsolutions/fumikiri-toybox-download/releases/latest/download/Fumikiri-Toybox.exe) |

See [all releases](https://github.com/jsolutions/fumikiri-toybox-download/releases) for what's new.

## Free here, on purpose

Fumikiri Toybox is on its way to Google Play for $1.99. Once it's there, buying it helps us out, and we're truly grateful to everyone who does.

If you can't, or you'd just rather not, that's completely fine too. The newest Windows and Android versions will always be here for free, with nothing held back. No explanation needed. Download it and have fun!

## Install

**Android** (Android 7 or newer, 64-bit)

1. On your device, tap the Android link above, then open the downloaded file.
2. If Android asks, allow your browser to install unknown apps, then go back and tap **Install**.

The app doesn't ask for any permissions.

**Windows** (64-bit Windows 10 or newer)

1. Download the Windows file and open it. There's nothing to install.
2. Windows may say it doesn't recognise the app, because it isn't signed with a Windows certificate. [Check your download](#check-your-download) first if you like, then choose **More info** and **Run anyway**.

## Check your download

Every release includes `SHA256SUMS.txt`, which lists a fingerprint for each file. If your file's fingerprint matches, it's exactly the file we published here, with nothing damaged or changed on the way.

On Windows, open PowerShell in your Downloads folder and run:

```powershell
Get-FileHash .\Fumikiri-Toybox.exe
Get-FileHash .\Fumikiri-Toybox.apk
```

On Mac or Linux, put `SHA256SUMS.txt` in the same folder as your download and run:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

It will report any file you didn't download as missing, which is fine.

Compare the result with [the newest SHA256SUMS.txt](https://github.com/jsolutions/fumikiri-toybox-download/releases/latest/download/SHA256SUMS.txt). Capital and small letters don't matter. If it doesn't match, don't open the file: delete it and download it again from this page.

## Good to know

This repository holds the finished apps, not the source code. Fumikiri Toybox is made with [Godot Engine](https://godotengine.org); its licence notices are in `LICENSES.txt` with each release.
