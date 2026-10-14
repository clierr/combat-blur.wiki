## The settings won't open

Make sure you're in a world and close any open screen before pressing F8. Check **Controls → Key Binds → Combat Blur** for the current binding or a conflict with another mod. On some keyboards you may need Fn + F8. You can always try **/cb** or **/combatblur** instead.

If the Combat Blur keybinding is missing and the commands don't work, check that the mod loaded. Common causes are the wrong instance's `mods` folder, the wrong loader-family JAR, a missing Fabric API dependency, or an unsupported Minecraft version. [Installation](Installation) lists the files and requirements.

## Minecraft crashes or refuses to start

Check the exact Minecraft and loader versions, then make sure you have only one Combat Blur JAR installed. For 1.21.x use Java 21; for 26.x use Java 25. Fabric and Quilt also need the matching Fabric API.

Try a separate instance with Combat Blur and its required dependencies. If that works, add your other mods back in small groups to find the conflict. Keep your normal instance and worlds intact while testing.

## The image is too blurry

Lower **Strength** first. The default is 1.0, but a lower value is fine if it helps you follow movement. If the main problem is an afterimage that hangs around, lower **History blending** or raise **Ghost suppression** a little.

For long streaks during fast turns, lower **Maximum radius**. If your weapon is distracting, switch off **Blur first-person hand**. See [Settings](Settings) for what each control does.

## The effect is missing or looks wrong

Check that **Enabled** is on, Strength is above zero, and the camera-motion toggles you want are enabled. Test while moving or turning; a still camera doesn't show rotation blur. The HUD and crosshair are meant to stay sharp.

If you use a shader pack or another rendering mod, try disabling it in a test instance. On 26.2 or 26.3, you can also try the other Minecraft graphics backend and restart the game. Tell us whether the problem happens on OpenGL, Vulkan, or both.

## FPS drops when blur is enabled

Compare the same scene with **Enabled** on and off. If the difference comes from Combat Blur, try lowering **Samples** from 32 to 16. Higher sample counts do more GPU work. If the game also runs poorly with blur disabled, check the rest of the instance too.

## Reporting a bug

[Open a GitHub issue](https://github.com/clierr/combat-blur/issues) and include:

- Minecraft, mod loader and Combat Blur versions.
- Your graphics card and whether you're using OpenGL or Vulkan.
- Other rendering mods or shader packs you're using.
- What you did, what happened, and what you expected. Screenshots or a short clip help with visual problems.
- The relevant log or crash report. `logs/latest.log` and `crash-reports` are inside the instance folder.

Remove access tokens, private server addresses and personal information from logs before posting them. If you tested a clean instance, mention the result.
