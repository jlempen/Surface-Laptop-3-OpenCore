![OpenCore logo](https://github.com/acidanthera/OpenCorePkg/raw/master/Docs/Logos/OpenCore_with_text_Small.png)

# Surface-Laptop-3-OpenCore
macOS on the Microsoft Surface Laptop 3 thanks to [Acidanthera's OpenCore bootloader](https://github.com/acidanthera/OpenCorePkg).

> [!WARNING]
> ### Updating your EFI to my latest EFI folder on macOS Sequoia or Tahoe
> 
> If you installed `macOS Sequoia or Tahoe` with an earlier version of my EFI folder which required root patching with the `OCLP-Mod` utility and wish to update your EFI to my latest EFI which eliminates the need for a firmware downgrade and root patching, you <ins>**MUST**</ins> roll back the root patches before booting with the new EFI folder. Failing to do so will very likely result in a kernel panic on boot and thus an unbootable system! Please make sure you have a bootable USB stick with a backup of your working EFI folder on hand before proceeding with the update!
>
> To roll back the root patches, open the `OCLP-Mod` app, click on the upper right option (the same button used to apply the root patches) and wait for the process to complete. Now you may reboot your SL3 with the latest and greatest EFI folder downloaded from this repository. Once everything is confirmed working, you can uninstall the `OCLP-Mod` app with the [official uninstaller](https://github.com/laobamac/OCLP-Mod/releases/download/3.1.9/OCLP-Mod-Uninstaller.pkg).
>
> ### Installing or upgrading to macOS Tahoe
> 
> When  <ins>**upgrading**</ins> your existing installation to macOS Tahoe, you <ins>**MUST**</ins> log out of your `Apple Account` (iCloud) before proceeding with the upgrade. Furthermore make sure you <ins>**DESELECT**</ins> the option to enable `FileVault` disk encryption in the installer and do not sign into your `Apple Account` (iCloud) until the installer is done and you reach the desktop. Failing to do so will eventually encrypt your disk and prevent you from unlocking your disk with your password on restart.
>
> If `FileVault` disk encryption is enabled in your existing installation of macOS and you wish to keep it enabled in macOS Tahoe, then [carefully read the section below](https://github.com/jlempen/Surface-Laptop-3-OpenCore/tree/main#fixing-filevault-when-upgrading-to-macos-tahoe) before proceeding with the upgrade.
>
> When doing a <ins>**clean install**</ins> of macOS Tahoe, make sure you <ins>**DESELECT**</ins> the option to enable `FileVault` disk encryption in the installer and do not sign into your `Apple Account` (iCloud) until the installer is done and you reach the desktop. Failing to do so will eventually encrypt your disk and prevent you from unlocking your disk with your password on restart.
>
> If you wish to enable `FileVault` disk encryption in macOS Tahoe, [carefully read the section below](https://github.com/jlempen/Surface-Laptop-3-OpenCore/tree/main#fixing-filevault-when-upgrading-to-macos-tahoe).

## Latest News
* (20251212) Disabled `igfxfw` and enabled `rps-control` in the graphics DeviceProperties to fix screen tearing issues
* (20261212) Replaced the `AirportItlwm-Ventura.kext` with the new `ForbiddenItlwm-Ventura.kext`
* (20261211) This new EFI eliminates the need for a firmware downgrade! You may now install Windows normally and let it update the firmware of your SL3 to the latest available version, thank you very much [diarrhea3](https://github.com/diarrhea3) for your fantastic contribution to this repository!
* (20261208) Replaced `BigSurfaceSLB3.kext` with the `BigSurfaceSLB3-2026.kext` fork by [diarrhea3](https://github.com/diarrhea3). This should eliminate the need for a cumbersome firmware downgrade!
* (20261208) Use [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) to replace all [AirportItlwm](https://github.com/OpenIntelWireless) kexts for Tahoe, Sequoia and Sonoma. No need for root patches on Tahoe and Sequoia any more!
* (20261208) Use [IntelBTUnified](https://github.com/laguillo/IntelBTUnified) to replace all Bluetooth related kexts
* (20261208) The boot process and wake from hibernation is now much quicker thanks to a fix by [dmedina0930](https://github.com/dmedina0930)
* (20261208) Replaced the old `DisablePROCHOT.efi` driver with the new fork by [Magniquick](https://github.com/Magniquick/DisablePROCHOT/)
* (20261208) Added the [SimpleHDA.kext](https://github.com/laobamac/SimpleHDA) which fixes audio without the need for root patches on macOS Tahoe
* (20261208) Fixed the hissing audio after wake from hibernation with the new `AppleALC.kext` by [dmedina0930](https://github.com/dmedina0930)
* (20260127) Added instructions to enable Wifi in the macOS Sequoia and Tahoe installer ([see section below](https://github.com/jlempen/Surface-Laptop-3-OpenCore/tree/main#enabling-the-intel-wireless-card-in-the-macos-sequoia-and-tahoe-installer)).
* (20260111) Added the `apfs_aligned.efi` driver to fix `FileVault` when upgrading to macOS Tahoe ([see section below](https://github.com/jlempen/Surface-Laptop-3-OpenCore/tree/main#fixing-filevault-when-upgrading-to-macos-tahoe)).

## Software Specifications
| Software         | Version                            |
| ---------------- | ---------------------------------- |
| Target OS        | Apple macOS 13 Ventura, 14 Sonoma, 15 Sequoia and 26 Tahoe |
| OpenCore         | [MOD-OC v1.0.9](https://github.com/wjz304/OpenCore_NO_ACPI_Build/releases/download/1.0.9_3ae03d9/OpenCore-Mod-1.0.9-RELEASE.zip) |
| SMBIOS           | MacBookPro16,2 |
| SSD format       | APFS file system, GPT partition table |

## Abstract
With its nice display, large and smooth trackpad, comfortable keyboard and its quite decent speakers, the `Surface Laptop 3` series is an excellent Hackintosh laptop. Moreover, the M.2 2230 SSD can be swapped easily for a larger one.

Apart from ACPI S3 Sleep which is broken, everything on the `Intel 13.5-Inch and 15-Inch Surface Laptop 3` is working perfectly like on a real Mac. ACPI S4 Hibernate works great, though, and resuming from Hibernation only takes a few seconds. The advantage Hibernate has over Sleep is that the device doesn't draw any power while in a hibernated state.

The battery runtime is around five hours.

> [!IMPORTANT]
> For macOS to be able to boot on the Surface Laptop 3, the `Secure Boot` option _**must be disabled**_ [in the UEFI](https://github.com/jlempen/Surface-Laptop-3-OpenCore/blob/main/README.md#uefi-settings). The boot screen will then display a large red bar with a padlock symbol at the top of the display when Secure Boot is disabled.

> [!IMPORTANT]
> Samsung PM981 and PM991 SSDs are known to cause various kernel panics, as well as boot and hibernation issues. If you run into such problems, consider replacing the Samsung drive with an SSD from Kioxia or Western Digital. I've had no issues with the Kioxia BG3 and the Western Digital Black SN770M drives.

> [!IMPORTANT]
> If your Surface Laptop 3 randomly shuts down due to overheating during the macOS installation process, disable the `DisablePROCHOT.efi` driver in the `UEFI -> Drivers` section of your `config.plist` file.
> Once macOS is up and running, you can enable the driver again.

## Disclaimer
This repository is neither a howto nor an installation manual. Using these files requires at least basic knowledge of [Acidanthera's OpenCore bootloader](https://github.com/acidanthera/OpenCorePkg), ACPI, UEFI and the art of hackintoshing in general. I recommend reading the excellent [Dortania's OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide), as well as all its linked resources. For those who wish to improve their hackintoshing knowledge, [5T33Z0's OC-Little-Translated](https://github.com/5T33Z0/OC-Little-Translated) repository is the most comprehensive resource I've found on the subject.

## Recommendations
I recommend completely erasing the device's SSD by creating a new GPT partition table before attempting to install macOS, as it makes the installation process much easier. You may use any Linux live ISO with a partitioning tool such as `GParted` or `KPartition` to erase the SSD.

Please be aware that all `PlatformInfo` and `SMBIOS` information was removed from the OpenCore `config.plist` file. Users will therefore need to generate their own `PlatformInfo` with [CorpNewt's GenSMBIOS tool](https://github.com/corpnewt/GenSMBIOS) before attempting to boot a Surface Laptop 3 with this repository's EFI folder.

`BigSurfaceSLB3-2026.kext` is required to enable the trackpad, the keyboard, the touchscreen, the battery status, the power and volume buttons and the ambient light sensor. Updating this `kext` with the official one from [Xiashangning's BigSurface repo](https://github.com/Xiashangning/BigSurface) will most certainly break something! `BigSurfaceSLB3-2026.kext` is a modified version of `BigSurface` v6.5 which fixes the skipping/lagging trackpad and hibernate mode 25.

`ForbiddenItlwm-Ventura.kext`, `ForbiddenItlwm-Sonoma.kext`, `ForbiddenItlwm-Sequoia.kext` and `ForbiddenItlwm-Tahoe.kext` from the [retropineaple repo](https://github.com/retropineaple/ForbiddenItlwm) are drivers required to enable the Wifi chip. This EFI will dynamically load the appropriate kext for macOS Ventura, Sonoma, Sequoia or Tahoe depending on the running kernel. No need to manually replace the kext file when updating your version of macOS. 

the `Itlwm.kext` driver for the Intel Wifi chip and its companion app [HeliPort](https://github.com/joshcalvert47/HeliPort) are included but disabled in this EFI for those who prefer to connect to their Wifi network this way. You'll find the latest stable `HeliPort.dmg` in the [Tools folder](https://github.com/jlempen/Surface-Laptop-3-OpenCore/blob/main/Tools/HeliPort.dmg) of this repo.

The macOS installer USB sticks created on Linux or Windows are __online__ installers which require a working Internet connection. To install macOS Sequoia or Tahoe with an online installer, you'll need to disable the `ForbiddenItlwm.kext` Intel Wifi driver and use the `itlwm.kext` Intel Wifi driver instead. To do so, [follow the instructions here](https://github.com/jlempen/Surface-Laptop-3-OpenCore/tree/main#enabling-the-intel-wireless-card-in-the-macos-sequoia-and-tahoe-installer). You could also use an USB to Ethernet adapter to connect to your router with a good old Ethernet cable.

This repository uses the unofficial OpenCore_NO_ACPI_Build fork of OpenCore by [btwise](https://gitee.com/btwise/OpenCore_NO_ACPI), wich is not endorsed by Acidanthera (the dev team behind OpenCore). The main (and only) difference between this fork and the official OpenCore version is that it allows to prevent ACPI injection (e.g. patches, tables, boot parameters) into other OSes besides macOS.

Windows and Linux should be detected automagically by the OpenCore boot loader even when installed after macOS.

<details>
  <summary>Computer Specifications</summary>
  
## Computer Specifications
| Device           | Hardware                           |
| ---------------- | ---------------------------------- |
| CPU              | Intel Core i7-1065G7 or Intel Core i5-1035G7 |
| iGPU             | Intel Iris Plus Graphics |
| Audio            | Realtek ALC274 |
| RAM              | 8 or 16 GB RAM |
| Wifi + Bluetooth | Wifi6 AX200, Bluetooth 5.0 |
| Storage          | Kioxia/Toshiba/SK Hynix PCIe NVMe 2230 SSD |
| USB Type-C 3.1 Gen 1 | Supports Power Delivery and DisplayPort |
| Camera | 720p |
| IR camera | Intel(R) AVStream Camera 2500, ISP Interface |
| Keyboard / Trackpad | |
| Display | 13.50 inch 3:2, 2256 x 1504 pixel or 15 inch 3:2, 2496 x 1664 pixel 201 PPI |
| Touchscreen | 10-point capacitive |
| Battery | |
| Ambient light sensor | |
</details>

<details>
  <summary>What works</summary>
  
## What works
- [x] CPU power management
- [x] CPU SpeedStep
- [x] iGPU with full acceleration
- [x] SSD drive
- [x] USB-C port
- [x] USB-A port
- [x] WLAN
- [x] Bluetooth
- [x] 720p camera
- [x] Internal speakers, microphone and Combojack
- [x] Power, volume up and volume down buttons
- [x] Keyboard with working brightness, volume and mute keys, working caps lock light
- [x] Trackpad with native multi-touch gestures
- [x] Ambient light sensor
- [x] Battery percentage and cycle count
- [x] Hibernation (hibernatemode 25) - the device successfully wakes up from hibernation mode
- [x] USB Type-C to HDMI
- [x] USB Type-C to USB3 & USB2
- [x] USB Type-C Power Delivery
</details>

<details>
  <summary>What needs some more work</summary>
  
## What needs some more work
- [ ] The Touchscreen is disabled for now as it causes severe throttling and overheating issues
</details>

<details>
  <summary>What will probably never work</summary>
  
## What will probably never work
- [ ] Sleep (hibernatemode 3) - the device only turns off the display without sleeping
- [ ] IR camera (Windows Hello)
</details>

<details>
  <summary>UEFI Settings</summary>
  
## UEFI Settings
To enter the UEFI Settings, power on your Surface Laptop 3 and hold the `Volume Up Button` as soon as the Surface Logo is displayed on the screen.

The `Secure Boot` setting ***must be disabled to boot macOS***. I also recommend moving `USB Storage` to the top of the boot configuration list, which makes booting from an USB stick much easier.

| Security | |
| -------- | ----- |
| Secure Boot | Disabled |

| Boot configuration | |
| -------- | ----- |
| USB Storage | Move the item to the top of the list |
</details>

<details>
  <summary>Disabling Sleep and enabling Hibernate</summary>
  
## Disabling Sleep and enabling Hibernate
As we still haven't found a solution for the Sleep/Wake issues on the Surface Laptop 3, disable Sleep altogether and use Hibernate for now. Open the `Terminal` and enter the following commands, then reboot for the changes to take effect:
```
sudo pmset restoredefaults
sudo pmset -a hibernatemode 25
```
If for whatever reason Hibernate is not working on your system, you should reset the `Power Management` settings and rebuild the `sleepimage` file. To do so, open the `Terminal` and enter the following commands, then reboot for the changes to take effect:
```
sudo rm /Library/Preferences/com.apple.PowerManagement*
sudo rm /var/vm/sleepimage
sudo pmset hibernatefile /var/vm/sleepimage
```
Once you are back in macOS, disable Sleep and enable Hibernate again, then reboot:
```
sudo pmset restoredefaults
sudo pmset -a hibernatemode 25
```

It's also a good idea to reset the NVRAM before rebooting into macOS. To do so, press the space bar in the OpenCore picker and use the arrow keys to select `Reset NVRAM`.

Keep in mind that once the Surface Laptop 3 hibernates, you need to let it hibernate for a couple of minutes before waking it up. Failing to do so will disrupt hibernation and the device will hang. You'll have to turn it off forcefully by pressing on the power button for 10 seconds. Sometimes you even need to press the power button for up to 20 seconds to restart the laptop.
</details>

<details>
  <summary>Enabling the Intel Wireless Card in the macOS Sequoia and Tahoe installer</summary>
  
## Enabling the Intel Wireless Card in the macOS Sequoia and Tahoe installer
To have working Wifi in the installer for macOS Sequoia or Tahoe, you'll need to disable the `ForbiddenItlwm.kext` driver and use the `itlwm.kext` driver instead.

Open the `Kernel -> Add` tab in your `config.plist` file.

Disable the following kexts:

```
ForbiddenItlwm-Sequoia.kext
ForbiddenItlwm-Tahoe.kext
```

Then enable the following kext:

```
itlwm.kext
```

Save and close the `config.plist` file.

Then open the `info.plist` file inside the `itlwm.kext` and add the name and password for your Wifi network in the `ssid` and `password` fields. Save and close the file and reboot into the macOS installer. Your installer should automagically connect to your Wifi network now.

<img width="930" height="771" alt="Image" src="https://github.com/user-attachments/assets/094a62e7-bb90-4d8b-a92e-57f7c4a4f682" />

Once macOS Sequoia or Tahoe is up and running, you may switch back to the `ForbiddenItlwm.kext` driver by reverting the changes you made above.
</details>

<details>
  <summary>Enabling native HiDPI display settings in macOS</summary>
  
## Enabling native HiDPI display settings in macOS
On the installed macOS system, the default display resolution is less than ideal. To enable native HiDPI settings in the Display Preferences of macOS, download and run [xzhih's one-key-hidpi script](https://github.com/xzhih/one-key-hidpi) and select the option `(7) Manual input resolution`, then copy and paste the resolutions below into the terminal, press Enter and reboot for the changes to take effect. This will give you five sane preset resolutions for your Surface Laptop 3.

For the 13.5-Inch Surface Laptop 3:
```
2254x1504 1920x1280 1600x1066 1344x896 1280x854 1128x752
```

For the 15-Inch Surface Laptop 3:
```
2496x1664 2250x1500 2048x1366 1920x1280 1600x1066 1344x896 1280x854 1248x832
```

You may also download and install [BetterDisplay](https://github.com/waydabber/BetterDisplay) to change and manage the display resolutions on the Surface Laptop 3.
</details>

<details>
  <summary>Fixing broken Bluetooth on Wake from Hibernation</summary>
  
## Fixing broken Bluetooth on Wake from Hibernation
After the device wakes up from Hibernation, Bluetooth may be broken / unable to connect.

A very simple fix for this issue is to [download and install Bluesnooze](https://github.com/mre/bluesnooze). Launch the app, enable `Launch at login` and you're done!
</details>

<details>
  <summary>Fixing FileVault when upgrading to macOS Tahoe</summary>
  
## Fixing FileVault when upgrading to macOS Tahoe
If `FileVault` disk encryption is enabled during the upgrade or install of macOS Tahoe, the `FileVault` login window will reject your password and the encrypted disk will remain locked after the first reboot. This is due to Tahoe's APFS filesystem driver not supporting the software `FileVault` disk encryption created with previous versions of macOS.

There are two solutions to this rather annoying issue:

### Enabling the older APFS driver from macOS Sequoia
Open the `UEFI -> Drivers` tab in your `config.plist` file and enable the `apfs_aligned.efi` driver.

Then head over to the `UEFI -> APFS` tab and disable the `EnableJumpstart` option.

Save and close the `config.plist` file and restart your computer. The `FileVault` login window should now accept your password and unlock the disk.

### Turning off FileVault in the macOS Recovery Console
Follow the nice instructions [on Jac Timms' website](https://www.ichi.co.uk/blog/removing-file-vault-from-internet-recovery-console).
</details>

<details>
  <summary>Installing the IPTSDaemon to enable multi-touch gestures on the touchscreen</summary>
  
## Installing the IPTSDaemon to enable multi-touch gestures on the touchscreen
The [IPTSDaemon](https://github.com/Xiashangning/IPTSDaemon) is a tool made by the author of BigSurface [Xiashangning](https://github.com/Xiashangning). It enables the touchscreen on Surface devices running macOS.

1. Download the [IPTSDaemon](https://github.com/jlempen/Surface-Book-3-OpenCore/blob/main/Tools/IPTSDaemon.zip)
2. Unzip the downloaded file
3. Open a `Terminal` and navigate to the `IPTSDaemon` folder:
```
cd /Downloads/IPTSDaemon/IPTSDaemon
```
4. Run the `install_daemon.sh` script:
```
sudo bash install_daemon.sh
```
5. Enter your password to install the daemon

Now you'll see a nasty popup window:

![Nasty popup window](https://github.com/user-attachments/assets/eacbfe79-04a4-4bd8-b851-ba83cd55e9b6)

This is actually macOS's way of telling you that Apple considers that the software is from an untrusted source because it is unsigned. But it's actually very easy to tell it to open the file anyway.

Click on the "Show in Finder" button of this popup window, then right-click on the `libinih.0.dylib` file and select the first option, "Open". Nothing will happen, but the annoying popup window will not show anymore for this file. Now repeat the same procedure for the `libfmt.9.dylib` file and you're done.

Perhaps you'll need to repeat this a few times, as the popup window appearing for one file will block the "Open" popup window for the other file and vice versa. Basically, once there's no warning popup appearing anymore, both files were registered and started.

You may now verify that the multitouch gestures are working on your touchscreen by playing around with the standard macOS multitouch gestures you're used to on your trackpad, but the same gestures now work on the touchscreen as well :-)

These instructions are confirmed working on SL3 and SB3 running macOS Ventura and Sonoma. On macOS Sequoia and Tahoe, the procedure is pretty much similar, but there won't be a "Show in Finder" button in the popup window. To open the dylib files, you'll have to go to the `System Settings` -> `Privacy and Security` -> `Security` section and open the files from there.
</details>

<details>
  <summary>Disabling the touchscreen in macOS</summary>
  
## Disabling the touchscreen in macOS
Some users report throttling and overheating issues related to the touchscreen driver. To disable the touchscreen entirely in macOS, locate the `BigSurfaceSLB3-2026.kext` in the `EFI/OC/Kexts` folder, then right click on the kext and select `Show package contents`, open the `Contents` folder and open the `Info.plist` file with a plist editor. Now simply delete the `Surface Management Engine` key in the `IOKitPersonalities` section of the file. Save the file and reboot.

If you installed the `IPTSDaemon` helper tool for the touchscreen, you should uninstall it as well:

1. Download the [IPTSDaemon](https://github.com/jlempen/Surface-Book-3-OpenCore/blob/main/Tools/IPTSDaemon.zip)
2. Unzip the downloaded file
3. Open a `Terminal` and navigate to the `IPTSDaemon` folder:
```
cd /Downloads/IPTSDaemon/IPTSDaemon
```
4. Run the `uninstall_daemon.sh` script:
```
sudo bash uninstall_daemon.sh
```
Enter your password to uninstall the daemon and config files and you're done.
</details>

<details>
  <summary>Fixing broken Apple Messages and FaceTime on macOS Sonoma</summary>
  
## Fixing broken Apple Messages and FaceTime on macOS Sonoma
To fix issues with Apple Messages and FaceTime related to the [Intel Wireless driver](https://github.com/OpenIntelWireless/itlwm) on macOS Sonoma, disable all `ForbiddenItlwm-***.kext` entries under `Kernel -> Add` in your `config.plist` file and use the [itlwm_v2.3.0_stable.kext.zip](https://github.com/OpenIntelWireless/itlwm/releases/download/v2.3.0/itlwm_v2.3.0_stable.kext.zip) and its companion app [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases/download/v1.5.0/HeliPort.dmg) instead.

The latest version 2.3.0 of `itlwm.kext` is already included in the Kext folder and `config.plist` file.
</details>

<details>
  <summary>Related repositories</summary>
  
## Related repositories
* https://github.com/jc-bao/surface-laptop3-ventura
* https://github.com/Xiashangning/BigSurface
</details>
