<p align="center">
  <img src="docs/images/banner.jpg" alt="GizmoBackup: simple Linux data protection" width="100%">
  <img src="docs/images/banner-windows.jpg" alt="GizmoBackup: simple Windows data protection" width="100%">
</p>

<p align="center">
  Scheduled backups for Windows and Linux, with a window, a tray icon and point-in-time restore.
</p>

<p align="center">
  <a href="https://github.com/dtylerb/gizmobackup/releases/latest"><img src="https://img.shields.io/github/v/release/dtylerb/gizmobackup?label=latest%20release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Linux%20Mint%2021%20%7C%2022-87CF3E" alt="Linux Mint 21 and 22">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4" alt="Windows 10 and 11">
</p>

<p align="center">
  <b><a href="https://github.com/dtylerb/gizmobackup/releases/latest">Download for Windows or Linux</a></b>
</p>

## What it does

- **Jobs.** Make as many as you like, each with its own files and folders, exclusions, schedule and destinations.
- **Several destinations per job.** Local folders, USB drives or network shares. Each is backed up to separately, so one being unavailable doesn't stop the others.
- **Choose how each destination stores it:**
  - plain folders you can browse in any file manager
  - ZIP archives, optionally split into fixed-size pieces (handy for FAT32 drives)
  - incremental: one full copy, then only what changed
- **Retention.** Keep the number of restore points you want; older ones are removed or merged automatically.
- **Schedules.** Hourly, every few hours, a custom interval, daily, weekly, monthly, or only when you click *Back Up Now*.
- **Runs in the background.** A system service does the work, so backups don't depend on the window being open. The tray icon shows what it's doing.

The screenshots below are from Linux. The Windows version has the same interface.

## Restoring

Slide to the date you want, tick files or whole folders, and put them back where they were or somewhere else. You can search by name, see what changed between restore points, and open a backup from another computer or a deleted job. By default an existing file is never overwritten.

<p align="center">
  <img src="docs/images/restore-window.png" alt="The Restore window, with a timeline of restore points and a file tree" width="640">
</p>

## Setting up a backup

<p align="center">
  <img src="docs/images/main-window.png" alt="The main window, showing a job's folders and destinations" width="590">
</p>

1. Add the files and folders you want to protect.
2. Add one or more destinations, and adjust each one under *Destination Settings*.
3. Pick a time on the *Schedule* tab.
4. Click **Save Settings**.

## Install on Windows

**You need:** Windows 10 (version 1809 or later) or Windows 11, 64-bit. There is nothing else to install first.

Download `GizmoBackup-Setup-<version>.exe` from the [latest release](https://github.com/dtylerb/gizmobackup/releases/latest) and run it. The installer is not code-signed, so Windows may say it protected your PC or that the publisher is unknown. If you downloaded it from this page, choose *More info*, then *Run anyway*.

To upgrade, run the newer installer over the old one. To remove it, use *Settings > Apps*. It asks whether to delete your settings and logs, and your backups are never touched.

Good to know on Windows:

- **Open files** are read from a Volume Shadow Copy, so files in use can usually still be backed up.
- **Network shares** (`\\server\share`) can have their own username and password, which the backup service uses to connect.
- **Not backed up:** file owners, permissions (ACLs) and alternate data streams.
- **Online-only cloud files** (not downloaded to this computer) are skipped.

## Install on Linux

**You need:** Linux Mint 21 or 22 (other recent Debian or Ubuntu based systems should work), 64-bit x86, Python 3.10 or later and glibc 2.34 or later.

Download the `.deb` from the [latest release](https://github.com/dtylerb/gizmobackup/releases/latest), then either open it with your software installer or run this in the folder you saved it to:

```bash
sudo apt install ./gizmobackup_*_amd64.deb
```

Then open **GizmoBackup** from the application menu. To upgrade, install the newer `.deb` the same way.

To remove it (your backups are never touched):

```bash
sudo apt remove gizmobackup    # keeps your settings
sudo apt purge gizmobackup     # removes settings and logs too
```

> **GNOME users:** GNOME Shell needs the *AppIndicator and KStatusNotifierItem Support* extension to show tray icons. Everything else works without it.

## Your files stay readable

Backups are ordinary folders and ZIP files, so you can get at them without GizmoBackup. ZIPs open with common archive tools (a split archive needs something like 7-Zip). An incremental backup is spread over a full copy plus later changes, so the Restore window is the easy way to put one back together.

## Problems and ideas

Please [open an issue](https://github.com/dtylerb/gizmobackup/issues). For a failed backup, include the relevant lines from the *Logs* tab, after removing anything private.

---

<p align="center"><sub>GizmoBackup is made in spare time. If it's useful to you, you can <a href="https://ko-fi.com/tyler_bitwise">support it on Ko-fi</a>.</sub></p>
