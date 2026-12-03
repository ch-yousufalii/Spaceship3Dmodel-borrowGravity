# Spaceship 3D Model – Borrow Gravity

A collection of 3D spaceship and space-station assets: one exterior ship and six interior sets (hallways, control room, mechanical/pipe room, crew quarters, hangar).

> **About the images:** the **Preview render** images are Blender renders of the models, stored in [`previews/`](./previews). The smaller images under them are the **base color texture maps**, so they show the materials, not the scene. Models without a render can be viewed by opening the source file in Blender (or any tool that reads FBX).

## Previews

| [SpaceShip](./SpaceShip) | [Interior-001](./Interior-001) |
|---|---|
| [<img src="./previews/SpaceShip.png" width="400">](./SpaceShip) | [<img src="./previews/Interior-001.png" width="400">](./Interior-001) |
| [**Interior-004**](./Interior-004) | [**Interior-005**](./Interior-005) |
| [<img src="./previews/Interior-004.png" width="400">](./Interior-004) | [<img src="./previews/Interior-005.png" width="400">](./Interior-005) |

## Folder overview

| Folder | What it is | Main file | Format | Textures |
|---|---|---|---|---|
| [SpaceShip](./SpaceShip) | Spaceship exterior | [`source/SpaceShip.zip`](./SpaceShip/source/SpaceShip.zip) | `.blend`, `.fbx`, `.obj` (zipped) | Yes (PBR, 4K) |
| [Interior-001](./Interior-001) | Space station scene (rooms, railings, columns, InfoBot) | [`Space Station Scene.blend`](./Interior-001/Space%20Station%20Scene.blend) | `.blend` | Yes (PBR) |
| [Interior-002](./Interior-002) | Ship hallway | [`source/Ship Hallway.fbx`](./Interior-002/source/Ship%20Hallway.fbx) | `.fbx` | No |
| [Interior-003](./Interior-003) | Full hallways and crew quarters (beds, doors, pipes) | [`source/ALIEN.fbx`](./Interior-003/source/ALIEN.fbx) | `.fbx` | Yes (PBR) |
| [Interior-004](./Interior-004) | Interior with control room (no textures) | [`source/SpaceShip.zip`](./Interior-004/source/SpaceShip.zip) | `.blend` (zipped) | No |
| [Interior-005](./Interior-005) | Mechanical room with pipes | [`source/Space Ship - Mechanical Room 01.fbx`](./Interior-005/source/Space%20Ship%20-%20Mechanical%20Room%2001.fbx) | `.fbx` | Yes |
| [interior-006](./interior-006) | Sci-fi hangar interior | [`source/star wars hangar.rar`](./interior-006/source/star%20wars%20hangar.rar) | `.rar` archive | Inside the archive |
| [Interior-007](./Interior-007) | Short low-poly hallway | [`source/statek.fbx`](./Interior-007/source/statek.fbx) | `.fbx` | Displacement map only |

---

## SpaceShip

The exterior of the spaceship.

**Preview render:** [`previews/SpaceShip.png`](./previews/SpaceShip.png)

[<img src="./previews/SpaceShip.png" width="700">](./previews/SpaceShip.png)

- **Source:** [`SpaceShip/source/SpaceShip.zip`](./SpaceShip/source/SpaceShip.zip) contains `SpaceShip.blend`, `SpaceShip.fbx`, `StarShip2.obj` + `StarShip2.mtl`, and `Texture.zip`
- **Textures:** [`SpaceShip/textures`](./SpaceShip/textures): Base color, Metallic, Roughness, Normal (DirectX), Emissive, Mixed AO

| Base color | Emissive |
|---|---|
| <img src="./SpaceShip/textures/Material.001_Base_color.jpg" width="300"> | <img src="./SpaceShip/textures/Material.001_Emissive.jpg" width="300"> |

**To use it:** unzip `SpaceShip.zip`, then open `SpaceShip.blend` in Blender or import `SpaceShip.fbx` / `StarShip2.obj` into your engine. Hook up the textures from the `textures` folder (use the DirectX normal map for Unreal/DirectX; flip green for OpenGL/Unity/Blender).

---

## Interior-001: Space Station Scene

A space station interior with rooms, railings, columns, an outside shell and an "InfoBot / Panic Bot" prop.

**Preview render:** [`previews/Interior-001.png`](./previews/Interior-001.png)

[<img src="./previews/Interior-001.png" width="700">](./previews/Interior-001.png)

- **Source:** [`Interior-001/Space Station Scene.blend`](./Interior-001/Space%20Station%20Scene.blend)
- **Textures:** in the same folder: `color`, `metalness`, `rough`, `nmap` (normal) for each material: `Room_1_Done`, `out_side`, `Railings`, `column`, `t1`, `texture_3`, `InfoBot_Panic_Bot`

| Room | Outside | Railings | InfoBot |
|---|---|---|---|
| <img src="./Interior-001/Room_1_Done_UVMap_color_3.jpg" width="180"> | <img src="./Interior-001/out_side_UVMap_color.jpg" width="180"> | <img src="./Interior-001/Railings_texture_UVMap_color.jpg" width="180"> | <img src="./Interior-001/InfoBot_Panic_Bot_color.jpg" width="180"> |

