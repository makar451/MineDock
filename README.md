# MineDock

MineDock is a Windows desktop app for managing local Minecraft Java Edition servers. Its interface is in Ukrainian.

## What it does

- Organizes local servers and imports modpacks from local CurseForge profiles.
- Starts and stops server processes, displays the console and manages backups.
- Previews changes to Minecraft, the loader and installed mods before creating a separate test copy.
- Checks for required libraries, reports conflicts and verifies downloaded files against published checksums.

## How the optional CurseForge integration works

A server owner can request a catalog search or a compatibility check. The proposed integration uses file fingerprints to identify installed mods and requests release metadata for the selected Minecraft version and loader. The preview shows the required dependencies before the owner approves installation.

MineDock uses provider download links, observes author distribution restrictions and links to the original projects. It does not operate a mod mirror. The local app protects the API key using Windows encryption. Modrinth is also supported.

## About this repository

This repository hosts the project website and documentation. The desktop application's source code is private. The site is a static HTML page with an embedded logo and no analytics.

MineDock is independent of Mojang, Microsoft, CurseForge and Modrinth.
