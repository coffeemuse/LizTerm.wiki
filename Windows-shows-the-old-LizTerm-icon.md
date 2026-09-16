LizTerm 0.6.1 has a new app icon: Liz on a green 3270 screen. After upgrading, Windows may keep showing the old icon
on the taskbar, the Start menu, desktop shortcuts or in File Explorer. The new build no longer contains the old icon.
Windows is showing a copy it saved in its own icon cache.

## Fix: clear the Windows icon cache

1. Save your work. The taskbar and any open File Explorer windows disappear for a few seconds and then come back.
2. Open **Windows PowerShell**. It doesn't need to run as administrator, because the cache is in your own profile.
3. Paste this and press Enter:

```powershell
Stop-Process -Name explorer -Force
Remove-Item "$env:LOCALAPPDATA\IconCache.db" -Force
Remove-Item "$env:LOCALAPPDATA\Microsoft\Windows\Explorer\iconcache*" -Force
Start-Process explorer
```

What it does:

- stops File Explorer, which also runs the taskbar and desktop
- deletes the icon cache files
- starts File Explorer again, and Windows rebuilds the cache from the icons that are really installed

If PowerShell says a file is in use, or that `IconCache.db` can't be found, you can ignore it. Check whether the new
icon shows up. If it doesn't, restart Windows and look again.

## If it still shows the old icon

- **Pinned to the taskbar:** unpin LizTerm and pin it again.
- **Desktop shortcut:** delete the shortcut and make a new one.

If none of this helps, please [open an issue](https://github.com/coffeemuse/LizTerm/issues) and say where you still
see the old icon.
