In testing, LizTerm 0.6.1 once failed to start after its installer ran over an earlier version on Windows. The
installer finished without an error, but LizTerm didn't open and showed no error. It has happened once so far and may
not happen to you. The cause isn't known yet; it is tracked in
[issue #129](https://github.com/coffeemuse/LizTerm/issues/129).

## Fix: uninstall, then install again

1. Close LizTerm if it's running.
2. Optional: back up your profiles and preferences by copying the `%APPDATA%\LizTerm` folder somewhere safe. They
   live outside the install folder, but a backup costs nothing.
3. Uninstall LizTerm: **Settings > Apps > Installed apps**, find **LizTerm**, then **...** > **Uninstall**.
4. Run the new installer from the
   [Releases page](https://github.com/coffeemuse/LizTerm/releases/latest).

## Avoiding it

- Uninstall the earlier version before you install a new one.
- Or use the ZIP archive (`LizTerm-win-x64-<version>.zip` or `LizTerm-win-arm64-<version>.zip`) instead. It
  doesn't use the installer: unpack it and run `LizTerm.App.exe`.

## If this happens to you

Please comment on [issue #129](https://github.com/coffeemuse/LizTerm/issues/129) with:

- the version you upgraded from, and whether it was x64 or ARM64
- what happened when you tried to start LizTerm: nothing at all, a window that flashed, or an error message
- whether the earlier version was still running while the installer ran
- any `.NET Runtime` or `Application Error` entries from that time in Event Viewer, under
  **Windows Logs > Application**
