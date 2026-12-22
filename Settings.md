Settings controls the window, matching defaults, index, and palette tools.

The cog opens Settings. By default it sits in the top-right corner while windowed and in the title bar while fullscreen. Settings is also available from Mod Menu on Fabric and the mod list’s **Config** button on NeoForge.

The search bar filters rows by setting name and tooltip. Every search word must appear. A group heading stays while any of its rows match. A line below the results counts matching rows. The **×** button or **Escape** clears the search. **Escape** closes the screen when there is nothing to clear.

The button beside the search bar names the group that fills most of the list. It opens a list of groups to jump to.

Each group has **Undo** and **Reset**. **Reset** restores the group defaults and is greyed out when every shown row already matches them. **Undo** restores the values from when Settings opened and is greyed out when nothing in the group has changed. A blue bar and the word **changed** mark a row that differs from its default. **Reset all** and **Undo all** apply to every setting. **Reset all** lists changed settings and asks for confirmation. Neither changes Minecraft's key binds.

Changes apply immediately and save when Settings closes. Controls have tooltips. Right-clicking an option steps backward. The wheel scrolls one row at a time. A focused number field changes with the wheel. Each number shows its range beside the field.

**Key binds…** on the first row opens Minecraft's key binding screen at Chroma Studio. [[Keys and commands]] lists the defaults.

## Keys and window

| Setting | Default | What it does |
|---|---|---|
| **Chroma Studio keys** | | **Key binds…** opens the game's key binds at Chroma Studio, where **Look up a block's recipe** and the mod's other keys are set. |
| **Remember the window** | **On** | Restores position, size, and mode. |
| **Start tab** | **Match** | The first tab opened in a session. Later openings use the last tab. |
| **Pinned window opacity** | 0.8 | Opacity from 0.2 to 1. |
| **Pin and fullscreen buttons** | **Default** | **Default** puts the fullscreen button next to close. **Flipped** puts the pin button there instead. |
| **Settings button** | **Corner** | **Corner** or **Title bar** sets the cog position while windowed. Fullscreen always puts it in the title bar. |
| **Window colour** | **Default** | **Default**, **Warm**, **Vanilla**, **Dark**, or **Custom**. Colours the window, a pinned tab, and this screen. |
| **Custom colour** | `#243447` | The colour **Custom** builds on. The button opens a picker. When **Window colour** is not **Custom**, it reads **Use custom…** and first switches **Window colour** to **Custom**. |
| **Colour sliders** | **OKLCH** | **OKLCH**, **RGB**, or **HSL**. The space of the sliders on Match. The **RGB** or **HSL** field shows **OKLCH** instead. Matching doesn't change. |

The window also saves its position, width, height, and fullscreen mode without separate rows. Their defaults are centred, 400 by 220 GUI pixels, and windowed. **Reset** and **Undo** for **Keys and window** cover those too. They do not make **Reset** light up.

### Window colour

| Colour | Looks like |
|---|---|
| **Default** | Dark blue-grey with light text. |
| **Warm** | Dark brown with light text. |
| **Vanilla** | The inventory's light grey, `#C6C6C6`, with its darker border and dark text. |
| **Dark** | Mid grey, `#535353`, with light text. |
| **Custom** | Built from your own colour. |

Every other colour in the window comes from the one base colour: the title bar, panels, rows, borders, and muted text. Text is near-black on a light colour and near-white on a dark one. This keeps it readable on either background. Buttons, text fields, and tooltips are Minecraft's own and keep their look.

The **Custom colour** row opens a small picker with a colour square, a hue bar, and **Hex**, **RGB**, and **HSV** fields. The window and Settings change as you pick. The picker keeps its dark frame for readability. **Old** and **New** swatches compare the starting colour with the new one, and clicking **Old** goes back to it. After you click the square, the arrow keys move its marker. **Page Up** and **Page Down** change the hue. **Shift** increases the step size. A fullscreen window keeps Minecraft's blurred backdrop on **Default** and fills with the window colour on the others.

A field you type in shows its format below. An invalid value turns red with a note, and **Done** stays greyed out. **Done** or **Enter** keeps the new colour. **Cancel** or **Escape** restores the starting colour. If the picker opened with **Use custom…**, the window stays on **Custom**. **Undo** in **Keys and window** restores the theme from when Settings opened. Clicking outside the picker leaves it open.


## Matching

