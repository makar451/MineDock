# MineDock 0.6.3

MineDock is a Windows x64 app for local Minecraft Java Edition servers. The app and website are available in Ukrainian, English and Polish.

[Project website](https://makar451.github.io/MineDock/) · [Release notes](https://github.com/makar451/MineDock/releases/tag/v0.6.3)

## Download for Windows

- [Windows installer](https://github.com/makar451/MineDock/releases/download/v0.6.3/MineDock-Setup-0.6.3.exe) installs MineDock and adds a shortcut.
- [Portable ZIP](https://github.com/makar451/MineDock/releases/download/v0.6.3/MineDock-Portable-0.6.3-x64.zip) contains the app. Extract the entire archive before opening `MineDock.exe`.
- [SHA-256 checksums](https://github.com/makar451/MineDock/releases/download/v0.6.3/SHA256SUMS-0.6.3.txt) let you check a download against the published release.

This build has no publisher signature. Windows may display a warning. Check that your download came from this repository's release. From your Downloads folder in PowerShell, calculate its SHA-256 and compare the result with the corresponding entry in the checksum file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\MineDock-Setup-0.6.3.exe
```

## New in 0.6.3

Open the [MineDock trash](https://makar451.github.io/MineDock/guide.html#trash) and choose **Delete permanently** next to a server. Check its original path and date, then enter its exact name to confirm. Deleting the folder permanently removes the worlds, mods, settings and backups inside it. Separate backups are preserved. If the folder is already gone, only the entry is removed.

## Update MineDock

**On 0.6.1 or earlier?** Upgrade manually once. Save changes, stop your servers, wait for active tasks to finish and close MineDock. Run the installer or extract the portable ZIP into a separate folder. Stay on the same Windows account and leave your server folders in place to keep your library and settings.

Starting with 0.6.2, MineDock checks GitHub for stable releases when it opens and every 6 hours while running. When an update is available, stop your servers and let active tasks finish, then choose **Update & restart**. You can also choose **Later**. Open **Settings → MineDock updates** to check manually or disable automatic checks and notifications.

MineDock verifies the signed update metadata and the SHA-256 checksum of the portable ZIP used to update both editions. For manual installs, choose either the EXE or ZIP. You do not need to download the JSON file. The Windows installer has no Authenticode signature.

[Read the update instructions](https://makar451.github.io/MineDock/guide.html#updates)

## Get started

[Read the guide in Ukrainian, English or Polish](https://makar451.github.io/MineDock/guide.html). The app also includes an offline **Guide**.

Each new profile starts with an empty server library, a blank external address and no preset list of ports. The game port is selected locally when needed. The first server defaults to local access. Updating an existing profile preserves the user’s own library and network preferences. No worlds, server packs or API keys from the publisher are included.

1. Choose local folders for servers and backups. Add an existing server, import a local CurseForge profile or create a new server. A compatible version of Java is required.
2. Use the library to manage server processes, read console output and copy the active connection address. Friends connecting over the internet need access to the game port.
3. Back up your world before changing its game version or mods. Use a separate test copy to review changes, try a loader update and check that players can join.
4. With Chunky installed, generate terrain in advance. After stopping the server, export the surface map as JourneyMap 6 daytime tiles or browse the map offline.

## Catalogs and local data

The app asks before checking installed file fingerprints against Modrinth and optionally CurseForge. Review the listed dependencies and versions before installation. Some mods require manual downloads. Catalog metadata alone cannot guarantee a successful server launch. Downloads use provider links and respect author distribution restrictions.

This repository hosts the static website, documentation and release downloads. The desktop application's source code is private. The website has no analytics or third-party scripts. It uses the browser’s language preferences and saves an explicit language choice locally. The artwork and Manrope font are embedded in `index.html`, along with the font's SIL Open Font License.

MineDock is an independent project unaffiliated with Mojang, Microsoft, Modrinth or CurseForge.
