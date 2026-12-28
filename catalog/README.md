# Asset catalog

Complete AI-agent and human index for [Ogxcoders/RobloxAssets](https://github.com/Ogxcoders/RobloxAssets) (`main`, **92 repo files**, **1570.9 MB**, **2618 catalog codes**, **2,247 unpacked archive entries**).

<!-- CLEANUP_START -->
> **GitHub Cleanup Status:** **46 files (1552.6 MB)** verified on Google Drive `Assets/` (`01_Zips/` + `02_Raw/`) were removed from GitHub `main` to keep this repo lightweight. **26 newly uploaded files (1571.1 MB)** under `texture/juios/` (`12` new packs: `ahenwy`, `azzvik`, `dxvrso`, `hbfeyx`, `hyzdu`, `ijwdxt`, `lycczt`, `mngtb`, `onlcpu`, `pcmaq`, `reibva`, `sscflx`) remain on GitHub **pending upload to Google Drive** — listed in `pending_drive_upload_files[]` inside [repo_index.json](repo_index.json).
<!-- CLEANUP_END -->

<!-- GDRIVE_START -->
## Google Drive Storage (`Assets/`)

Primary full-file storage lives in Google Drive (`Assets/`):
- **Root folder:** [https://drive.google.com/drive/folders/18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o](https://drive.google.com/drive/folders/18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o) (`18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o`)
- **`01_Zips/`** (`1Ybf3GzFWrvFd16g9KTI2Pe9en0kf5I-A`): **20** complete joined `.zip` packs (**1543.43 MB**) — no `.part-*` splits needed.
- **`02_Raw/`** (`1bYcqBWTf3PKp-BS90tvL0w69NsRI2IDr`): **2265** unzipped files (**2107.0 MB**, 2055 unique by SHA-256, 210 exact duplicates flagged via `duplicate_of`).
- **`03_Catalog_Backup/`** (`1mE7CwQz6jq0kW3bfEBLd7QsX_nySiDVE`): backup copy of catalog files.
- **Machine indexes:** [drive_index.json](drive_index.json) (all Drive IDs, SHA-256, URLs, `gdown_cmd`), [drive_files.csv](drive_files.csv) (flat CSV), [codes.csv](codes.csv) (enriched with `drive_zip_id`, `drive_raw_id`, `gdown_cmd`).

**How AI agents fetch a single file without downloading a full pack:**
- Signed-in agent (`rclone`): `rclone copy "gdrive:<drive_path>" ./`
- Public agent (after `Assets/` is shared as *Anyone with the link → Viewer*): `gdown <drive_file_id>`
<!-- GDRIVE_END -->

## AI Agent Quick-Start (start here)

| File | Format | Use it for |
| --- | --- | --- |
| [repo_index.json](repo_index.json) | JSON | Single machine-readable manifest: every repo file (`raw_url`, `sha`, `bytes`), split-archive join commands, category map (`A`–`X`), and guides. |
| [repo_files.csv](repo_files.csv) | CSV | Flat list of all 92 files directly in the GitHub repo with exact `path`, `bytes`, `sha`, `raw_url`, and `split_group`. |
| [codes.csv](codes.csv) | CSV | All **2618 asset codes** (`A1`–`X937`) mapped to exact `repo_path`, `archive_member`, and `location_status`. |
| [all_files.csv](all_files.csv) | CSV | All 2,295 `repo` + `unpacked` archive entries with `repo_path`, `split_group`, and `raw_url`. |

**Lookup workflow:** pick a code (e.g., `Hero: I1 + Q27 + R14` / `Lighting: V4` / `World: T12` / `Sound: X57`) → look up `repo_path` and `archive_member` in [codes.csv](codes.csv) → fetch the zip (or join split parts below) → extract `archive_member`.

## Code → Exact Repository Location Map (`A`–`X`)

| Code | Category | Count | Exact Repo Location | Status / Notes |
| --- | --- | ---: | --- | --- |
| [A](#a) | Rig Vault characters | 19 | `RobloxRigVault_Free_Release.zip` | A14 has hair + beanie |
| [B](#b) | Starter Rigs | 7 | `Roblox Starter Rigs v1.2.zip` | Mostly blank bodies |
| [C](#c) | Rigs Suite R15/R6 bodies | 12 | `RobloxRigsSuite.zip` | Some textures missing/striped |
| [D](#d) | Fluid Rig, ViRig, Comix rig | 7 | `Fluid Rig E2.zip`, `ViRig_Addon_1_2_1.zip`, `BlockyRigByComixProd.blend` | `D7` = `BlockyRigByComixProd.blend` (missing texture) |
| [E](#e) | Hair, hats, accessories | 11 | `RobloxRigVault_Free_Release.zip` | Extracted from Rig Vault rigs |
| [F](#f) | Faces and expressions | 449 | `Content.zip` (`Roblox HD Faces.zip`), `Fluid Rig E2.zip` | Exact member paths in `codes.csv` |
| [G](#g) | Clothing fabrics & patterns | 34 | `Starter-Clothing-Kit.zip` (`G1`–`G25`), `texture/juios/ypoknv/Materials_Fabric_03_split/` (`G26`–`G34`) | Split zip for `G26`–`G34` |
| [H](#h) | Belts, buttons, shoes, zips, shading | 61 | `Starter-Clothing-Kit.zip` | `Starter-Clothing-Kit/Files/` |
| [I](#i) | Bacon boy & girl | 2 | `CTR-Pack-split/CTR-Pack.zip.part-00..01` | `CTR-Pack/CTR Template 1.2.blend` |
| [J](#j) | Skies, effects, thumbnail assets | 104 | `CTR-Pack-split/CTR-Pack.zip.part-00..01` | `CTR-Pack/CTR Asset Pack.psd` |
| [K](#k) | Textures inside rigs | 56 | Rig zips (`Fluid Rig E2`, `RigVault`, `RigsSuite`, `Starter Rigs`, `ViRig`) | Exact matches in `codes.csv` |
| [L](#l) | Rig Vault icons | 50 | `RobloxRigVault_Free_Release.zip` | `Rigs/ICONS/*.webp` |
| [M](#m) | Rhino lighting moods | 50 | `RhinoLighting.zip` | `Rhino Lightrooms/Images/*.png` |
| [N](#n) | Outfit pack item names | 243 | `AvatarPack.zip` | Names only from 4 `.rbxl` files |
| [P](#p) | Poses | 311 | `PosingPack.zip` | Single held poses |
| [Q](#q) | Eyes | 29 | `Fluid Rig E2.zip`, `RobloxRigsSuite.zip` | Mix with any `R` mouth |
| [R](#r) | Mouths | 34 | `Fluid Rig E2.zip`, `RobloxRigsSuite.zip` | Mix with any `Q` eyes |
| [S](#s) | Face extras & add-on images | 14 | `Fluid Rig E2.zip`, `RobloxRigsSuite.zip`, `RobloxRigVault_Free_Release.zip` | Exact paths in `codes.csv` |
| [T](#t) | World PBR textures (6 packs × 9) | 54 | `texture/juios/` (see table below) | Exact zip + member path in `codes.csv` |
| [U](#u) | Kenney fantasy textures | 117 | **Not in this repo** (preview sheet only) | `catalog/images/20_Kenney_Textures.jpg` only |
| [V](#v) | Action Lightrooms & Head PFP light | 16 | `ActionLightroomsDEMO.zip` (`V1`–`V15`), `Head-PFP-Lightroom.zip` (`V16`) | Lighting presets |
| [W](#w) | Stylized fantasy tree | 1 | `Stylized Fantasy Tree 3.2.blend` | Guide: `Tree Parameters.pdf` |
| [X](#x) | Sound effects | 937 | `SFX-Pack-split/1000+UR.FASTEDITOR SFX.zip.part-00..04` | Exact inner path in `codes.csv` |

*(Note: letter `O` is unused in the code scheme.)*

## Complete Repository File Map

### Split Archives (must be joined before unzipping)

| Output Zip | Repo Parts | Combined Size | Contents |
| --- | --- | ---: | --- |
| `CTR-Pack.zip` | `CTR-Pack-split/CTR-Pack.zip.part-00` .. `part-01` | 101.05 MB | `I1`–`I2`, `J1`–`J104` |
| `1000+UR.FASTEDITOR SFX.zip` | `SFX-Pack-split/1000+UR.FASTEDITOR SFX.zip.part-00` .. `part-04` | 464.10 MB | `X1`–`X937` |
| `Materials_GlassWindows_01.zip` | `texture/juios/csodk/Materials_GlassWindows_01_split/*.part-00` .. `part-02` | 229.07 MB | 9 Glass/Window PBR materials (`T`) |
| `Materials_Wood_02.zip` | `texture/juios/sLFhm/Materials_Wood_02_split/*.part-00` .. `part-02` | 271.73 MB | 9 Wood 4K PBR materials (`T`) |
| `Materials_Fabric_03.zip` | `texture/juios/ypoknv/Materials_Fabric_03_split/*.part-00` .. `part-01` | 155.54 MB | 9 Fabric PBR materials (`T`, `G26`–`G34`) |

- **Bash join:** `cat <folder>/<name>.zip.part-* > <name>.zip`
- **Exact Bash & PowerShell join commands:** `split_archives[]` inside [repo_index.json](repo_index.json).

### `texture/juios/` — Julio Sillet Free PBR Material Packs (6 packs, 14 files)

*(Note: root `README.md` mentions "3 downloaded", while `texture/juios/` actually contains all **6** packs below.)*

| Folder | Product | Files in Repo |
| --- | --- | --- |
| `texture/juios/sLFhm/` | Material Pack Wood - 02 | `Materials_Wood_02_split/Materials_Wood_02.zip.part-00..02` (271.73 MB) |
| `texture/juios/ypoknv/` | Materials Fabric 03 | `Materials_Fabric_03_split/Materials_Fabric_03.zip.part-00..01` (155.54 MB) |
| `texture/juios/csodk/` | Materials Glass Windows 01 | `Materials_GlassWindows_01_split/Materials_GlassWindows_01.zip.part-00..02` (229.07 MB) |
| `texture/juios/gsbsgn/` | Stylized Grass & Dirt | `Stylized_GrassAndDirt.zip` (19.17 MB) |
| `texture/juios/pphhcc/` | Stylized Concrete | `Materials_Stylized_Concrete.zip` (26.51 MB), `Preview.jpg` (4.10 MB) |
| `texture/juios/tubzew/` | Stylized Bricks & Plaster | `Materials_Stylized_BricksPlaster.zip` (29.02 MB), `Render_Thumb.jpg` (1.11 MB) |

### Root Archives & Direct Assets

| File | Size | Codes / Purpose |
| --- | ---: | --- |
| `ActionLightroomsDEMO.zip` | 0.53 MB | `V1`–`V15` |
| `AvatarPack.zip` | 2.09 MB | `N1`–`N243` (4 `.rbxl` files) |
| `BlockyRigByComixProd.blend` | 0.80 MB | `D7` (missing texture) |
| `Content.zip` | 14.56 MB | `F` (HD Faces), rig copies |
| `Fluid Rig E2.zip` | 24.51 MB | `D`, `F`, `K`, `Q`, `R`, `S` |
| `Head-PFP-Lightroom.zip` | 0.10 MB | `V16` |
| `PosingPack.zip` | 16.01 MB | `P1`–`P311` |
| `RhinoLighting.zip` | 41.35 MB | `M1`–`M50` + lighting add-on |
| `Roblox Starter Rigs v1.2.zip` | 2.63 MB | `B1`–`B7` |
| `RobloxRigVault_Free_Release.zip` | 33.74 MB | `A1`–`A19`, `E1`–`E11`, `L1`–`L50` |
| `RobloxRigsSuite.zip` | 22.08 MB | `C1`–`C12`, `K`, `Q`, `R`, `S` |
| `Starter-Clothing-Kit.zip` | 88.92 MB | `G1`–`G25`, `H1`–`H61`, templates |
| `Stylized Fantasy Tree 3.2.blend` | 2.80 MB | `W1` |
| `ViRig_Addon_1_2_1.zip` | 0.71 MB | `D` (ViRig) + add-on |

### Guides & Documentation (13 files)

- `Tree Parameters.pdf` (for `Stylized Fantasy Tree 3.2.blend`)
- `README.md`, `texture/juios/README.md`
- 11 tutorial `.txt` files at repo root (exact names & raw URLs in [repo_files.csv](repo_files.csv) and [repo_index.json](repo_index.json)).

## Visual Sheets

<a id="a"></a>

## A: Rig Vault characters (19)

A14 has hair and a beanie.

![A](images/1_Characters_RigVault.jpg)

<a id="b"></a>

## B: Starter Rigs (7)

Mostly blank bodies; add a face and clothes.

![B](images/2_Characters_Starter.jpg)

<a id="c"></a>

## C: Rigs Suite R15 bodies (12, R6 versions also exist)

Some show missing textures or render stripes.

![C](images/3_Characters_RigsSuite.jpg)

<a id="d"></a>

## D: Fluid Rig, ViRig, Comix rig (7)

D7 renders pink (missing texture).

![D](images/4_Characters_Other.jpg)

<a id="e"></a>

## E: Hair, hats and accessories (11)

![E](images/5_Accessories.jpg)

<a id="f"></a>

## F: Faces and expressions (449)

![F](images/6_Faces_1.jpg)
![F](images/6_Faces_2.jpg)
![F](images/6_Faces_3.jpg)
![F](images/6_Faces_4.jpg)
![F](images/6_Faces_5.jpg)

<a id="g"></a>

## G: Clothing fabrics and patterns (34)

![G](images/7_Clothing_Fabrics.jpg)

<a id="h"></a>

## H: Belts, buttons, pockets, shoes, zips, shading (61)

![H](images/8_Clothing_Details.jpg)

<a id="i"></a>

## I: Bacon boy and girl with hair and outfits (2)

![I](images/10_Bacon_Characters.jpg)

<a id="j"></a>

## J: Skies, effects and thumbnail assets (104)

![J](images/11_Assets_1.jpg)
![J](images/11_Assets_2.jpg)
![J](images/11_Assets_3.jpg)

<a id="k"></a>

## K: Textures inside the rigs (56)

![K](images/12_Rig_Textures.jpg)

<a id="l"></a>

## L: Rig Vault icons (50)

Many are of characters not in the free release.

![L](images/13_RigVault_Icons.jpg)

<a id="m"></a>

## M: Rhino lighting moods (50)

![M](images/14_Lighting.jpg)

<a id="n"></a>

## N: Outfit pack item names (243)

Names only, no 3D previews.

![N](images/15_Outfit_Item_Names_1.jpg)
![N](images/15_Outfit_Item_Names_2.jpg)

<a id="p"></a>

## P: Poses (311)

Single held poses.

![P](images/9_Poses_1.jpg)
![P](images/9_Poses_2.jpg)
![P](images/9_Poses_3.jpg)
![P](images/9_Poses_4.jpg)

<a id="q"></a>

## Q: Eyes (29)

Mix with any mouth.

![Q](images/16_Eyes.jpg)

<a id="r"></a>

## R: Mouths (34)

Mix with any eyes.

![R](images/17_Mouths.jpg)

<a id="s"></a>

## S: Face extras and add-on images (14)

![S](images/18_Face_Extras.jpg)

<a id="t"></a>

## T: World textures (54)

![T](images/19_World_Textures.jpg)

<a id="u"></a>

## U: Kenney fantasy textures (117)

From the separately uploaded Kenney zip; the images are only in this catalog.

![U](images/20_Kenney_Textures.jpg)

<a id="v"></a>

## V: Action Lightrooms presets and head picture light (16)

![V](images/22_Lighting_2.jpg)

<a id="w"></a>

## W: Stylized fantasy tree

![W](images/23_Tree.jpg)

<a id="x"></a>

## X: Sound effects (937)

Not listened to. Many names point to games, shows and memes; check rights before public use.

![X](images/21_Sounds_01.jpg)
![X](images/21_Sounds_02.jpg)
![X](images/21_Sounds_03.jpg)
![X](images/21_Sounds_04.jpg)
![X](images/21_Sounds_05.jpg)
![X](images/21_Sounds_06.jpg)
![X](images/21_Sounds_07.jpg)
![X](images/21_Sounds_08.jpg)
![X](images/21_Sounds_09.jpg)

## Limits

- The outfit pack (`.rbxl`) has item names only.
- Install video: sampled frames only; it shows how to install a lighting add-on.
- Add-on code: searched for risky commands, not read line by line.
- Video story script: not yet provided.
