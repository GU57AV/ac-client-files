# Asheron's Call client files

The two files an Asheron's Call client install for ACEmulator servers needs, kept as release downloads so
installs don't depend on the Wayback Machine and archive.org staying reachable. Used by
[ac-client-setup](https://github.com/GU57AV/ac-client-setup) (its script tries these first and the original
sources second, and checks the same SHA-256 either way).

**Downloads:** [release `files-2026-11`](https://github.com/GU57AV/ac-client-files/releases/tag/files-2026-11)

| File | Size | SHA-256 | What, where it comes from |
|---|---|---|---|
| `ac1install.exe` | 598,884,909 bytes | `251de0067f9599a2a566cf7b218b2cb9163292b571bd48050cc6b754f61eefc7` | Turbine's original Asheron's Call installer (InstallShield, 2004). Turbine's URL `content.turbine.com/sites/clientdl/ac1/ac1install.exe` is gone; this is the Wayback Machine copy (captures 2014-2024 are identical) that the community guides (emulator.ac, ACCPP) link to |
| `ac-updates.zip` | 507,898,112 bytes | `66e90236326c8713be014b4cd5b0bf7ac7331970d0d3e9a2552c2e78f92ed3d6` | End-of-retail client files (`acclient.exe`, `client_portal.dat` 926,941,184 bytes, `client_cell_1.dat` 348,127,232 bytes, `client_local_English.dat`). archive.org item `ac-updates`, byte-identical (MD5 `968e92e9325ed19d7a9188734dfae090`) to the MEGA file the community guides link to |

Check a download: `Get-FileHash <file>` (PowerShell) or `sha256sum <file>`.

## Use

1. Run `ac1install.exe`, keep the default folder `C:\Turbine\Asheron's Call`, don't launch or update the game.
2. Move `acclient.exe`, `client_cell_1.dat`, `client_local_English.dat`, `client_portal.dat` out of that folder
   (backup), then copy the four files from `ac-updates.zip` in.

Or let [ac-client-setup](https://github.com/GU57AV/ac-client-setup) do it, including Decal, ThwargLauncher and
the plugins.

## Copyright

Asheron's Call and its client files are © Warner Bros. Entertainment (originally Turbine). These are the
unmodified files as preserved by the community for use with private, non-commercial emulator servers. This repo
claims no rights to them and is not affiliated with Warner Bros. or Turbine. The GPL-3.0 [LICENSE](LICENSE) covers only
this repo's own text (this README), not the release files. If you hold the rights and want them
removed, open an issue.
