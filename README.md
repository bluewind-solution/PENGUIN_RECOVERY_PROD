<p align="center">
  <img src="icon.png" alt="Penguin Recover" width="128" height="128">
</p>

<h1 align="center">Penguin Recover</h1>

<p align="center">
  Free file recovery for Windows. Bring back deleted files from hard drives, SSDs, USB drives and memory cards.
</p>

<p align="center">
  <a href="https://github.com/bluewind-solution/PENGUIN_RECOVER_PROD/releases/latest"><strong>Download the latest version</strong></a>
</p>

---

## What is Penguin Recover?

Penguin Recover is a free desktop tool that finds files you deleted by mistake and saves them back to your computer. It reads your disk directly, shows you what it found, lets you preview images and text files, and recovers the ones you choose with their original folder names.

It is made by [Bluewind Solution Co., Ltd.](https://www.bluewindsolution.com) and is free for anyone to use.

## Download and install

1. Open the [Releases page](https://github.com/bluewind-solution/PENGUIN_RECOVER_PROD/releases/latest).
2. Under **Assets**, download `PenguinRecover_Setup_1.0.0.exe`.
3. Run the file and follow the setup. Penguin Recover is installed to `C:\Program Files\Penguin Recover`, and shortcuts are added to the Start Menu and the Desktop.
4. To remove it later, open **Settings > Apps > Installed apps**, find Penguin Recover and choose **Uninstall**.

**Important: install on a different drive than the one you want to recover from.** Installing or saving anything to the drive that lost files can overwrite the deleted data for good.

### Requirements

- Windows 10 or Windows 11, 64-bit
- .NET 10 Desktop Runtime (x64). Most PCs do not have it yet. If it is missing, the setup tells you and offers a download link. Install the runtime, then run the setup again. Direct link: [Download .NET 10 Desktop Runtime](https://aka.ms/dotnet/10.0/windowsdesktop-runtime-win-x64.exe) (about 60 MB, from Microsoft).

### "Windows protected your PC" warning

The installer is not code-signed yet, so Windows SmartScreen may show a blue "Windows protected your PC" window with "Unknown publisher". This is expected for unsigned software. To continue, click **More info**, then **Run anyway**.

You can check that your download is the original file. The SHA-256 checksum of `PenguinRecover_Setup_1.0.0.exe` is:

```
AAE7D0305F70DF273B1B7FEE66D7F217E6687251788EA1F0A39D535441547D58
```

To see the checksum of your file, run this in PowerShell:

```powershell
Get-FileHash .\PenguinRecover_Setup_1.0.0.exe -Algorithm SHA256
```

## How to recover files

1. **Pick the source disk.** Every disk with a drive letter is listed with its file system, size and used space.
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
| **Recycle Bin** | Lists files still in the Recycle Bin and restores them. | Files you deleted normally and did not yet empty. |

### Recovery chance

Each file shows a recovery chance, based on how much of the file's space is still free (not reused by other data):

- **High**: all or nearly all of the file is still there.
- **Partial**: some of the file was overwritten. It may open damaged.
- **Lost**: the file's space was reused. These are hidden by default.

## Features

- Three modes: Quick scan, Deep scan, Recycle Bin
- File type filter with category buttons and custom extensions
- Recovery chance for every file (colour and text, not colour only)
- Search, sortable columns, select all, selection size summary
- Preview of images and text files before you recover
- Live progress, live results, cancel at any time
- Keeps the original folder structure, avoids name clashes, restores the modified date, and removes half-written files if something fails
- Warns you before saving to the same disk you are recovering from
- Clean light interface that works with keyboard and screen readers

## Administrator permission

Penguin Recover starts with normal user rights, so it always opens. Reading a disk directly needs administrator permission. Without it, an amber banner appears under the title bar. Click the banner (or start a disk scan) and a help window explains what to do, with a **Restart as administrator** button. Windows will ask you to confirm. Recycle Bin mode works without administrator permission.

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
- **Drives without a drive letter:** unmounted or RAW partitions are not listed.

## Tips for the best result

- Stop using the affected drive right away.
- Do not install anything on it and do not save recovered files to it.
- Try Quick scan first. Use Deep scan if Quick scan does not find your files.
- Recover to a different drive, such as a USB drive or a second internal disk.

## Platform

This release is for Windows only.

## About

Penguin Recover is made by **Bluewind Solution Co., Ltd.** Software engineering and IT consulting in Thailand since 2012.
*We are the wind beneath your wings.*

Website: [www.bluewindsolution.com](https://www.bluewindsolution.com)

## License and disclaimer

Copyright © 2026 Bluewind Solution Co., Ltd. All rights reserved.

Penguin Recover is free to use. It is provided "as is", without warranty of any kind. Data recovery can never be guaranteed, so always keep backups of important files.