| Setting | Default | What it does |
|---|---|---|
| **Face** | **Side** | **Any**, **Top**, **Side**, **Bottom**, **North**, **South**, **West**, or **East**. See [[Match]]. |
| **Shading** | **Off** | Applies directional face darkening to Match candidates. |
| **Colour difference** | **OKLab** | **OKLab**, **CIEDE2000**, **CIE76**, **sRGB**, or **Map colour**. |
| **Results at least** | 12 | The fewest results Match lists, from 3 to 60. A bigger window lists more. |
| **Viewing distance (blocks)** | 24 | 1 to 192 blocks. 192 means **Far**. |
| **Block kind** | **Block** | The kind Match starts on. The [[Match]] filters also apply to Gradient, Explore, **Generate**, **Image**, and [[Shade scroll]]. |
| **Full cubes only** | **Off** | Starts Match with full cubes only. |
| **Solid blocks only** | **Off** | Starts Match with collidable blocks only. |
| **Opaque blocks only** | **Off** | Starts Match with opaque blocks only. |
| **Survival blocks only** | **Off** | Starts Match without the blocks on the hand-kept creative-only list. |
| **Leave out falling blocks** | **On** | Starts Match with **Falls** left out. See [[Leave out|Match#leave-out]] for all five. |
| **Leave out changing blocks** | **On** | Starts Match with **Changes** left out. |
| **Leave out reacting blocks** | **On** | Starts Match with **Reacts** left out. |
| **Leave out blocks with gaps** | **Off** | Starts Match with **Gaps** left out. |
| **Leave out mixed sides** | **Off** | Starts Match with **Mixed sides** left out. |
| **Show ΔE** | **On** | Shows numerical colour difference in Match results. |

## Block index

**Refresh**, beside **Reset** in this group, rebuilds the index in the background and reads every texture afresh. It is useful after editing a loaded resource pack because its cache key may stay the same. **Reset** restores the group's settings instead.

| Setting | Default | What it does |
|---|---|---|
| **Technical blocks** | **Off** | Includes blocks outside the ordinary creative tabs. |
| **List states separately** | **Off** | Shows one result per indexed state instead of one per block. |
| **States per block** | 8 | Maximum retained texture-distinct states per block, from 1 to 8. Applies on the next build. |
| **Average animated textures** | **On** | Averages animation frames by duration. **Off** uses the first. Applies on the next build. |
| **Cache folder** | **Empty** | Uses `config/chromastudio/cache/` when empty. An absolute custom path avoids dependence on the process working folder. A relative cache path starts in the game process's working folder. |
| **Rebuild on reload** | **On** | Rebuilds on resource reload. With it off, an already finished index stays as it was. |

## Biome

| Setting | Default | What it does |
|---|---|---|
| **Biome** | **Where you stand** | **Where you stand**, **Chosen**, or **All biomes**. **All biomes** still matches your local tint and adds ranges in Match. |
| **Chosen biome** | `minecraft:plains` | Registry ID for **Chosen**. The Match picker can search modded biomes too. |

## Gradient

| Setting | Default | What it does |
|---|---|---|
| **Steps** | 9 | Starting number of steps, from 2 to 32. |
| **Easing** | **Smooth** | **Linear**, **Smooth**, **Ease in**, or **Ease out**. |
| **Hue arc** | **Shortest** | **Shortest** or **Longest** route around the hue wheel. |
| **Fit** | **Even steps** | **Even steps**, **Closest**, or **Even texture**. See [[Fit|Gradient#fit]]. |

The Gradient tab keeps its stops and choices during the session. These settings provide starting defaults and do not replace edits already made in the tab.

## Palettes

| Setting | Default | What it does |
|---|---|---|
| **Generated colours** | 6 | Generated colours, from 2 to 32. |
| **Captured blocks** | 12 | Most common captured states to keep, from 1 to 64. |
| **Shulker boxes in a hotbar fill** | **Never** | Where [[Hotbar fill]] puts the blocks past the ninth: **Never**, **When full**, or **Always**. |
| **Diorama projection** | **Orthographic** | **Orthographic** or **Perspective** for the 3D diorama. |
| **Export folder** | **Empty** | Uses Litematica's folder when available, otherwise `<game>/schematics/`. A relative override starts in the game folder. |
| **Layout** | **Strip** | **Strip**, **Wall**, **Patch grid**, **Noise clusters**, **Height gradient**, **Random dither**, or **House**. |
| **Patch size** | 3 | Square side in **Patch grid**, from 1 to 16 blocks. |
| **Gap between blocks** | **Off** | One-block gap between entries. It does not apply to mixed walls or the house. |

## Tooltips and HUD

| Setting | Default | What it does |
|---|---|---|
| **Item tooltips** | **Hold Shift** | **Hold Shift**, **Always**, or **Never**. |
| **Tooltip: swatch** | **On** | Shows the colour swatch. |
| **Tooltip: hex** | **On** | Shows the hex code. |
| **Tooltip: kind** | **On** | Shows the block kind. |
| **Tooltip: texture** | **On** | Shows **Flat**, **Grainy**, or **Busy**. |
| **Tooltip: ΔE** | **On** | Shows difference from the current Match target. |
| **Readout time (seconds)** | 4 | Eyedropper readout duration, from 1 to 30 seconds. |
| **Shade scroll** | **Lighter and darker** | **Lighter and darker**, **Selected palette**, or **Off**. See [[Shade scroll]]. |
| **Shade scroll step** | 7 | How much lighter or darker each shade gets, from 2 to 20 out of 100. Available with **Lighter and darker**. |

The tooltip lines appear on indexed block items in inventory tooltips. They use the current Match target, biome, and viewing distance.

## Integrations

| Setting | Default | What it does |
|---|---|---|
| **Litematica placement** | **Where you look** | **Where you look** or **Where you stand**. Looking falls back to your position when no block is in reach. |
| **Axiom hotbars in a hotbar fill** | **Off** | Puts the blocks past the ninth into Axiom's hotbars, on Fabric. See [[Hotbar fill]]. Shown only with Axiom. Greyed out with an Axiom whose hotbars Chroma Studio doesn't know. |

The [[Axiom]] palette brush also saves its last palette, mode, **From**, **Match**, radius, and **Whole build**. These have no rows of their own. **Reset** and **Undo** for **Integrations** cover those too.

## Settings file

Settings save in `<game>/config/chromastudio/settings.json`. Missing, mistyped, or out-of-range values use their defaults. Invalid text entered on the screen turns red and leaves the setting unchanged.

See [[Resource packs and modded blocks]] for cache and reload behaviour.
