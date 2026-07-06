# ThinkPad T495s Ryzentosh
For those who'd want *the last x86 macOS version ever* on their ThinkPad no matter what.

![Screenshot](Screenshots/Tahoe/screenshot.png)


### ℹ️ This is a test branch for macOS Tahoe.
Updates to NootedRed and [a workaround for GPU crashes](https://github.com/ChefKissInc/NootedRed/discussions/430) have made Tahoe more stable than before, so I'm testing it out under this branch.

> This EFI has only been possible due to the strong community efforts for AMD APU support (namely the work done on [NootedRed.kext](https://chefkiss.dev/applehax/nootedred), thanks @ChefKissInc <3)
>
> If you don't know what NootedRed is, please don't use this EFI for your own sanity (or any prebuilts for that matter).

# What's in the box
- **OpenCore version:** 1.0.7
- **macOS version:** Tahoe
- **SMBIOS:** `MacBookPro16,2` (generate serials before booting)


# My unit:

| Component               | Details                                         |
| ----------------------- | ----------------------------------------------- |
| **CPU**                 | AMD Ryzen 5 PRO 3500U w/ Radeon Vega Mobile Gfx |
| **iGPU**                | AMD Radeon(TM) Vega 8 Graphics                  |
| **dGPU**                | None                                            |
| **RAM**                 | 16GB 2400MHz DDR4                               |
| **Display**             | 1080p (no touch)                                |
| **Sound**               | Realtek                                         |
| **Wi-Fi/Bluetooth**     | Intel Wireless-AC 9260                          |
| **Storage Controllers** | FCH SATA Controller                             |
| **SD Controller**       | Realtek PCIE CardReader *(haven't tested)*      |

I've tried setting 1G and 2G iGPU allocation, the results seem to be the same.

# My testing
Currently using ~~Ventura~~ Tahoe on this laptop for development/study as a **secondary machine**. So far Tahoe seems to be more or less as stable as Ventura now with a few differences.
## Tested Operating Systems
- macOS Ventura 13.7.8
- macOS Sonoma 14.8.4
- macOS Sequoia 15.7.3
- **macOS Tahoe 26.5.1 (current)**

## Benchmarks (Tahoe vs Sonoma)
**CPU:** I'm not sure what's wrong with the CPU benchmark but I attempted it several times and always got terrible results. CPU performance might've been affected as this is using a different SMBIOS (even though both the SMBIOSes are for the same era CPUs).
| macOS 26.5.1                                     | macOS 14.8.4                                     |
| ------------------------------------------------ | ------------------------------------------------ |
| ![macOS 26.5.1](Screenshots/Tahoe/geekbench.png) | ![macOS 14.8.4](Screenshots/geekbench-macos.png) |

**Metal:** Metal performance seems to be more or less the same (under margin of error).
| macOS 26.5.1                                 | macOS 14.8.4                                      |
| -------------------------------------------- | ------------------------------------------------- |
| ![macOS 26.5.1](Screenshots/Tahoe/metal.png) | ![macOS 14.8.4](Screenshots/screenshot-metal.png) |

## What's working
- All the basics (Keyboard, Trackpad, TrackPoint, webcam, ALC audio, Wi-Fi/Bluetooth etc.)
- ~~Some Continuity features (what you usually get on Intel Wireless)~~ Broken on Tahoe
- CPU power management (battery life is comparable to Windows 11)

## What's not working
- AirDrop (I believe is possible but didn't bother fixing)
- iMessage and Continuity features aren't working for some reason (need to investigate)
- *System Settings* and *About this Mac* crash upon opening some time after boot
- Many NootedRed-specific issues

In my experience, NootedRed stability is overall similar in all tested macOS versions now. All iGPU related issues I've encountered are recognized NootedRed issues:
- ~~Black screen after a long sleep: https://github.com/ChefKissInc/NootedRed/issues/213#event-11912431468~~ Current NootedRed build fixed this.
- ~~GPU-related random crashes **(Sonoma+ only, Ventura is safe)**: https://github.com/ChefKissInc/NootedRed/issues/235~~ The [Workaround](https://github.com/ChefKissInc/NootedRed/discussions/430) for this fixed it.
- Any Chromium-based app + Hardware acceleration = Crash: https://chefkiss.dev/applehax/nootedred/#chrome-chromium-based-browsers-and-apps-like-sublime-text-cause-graphical-artefacts-amongst-other-problems
- External display stuck at 4K@30 without audio: https://github.com/ChefKissInc/NootedRed/issues/225
- Brightness seems to be oddly broken on my machine. I still don't quite understand the issue as I couldn't find this documented anywhere, but basically, the brightness doesn't go below ~95% (slider moves freely but the backlight doesn't change). Once I noticed my brightness slightly adjust as if my machine has an ambient light sensor (T495s doesn't), so this might be a more complicated issue.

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