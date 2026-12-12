# TAZA Food Mart POS downloads

These are the installers and guides for setting up TAZA Food Mart's tills, menu board TVs and label printer. You don't need a GitHub account to download them.

**Where to get the files:** click **Releases** on the right of this page (or go to the `Releases` link below the green Code button), open the newest release, and click a file under **Assets** to download it.

## What to download

| You are setting up | Download | Then |
| --- | --- | --- |
| A register till (counter PC) | `afs-register-win-x64` zip | Copy it to the register PC, right-click > Extract All, double-click **Install.cmd**, type `https://pos.tazafoodmart.ca`. Steps: *TAZA-register-setup-guide.pdf*. |
| A till's scale, receipt printer, drawer or card terminal | Already inside the register zip | On the register PC, right-click **Setup-Devices.cmd** in `C:\AFS\DeviceService` > Run as administrator. Steps: *TAZA-register-hardware-guide.pdf*. |
| A PC behind the menu board TVs | `AFS-MenuBoard-win-x64-<version>.zip` | Extract All, double-click **Install-MenuBoard.cmd**, then type the server, business `taza` and the 6-digit pairing code from the manager. Steps: *TAZA-Menu-Board-Setup-Guide.pdf*. |
| The Zebra label printer PC | `afs-register-win-x64` zip | Ask the manager: it's installed without the till screen and paired from Shelf labels. |

## Before you start

- Use a Windows 10 or 11 PC (64-bit) and sign in as an administrator.
- Anything that asks for the owner PIN, a pairing code or the back office: ask Eric.
- Windows may warn that the file came from the internet. Click **More info > Run anyway** only for files downloaded from this page.

## Need help?

Every till has a Hardware check: tap **Printer ready** at the top of the till. It shows each device in green, amber or red with what to try.
