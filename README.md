# EAL_Installer / Easy Aim Lock Installer

Easy Aim Lock is a universal object-tracking tool. This repository is a
download-only distribution, it contains the Windows installer zip with the executable inside.

## Before you start

Make sure you have at least **10 GB of free HDD/SSD space** available. The
installer and its required components use about that much space.
For the smoothest installation, update your graphics driver if applicable,
save important work, and close other applications. A system restore point is
also recommended before installing system-level software.

## Minimum hardware requirements

- A Windows PC or a Mac running Windows through **Boot Camp**
- At least **10 GB of free HDD/SSD space**
- A [Titan Two ConsoleTuner device](https://a.co/d/0Dv24tl)
- One of the following video sources:
  - [Remote Play](https://www.playstation.com/en-us/remote-play/)
  - A **UVC-compatible capture card**, such as:
    - USB [cheap option](https://a.co/d/4xOHAdA)
    - USB [better option](https://a.co/d/as7enEh)
    - [Elgato Game Capture 4K X](https://www.elgato.com/us/en/p/game-capture-4k-x)

## Performance and compatibility

- Easy Aim Lock works on any machine for basic tasks.
- For AI object tracking, an **NVIDIA GPU (30-series or newer)** is
  recommended to avoid poor frame rates.
- Running Easy Aim Lock and a modern game on the **same PC** can significantly
  reduce performance, even when the minimum requirements are met.
- For best results, use a **dual-PC** or **PC + console** setup so Easy Aim Lock
  runs independently from the game.
- Test compatibility and performance with the free trial before purchasing.

### Capture cards known to work

The following UVC-compatible capture cards are known to work:

- AVerMedia Live Gamer MINI (GC311)
- AVerMedia Live Gamer ULTRA (GC553)
- AVerMedia Live Gamer HD 2 (GC570)
- Elgato Game Capture HD60
- Elgato 4K Pro
- Elgato HD60 X / 4K
- Elgato HD60 S
- Elgato HD60 S+
- Elgato Game Capture 4K60 Pro MK.2
- Pengo 4K HDMI Grabber
- Razer Ripsaw HD
- Ezcap Live Gamer Raw

## Download

1. Open the repository's [Releases](../../releases) page.
2. Open the latest release.
3. Download **`EAL_Installer.zip`** to your Windows computer.

If the ZIP is provided in the repository file list instead of as a release
asset, select **`EAL_Installer.zip`**, then choose **Download raw file**.

## Install

1. Open your Downloads folder and right-click **`EAL_Installer.zip`**.
2. Select **Extract All...**, choose a location you can find again, and select
   **Extract**.
3. Open the extracted folder.
4. Double-click **`EAL_Installer.exe`** to start the installer.
5. Follow the installer prompts. If you are unsure where to install it, leave
   everything at its default.

The installer may take some time to finish because it downloads and configures
the required components. Plan for approximately **10–15 minutes**, depending
on your internet speed, and about **10 GB of space** for the installation.
Restart Windows if the installer asks you to do so.

## Important security notice

`EAL_Installer.exe` is currently **not digitally signed**. Because of that,
Windows SmartScreen or antivirus software may warn about, quarantine, or block
the file. An unsigned warning does not by itself prove that the file is
malicious, but it also does not prove that the file is safe.

Only continue if you intentionally downloaded the archive from the official
Easy Aim Lock repository or release and you trust that source. Confirm that
the archive is named `EAL_Installer.zip` and the executable inside is named
`EAL_Installer.exe`.

The installer can trigger antivirus heuristics because it is unsigned, runs
with installer privileges, downloads dependencies, and changes files on the
computer. Those behaviors can look suspicious even when the file came from
the expected release. This warning is a consequence of the missing publisher
signature, it is not a guarantee that the file is safe.

### If Windows blocks or removes the installer

If you have verified that the file came from the official release, use the
security product's **Allow**, **Restore**, or **Allow on device** action for
this specific file. In Microsoft Defender:

1. Open **Windows Security**.
2. Select **Virus & threat protection** > **Protection history**.
3. Open the event for `EAL_Installer.exe` and choose **Allow on device** or
   **Restore**, if available.
4. Extract the ZIP again if Defender removed the extracted executable.
5. If Defender blocks it again, select **Manage settings** > **Exclusions** >
   **Add or remove exclusions** > **Add an exclusion** > **File**, then select
   the extracted `EAL_Installer.exe`. Remove this exclusion after installation
   if you do not plan to keep the installer.

Other antivirus products use different names, but the equivalent action is
usually in **Quarantine**, **Detection history**, or **Exceptions**. Add an
exception for this installer only, not for the entire Downloads folder.

If Windows SmartScreen appears, select **More info**, verify that the file is
`EAL_Installer.exe`, and select **Run anyway** if you accept the risk. If the
ZIP itself is blocked before extraction, allow or restore the downloaded ZIP
in your antivirus product first, then extract it again.

The archive's checksum is published with the release, compare it with a
locally calculated checksum before extracting:

```powershell
Get-FileHash .\EAL_Installer.zip -Algorithm SHA256
```

## Troubleshooting

- **The download is blocked:** Confirm that you are using the official
  repository or release page. Do not use a mirror you cannot verify.
- **The ZIP will not open:** Download it again and make sure the download
  completed before extracting. Chrome may block the download, you may need to manually click allow for it to continue.
- **The installer will not start:** Confirm that you extracted the ZIP first,
  then review the Windows or antivirus event details. Do not run an
  executable that your security product identifies as malicious unless the
  detection has been independently investigated.
- **Installation fails:** Contact
  [support@easyaimlock.com](mailto:support@easyaimlock.com) and include the
  installer error message. Easy Aim Lock support is also available through the
  official Discord community.

