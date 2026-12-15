# TAZA Food Mart POS downloads

These are the installers and guides for setting up TAZA Food Mart's tills, menu board TVs and label printer. You don't need a GitHub account to download them.

**How to download a file:** click its link below, then click the **Download** button (the arrow pointing down, top right of the file). The register till installer is on the **Releases** page (right side of this page, under *Releases*): open the newest release and click the zip under **Assets**.

| File | What it is |
| --- | --- |
| [AFS-MenuBoard-win-x64-0.10.0.zip](menu-board/AFS-MenuBoard-win-x64-0.10.0.zip) | Menu Board app for the PCs behind the TVs (version 0.10.0) |
| [TAZA-register-setup-guide.pdf](guides/TAZA-register-setup-guide.pdf) | Setting up a register till, with pictures |
| [TAZA-register-hardware-guide.pdf](guides/TAZA-register-hardware-guide.pdf) | Scale, printer, drawer, scanner, card terminal: set up and fix |
| [TAZA-Menu-Board-TV-Setup-Guide.pdf](guides/TAZA-Menu-Board-TV-Setup-Guide.pdf) | Setting up the menu board TVs: 5 steps with pictures, which PC drives which TV |
| afs-register-win-x64 zip (on **Releases**) | Register till installer |

## What to download

| You are setting up | Download | Then |
| --- | --- | --- |
| A register till (counter PC) | `afs-register-win-x64` zip | Copy it to the register PC, right-click > Extract All, double-click **Install.cmd**, type `https://pos.tazafoodmart.ca`. Steps: *TAZA-register-setup-guide.pdf*. |
| A till's scale, receipt printer, drawer or card terminal | Already inside the register zip | On the register PC, right-click **Setup-Devices.cmd** in `C:\AFS\DeviceService` > Run as administrator. Steps: *TAZA-register-hardware-guide.pdf*. |
| A PC behind the menu board TVs | `AFS-MenuBoard-win-x64-0.10.0.zip` | Extract All, double-click **Install-MenuBoard.cmd**. Nothing to type: the TVs show a 6-digit code. Give that code to Eric, who types it in the back office (Kitchen orders > Menu boards > Display PCs > Pair a TV PC). Steps: *TAZA-Menu-Board-TV-Setup-Guide.pdf*. |
| The Zebra label printer PC | `afs-register-win-x64` zip | Ask the manager: it's installed without the till screen and paired from Shelf labels. |

## Before you start

- Use a Windows 10 or 11 PC (64-bit) and sign in as an administrator.
- Anything that asks for the owner PIN or the back office: ask Eric. The menu board TVs show their own pairing code; you don't type it on the TV PC.
- Windows may warn that the file came from the internet. Click **More info > Run anyway** only for files downloaded from this page.

## Need help?

Every till has a Hardware check: tap **Printer ready** at the top of the till. It shows each device in green, amber or red with what to try.
