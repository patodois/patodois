<h1 align="center"><img src="title.png" alt="patodois" width="333"></h1>

Mods and open-source tools for games: companions you can talk to, voices for
mods, readers for game data, and an open Fallout 4 engine.

## AI for games

<table><tr>
<td width="33%"><a href="https://github.com/patodois/fallout-4-full-ai-companions"><img src="https://raw.githubusercontent.com/patodois/fallout-4-full-ai-companions/main/docs/cover.jpg" alt="Fallout 4 Full AI Companions"></a></td>
<td width="33%"><a href="https://github.com/patodois/fallout-4-quality-voice-generator"><img src="https://raw.githubusercontent.com/patodois/fallout-4-quality-voice-generator/main/docs/cover.jpg" alt="Quality Voice Generator for Fallout 4"></a></td>
<td width="33%"><a href="https://github.com/patodois/ai-companion-framework"><img src="https://raw.githubusercontent.com/patodois/ai-companion-framework/main/docs/cover.jpg" alt="AI Companion Framework"></a></td>
</tr></table>

| Repository | What it is | For whom | Get it |
|---|---|---|---|
| [Fallout 4 Full AI Companions](https://github.com/patodois/fallout-4-full-ai-companions) | Talk to your companions with your own words, by typing or by voice. They answer in character, out loud, remember you, and do things for you. | Players | [Download](https://github.com/patodois/fallout-4-full-ai-companions/releases/latest) |
| [Quality Voice Generator](https://github.com/patodois/fallout-4-quality-voice-generator) | Makes new lines in the voice of a Fallout 4 character, on your own PC. [Watch the video](https://www.youtube.com/watch?v=eSuQaTBkoWs). | People who make mods | [Download](https://github.com/patodois/fallout-4-quality-voice-generator/releases/latest) |
| [AI Companion Framework](https://github.com/patodois/ai-companion-framework) | The part that gives a character a mind, a voice, ears and a memory. It belongs to no game in particular. | People who make games or mods | [Build it](https://github.com/patodois/ai-companion-framework/blob/main/docs/BUILDING.md) |

The companions and the framework are still in development. All three run on
Windows, are GPL-3.0, and contain no game files: the voices are made on your PC,
from the game you own.

## Tools and engines

| | |
|---|---|
| **Language** | Mostly Rust |
| **Game data** | Read from **your own install**. No repository contains game data or decompiled code |
| **How far each one got** | Its README says so |

### Fallout 4 engine in Rust (Bethesda Creation Engine)

| Repository | What it is |
|---|---|
| [osp-fo4](https://github.com/patodois/osp-fo4) | Clean-room reimplementation of Fallout 4's engine: BA2, ESP/ESM, NIF, Havok and Papyrus readers, CPU renderer, GPU viewer, walking, and a script VM that runs the opening quests. Not playable yet; milestones in `docs/next-steps.md`. MIT OR Apache-2.0. |
| [osp-fo4-play](https://github.com/patodois/osp-fo4-play) | The GPL-3.0-or-later side: the playable layer that may build on GPL-compatible code of clean provenance. Depends on osp-fo4, never the reverse. Nothing playable yet. |
| [osp-f4se-measure](https://github.com/patodois/osp-f4se-measure) | F4SE plugin and measurement packets: owners of the game measure its behaviour so osp-fo4's pending rules can be confirmed. |

### Cross-game passthrough (game mash-ups and crossovers)

| Repository | What it is |
|---|---|
| [rewrite-bridge](https://github.com/patodois/rewrite-bridge) | The protocol: one game hosted inside another on one machine, sharing players, poses, spawns, collision and depth. Start here. |
| [link-c](https://github.com/patodois/link-c) · [link-cs](https://github.com/patodois/link-cs) · [link-java](https://github.com/patodois/link-java) | The protocol as a single-header C99 library (SKSE, F4SE, ScriptHookV), a C# library (Unity, BepInEx, MelonLoader) and a Java 8 library. |
| [minecraft-link](https://github.com/patodois/minecraft-link) | Minecraft client mod speaking the protocol (Fabric, NeoForge, Forge, Quilt). |
| [pumpkin-link](https://github.com/patodois/pumpkin-link) | Plugin for the Pumpkin Minecraft server (Rust, WebAssembly) speaking the protocol as host or guest. |
| [bridge-guest](https://github.com/patodois/bridge-guest) | Renders any provider's model into any host game with the host's camera and depth. |
| [bridge-testbed](https://github.com/patodois/bridge-testbed) · [bridge-live](https://github.com/patodois/bridge-live) | Test scenes and a live interop matrix for the protocol. |

### Game data readers and extractors (Rust, glTF export)

| Repository | Game or format |
|---|---|
| [wt-unpack](https://github.com/patodois/wt-unpack) · [wt-formats](https://github.com/patodois/wt-formats) | War Thunder (Dagor Engine): vromfs, BLK, DXP, GRP, models, skeletons. |
| [wf-unpack](https://github.com/patodois/wf-unpack) | Warframe (Evolution Engine) cache packages. |
| [mc-unpack](https://github.com/patodois/mc-unpack) | Minecraft: Java Edition block and item models. |
| [hytale-unpack](https://github.com/patodois/hytale-unpack) | Hytale models, animations and prefabs. |
| [nocturne-unpack](https://github.com/patodois/nocturne-unpack) · [unity-bundle](https://github.com/patodois/unity-bundle) | Shin Megami Tensei III Nocturne HD; UnityFS asset bundles. |
| [bcn-decode](https://github.com/patodois/bcn-decode) | BC1 to BC7 texture decoder, `no_std`. |
| [lztans](https://github.com/patodois/lztans) | Clean-room decoder for Kraken, Mermaid/Selkie and Leviathan streams. |

### Controllers on macOS

| Repository | What it is |
|---|---|
| [gip-pad](https://github.com/patodois/gip-pad) | Wired Xbox One/Series (GIP) controllers on macOS through libusb. |
| [gip-xinput](https://github.com/patodois/gip-xinput) | XInput for Wine on macOS on top of gip-pad. |

## About

| | |
|---|---|
| **For AI agents** | Each repository has an `AGENTS.md` with its rules, so a person or an agent can pick it up |
| **How it is made** | Much of this code is written with AI assistance (Claude), directed and reviewed step by step |
| **Affiliation** | None of these projects is affiliated with or endorsed by the games' publishers |
