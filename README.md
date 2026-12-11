<div align="center">

# ⚔️ AUTREX

**The all-in-one companion app for League of Legends**

[![Website](https://img.shields.io/badge/🌐_Website-autrex.app-C89B3C?style=for-the-badge&labelColor=010A13)](https://autrex.app)
[![Download](https://img.shields.io/github/v/release/Spryzenweb/Autrex?style=for-the-badge&label=Latest&color=0AC8B9&labelColor=010A13)](https://github.com/Spryzenweb/Autrex/releases/latest)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=010A13)](https://discord.com/invite/9pRAkEmu5e)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-0AC8B9?style=for-the-badge&labelColor=010A13)](https://github.com/Spryzenweb/Autrex/releases/latest)

> Skin changer, a library of 3,000+ mods, in-client features, clips, a community blacklist and remote control from your phone, in one app.
> **The skin changer is back on Windows** with a new method that writes skins into the game's own files and touches nothing else.

</div>

---

## ✨ What's new

- **Skin changer on Windows (4.0.23+):** skins, chromas, custom skins, maps, fonts and party mods work again, with nothing else to install. LTK Manager is no longer needed.
- **Classic map:** keep the classic Summoner's Rift look during map events.
- **Clips:** choose which moments become clips. New moments: outplays, solo kills and teamfights, with tags like *outnumbered*, *low HP* and *ace*.
- **Rounded window corners** on Windows 11.

Full notes for every version are on the [releases page](https://github.com/Spryzenweb/Autrex/releases).

---

## ⚡ Features

| Feature | What it does |
|---|---|
| 👗 **Skin Changer** | Every champion, skin, chroma and form in a locker-style screen with a big preview. One click to equip. |
| 📦 **Mod Library** | 3,000+ custom skins and mods, browsable by category and champion. Add your own `.fantome`, `.zip` or `.modpkg` mods too. |
| 🗺️ **Classic Map** | Summoner's Rift without the event theme, applied with your skin. |
| 🎉 **Party Mode** | Share skins with friends who use Autrex, with a party code or automatically in your lobby: each of you sees the other's skins. |
| 🎨 **Autrex Client** | Inside the League client: pick any skin from the normal champ select screen, auto accept, auto pick/ban, a quick dodge button, a names card with every player's rank and recent games, builds and the tier list. Client themes with a theme studio. |
| 📊 **Live Game Screen** | All 10 players' ranks, win rates and champion stats, as a window or a transparent overlay. |
| 🧠 **Smart Builds** | Runes, spells and items for your actual lane matchup, applied in one click. |
| 🚫 **Community Blacklist** | Flag toxic players, inters and scammers. If one lands on your team again, Autrex warns you in champ select. |
| 🎬 **Clips** | Automatic match recording with highlight moments, a built-in clip player and shareable clip pages. |
| 📱 **Remote Control** | From your phone at `autrex.app/remote`: queue up, accept, ban, pick and set runes without sitting at your PC. |
| 👥 **Account Manager** | Saved accounts, rank emblems and quick sign-in. |
| 🧰 **Tools** | Loot manager, bulk champion purchase, profile and badge settings, client settings editor. |

---

## 🛡️ How the skin changer works

**Windows:** just before your match starts, Autrex writes your skins into the game's own WAD files. Each archive keeps the game's original header and table of contents byte for byte, and nothing is loaded into the game's process. The original files are stored first and put back as soon as the game closes; if Autrex was closed early, they are restored the next time it opens.

**macOS:** Autrex builds an overlay with the selected skins and runs the patcher next to the game. macOS asks for your password once per session, for the patcher only.

Skins come from the community **LeagueSkins** library and are checked against its hashes. Champion data comes from **CommunityDragon**.

> Custom mods have to fit in the game's own files. A very large mod, or many mods at once, may not apply in full. Choose your skins a few seconds before champ select ends: a change in the last moments may only apply from the next game.

---

## 🧊 Autrex Mini (open source)

Want only the skin changer, and to read exactly how it works? **[Autrex Mini](https://github.com/Spryzenweb/autrex-mini)** is a small, MIT-licensed Windows app that does just that, as an installer or a single portable `.exe`. Use it, change it and publish it again however you like.

---

## 🚀 Download and install

**[⬇ Download the latest version](https://github.com/Spryzenweb/Autrex/releases/latest)**

| Platform | File |
|---|---|
| 🪟 Windows 10 / 11 | `Autrex-<version>-setup.exe` |
| 🍎 macOS Apple Silicon (M1–M4) | `Autrex-<version>-arm64.dmg` |
| 🍎 macOS Intel | `Autrex-<version>-x64.dmg` |

1. Download the file for your platform and install it.
2. Open Autrex and sign in with your Autrex account (create one at [autrex.app](https://autrex.app)).
3. Open the League of Legends client. Autrex connects by itself.

Updates install themselves: restart Autrex when a new version is out. Coming from 3.x? It updates itself to 4.x.

### Account, Premium and Discord

Autrex is free to use. Some features, such as the in-client skin changer, need Premium. Link your Discord account to your Autrex account on the website at [autrex.app/user/discord](https://autrex.app/user/discord) to get your Discord role and Premium. It only opens Discord's own approval screen and never asks for your password.

---

## ⚙️ Privacy

Your settings and saved accounts stay **on your computer**. Autrex talks to the League client only through the local LCU API on your own machine.

---

## 💬 Community

- **Discord:** [discord.com/invite/9pRAkEmu5e](https://discord.com/invite/9pRAkEmu5e) for bug reports, feature requests and announcements.
- **Website:** [autrex.app](https://autrex.app)

---

## ⚠️ Disclaimer

Autrex is a third-party companion app for League of Legends and is not endorsed by or affiliated with Riot Games. Custom skins only change what you see on your own screen, but using any third-party tool with League is at your own risk.

---

<div align="center">

**Made by Batuhan Arslan**

⭐ If you like the project, give the repo a star!

</div>
