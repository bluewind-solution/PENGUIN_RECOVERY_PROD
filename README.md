<p align="center">
  <img src="icon.png" alt="Penguin Recover" width="128" height="128">
</p>

<h1 align="center">Penguin Recover</h1>

<p align="center">
  Free file recovery for Windows and Mac. Bring back deleted files from hard drives, SSDs, USB drives and memory cards.
</p>

<p align="center">
  <a href="https://github.com/bluewind-solution/PENGUIN_RECOVER_PROD/releases/latest"><strong>Download the latest version</strong></a>
</p>

---

## What is Penguin Recover?

Penguin Recover is a free desktop tool that finds files you deleted by mistake and saves them back to your computer. It reads your disk directly, shows you what it found, lets you preview images and text files, and recovers the ones you choose with their original folder names.

It is made by [Bluewind Solution Co., Ltd.](https://www.bluewindsolution.com) and is free for anyone to use.

## Downloads

Open the [Releases page](https://github.com/bluewind-solution/PENGUIN_RECOVER_PROD/releases/latest) and download the file for your computer from the **Assets** list.

| Your computer | Download | Needs |
|---|---|---|
| **Windows** 10 or 11, 64-bit | `PenguinRecover_Setup_1.0.0.exe` | .NET 10 Desktop Runtime (setup helps you get it) |
| **Mac with Apple silicon** (M1, M2, M3 and newer) | `PenguinRecover_1.0.0_macOS_AppleSilicon.zip` | macOS 13 Ventura or newer |
| **Mac with an Intel processor** | `PenguinRecover_1.0.0_macOS_Intel.zip` | macOS 13 Ventura or newer |

All three versions look the same and work the same way. Each release lists a SHA-256 checksum for every file so you can check your download (see [Check your download](#check-your-download)).

**Important: install on a different drive than the one you want to recover from.** Installing or saving anything to the drive that lost files can overwrite the deleted data for good.

### Which Mac do I have?

Click the Apple menu, then **About This Mac**.

- **Chip: Apple M1, M2, M3** (or newer) means Apple silicon. Download the Apple silicon version.
- **Processor: Intel** means an Intel Mac. Download the Intel version.

The Intel version also runs on Apple silicon through Rosetta, but the Apple silicon version is the better choice there.

## Install on Windows

1. Download `PenguinRecover_Setup_1.0.0.exe` and run it.
2. Follow the setup. Penguin Recover is installed to `C:\Program Files\Penguin Recover`, and shortcuts are added to the Start Menu and the Desktop.
3. To remove it later, open **Settings > Apps > Installed apps**, find Penguin Recover and choose **Uninstall**.

**.NET 10 Desktop Runtime.** Most PCs do not have it yet. If it is missing, the setup tells you and offers a download link. Install the runtime, then run the setup again. Direct link: [Download .NET 10 Desktop Runtime](https://aka.ms/dotnet/10.0/windowsdesktop-runtime-win-x64.exe) (about 60 MB, from Microsoft).

**"Windows protected your PC" warning.** The installer is not code-signed yet, so Windows SmartScreen may show a blue window with "Unknown publisher". This is expected for unsigned software. Click **More info**, then **Run anyway**.

## Install on Mac

No extra software is needed. The Mac versions already include everything they need.

1. Download the zip for your Mac and double-click it to unpack it. You get `Penguin Recover (Apple silicon).app` or `Penguin Recover (Intel).app`.
2. Drag the app into your **Applications** folder.
3. **First start:** the app is not notarized by Apple yet, so macOS blocks a normal double-click. Right-click (or Control-click) the app, choose **Open**, then click **Open** again in the window that appears. You only need to do this once.
4. On macOS 15 (Sequoia) and newer, the **Open** button may not appear. In that case, try to open the app once, then go to **System Settings > Privacy & Security**, scroll down, click **Open Anyway** next to Penguin Recover and confirm.
5. To remove it later, drag the app from Applications to the Trash.

### Permissions on Mac

Reading a disk directly needs administrator permission on a Mac.

1. Click **Restart as administrator** in the app and enter your Mac password when asked.
2. If macOS still blocks the disk, open **System Settings > Privacy & Security > Full Disk Access**, switch on Penguin Recover, then restart the app.
3. You can also start the app from Terminal with `sudo`:

```bash
sudo "/Applications/Penguin Recover (Apple silicon).app/Contents/MacOS/PENGUIN_RECOVER_OSX"
```

Use `Penguin Recover (Intel).app` in the path for the Intel version. Trash mode works without administrator permission.

## Check your download

Each release lists the SHA-256 checksum of every file. To see the checksum of your file:

Windows (PowerShell):

```powershell
Get-FileHash .\PenguinRecover_Setup_1.0.0.exe -Algorithm SHA256
```

Mac (Terminal):

```bash
shasum -a 256 PenguinRecover_1.0.0_macOS_AppleSilicon.zip
```

If the result matches the checksum in the release notes, the file is the original.

## How to recover files

1. **Pick the source disk.** Every disk with a file system is listed with its name, size and used space.
2. **Pick a recovery mode** (see below).
3. **Choose file types** (optional). Use the icon buttons for Images, Documents, Videos, Audio, Archives and Other, or type your own extensions. The filter is applied while scanning, so a Deep scan only searches for the types you chose.
4. **Click Scan.** Results appear live in the list. You can cancel at any time.
5. **Review the results.** Search by name or folder, sort by any column, and preview images and text files.
6. **Select the files and click Recover.** Choose a folder on a **different disk** than the one you are recovering from.

### Recovery modes

| Mode | What it does | Best for |
|---|---|---|
| **Quick scan** | Reads the file system and lists deleted files with their name, folder, size and date. Works on NTFS, FAT32 and exFAT. | Files deleted recently, when you want names and folders back. |
| **Deep scan** | Searches the free space for file signatures. Works even after a format, but original names and folders are lost. Finds JPG, PNG, GIF, BMP, WEBP, PDF, DOCX, XLSX, PPTX, ZIP, 7Z, MP4, MOV, WAV and AVI files. | Formatted drives, or when Quick scan finds nothing. |
| **Recycle Bin** (Windows) or **Trash** (Mac) | Lists files that are still in the Recycle Bin or Trash and restores them. | Files you deleted normally and did not yet empty. |

### Recovery chance

Each file shows a recovery chance, based on how much of the file's space is still free (not reused by other data):

- **High**: all or nearly all of the file is still there.
- **Partial**: some of the file was overwritten. It may open damaged.
- **Lost**: the file's space was reused. These are hidden by default.

## Features

- Three modes: Quick scan, Deep scan, Recycle Bin or Trash
- File type filter with category buttons and custom extensions
- Recovery chance for every file (colour and text, not colour only)
- Search, sortable columns, select all, selection size summary
- Preview of images and text files before you recover
- Live progress, live results, cancel at any time
- Keeps the original folder structure, avoids name clashes, restores the modified date, and removes half-written files if something fails
- Warns you before saving to the same disk you are recovering from
- Same clean light interface on Windows and Mac

## Administrator permission

Penguin Recover starts with normal user rights, so it always opens. Reading a disk directly needs administrator permission. Without it, a banner appears and explains what to do, with a **Restart as administrator** button. On Windows the system asks you to confirm. On Mac you enter your password (see [Permissions on Mac](#permissions-on-mac)). Recycle Bin and Trash modes work without administrator permission.

## Is it safe?

- **Read-only.** Penguin Recover only reads from the source disk. It never writes to it, repairs it or formats it.
- **Safe saving.** If you pick a destination on the same disk, a warning window explains the risk. You must confirm before it continues, and "Choose another folder" is the default button.
- **Private.** The app works on your computer. It does not upload your files.

## How it works

1. It reads the disk's allocation map (NTFS `$Bitmap`, exFAT allocation bitmap, FAT32 table) to know which space is free.
2. **Quick scan** walks the file system records (NTFS Master File Table, FAT32 and exFAT directory entries), rebuilds file names and folder paths, and reads size and date.
3. **Deep scan** visits only free space, detects a known file header, measures the file from its own structure (for example JPEG segments, PNG chunks, ZIP directory, MP4 boxes) and skips past it.
4. **Recover** copies the file's data to your chosen folder in 1 MB blocks.

## Limits

No recovery tool can promise to get every file back.

- **SSDs with TRIM:** deleted data is often erased by the drive soon after deletion. Nothing can recover it.
- **Overwritten data:** if new files were saved after deletion, the old data may be gone or damaged.
- **FAT32 and exFAT:** deleted files are assumed to be stored in one piece. Fragmented files may come back damaged.
- **NTFS:** compressed files, encrypted files, alternate data streams and files with MFT attribute lists are skipped.
- **Windows:** unmounted or RAW partitions without a drive letter are not listed.
- **Mac:** Quick scan does not support APFS volumes (the default Mac format) or FileVault-encrypted volumes. Encrypted data cannot be read. HFS+ volumes can only be searched with Deep scan. Trash mode works on any mounted volume.
- **Mac testing:** the Mac versions are new and have had less real-world testing than the Windows version.

## Tips for the best result

- Stop using the affected drive right away.
- Do not install anything on it and do not save recovered files to it.
- Try Quick scan first. Use Deep scan if Quick scan does not find your files.
- Recover to a different drive, such as a USB drive or a second internal disk.

## About

Penguin Recover is made by **Bluewind Solution Co., Ltd.** Software engineering and IT consulting in Thailand since 2012.
*We are the wind beneath your wings.*

Website: [www.bluewindsolution.com](https://www.bluewindsolution.com)

## License and disclaimer

Copyright © 2026 Bluewind Solution Co., Ltd. All rights reserved.

Penguin Recover is free to use. It is provided "as is", without warranty of any kind. Data recovery can never be guaranteed, so always keep backups of important files.
