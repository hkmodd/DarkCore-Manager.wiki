
<div align="center">

```
╔══════════════════════════════════════════════════════════════════╗
║                                                                  ║
║        ░██████╗░██╗░░░██╗██╗██████╗░███████╗                    ║
║        ██╔════╝░██║░░░██║██║██╔══██╗██╔════╝                    ║
║        ██║░░██╗░██║░░░██║██║██║░░██║█████╗░░                    ║
║        ██║░░╚██╗██║░░░██║██║██║░░██║██╔══╝░░                    ║
║        ╚██████╔╝╚██████╔╝██║██████╔╝███████╗                    ║
║        ░╚═════╝░░╚═════╝░╚═╝╚═════╝░╚══════╝                    ║
║                                                                  ║
║          O  P  E  R  A  T  I  O  N  A  L    G  U  I  D  E       ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

</div>

<br>

### ⚙️ Phase 1 — Environment Mapping

On first boot, navigate to **SETTINGS** to initialize your environment:

<table>
<tr>
<td width="60">🎮</td>
<td><b>Steam Root</b></td>
<td>Directory containing <code>steam.exe</code>. Auto-detected from Windows Registry.</td>
</tr>
<tr>
<td>🔑</td>
<td><b>GreenLuma Path</b></td>
<td>Folder with <code>GreenLuma_2025_x64.dll</code>. <b>Must be v1.7.0.</b></td>
</tr>
<tr>
<td>🔓</td>
<td><b>Steamless Path</b></td>
<td>(Optional) Path to <code>Steamless.CLI.exe</code> for DRM binary preprocessing.</td>
</tr>
<tr>
<td>📡</td>
<td><b>API Key</b></td>
<td>(Optional) Morrenus API key for full metadata access. Displayed with glitch-style security visualization.</td>
</tr>
</table>

> [!TIP]
> DarkCore auto-detects your Steam installation path from the Windows Registry on first boot. Multi-library setups across multiple drives are fully supported.

<br>

### ⚙️ Phase 2 — The Execution Cycle

<table>
<tr><td width="50">

**`01`**

</td><td>

**SEARCH** — Navigate to the Install tab. Type a game name or AppID. Results appear in a responsive grid with live cover art pulled from Steam CDN. Hover over any card for a **premium detail popup** with Metacritic scores, genres, platforms, and descriptions.

</td></tr>
<tr><td>

**`02`**

</td><td>

**INSTALL** — Click any uninstalled game to open **The Manifestor**. It fetches the full game hierarchy including all DLCs, displays slot usage against the 130-entry AppList limit, and lets you surgically select which content to include.

</td></tr>
<tr><td>

**`03`**

</td><td>

**CHOOSE** — After DLC selection, choose your path: **Family Shared** (AppList-only, zero downloads, zero API calls) or **Download** (full content acquisition). Family Shared is instant — perfect for games shared by another account.

</td></tr>
<tr><td>

**`04`**

</td><td>

**DEPLOY** — If downloading, select your target Steam Library drive and installation folder (auto-detected with smart scan). Then choose: **Steam Protocol** (standard client-driven download) or **Direct Download** (experimental CDN-direct acquisition that bypasses the client entirely).

</td></tr>
<tr><td>

**`05`**

</td><td>

**PLAY** — Click any installed game card to launch. DarkCore handles the full injection chain: `AppList` write → GreenLuma configuration → Stealth Mode → Process injection via `QueueUserAPC` → Game launch. If Steam isn't running, it starts with injection in a single operation.

</td></tr>
</table>

<br>

### ⚙️ Phase 3 — Library Management

The **Library** tab is your command center for all installed content:

<table>
<tr><td width="50">🔄</td><td><b>Profiles</b> — Hot-swap between unlimited AppList configurations. Create, load, save, and delete profiles. Each profile is a complete snapshot of your managed library.</td></tr>
<tr><td>📡</td><td><b>Update Watcher</b> — Automatic background BuildID monitoring. Detects when games receive updates and flags them for manifest re-download. Manual check available via the toolbar.</td></tr>
<tr><td>🔄</td><td><b>WUDRM Recovery</b> — When Steam flags a game as "Update Required", DarkCore's <b>Wudrm Auto-Recovery</b> engine silently downloads the correct manifests from SteamCMD public API and places them in <code>depotcache</code>.</td></tr>
<tr><td>🔓</td><td><b>Steamless Integration</b> — One-click DRM removal for offline play. Automatic backup creation with <code>.bak</code> extension before processing.</td></tr>
<tr><td>🎮</td><td><b>Goldberg Emulator</b> — Generate Goldberg configurations per-game with custom username and SteamID. Supports both x86 and x64 targeting.</td></tr>
<tr><td>❌</td><td><b>Clean Delete</b> — Remove games with full DLC association detection. Automatically finds and offers to remove all related DLC entries alongside the base game.</td></tr>
</table>

<br>

---

<br>

<div align="center">

```