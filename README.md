# GaMa87 Scoop bucket

[![Tests](https://github.com/GaMa87/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/GaMa87/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/GaMa87/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/GaMa87/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [Gall](https://github.com/GaMa87/gall), a keyboard-first file manager.

## Install

```pwsh
scoop bucket add gama87 https://github.com/GaMa87/scoop-bucket
scoop install gama87/gall
```

## Packages

| Package | Description |
| --- | --- |
| [`gall`](bucket/gall.json) | Keyboard-first file manager (Windows x64 portable build) |

Gall needs the Microsoft Edge WebView2 Runtime, which is included in Windows 10 and 11.

## Update

```pwsh
scoop update
scoop update gall
```

The Excavator workflow checks for new stable releases every four hours and updates the manifests.

## Settings and portable mode

Settings and data are kept in `%APPDATA%\gall` and survive updates.

For portable mode, create an empty file named `portable` in the persist folder and reinstall.
Data then lives in `UserData` inside that folder. Existing data in `%APPDATA%\gall` is not moved.

```pwsh
$root = if ($env:SCOOP) { $env:SCOOP } else { "$HOME\scoop" }
New-Item "$root\persist\gall\portable" -ItemType File -Force
scoop uninstall gall
scoop install gama87/gall
```

## Uninstall

```pwsh
scoop uninstall gall
```

Add `--purge` to also delete the persist folder. `%APPDATA%\gall` is not removed.

## Problems

Report problems with the app in [GaMa87/gall](https://github.com/GaMa87/gall/issues), and problems with
installing or updating through Scoop in [this repository](https://github.com/GaMa87/scoop-bucket/issues).

## License

The files in this bucket are released under the [Unlicense](LICENSE). Gall itself is
[MIT licensed](https://github.com/GaMa87/gall/blob/main/LICENSE).
