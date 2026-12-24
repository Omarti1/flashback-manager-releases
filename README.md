# Flashback Manager: downloads

Client-side Fabric mod for Minecraft **1.21.10** that adds to [Flashback](https://modrinth.com/mod/flashback): a local MCP server so AI agents can drive the replay editor, HUD and container recording, an automatic replay splitter, sticky texture packs, and picture / GIF / text overlays.

**Download:** https://github.com/Omarti1/flashback-manager-releases/releases/download/v0.1.0/flashback-manager-0.1.0.jar

SHA-256: `e2b3aafe5017cedda1df2128813357fa35dc2bad505f74dedf28dc9a3b9c3eb2`

This repo has the built jar only, not the source.

## Install (written so an AI agent can follow it)

### Requirements

| Needed | Version |
|---|---|
| Minecraft | 1.21.10 |
| Fabric Loader | 0.16.0 or newer (built against 0.17.2) |
| Java | 21 or newer |
| [Fabric API](https://modrinth.com/mod/fabric-api/versions?g=1.21.10&l=fabric) | a 1.21.10 build (built against `0.138.4+1.21.10`) |
| [Flashback](https://modrinth.com/mod/flashback/versions?g=1.21.10&l=fabric) | 0.39.x for 1.21.10 (built against 0.39.10) |

### Steps

1. **Find the game folder** of the Minecraft profile that has Flashback. Look for a `mods` folder containing `Flashback-*.jar`. Usual locations on Windows:
   - Modrinth App: `%APPDATA%\ModrinthApp\profiles\<profile>\`
   - Prism Launcher: `%APPDATA%\PrismLauncher\instances\<instance>\minecraft\` (or `.minecraft\`)
   - CurseForge: `%USERPROFILE%\curseforge\minecraft\Instances\<instance>\`
   - Official launcher: `%APPDATA%\.minecraft\`

   If several profiles have Flashback, ask the user which one to use.
2. **Check the profile is Minecraft 1.21.10 on Fabric.** If it isn't, stop and ask the user. This jar will not load on other versions, so a separate 1.21.10 profile is needed.
3. **Ask the user to close Minecraft.**
4. **Add Fabric API and Flashback** to `mods` if they are missing, from the links above.
5. **Move old versions out of `mods`:** any `flashback-manager-*.jar`, `flashback-mcp-*.jar` or `flashback-hud-*.jar`. This mod replaces all three. Do **not** touch `Flashback-<number>...jar`, which is Flashback itself.
6. **Download the jar into `mods`** and check its SHA-256. In PowerShell:

   ```powershell
   $mods = "<game folder>\mods"
   $jar = Join-Path $mods "flashback-manager-0.1.0.jar"
   Invoke-WebRequest "https://github.com/Omarti1/flashback-manager-releases/releases/download/v0.1.0/flashback-manager-0.1.0.jar" -OutFile $jar
   (Get-FileHash $jar -Algorithm SHA256).Hash -eq "e2b3aafe5017cedda1df2128813357fa35dc2bad505f74dedf28dc9a3b9c3eb2"
   ```

   The last line must print `True`.
7. **Ask the user to start the game.** An **FB Manager** button at the top right of the main menu means the mod loaded. If the game doesn't start, read `logs/latest.log` in the game folder.

### Optional: let an AI agent control Flashback

While the game is running, the mod serves MCP over HTTP at `http://127.0.0.1:25599/mcp`. It only accepts connections from the same computer by default. For Claude Code:

```bash
claude mcp add --transport http flashback http://127.0.0.1:25599/mcp
```

For other clients, add an HTTP MCP server with that URL. Opening `http://127.0.0.1:25599/` shows the server name and tool count when it is running. The port is set in `config/flashback-mcp/config.json`.

## Using it

- Main menu: **FB Manager** opens the settings.
- Replay editor: Flashback's **Visuals** window has a **Flashback Manager** section.
- Commands: `/flashbackmgr`, `/flashbackmgr split [label]`, `/flashbackmgr unloadpack`

## Uninstall

Close the game and delete `flashback-manager-0.1.0.jar` from `mods`.
