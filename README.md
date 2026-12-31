# Purrify

**Clean, tune and revive your Windows PC.** Purrify clears junk files, manages startup apps and applies safe performance tweaks, with one-click undo.

Made by **PIXL MEDIA** · [Website](https://purrrify.netlify.app/) · [Support](https://purrrify.netlify.app/#support) · [Privacy](https://purrrify.netlify.app/#privacy)

---

## Download

1. Open the [**Releases**](../../releases/latest) page.
2. Under **Assets**, download `Purrify_Setup_<version>.exe`.
3. Run it and follow the steps.

**Requirements:** Windows 10 or 11 (64-bit). About 100 MB of free space.

> **"Windows protected your PC" / "Unknown publisher"?**
> Purrify is new and its installer is not code-signed yet, so Windows SmartScreen may warn you.
> Click **More info**, then **Run anyway**. You can compare the file's SHA-256 checksum with the one on the release page if you want to be sure it is untouched.

## Install

The installer takes about a minute:

1. **Welcome**: click Next.
2. **Licence agreement**: scroll to the end, tick the box and continue.
3. **Options**: choose the install folder and whether to add a desktop and Start menu shortcut. The defaults are fine. Purrify installs for your own account only.
4. **Install**: wait for the bar to finish, then click **Finish** to open Purrify.

## First run

Purrify asks Windows for **administrator permission once, each time it opens**. Choose **Yes**. It needs this to clean Windows folders and change system settings. After that it never asks again while you use it.

## What it does

| Area | What you can do |
|---|---|
| **Home** | See your drive usage, how much space can be reclaimed, and run **Clean Up Now**. |
| **Deep Scan** | Find more junk: temporary files, Windows temp, update leftovers, browser caches and, if installed, Internet Download Manager's temporary download data. Review the list, then delete. |
| **Startup apps** | See what launches with Windows and switch items on or off. |
| **Troubleshoot** | Clear browser caches (you stay signed in), fix fingerprint sign-in problems, hard-reset fingerprints, reset the network. |
| **Settings** | Num Lock state at startup, classic right-click menu on/off, Memory Integrity, fast animations (Pro), license and update options. |
| **Optimize Performance** (Pro) | Applies a set of performance tweaks (Expert-Lite work mode). Everything it changes is backed up first, so **Revert** can undo it. |

Purrify only deletes or changes things when you press a button. It never touches your Downloads folder or your documents.

## Free and Pro

| | Free | +PRO |
|---|:---:|:---:|
| Deep Scan | ✓ | ✓ |
| Junk-file cleanup | ✓ | ✓ |
| Basic performance tools | ✓ | ✓ |
| Optimize Performance (Expert-Lite) | | ✓ |
| Faster animations | | ✓ |
| Revives older PCs with new life | | ✓ |

**+PRO is a one-time purchase for one PC.** No subscription.

### Buy and activate Pro

1. In Purrify, click **Upgrade to +PRO**. Your browser opens a secure checkout (payment is handled by Polar).
2. After paying, your **license key** arrives by email.
3. Back in Purrify choose **I have a license key** (or **Settings → License**), paste the key and click **Activate**.

### Use your key on a different PC

A key works on **one PC at a time**.

1. On the old PC open **Settings → License → Deactivate this PC**.
2. On the new PC activate the same key.

If the old PC is gone (for example you reinstalled Windows), open the customer-portal link in your purchase email and remove the old activation there, or contact support.

Pro keeps working offline for 14 days between checks. After that it pauses until the PC goes online again. A refunded key stops working at the next check.

## Updates

Purrify checks for a newer version about once a day. When there is one, a green **Update** button appears at the top. Click it, then **Update now**. Purrify downloads the new installer, verifies it, closes, updates in place and reopens. Your license and settings are kept.

You can also check yourself: **Settings → Check for updates**.

## Undo and safety

- **Optimize Performance** saves your original settings before changing anything. Use **Revert** in Settings to restore them.
- Cleaning removes only temporary and cache files. Keep backups of anything important as a general habit.
- Windows services paused during a clean-up are always switched back on, even if you close the app.

## Uninstall

**Settings → Apps → Installed apps → Purrify → Uninstall.** Windows asks for permission once.

Your license and clean history are kept, so a reinstall remembers them. Before moving a Pro key to another PC, deactivate it first (see above). To remove everything, also delete `C:\ProgramData\Purrify` and `%LOCALAPPDATA%\Purrify`.

## Privacy

- Purrify has no account, ads or analytics.
- Your files and the list of your apps never leave your PC.
- If you use Pro, it sends **only your license key and a one-way hashed machine code** to Polar to activate and check the license.
- About once a day it requests a small `version.json` file from the Purrify website to look for updates. This contains no personal information.

Full details: [Privacy policy](https://purrrify.netlify.app/#privacy).

## Troubleshooting

| Problem | What to try |
|---|---|
| **"This key can't be used here"** | The key is active on another PC, was refunded, or is mistyped. Deactivate it on the old PC, or contact support. |
| **Can't reach the license server** | Check your internet connection and try again. Make sure a firewall or VPN is not blocking `api.polar.sh`. |
| **Windows asks for permission every time I open Purrify** | That is expected. Purrify needs administrator rights. |
| **Setup says it cannot write to the folder** | Close Purrify if it is open, or pick a folder inside your user profile. |
| **Update did not start** | Click **Check for updates** again, or download the newest installer from Releases and run it. It installs over the old version. |

## Support

Visit the [support page](https://purrrify.netlify.app/#support) and include your Purrify version (shown in **Settings**) and what you were doing.

---

© PIXL MEDIA. Purrify is licensed, not sold; see the licence agreement shown during setup.
