# Duskforged Weapons - Documentation

Version 1.0 | Unreal Engine 5.8+ | Content only (no C++, no plugins)

## Quick start

1. Add the product to your project from the Fab library (Epic Games Launcher or the Fab plugin in the editor).
2. The content is installed in `Content/DuskforgedWeapons/`.
3. Open `Content/DuskforgedWeapons/Maps/L_Duskforged_Showcase`. To look through one of its cameras, select `Camera_Showcase`, `Camera_Variants` or `Camera_Rack` in the Outliner and use **Pilot**.

Folder layout:

```
Content/DuskforgedWeapons/
  Maps/                     L_Duskforged_Showcase
  Materials/                M_Duskforged_Master, M_Duskforged_CursedSmoke
  Materials/Instances/      MI_* (parts, variants, bloody, smoke presets)
  Meshes/Blades|Guards|Grips|Pommels|Scabbards|Props|FX
  Textures/                 tiling textures, Masks/, Runes/
```

## Assembling a sword

Every part has its pivot on the blade axis.

| Part | Pivot | Sockets |
|---|---|---|
| Blade / Scabbard | base of the blade (where it meets the guard) | - |
| Guard | blade side of the guard | `Blade`, `Grip` |
| Grip | top of the grip | `Pommel` |
| Pommel | top of the pommel | - |

**In a Blueprint (recommended):**

1. Add a Static Mesh component for the guard. Make it the root of the weapon.
2. Add the blade (or the scabbard) as a child of the guard, with **Parent Socket** = `Blade`.
3. Add the grip as a child of the guard, with **Parent Socket** = `Grip`.
4. Add the pommel as a child of the grip, with **Parent Socket** = `Pommel`.

Any blade fits any guard, any grip fits any guard, and any pommel fits any grip. That gives 7 x 6 x 4 x 6 = 1,008 swords.

**In a level:** place the guard, then drag each other part onto it in the Outliner and snap it to the socket. Or place every part at the same location, then lower the grip by 2.6 cm and the pommel by the grip length:

| Grip | Length |
|---|---|
| LeatherShort | 10.5 cm |
| Wire | 16 cm |
| Banded | 20 cm |
| LeatherLong | 22 cm |

To attach a sword to a character, attach the guard to your hand socket. The `Grip` socket gives you the grip position.

## Variants

Each blade has these material instances in `Materials/Instances`:

| Instance | Look |
|---|---|
| `MI_Blade_<Name>_DarkSteel_Blade` | plain dark steel |
| `MI_Blade_<Name>_Cursed` | blackened steel, red to orange runes |
| `MI_Blade_<Name>_Frost` | cold steel, blue runes |
| `MI_Blade_<Name>_Holy` | pale steel, gold runes |
| `MI_Blade_<Name>_Bloody` | plain steel with blood and dirt |

**Smoke:** place `Meshes/FX/SM_FX_CursedSmoke_<Name>` at the same transform as the blade, or attach it to the blade. Then set its material to one of these:

- `MI_FX_Smoke_Cursed`
- `MI_FX_Smoke_Frost`
- `MI_FX_Smoke_Holy`

For the smoke mesh, turn off **Cast Shadow** and collision, as the showcase map does.

## Master material parameters (`M_Duskforged_Master`)

**Surface**

| Parameter | Default | What it does |
|---|---|---|
| BaseColor / EdgeColor / DirtColor | per instance | color of the surface, of worn edges and of dirt in cavities |
| RoughBase / RoughEdge / RoughDirt | per instance | roughness of each zone |
| Metallic / DirtMetallic | per instance | metalness of clean areas and of dirt |
| EdgeIntensity | 3.0 | how much edge wear shows (uses mask G) |
| DirtIntensity | 2.0 | how much cavity dirt shows (uses mask B) |
| AOStrength | 0.8 | baked AO strength (mask R) |
| Grunge, GrungeTiling | 3.0 | noise that breaks up wear and dirt |

**Detail**

| Parameter | Default | What it does |
|---|---|---|
| DetailNormal, DetailTilingU/V, NormalStrength | per slot | brushed-metal or leather detail normal |
| Scratches, ScratchIntensity, RoughScratch | per slot | fine scratches that catch the light |

**Blood**

| Parameter | Default | What it does |
|---|---|---|
| BloodAmount | 0.0 | 0 = clean, about 0.5 = splatter in the cavities, 1 = heavily covered |
| BloodColor | dark red | blood color, for example green or black for creatures |
| BloodRoughness | 0.18 | wet look (raise it for dried blood) |
| BloodTiling | 2.0 | size of the blood pattern |

**Runes**

| Parameter | Default | What it does |
|---|---|---|
| Runes | none | rune mask of the blade (`T_Blade_<Name>_Runes`) |
| RuneGlow | 0 (variants: 6 - 9) | emissive strength; 0 turns the runes off |
| RuneColorA / RuneColorB | per variant | gradient from the base to the tip of the blade |
| HaloAmount | 0.12 | soft glow around the glyphs |
| BreathSpeed / BreathMin | 0.35 / 0.25 | speed and lowest level of the pulse |

## Smoke material parameters (`M_Duskforged_CursedSmoke`)

| Parameter | Default | What it does |
|---|---|---|
| SmokeSpeed | 0.22 | how fast puffs cycle |
| SizeStart / SizeEnd | 3 / 16 | puff size (cm) when born and when it fades |
| RiseHeight | 28 | how far a puff rises (cm) |
| DriftDistance | 9 | sideways drift (cm) |
| Density | 0.45 | opacity |
| SmokeColor | per preset | color of the smoke |
| GlowStrength / GlowFalloff | 4 / 2.2 | rune-colored glow near the blade |

The smoke is a static mesh of small cards. The material turns each card toward the camera and animates it with World Position Offset, so it costs no CPU and needs no Niagara system. The mesh bounds are extended so the puffs are not culled.

## Wall rack

`SM_Prop_WallRack` is 1.95 m wide and 1.64 m tall. Place it against a wall with its hooks facing the room.

Sockets `Weapon_1` to `Weapon_7` sit on the hooks, from left to right. To hang a weapon, put its guard at the socket and turn it blade-down (Roll 180). The centre hooks (`Weapon_4`) are closer together, so a dagger fits there.

## Performance notes

- Each mesh has 3 LODs (100 / 50 / 25%) and box collision.
- A full sword is about 3,400 - 10,800 triangles at LOD0.
- Materials: about 10 texture samples for the master and 2 for the smoke. The smoke is translucent and unlit, so keep it to the weapons that matter on screen.

## Support

Studio Montelli - studiomontelliofc@gmail.com
