<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge&logo=modrinth" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Server--Side_Only-success?style=for-the-badge" alt="100% Server-Side">
  <img src="https://img.shields.io/badge/Language-Java_17_to_25-orange?style=for-the-badge&logo=java" alt="Java 17 to 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-1.20.1%20to%2026.2-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 to 26.2">
</p>

# Server Pack Switcher

> **"Dynamic, player-driven server resource pack switching with automatic Modrinth resolution and persistent player preferences."**

Dedicated Minecraft servers normally lock every connecting player into a single global `server.properties` resource pack.

**Server Pack Switcher** runs entirely on the server and sends clean `ClientboundResourcePackPopPacket` / `ClientboundResourcePackPushPacket` packets on demand via `/pack`, remembering each player's chosen look across reconnects — with zero client mod installation required.

> [!NOTE]
> **1 Jar 1 Version Policy & Server-Side Compatibility:**
> - **1 Jar 1 Version Policy:** I build **1 dedicated JAR for each Minecraft version** (`1.20.1`, `1.21.1`, `1.21.11`, `26.2`). Download the build matching your server's Minecraft version.
> - **100% Server-Side Only:** Unmodified vanilla clients can join your server and switch packs with standard `/pack` commands.
> - **Required Dependencies (Server):** Requires **[Fabric API](https://modrinth.com/mod/fabric-api)** and **[Dasik Library](https://modrinth.com/mod/dasik-library)**.

---

## Features

- **Player-Driven Swapping (`/pack <name>`):** Players switch between server-curated resource packs directly via chat without reconnecting.
- **Persistent Reconnect Preferences (`PlayerPreferences`):** Stores each player's selected pack by UUID so their preferred pack pushes automatically when they rejoin.
- **Async Modrinth Pack Resolution (`PackConfig`):** Provide a Modrinth project slug, URL, or version ID — the server asynchronously resolves the latest `.zip` download URL and SHA-1 hash from the Modrinth API without manual hash maintenance.
- **Clean Pop-Before-Push Swapping:** Sends `ClientboundResourcePackPopPacket` for the previously selected pack before pushing the new pack so server packs never stack unintentionally.
- **Operator Override & Live Reload:** Server admins can push or clear packs for specific players (`@a`, targets) and reload JSON configs live with `/pack reload`.

---

## Configuration (`config/serverpackswitcher.json`)

Created automatically on first startup. Configure packs via Modrinth links/slugs or direct `.zip` URLs:

```json
{
  "packs": {
    "freshanimations": {
      "modrinth": "https://modrinth.com/resourcepack/fresh-animations",
      "required": false,
      "prompt": "Would you like to apply Fresh Animations?"
    },
    "custom_pack": {
      "url": "https://example.com/custom_pack.zip",
      "hash": "da39a3ee5e6b4b0d3255bfef95601890afd80709",
      "required": false,
      "prompt": "Apply custom server pack?"
    }
  }
}
```

### Config Fields
- `modrinth` *(Optional String)*: Modrinth resource pack URL, slug, or version ID (auto-resolves file URL and SHA-1 hash).
- `url` *(Required if `modrinth` omitted)*: Direct download link to a `.zip` resource pack.
- `hash` *(Optional String)*: 40-character hexadecimal SHA-1 digest for client caching.
- `required` *(Optional Boolean, default `false`)*: Marks the resource pack prompt as mandatory on supported clients.
- `prompt` *(Optional String)*: Custom message shown in the client download prompt.

---

## Commands (`/pack`)

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/pack list` | Everyone | Lists all configured server resource packs |
| `/pack <pack_name>` | Everyone | Applies a configured pack to yourself and saves preference |
| `/pack apply <pack_name>` | Everyone | Explicit alias for `/pack <pack_name>` |
| `/pack pop` / `/pack clear` | Everyone | Removes your active switched resource pack |
| `/pack apply <pack_name> <targets>` | Operators | Pushes a pack onto specified target players |
| `/pack pop <targets>` / `/pack clear <targets>` | Operators | Clears active packs from target players |
| `/pack reload` | Operators | Reloads `config/serverpackswitcher.json` and refreshes Modrinth metadata |

---

## Compatibility & Supported Anchors

| Minecraft Target | Mod Version | Java Target | Dasik Library |
| :--- | :--- | :---: | :--- |
| **MC `1.20.1`** | `1.0.0+1.20.1` | `Java 17` | `1.4.0+1.20.1` |
| **MC `1.21.1`** | `1.0.0+1.21.1` | `Java 21` | `1.4.0+1.21.1` |
| **MC `1.21.11`** | `1.0.0+1.21.11` | `Java 21` | `1.4.0+1.21.11` |
| **MC `26.2`** | `1.0.3` | `Java 25` | `>=1.8.2` |

---

## Install Instructions

1. Install Fabric Loader, **[Fabric API](https://modrinth.com/mod/fabric-api)**, and **[Dasik Library](https://modrinth.com/mod/dasik-library)** on your server.
2. Place the **Server Pack Switcher** JAR matching your Minecraft version inside the server `mods/` folder.
3. Start the server once to generate `config/serverpackswitcher.json`, configure your packs, and run `/pack reload`.

---

## Support & Credits

<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>

> [!NOTE]
> **Indonesian Users:** SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.

| Role | Author / Link |
| :--- | :--- |
| **Creator / Author** | **Dasik** (Rifaditya) |
| **Community** | [Official Discord](https://discord.gg/EV99bgAFqb) |
| **License** | [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html) |
| **Source & Issues** | [GitHub Repository](https://github.com/Rifaditya/server-pack-switcher) |
| **Documentation** | [Official Studio Docs](https://dasik-mc-studio.pages.dev/server-pack-switcher/) |

> [!IMPORTANT]
> **Modpack Permissions & Distribution:**<br>
> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (**Modrinth** or **CurseForge**). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited.
> <br><br>
> **License & Fork Guidelines (DSRL v1.0):**<br>
> This project is licensed under [**DSRL v1.0**](https://rifaditya.github.io/DSRL/license.html). Substantial forks or community ports must credit Dasik (Rifaditya), remain under **DSRL v1.0**, and use a distinct name, ID, and icon.<br>
> **Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.**

---

<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Description last updated: December 16, 2026</em>
</p>