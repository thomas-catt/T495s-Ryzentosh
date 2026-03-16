# ThinkPad T495s Ryzentosh
For those who'd want macOS on their ThinkPad no matter what.

![Screenshot](Screenshots/screenshot.png)


### ⚠️ This EFI isn't particularly stable, especially on recent macOS versions including Sonoma and later.
Do not expect a daily drivable system out of this, do your thorough testing.

> This EFI has only been possible due to the strong community efforts for AMD APU support (namely the work done on [NootedRed.kext](https://chefkiss.dev/applehax/nootedred), thanks @ChefKissInc <3)
>
> If you don't know what NootedRed is, please don't use this EFI for your own sanity (or any prebuilts for that matter).

# What's in the box
- **OpenCore version:** 1.0.7
- **macOS version:** Ventura (recommended)
- **SMBIOS:** `MacBookPro16,3` (generate serials before booting)


# My unit:

| Component | Details |
| --- | --- |
| **CPU** | AMD Ryzen 5 PRO 3500U w/ Radeon Vega Mobile Gfx |
| **iGPU** | AMD Radeon(TM) Vega 8 Graphics |
| **dGPU** | None |
| **RAM** | 16GB 2400MHz DDR4 |
| **Display** | 1080p (no touch) |
| **Sound** | Realtek |
| **Wi-Fi/Bluetooth** | Intel Wireless-AC 9260 |
| **Storage Controllers** | FCH SATA Controller |
| **SD Controller** | Realtek PCIE CardReader *(haven't tested)* |

I've tried setting 1G and 2G iGPU allocation, the results seem to be the same.

# My testing
Currently using Ventura on this laptop for development/study as a **secondary machine**. So far seems to be usable with Ventura under some compromises.
## Tested Operating Systems
- **macOS Ventura 13.7.8 (most usable)**
- macOS Sonoma 14.8.4
- macOS Sequoia 15.7.3
- macOS Tahoe 26.3.1

## Benchmarks
#### CPU:
| macOS 14.8.4 | Windows 11 Pro |
| --- | --- |
| ![macOS 14.8.4](Screenshots/geekbench-macos.png) | ![Windows 11 Pro](Screenshots/geekbench-windows.png) |

#### Metal:
![Metal](Screenshots/screenshot-metal.png)

## What's working
- All the basics (Keyboard, Trackpad, TrackPoint, webcam, ALC audio, Wi-Fi/Bluetooth etc.)
- Some Continuity features (what you usually get on Intel Wireless)
- CPU power management (battery life is comparable to Windows 11)

## What's not working
- AirDrop (I believe is possible but didn't bother fixing)
- Many NootedRed-specific issues

NootedRed stability is overall similar throughout Sonoma till Tahoe, but better on Ventura. All iGPU related issues I've encountered are recognized NootedRed issues:
- Black screen after a long sleep: https://github.com/ChefKissInc/NootedRed/issues/213#event-11912431468
- GPU-related random crashes **(Sonoma+ only, Ventura is safe)**: https://github.com/ChefKissInc/NootedRed/issues/235
- Any Chromium-based app + Hardware acceleration = Crash: https://chefkiss.dev/applehax/nootedred/#chrome-chromium-based-browsers-and-apps-like-sublime-text-cause-graphical-artefacts-amongst-other-problems
- External display stuck at 4K@30 without audio: https://github.com/ChefKissInc/NootedRed/issues/225

There seems to be little hope for fixes, especially on Picasso (Ryzen 3000-series mobile APUs).

# FAQs? How-tos?
This is not a guide, it's a configuration repository. Go learn hackintoshing [elsewhere](https://dortania.github.io/OpenCore-Install-Guide/).

# Issue-tracking & Contribution
I am not actively maintaining this EFI but feel free to report any issues I missed.

Fork the repo all you want.

# Credits:
- EFI is based on an **[OpenCore Simplify](https://github.com/lzhoang2801/OpCore-Simplify) generated configuration**.
- AMD APU support: [NootedRed on GitHub](https://github.com/ChefKissInc/NootedRed)
- All other added Kexts are releases obtained through each of the kext's public repositories
- The bootloader: [OpenCore](https://github.com/acidanthera/OpenCorePkg)
- For macOS: Apple