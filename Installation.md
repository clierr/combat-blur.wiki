## Choose your download

The 0.1.1beta release has four files. The Fabric download also works on Quilt; the NeoForge download includes Forge support.

| Your loader | Minecraft | Download |
|---|---|---|
| Fabric or Quilt | 1.21.x | `combatblur-fabric-0.1.1beta+mc1.21.x.jar` |
| NeoForge or Forge | 1.21.x | `combatblur-neoforge-0.1.1beta+mc1.21.x.jar` |
| Fabric or Quilt | 26.x | `combatblur-fabric-0.1.1beta+mc26.x.jar` |
| NeoForge or Forge | 26.x | `combatblur-neoforge-0.1.1beta+mc26.x.jar` |

**1.21.x** covers 1.21 and 1.21.1 through 1.21.11. **26.x** covers 26.1, 26.1.1, 26.1.2, 26.2 and 26.3. The names don't promise support for future versions. Your chosen loader also needs a release for your Minecraft version.

Minecraft 1.8.9, 1.12, 1.16 and 1.20.x aren't included in these downloads.

## Install it

1. Create or open an instance with your chosen Minecraft version and mod loader.
2. Download the matching Combat Blur JAR from [GitHub Releases](https://github.com/clierr/combat-blur/releases) or [Modrinth](https://modrinth.com/mod/combat-blur).
3. Put it in that instance's `mods` folder. Remove the old Combat Blur JAR if you're updating; don't keep two versions installed.
4. On Fabric or Quilt, install **Fabric API** for the same Minecraft version. **Mod Menu** is optional. Forge and NeoForge don't need Fabric API.
5. Launch the game, enter a world and press **F8**. You can also use **/cb** or **/combatblur**.

Use **Java 21** for 1.21.x and **Java 25** for 26.x. If your launcher manages Java automatically, check the instance's runtime when you see a Java-version error.

Combat Blur is a client mod. You don't need to add it to the server.

## OpenGL and Vulkan

The mod uses Minecraft's selected graphics backend. On **26.2 and 26.3**, you can choose OpenGL or Vulkan in Minecraft's video settings and restart the game. There is no separate Vulkan download or switch inside Combat Blur. Earlier supported versions use OpenGL.

## Using other rendering mods

Shader packs and mods that replace parts of the renderer can affect the blur. Compatibility depends on the combination; a supported loader alone doesn't guarantee that every modpack will work. If something looks wrong, try a clean instance with Combat Blur and its required dependencies first. See [Troubleshooting](Troubleshooting).