**To use it:** open the `.blend` in Blender. If textures appear pink, use *File → External Data → Find Missing Files* and point it at the `Interior-001` folder.

---

## Interior-002: Ship Hallway

A single spaceship hallway section.

- **Source:** [`Interior-002/source/Ship Hallway.fbx`](./Interior-002/source/Ship%20Hallway.fbx)
- **Textures:** none included
- **Preview:** no images available

**To use it:** import the FBX into Blender / Unity / Unreal and assign your own materials.

---

## Interior-003: Full Hallways and Crew Quarters

Full hallway set with crew quarters: beds, pillows, bed supports, door pads, foot stands, painted pipes, metal bars, floor and logo decals.

- **Source:** [`Interior-003/source/ALIEN.fbx`](./Interior-003/source/ALIEN.fbx)
- **Textures:** [`Interior-003/textures`](./Interior-003/textures): Base color, Metallic, Roughness, Normal (OpenGL and DirectX), Emissive, Opacity

| Painted metal | Pipes | Bed sheets | Door pad | Logo decals |
|---|---|---|---|---|
| <img src="./Interior-003/textures/METAL-PAINT_INST_basecolor.png" width="150"> | <img src="./Interior-003/textures/PAINT_PIPES_INST_basecolor.png" width="150"> | <img src="./Interior-003/textures/bedsheet-pillows_Base_color.png" width="150"> | <img src="./Interior-003/textures/DOOR-PAD_Base_color.png" width="150"> | <img src="./Interior-003/textures/LOGODECALS.png" width="150"> |

**To use it:** import `ALIEN.fbx`, then assign the textures by name (e.g. `DOOR-PAD_*` → door pad material). Use the `_Normal_OpenGL` maps in Blender/Unity and `_Normal_DirectX` in Unreal.

---

## Interior-004: Control Room (untextured)

Spaceship interior that includes a control room. Modelled only, no textures.

**Preview render:** [`previews/Interior-004.png`](./previews/Interior-004.png)

[<img src="./previews/Interior-004.png" width="700">](./previews/Interior-004.png)

- **Source:** [`Interior-004/source/SpaceShip.zip`](./Interior-004/source/SpaceShip.zip) contains `SpaceShip.blend` (~160 MB unzipped)
- **Textures:** none

**To use it:** unzip, open `SpaceShip.blend` in Blender, and add materials.

---

## Interior-005: Mechanical Room (pipes)

A mechanical room full of pipes and machinery.

**Preview render:** [`previews/Interior-005.png`](./previews/Interior-005.png)

[<img src="./previews/Interior-005.png" width="700">](./previews/Interior-005.png)

- **Source:** [`Interior-005/source/Space Ship - Mechanical Room 01.fbx`](./Interior-005/source/Space%20Ship%20-%20Mechanical%20Room%2001.fbx)
- **Textures:** [`Interior-005/textures`](./Interior-005/textures): exported as `Image_N.png`. Files with `@channels=G` / `@channels=B` are single channels split from packed maps (usually roughness / metallic).

| Sample | Sample | Sample |
|---|---|---|
| <img src="./Interior-005/textures/Image_62.png" width="200"> | <img src="./Interior-005/textures/Image_66.png" width="200"> | <img src="./Interior-005/textures/Image_59.png" width="200"> |

**To use it:** import the FBX. Most engines will pick up the textures automatically if the `textures` folder stays next to `source`.

---

## interior-006: Hangar

A sci-fi hangar interior.

- **Source:** [`interior-006/source/star wars hangar.rar`](./interior-006/source/star%20wars%20hangar.rar)
- **Preview:** no images available

**To use it:** extract the `.rar` (7-Zip, WinRAR or `unrar x`), then open or import the model inside.

---

## Interior-007: Short Low-poly Hallway

A short, low-poly hallway section.

- **Source:** [`Interior-007/source/statek.fbx`](./Interior-007/source/statek.fbx)
- **Textures:** [`Interior-007/textures/corrugated_iron_02_disp_4k.png`](./Interior-007/textures/corrugated_iron_02_disp_4k.png) (corrugated iron displacement map, 4K)
- **Preview:** no images available

**To use it:** import the FBX and use the displacement map on the corrugated metal surfaces.

---

## Getting started

```bash
git clone https://github.com/ch-yousufalii/Spaceship3Dmodel-borrowGravity.git
cd Spaceship3Dmodel-borrowGravity
```

1. Pick a folder from the table above.
2. Unzip/extract the file in `source/` if it's an archive.
3. Open `.blend` files in **Blender** (3.x or newer recommended). Import `.fbx` / `.obj` into Blender, Unity or Unreal.
4. Connect the textures in the folder's `textures/` directory to the matching materials.

## TODO

- Add preview renders for Interior-002, Interior-003, interior-006 and Interior-007 to [`previews/`](./previews).
