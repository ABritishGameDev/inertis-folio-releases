# Installing Folio

Current version: **0.7.0** (27 December 2026), Windows 10 (1809 or later) or Windows 11, 64-bit.

## Before you start

- Download only from this repository or [the official website](https://inertisstudios.co.uk/software/folio).
- **The installer is not code-signed yet.** Windows SmartScreen may say "Windows protected your PC" and name an unknown publisher. That message means Windows does not recognise the publisher. It does not mean malware was found.
- Leave your antivirus and Windows security switched on. If a security tool blocks the file, do not work around it: [tell us](https://github.com/ABritishGameDev/inertis-folio-releases/issues/new?template=bug-report.yml) which tool and what it said.

You need about 200 MB of free space, plus room for preview images as your library grows.

## Install

1. Download [`InertisFolio-0.7.0-Setup.exe`](https://github.com/ABritishGameDev/inertis-folio-releases/releases/download/v0.7.0/InertisFolio-0.7.0-Setup.exe).
2. Check the file if you like (see below).
3. Run it. If SmartScreen appears and you downloaded the file from this page, choose **More info**, then **Run anyway**.
4. Choose where to install it, and tick the desktop shortcut if you want one.
5. Finish and open Folio from the Start menu.

## Check the download

The published SHA-256 of `InertisFolio-0.7.0-Setup.exe` is:

```
982ae6195d8ff4f3fa204c1df10f35b509189d2dbf0e546061fb16570fc19b2f
```

In PowerShell, in the folder that holds the download:

```powershell
Get-FileHash .\InertisFolio-0.7.0-Setup.exe -Algorithm SHA256
```

The two values must match (upper or lower case does not matter). The same value is in `InertisFolio-0.7.0-Setup.exe.sha256.txt` on the [release page](https://github.com/ABritishGameDev/inertis-folio-releases/releases/tag/v0.7.0). A matching checksum proves you have the file we published. It is not a substitute for a code signature.

## Update

Inside Folio, open **About** and choose **Check for updates**. Folio backs up your catalogue, downloads the new installer and checks its SHA-256 before running it. **Repair** reinstalls the version you have, and **Install an earlier version** goes back.

You can also download a newer installer from this page and run it over the old version. Your catalogue is kept.

## Uninstall

Use **Settings > Apps > Installed apps** in Windows. Your original assets are never touched. Your catalogue and backups stay in `%LOCALAPPDATA%\Inertis Studios\Folio`. Delete that folder yourself if you want them gone.

Having trouble? See [TROUBLESHOOTING.md](TROUBLESHOOTING.md).
