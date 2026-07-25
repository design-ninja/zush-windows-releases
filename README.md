# Zush for Windows — downloads

Public download artifacts for **[Zush](https://zushapp.com)**, an AI file renamer and batch rename
tool for Windows that renames files by what they contain.

This repository holds release binaries only. It exists so that package managers have a stable,
anonymously downloadable URL for every version.

## Install

**winget**

```powershell
winget install Lirikpro.Zush
```

`winget install zush` works too. If winget offers both this package and the Microsoft Store
listing, pick the source explicitly: `winget install zush --source winget`.

**Scoop**

```powershell
scoop bucket add zush https://github.com/design-ninja/scoop-zush
scoop install zush
```

**Microsoft Store**

Zush is also published on the Microsoft Store, where it is signed by Microsoft and updates
automatically: <https://apps.microsoft.com/search?query=zush>

**Manual download**

Grab `zush-<version>-win-x64.zip` or `zush-<version>-win-arm64.zip` from
[Releases](https://github.com/design-ninja/zush-windows-releases/releases), unzip anywhere, and run
`Zush.Windows.App.exe`.

## About these archives

- Portable and self-contained — no installer, no separate .NET runtime required.
- Windows 10 version 2004 (build 19041) or newer.
- x64 and arm64 builds are published for every version.
- The archives are **not code-signed**, so Windows may show "Publisher: unknown" on first run.
  The Microsoft Store build is signed by Microsoft if you prefer that.
- Settings and logs live in `%LOCALAPPDATA%\Zush`.

## Links

- Website — <https://zushapp.com>
- Changelog — <https://zushapp.com/changelog/windows>
- Feature requests — <https://zush.canny.io>
- Support — support@zushapp.com
- Privacy policy — <https://zushapp.com/privacy-policy>
- Terms of service — <https://zushapp.com/terms-of-service>

Zush is proprietary software. © 2026 lirik. All rights reserved.
