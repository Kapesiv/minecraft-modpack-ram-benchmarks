# Minecraft Modpack RAM Benchmarks (Measured Linux VM Boot Tests)

Open-source dataset of realistic starting RAM requirements for **395+ Minecraft modpacks** (Forge, NeoForge, Fabric) measured on isolated Linux VMs during world generation and multiplayer boot.

## Why This Dataset Exists
Many generic hosting charts claim 4–6 GB is enough for 300-mod kitchen-sink packs. On Linux, JVM heap (`-Xmx`) + metaspace + native allocations + OS overhead routinely trigger **`Exit Code 137` (OOM killer)** during worldgen on undersized containers. These starting floors reflect real `/proc/meminfo` headroom.

## Free Interactive Tools & Boot-Tested Lists (No Signup)
- **Interactive 395+ Modpack Finder (filter by RAM & playstyle):** https://coalhosting.com/tools/modpack-finder
- **Modpack RAM Calculator (any CurseForge / Modrinth pack):** https://coalhosting.com/minecraft-modpack-ram-calculator
- **Best Modpacks by RAM Tier:** [4 GB RAM](https://coalhosting.com/best-modpacks-for-4gb-ram) · [8 GB RAM](https://coalhosting.com/best-modpacks-for-8gb-ram) · [12–16 GB RAM](https://coalhosting.com/best-modpacks-for-12gb-ram) · [Lightweight](https://coalhosting.com/best-lightweight-minecraft-modpacks)
- **Best Modpacks by Playstyle:** [RPG & Adventure](https://coalhosting.com/best-rpg-minecraft-modpacks) · [Tech & Create](https://coalhosting.com/best-tech-minecraft-modpacks) · [Kitchen-Sink](https://coalhosting.com/best-kitchen-sink-minecraft-modpacks) · [Skyblock](https://coalhosting.com/best-skyblock-minecraft-modpacks)
- **Aikar JVM Flags & Startup Script Generator:** https://coalhosting.com/tools/aikar-flags-generator
- **Minecraft Lag & TPS Optimizer:** https://coalhosting.com/tools/lag-fixer
- **Minecraft Server Crash Doctor (paste `crash-report.txt`):** https://coalhosting.com/tools/crash-doctor
- **Full Live Benchmarks:** https://coalhosting.com/benchmarks

## Measured Modpack RAM Table (Top 50)

| Modpack | Loader | MC Version | Starting RAM | Pack Page |
|---------|--------|------------|--------------|-----------|
| All the Mods 10 | neoforge | 1.21.1 | **16 GB** | [Guide](https://coalhosting.com/modpacks/atm10) |
| FTB StoneBlock 3 | forge | 1.18.2 | **12 GB** | [Guide](https://coalhosting.com/modpacks/ftb-stoneblock-3) |
| Cobbleverse | fabric | 1.21.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/cobbleverse) |
| Parasites 100 Days | forge | 1.12.2 | **5 GB** | [Guide](https://coalhosting.com/modpacks/parasites-100-days) |
| RLCraft | forge | 1.12.2 | **6 GB** | [Guide](https://coalhosting.com/modpacks/rlcraft) |
| DeceasedCraft — Urban Zombie Apocalypse | forge | 1.20.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/deceasedcraft) |
| Better MC [Forge] BMC4 | forge | 1.20.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/better-mc-forge-bmc4) |
| Cisco's Fantasy Medieval RPG [Ultimate] | forge | 1.19.2 | **12 GB** | [Guide](https://coalhosting.com/modpacks/ciscos-medieval-rpg) |
| Prominence II: Hasturian Era | fabric | 1.20.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/prominence-ii) |
| FTB StoneBlock 4 | neoforge | 1.21.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/ftb-stoneblock-4) |
| Better MC [NeoForge] BMC5 | neoforge | 1.21.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/better-mc-neoforge-bmc5) |
| DawnCraft - An Adventure RPG | forge | 1.18.2 | **10 GB** | [Guide](https://coalhosting.com/modpacks/dawncraft) |
| All the Mods 9 | forge | 1.20.1 | **10 GB** | [Guide](https://coalhosting.com/modpacks/atm9) |
| All the Mods 9 - To the Sky | forge | 1.20.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/atm9-sky) |
| Create: Astral | fabric | 1.18.2 | **6 GB** | [Guide](https://coalhosting.com/modpacks/create-astral) |
| Enigmatica 9 | forge | 1.19.2 | **8 GB** | [Guide](https://coalhosting.com/modpacks/enigmatica-9) |
| Craft to Exile 2 | forge | 1.20.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/craft-to-exile-2) |
| Cobblemon Islands | fabric | 1.21.1 | **6 GB** | [Guide](https://coalhosting.com/modpacks/cobblemon-islands) |
| All the Mods 8 | forge | 1.19.2 | **10 GB** | [Guide](https://coalhosting.com/modpacks/atm8) |
| Roguelike Adventures and Dungeons 2 | forge | 1.16.5 | **8 GB** | [Guide](https://coalhosting.com/modpacks/rad2) |
| Create: Perfect World | forge | 1.20.1 | **6 GB** | [Guide](https://coalhosting.com/modpacks/create-perfect-world) |
| SkyFactory 5 | forge | 1.20.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/skyfactory-5) |
| SevTech: Ages | forge | 1.12.2 | **6 GB** | [Guide](https://coalhosting.com/modpacks/sevtech-ages) |
| Valhelsia 6 | forge | 1.20.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/valhelsia-6) |
| All the Mods 6 | forge | 1.16.5 | **10 GB** | [Guide](https://coalhosting.com/modpacks/atm6) |
| FTB Ultimate Reloaded | forge | 1.12.2 | **5 GB** | [Guide](https://coalhosting.com/modpacks/ftb-ultimate-reloaded) |
| Life in the Village 3 | forge | 1.19.2 | **6 GB** | [Guide](https://coalhosting.com/modpacks/life-in-the-village-3) |
| Vault Hunters Third Edition | forge | 1.18.2 | **8 GB** | [Guide](https://coalhosting.com/modpacks/vault-hunters) |
| Create: Above and Beyond | forge | 1.16.5 | **6 GB** | [Guide](https://coalhosting.com/modpacks/create-above-and-beyond) |
| FTB Presents: Direwolf20 - Season 14 | neoforge | 1.21.1 | **8 GB** | [Guide](https://coalhosting.com/modpacks/ftb-direwolf20-season-14) |
| Medieval MC [FORGE] | forge | 1.18.2 | **8 GB** | [Guide](https://coalhosting.com/modpacks/medieval-mc-forge) |
| SkyFactory 4 | forge | 1.12.2 | **5 GB** | [Guide](https://coalhosting.com/modpacks/skyfactory-4) |
| Better MC [FABRIC] BMC3 | fabric | 1.20.1 | **6 GB** | [Guide](https://coalhosting.com/modpacks/better-mc-fabric) |
| Enigmatica 2: Expert | forge | 1.12.2 | **8 GB** | [Guide](https://coalhosting.com/modpacks/enigmatica-2-expert) |
| Project Ozone 3: A New Way Forward | forge | 1.12.2 | **16 GB** | [Guide](https://coalhosting.com/modpacks/project-ozone-3) |
| Nomifactory (CEu) | forge | 1.12.2 | **8 GB** | [Guide](https://coalhosting.com/modpacks/nomifactory) |
| All the Mods 7 - To the Sky | forge | 1.18.2 | **8 GB** | [Guide](https://coalhosting.com/modpacks/atm7-sky) |
| FTB OceanBlock | forge | 1.16.5 | **6 GB** | [Guide](https://coalhosting.com/modpacks/oceanblock) |
| SevTech: Ages of the Sky | forge | 1.12.2 | **6 GB** | [Guide](https://coalhosting.com/modpacks/sevtech-ages-sky) |
| FTB Revelation | forge | 1.12.2 | **6 GB** | [Guide](https://coalhosting.com/modpacks/ftb-revelation) |
| Ragnamod VI | forge | 1.18.2 | **8 GB** | [Guide](https://coalhosting.com/modpacks/ragnamod-vi) |
| All the Mods 6 - To the Sky | forge | 1.16.5 | **8 GB** | [Guide](https://coalhosting.com/modpacks/atm6-sky) |
| FTB StoneBlock 2 | forge | 1.12.2 | **8 GB** | [Guide](https://coalhosting.com/modpacks/ftb-stoneblock-2) |
| Dungeons, Dragons and Space Shuttles | forge | 1.12.2 | **8 GB** | [Guide](https://coalhosting.com/modpacks/dungeons-dragons-space-shuttles) |
| Project Ozone Lite | forge | 1.12.2 | **6 GB** | [Guide](https://coalhosting.com/modpacks/project-ozone-lite) |
| Better Adventures+ | fabric | 1.20.1 | **6 GB** | [Guide](https://coalhosting.com/modpacks/better-adventures-plus) |
| Compact Claustrophobia | neoforge | 1.19.2 | **6 GB** | [Guide](https://coalhosting.com/modpacks/compact-claustrophobia) |
| Hexxit Updated | forge | 1.16.5 | **6 GB** | [Guide](https://coalhosting.com/modpacks/hexxit-updated) |
| Modern Skyblock 3: Departed | forge | 1.12.2 | **6 GB** | [Guide](https://coalhosting.com/modpacks/modern-skyblock-3) |
| Valhelsia 3 | forge | 1.16.5 | **8 GB** | [Guide](https://coalhosting.com/modpacks/valhelsia-3) |

Full machine-readable JSON for all **395** packs: [`benchmarks.json`](./benchmarks.json).

## Multiplayer Headroom Rule of Thumb
- **1–4 players:** Use the starting RAM floor above.
- **5+ players:** Add ~1 GB of RAM per 6 additional concurrent players exploring separate chunks.
- **JVM flags:** Use G1GC (Aikar-style flags) and keep `-Xmx` ~1.5–2 GB below total VM RAM so the Linux OOM killer never terminates Java.

---
Maintained by [CoalHosting](https://coalhosting.com) — EU isolated cloud VM game server hosting (Frankfurt, Amsterdam, Stockholm). MIT licensed — free to cite, fork, or use for any self-hosted or managed Minecraft server.
