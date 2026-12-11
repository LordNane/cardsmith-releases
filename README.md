# Cardsmith

A Windows app for making custom Magic-style cards, printing them, and playing with them in Tabletop Simulator.

**Made by LordNane. Proprietary software: © 2026 LordNane, all rights reserved.** This repository holds only the installers. See [LICENSE](LICENSE) for what you may and may not do.

## Install

1. Open **[Releases](../../releases/latest)** and download `Cardsmith-Setup-<version>.exe`.
2. Run it. Windows may say **"Windows protected your PC"**, because the app isn't code-signed. Click **More info → Run anyway**.
3. Accept the license, choose where to install, and finish. A Cardsmith shortcut goes on your desktop.

## Updates

Nothing to do. Each time Cardsmith starts, it checks for a new version and downloads it in the background. When it's ready, you'll see **"Cardsmith x.y.z is ready"**:
- **Restart now** updates right away;
- **Later** updates the next time you close Cardsmith.

## Fonts and frames (the data pack)

The card fonts and frame styles aren't in the installer. LordNane sends them to you separately as `Cardsmith-data-pack.zip`. To add them:

1. Start Cardsmith, open **Settings** and note the **Data folder** (usually `D:\Cardsmith`, or `Documents\Cardsmith` if you have no D: drive).
2. Close Cardsmith.
3. Unzip the pack into that folder, so it holds the `fonts`, `frame-packs` and `templates` folders.
4. Start Cardsmith again.

Don't share the data pack: it's for your personal decks only.

## Tabletop Simulator

**Tabletop Sim** (in the top bar) turns a project into a deck you can spawn from TTS's **Saved Objects**.

**Upload images for online play** puts the card images on your own GitHub account, so the other players can see them. It needs **Git** and the **GitHub CLI**, once:

1. Open a terminal (Windows key, type `cmd`, Enter) and run `winget install Git.Git`, then `winget install GitHub.cli`.
2. Close the terminal, open a new one and run `gh auth login`. Pick GitHub.com, HTTPS, and log in with a web browser.
3. Restart Cardsmith.

The first upload makes a public repo `<your GitHub name>/cardsmith-tts` on your account for the images. If you only play on your own PC, untick the switch instead.

## Problems

Send LordNane the crash log: `%APPDATA%\Cardsmith\logs\cardsmith.log` (paste that into File Explorer's address bar).
