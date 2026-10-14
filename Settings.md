## Opening and saving

Press **F8** while in a world, or use **/cb** or **/combatblur**. You can change the key under **Controls → Key Binds → Combat Blur → Open Combat Blur settings**. F8 opens the menu when no other screen is open, so close chat or your inventory first.

Fabric and Quilt players can also open it through Mod Menu. Forge and NeoForge have a config entry in the Mods screen.

Click **Apply** to save and stay in the menu, or **Done** to save and return. **Esc** cancels changes you haven't applied. **Reset page** restores the settings currently shown; click Apply afterwards to keep the reset. Search can help you find a control without switching categories.

## Getting the blur right

Start with **Strength**, then change one setting at a time. Walk around, turn quickly and swing your held item before deciding whether you like the result. A setting that looks good while standing still might feel too heavy during a fight.

### Motion blur

**Enabled** turns the effect on or off.

**Strength** ranges from **0 to 10** and defaults to **1.0**. Zero disables the blur. Raising it makes motion streaks and frame trails stronger. If the default feels too strong, try **0.5** and work up from there. You don't need to use the whole slider range.

**Camera rotation** controls blur from looking around. **Camera translation** controls blur from walking, strafing and sprinting. These are separate toggles, so you can keep turn blur while disabling movement blur, or the other way around.

### Temporal blending

**History blending** controls how much recent frames linger. More blending gives a stronger trailing look; less blending makes movement look cleaner. Strength also affects the persistence, so lower Strength first if everything feels too smeared.

**Ghost suppression** reduces old-frame trails by limiting colors from previous frames. Turn it up if you see obvious afterimages around players or your weapon. Too much can take away some of the smooth trailing look.

### Combat

**Blur first-person hand** includes your hand and held item. It's on by default. Turn it off if you prefer a clearer weapon while keeping the world blurred.

**Blur behind menus** lets the effect continue while a screen is open. It's off by default.

### Quality

Most players can leave these alone until they're happy with the blur strength.

| Setting | What to change it for |
|---|---|
| **Samples** | More samples make motion streaks smoother but require more GPU work. The default is 32. Try 16 if the effect costs too much performance. |
| **Maximum radius (pixels)** | Limits the length of streaks during fast turns. Lower it if long streaks cover too much of the scene. Strength also scales this limit. |
| **Depth edge threshold** | Controls how readily blur crosses depth boundaries. Lower values preserve edges more strongly. Leave it at the default unless edges are bothering you. |

### Interface

**Menu GUI scale** changes the size of the settings text and controls, from **0.60 to 1.50**. Click Apply to resize. It defaults to 1.00 and automatically fits smaller windows. It doesn't change your HUD scale.

## Config file

Settings are saved in **`config/combatblur.json`** inside the Minecraft instance. Close the game before editing that file manually. If you want a clean start, keep a backup and rename the file; the next launch will use the defaults. Open the menu and click Apply to save them.

## Does the mod add frames?

No. Blending frames can make movement look smoother, but it doesn't generate extra frames or raise your FPS. If the game is stuttering, troubleshoot the frame-rate problem as well as adjusting the blur.
