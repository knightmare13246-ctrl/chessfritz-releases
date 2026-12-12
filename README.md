# ChessFritz

A desktop chess workstation for Windows: analysis with Stockfish and Maia, game review, studies, databases, puzzles and training.

## Download

Get the latest installer from the [Releases page](../../releases/latest): `ChessFritz_<version>_x64-setup.exe`.

- Windows 10 or 11, 64-bit
- About 1.1 GB to download, more once installed (engines, neural nets and a private browser runtime are included, so nothing else needs installing)
- Installs for your user only; no administrator rights needed

## Updates

After installing, ChessFritz checks for updates by itself. When a new version is out, an **Update** button appears in the sidebar. An update downloads only the parts that changed, usually a few MB, and you can switch automatic checks off in Settings → Updates.

## Checking the download

Each release lists the installer's SHA-256 checksum. In PowerShell:

```powershell
Get-FileHash .\ChessFritz_0.1.6_x64-setup.exe
```

## Third-party components

The installer bundles third-party engines, networks and voices under their own licences; see `bundle/NOTICE.txt` in the installed folder.
