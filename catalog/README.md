# Asset catalog

Central AI-agent & human catalog for **Ogxcoders/RobloxAssets**.
- **Google Drive `Assets/`** ([open folder](https://drive.google.com/drive/folders/18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o)): holds **all 20 complete `.zip` packs (1543.43 MB)** in `01_Zips/` and **all 2265 unzipped files (2107.0 MB)** in `02_Raw/` (`2055` unique by SHA-256, `210` exact duplicates flagged).
- **GitHub `main`**: holds this lightweight catalog, preview sheets, docs, **9 VFX & animation files (42.38 MiB)** under `vfx/` & `animations/`, and **26 newly added files (1571.07 MB)** pending migration to Drive.

## AI Agent Quick-Start

| File | Format | What It Contains |
| --- | --- | --- |
| [repo_index.json](repo_index.json) | JSON (`v4.0`) | Master manifest: Google Drive folder IDs, category map (`A`–`X`), Drive guides, live GitHub docs, and pending Drive uploads. |
| [drive_index.json](drive_index.json) | JSON | Every file on Google Drive (`20` zips + `2,265` raw files) with `drive_file_id`, `drive_path`, `drive_url`, `gdown_cmd`, `bytes`, `sha256`, `duplicate_of`. |
| [drive_files.csv](drive_files.csv) | CSV | Flat 2,285-row version of `drive_index.json`. |
| [codes.csv](codes.csv) | CSV | All **2,618 asset codes (`A1`–`X937`)** with `location_status`, `drive_zip_id`, `drive_raw_id`, `archive_member`, and `gdown_cmd`. |
| [all_files.csv](all_files.csv) | CSV | All **2,295 archive/repo entries** updated with `storage_location`, `drive_zip_id`, `drive_raw_id`, `drive_url`, `gdown_cmd`, `sha256`, and `duplicate_of`. |
| [repo_files.csv](repo_files.csv) | CSV | Flat list of the **87 files** currently sitting on GitHub `main`. |

**Fetch one single asset fast (no full-zip download needed):**
- **Signed-in agent (`rclone`):** `rclone copy "gdrive:<drive_raw_path>" ./`
- **Public / unauthenticated agent (`gdown`, public — no login required):** `gdown <drive_raw_id>` *(or `<drive_zip_id>` for full multi-file packs)*

<!-- PUBLIC_DRIVE_START -->
## Public Google Drive Access (No Login Required for AI Agents)

**Public Root Folder:** [https://drive.google.com/drive/folders/18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o](https://drive.google.com/drive/folders/18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o) (`anyoneWithLink`, role: `reader` — verified `2026-12-28T16:26:56Z`)

### How Any AI Agent Should Download Assets

1. **Look up the exact `drive_file_id`** first (never guess folder paths — read the lightweight index on GitHub):
   - Asset codes (`A1`–`X937`): [`codes.csv`](codes.csv)
   - Full RobloxAssets Drive files (20 zips + 2,265 raw files): [`drive_index.json`](drive_index.json) / [`drive_files.csv`](drive_files.csv)
   - External 3D Filmmaking Library (54 files, 75.04 GB): [`external_library_index.json`](external_library_index.json) / [`external_library_files.csv`](external_library_files.csv)
2. **Download a single file (recommended — fast, works for files >100 MB):**
   ```bash
   pip install -q gdown
   gdown <drive_file_id>
   ```
   *Example (download 1 zip without login):*
   ```bash
   gdown 14Oc3pADgiTrB8bOzLb4nYBq8pCjPaPYl   # Head-PFP-Lightroom.zip
   ```
3. **Direct URL (small files under ~100 MB only):**
   ```text
   https://drive.google.com/uc?export=download&id=<drive_file_id>
   ```
   *(For files >100 MB, plain `curl` hits Google's virus-scan HTML page — always use `gdown`.)*
4. **Download a subfolder (up to ~50 files per folder):**
   ```bash
   gdown --folder "https://drive.google.com/drive/folders/<folder_id>"
   ```
   *(Subfolder IDs are stored in `repo_index.json` under `google_drive` and `external_3d_library.category_folders`.)*
5. **Owner / signed-in agents (fastest, no public download quota):**
   ```bash
   rclone copy "gdrive:<drive_path>" ./
   ```
6. **Rate-limit fallback:** If a public file hits Google Drive's temporary 24-hour quota, grab the matching unzipped file from `02_Raw/` (or the parent `.zip` from `01_Zips/`), or use a signed-in account.
<!-- PUBLIC_DRIVE_END -->

## Code → Storage Location Map (`A`–`X`)

| Code | Category | Count | Storage Status | Primary Google Drive Location |
| --- | --- | ---: | --- | --- |
| [A](#a) | Rig Vault characters | 19 | `on_drive_zip` | `Assets/01_Zips/Rigs/RobloxRigVault_Free_Release.zip` |
| [B](#b) | Starter Rigs | 7 | `on_drive_zip` | `Assets/01_Zips/Rigs/Roblox Starter Rigs v1.2.zip` |
| [C](#c) | Rigs Suite R15/R6 bodies | 12 | `on_drive_zip` | `Assets/01_Zips/Rigs/RobloxRigsSuite.zip` |
| [D](#d) | Fluid Rig, ViRig, Comix rig | 7 | `on_drive_zip_and_raw` | `Fluid Rig E2.zip`, `ViRig_Addon_1_2_1.zip`, `02_Raw/Rigs/BlockyRigByComixProd.blend` |
| [E](#e) | Hair, hats, accessories | 11 | `on_drive_zip` | `Assets/01_Zips/Rigs/RobloxRigVault_Free_Release.zip` |
| [F](#f) | Faces & expressions | 449 | `on_drive_zip_and_raw` | `Content.zip` / `Fluid Rig E2.zip` + individual PNGs in `02_Raw/` |
| [G](#g) | Clothing fabrics & patterns | 34 | `on_drive_zip_and_raw` | `Starter-Clothing-Kit.zip` (`G1`–`G25`), `Materials_Fabric_03.zip` (`G26`–`G34`) |
| [H](#h) | Belts, buttons, shoes, zips | 61 | `on_drive_zip_and_raw` | `Starter-Clothing-Kit.zip` + `02_Raw/Clothing/` |
| [I](#i) | Bacon boy & girl | 2 | `on_drive_zip` | `Assets/01_Zips/Characters_And_Faces/CTR-Pack.zip` (`CTR Template 1.2.blend`) |
| [J](#j) | Skies, effects, thumbnails | 104 | `on_drive_zip` | `Assets/01_Zips/Characters_And_Faces/CTR-Pack.zip` (`CTR Asset Pack.psd`) |
| [K](#k) | Textures inside rigs | 56 | `on_drive_zip_and_raw` | Rig zips + extracted textures in `02_Raw/` |
| [L](#l) | Rig Vault icons | 50 | `on_drive_zip_and_raw` | `RobloxRigVault_Free_Release.zip` + `02_Raw/Rigs/` |
| [M](#m) | Rhino lighting moods | 50 | `on_drive_zip_and_raw` | `RhinoLighting.zip` + `02_Raw/Lighting/` |
| [N](#n) | Outfit pack item names | 243 | `on_drive_zip` | `Assets/01_Zips/Characters_And_Faces/AvatarPack.zip` (`.rbxl` names only) |
| [P](#p) | Poses | 311 | `on_drive_zip` | `Assets/01_Zips/Poses/PosingPack.zip` |
| [Q](#q) | Eyes | 29 | `on_drive_zip` | `Fluid Rig E2.zip`, `RobloxRigsSuite.zip` |
| [R](#r) | Mouths | 34 | `on_drive_zip` | `Fluid Rig E2.zip`, `RobloxRigsSuite.zip` |
| [S](#s) | Face extras & add-on images | 14 | `on_drive_zip_and_raw` | Rig zips + `02_Raw/` |
| [T](#t) | World PBR textures (6 packs × 9) | 54 | `on_drive_zip_and_raw` | `01_Zips/Textures_JulioSillet/` + `02_Raw/Textures_JulioSillet/` |
| [U](#u) | Kenney fantasy textures | 117 | `preview_only_external` | **Preview only** (`catalog/images/20_Kenney_Textures.jpg`); source not stored |
| [V](#v) | Action Lightrooms & Head PFP light | 16 | `on_drive_zip` | `ActionLightroomsDEMO.zip` (`V1`–`V15`), `Head-PFP-Lightroom.zip` (`V16`) |
| [W](#w) | Stylized fantasy tree | 1 | `on_drive_raw` | `Assets/02_Raw/Environment/Stylized Fantasy Tree 3.2.blend` |
| [X](#x) | Sound effects | 937 | `on_drive_zip_and_raw` | `1000+UR.FASTEDITOR SFX.zip` + all individual audio files in `02_Raw/SFX/` |

*(Letter `O` is unused.)*

## Complete `.zip` Packs on Google Drive (`Assets/01_Zips/`)

*(All 5 previously split GitHub archives are already joined into complete `.zip` files on Drive.)*

| Drive Path (`Assets/01_Zips/...`) | Size | Drive File ID | Download Command |
| --- | ---: | --- | --- |
| `Characters_And_Faces/AvatarPack.zip` | 2.09 MB | `1PuXq7qAgsE8KxQrUXG4B2qaSPzYXdUvg` | `gdown 1PuXq7qAgsE8KxQrUXG4B2qaSPzYXdUvg` |
| `Characters_And_Faces/CTR-Pack.zip` | 101.05 MB | `1RsFztLXug6gxyF7IaANeBnzDZ6-wvSwI` | `gdown 1RsFztLXug6gxyF7IaANeBnzDZ6-wvSwI` |
| `Characters_And_Faces/Content.zip` | 14.56 MB | `1UIHMDHeR4JDqJ73ThHZQJw-T8gUv6NMd` | `gdown 1UIHMDHeR4JDqJ73ThHZQJw-T8gUv6NMd` |
| `Clothing/Starter-Clothing-Kit.zip` | 88.92 MB | `1Fum1lIeQpFX804gOMOp0FhXRHHCBurMU` | `gdown 1Fum1lIeQpFX804gOMOp0FhXRHHCBurMU` |
| `Lighting/ActionLightroomsDEMO.zip` | 0.53 MB | `1t92lXaLF9EYsjgIkCxBdi0ziPZe7QOtk` | `gdown 1t92lXaLF9EYsjgIkCxBdi0ziPZe7QOtk` |
| `Lighting/Head-PFP-Lightroom.zip` | 0.1 MB | `14Oc3pADgiTrB8bOzLb4nYBq8pCjPaPYl` | `gdown 14Oc3pADgiTrB8bOzLb4nYBq8pCjPaPYl` |
| `Lighting/RhinoLighting.zip` | 41.35 MB | `1se_L4S0p_xOgCPy8qCJ8PZoHOEYZ8VvJ` | `gdown 1se_L4S0p_xOgCPy8qCJ8PZoHOEYZ8VvJ` |
| `Poses/PosingPack.zip` | 16.01 MB | `1Qp0e6M2NY-PbK8ce6BOcbc8VrACfZayf` | `gdown 1Qp0e6M2NY-PbK8ce6BOcbc8VrACfZayf` |
| `Rigs/Fluid Rig E2.zip` | 24.51 MB | `1NS_-IS18FjbED65NRK0DRsnGHwK5EIwI` | `gdown 1NS_-IS18FjbED65NRK0DRsnGHwK5EIwI` |
| `Rigs/Roblox Starter Rigs v1.2.zip` | 2.63 MB | `1boYrFxIV5AWu8WqKPTMw8ekksj-KEl5f` | `gdown 1boYrFxIV5AWu8WqKPTMw8ekksj-KEl5f` |
| `Rigs/RobloxRigVault_Free_Release.zip` | 33.74 MB | `1594Dm2aYcLHz5H-Otyhdv-mFswrEEb8V` | `gdown 1594Dm2aYcLHz5H-Otyhdv-mFswrEEb8V` |
| `Rigs/RobloxRigsSuite.zip` | 22.08 MB | `1M6rXUIQwVn3mA4Z_r6KqNA-r0wvwK2np` | `gdown 1M6rXUIQwVn3mA4Z_r6KqNA-r0wvwK2np` |
| `Rigs/ViRig_Addon_1_2_1.zip` | 0.71 MB | `10anw8b1_5C_Yd5KQ0Gd_Zn4avQN7j6wY` | `gdown 10anw8b1_5C_Yd5KQ0Gd_Zn4avQN7j6wY` |
| `SFX/1000+UR.FASTEDITOR SFX.zip` | 464.1 MB | `1FnirtRtbfoROKNjaEh7ZIVxY7mL0nS15` | `gdown 1FnirtRtbfoROKNjaEh7ZIVxY7mL0nS15` |
| `Textures_JulioSillet/Materials_Fabric_03.zip` | 155.54 MB | `14U4X8cMN8HFEMDpNm2J8OaX4GLr5uRGX` | `gdown 14U4X8cMN8HFEMDpNm2J8OaX4GLr5uRGX` |
| `Textures_JulioSillet/Materials_GlassWindows_01.zip` | 229.07 MB | `1Ry5Zne0nKl0vvQaE6_mpvmBll1FGZ7Gj` | `gdown 1Ry5Zne0nKl0vvQaE6_mpvmBll1FGZ7Gj` |
| `Textures_JulioSillet/Materials_Stylized_BricksPlaster.zip` | 29.02 MB | `1hAexnyT4eF-apyj-uG9L4gE7_nOFRZPu` | `gdown 1hAexnyT4eF-apyj-uG9L4gE7_nOFRZPu` |
| `Textures_JulioSillet/Materials_Stylized_Concrete.zip` | 26.51 MB | `1l4S19FNmZN2H-O0sawE0YotSLtYAtGmz` | `gdown 1l4S19FNmZN2H-O0sawE0YotSLtYAtGmz` |
| `Textures_JulioSillet/Materials_Wood_02.zip` | 271.73 MB | `16EocBG3ySdh0sNBO9XQ_BNyLy2mfvNnu` | `gdown 16EocBG3ySdh0sNBO9XQ_BNyLy2mfvNnu` |
| `Textures_JulioSillet/Stylized_GrassAndDirt.zip` | 19.17 MB | `1_VK8pgp2TyBJKwQKYzuwf3v8TCBpVAq9` | `gdown 1_VK8pgp2TyBJKwQKYzuwf3v8TCBpVAq9` |

## Guides & Documentation on Google Drive (`Assets/02_Raw/`)

| File | Size | Drive File ID | Download Command |
| --- | ---: | --- | --- |
| `Tree Parameters.pdf` | 287,829 B | `1OeFZMxTaABzzlB5bF_RX_AgJgIIa0_CU` | `gdown 1OeFZMxTaABzzlB5bF_RX_AgJgIIa0_CU` |
| `EASY ROBLOX HEAD PFP TUTORIAL! .txt` | 8,910 B | `1IM0n6TKCL7pVTy8GoT9z0bylshXXrrOi` | `gdown 1IM0n6TKCL7pVTy8GoT9z0bylshXXrrOi` |
| `FREE ROBLOX BLOCKY RIG (Blender) (ViRig) .txt` | 4,267 B | `1Xjs0xl_2bd0PkTheZlTzh0baY7wwBcCz` | `gdown 1Xjs0xl_2bd0PkTheZlTzh0baY7wwBcCz` |
| `FREE ROBLOX GFX LIGHTROOMS ADDON! (Blender) (Action Lightrooms) .txt` | 5,848 B | `1yZVdgQ58MCAb11nWyDgq1lRiWM4yBuOo` | `gdown 1yZVdgQ58MCAb11nWyDgq1lRiWM4yBuOo` |
| `FREE ROBLOX RIGS WITH 2 FACE RIGS, R6, R15 AND MORE! (Blender 3.4+) Fluid Rig .txt` | 15,938 B | `1tQlTvuMPuCgF-hD-1z133zojMydXcCeP` | `gdown 1tQlTvuMPuCgF-hD-1z133zojMydXcCeP` |
| `Get Started w Roblox Rig Vault! .txt` | 4,210 B | `10XlH4prG-qM4NxOnH0MO4iLNPy1bRSsQ` | `gdown 10XlH4prG-qM4NxOnH0MO4iLNPy1bRSsQ` |
| `How To Install Roblox Rigs Suite .txt` | 1,226 B | `1gvg_CHUwCOqgVzLDHUv0EK9Bb5klnkaD` | `gdown 1gvg_CHUwCOqgVzLDHUv0EK9Bb5klnkaD` |
| `How To LIGHT Your Roblox GFX .txt` | 29,221 B | `1FYpZlyjkSiX30Pa7jRt6DmLfDxkgsjiq` | `gdown 1FYpZlyjkSiX30Pa7jRt6DmLfDxkgsjiq` |
| `How to MASTER Roblox Posing... .txt` | 24,717 B | `1cykTzURH4FqDxmRjBLE7K0kZYGCdsemh` | `gdown 1cykTzURH4FqDxmRjBLE7K0kZYGCdsemh` |
| `How to Make Roblox Clothing & Earn Robux FAST! + FREE Starter Kit .txt` | 12,737 B | `1RLWus1DffNrSsz70YZMeWgOHvEK9e3wS` | `gdown 1RLWus1DffNrSsz70YZMeWgOHvEK9e3wS` |
| `How to Use The ROBLOX STARTER RIGS Full Course .txt` | 25,354 B | `1zIBI6Wm9kr4eIjgBYh4lEbrmtsEM6ywr` | `gdown 1zIBI6Wm9kr4eIjgBYh4lEbrmtsEM6ywr` |
| `I Used ONE Pack to Make a High CTR Thumbnail in 10 Minutes... (FREE) .txt` | 14,904 B | `1fU-cN3m0aY8lKDbwSBi_GbRzhO4wnV5t` | `gdown 1fU-cN3m0aY8lKDbwSBi_GbRzhO4wnV5t` |
| `README.md` | 1,357 B | `1ut1HS-UKn3Y_jsNTYUO6kAQOSCggUfrF` | `gdown 1ut1HS-UKn3Y_jsNTYUO6kAQOSCggUfrF` |
| `texture_juios_README.md` | 1,015 B | `11rL8yENlHVHCVOxahr_8c4YTDH_p5OpC` | `gdown 11rL8yENlHVHCVOxahr_8c4YTDH_p5OpC` |

## Pending Migration on GitHub (`texture/juios/` — 12 new packs, 1571.07 MB)

These **26 files** were added to GitHub *after* the Drive migration snapshot and are **kept on GitHub until uploaded to Google Drive**:

| GitHub Folder | Archive | Files | Size |
| --- | --- | --- | ---: |
| `texture/juios/ahenwy/` | `Materials_Plastics.zip` | 3 (split+preview) | 109.49 MB |
| `texture/juios/azzvik/` | `Materials_MixPack_05.zip` | 1 (single) | 63.11 MB |
| `texture/juios/dxvrso/` | `Materials_MetalRoofAndSurfaces.zip` | 2 (single+preview) | 86.55 MB |
| `texture/juios/hbfeyx/` | `Materials_MixPack_04.zip` | 1 (single) | 80.45 MB |
| `texture/juios/hyzdu/` | `Materials_TilesAndMetals.zip` | 1 (single) | 61.27 MB |
| `texture/juios/ijwdxt/` | `MixPack_07.zip` | 2 (split) | 157.43 MB |
| `texture/juios/lycczt/` | `Materials_MixPack_08.zip` | 2 (split) | 110.93 MB |
| `texture/juios/mngtb/` | `Materials_MixPack_06.zip` | 2 (split) | 104.8 MB |
| `texture/juios/onlcpu/` | `Materials_BricksAndWalls.zip` | 4 (split+preview) | 268.79 MB |
| `texture/juios/pcmaq/` | `Materials_CarvedStone.zip` | 3 (split+preview) | 173.13 MB |
| `texture/juios/reibva/` | `Materials_Fabric_04.zip` | 3 (split+preview) | 196.17 MB |
| `texture/juios/sscflx/` | `Materials_Asphalt_01.zip` | 2 (split) | 158.95 MB |

<!-- NAAGSTUDIO_START -->
## VFX & Animations on GitHub `main` (`vfx/` & `animations/`)

Direct-hosted **9 files (42.38 MiB)** downloaded from `naagstudio.com` (stored directly on GitHub `main` — not yet migrated to Google Drive; indexed in `repo_index.json` under `naagstudio_vfx_and_animations`).

| Repo Path | Size | Contents |
| --- | ---: | --- |
| [`vfx/Wildlight/Roblox.zip`](../vfx/Wildlight/Roblox.zip) | 13.95 MB | Wildlight Intelfy VFX Roblox package (1,111 files: WildlightFX.rbxm, Preview.rbxl, 1,100 Luau presets P001-P100 & V0001-V1000, Rojo project JSONs, Catalog.csv, README.md). |
| [`vfx/Wildlight/Catalog.csv`](../vfx/Wildlight/Catalog.csv) | 170.7 KB | Wildlight VFX catalog (1,100 rows: 100 Natural P001-P100 + 1,000 Voxel V0001-V1000 across 39 groups). |
| [`vfx/Effect-Guide.csv`](../vfx/Effect-Guide.csv) | 871.1 KB | Field VFX effect guide (5,000 effects across 51 pack labels and 146 families; 515 loops, 664 actor-linked). |
| [`vfx/Relief/README.md`](../vfx/Relief/README.md) | 3.8 KB | Relief 600 Roblox effects documentation (docs only; ReliefFX.rbxm and Preview.rbxl not included). |
| [`vfx/Wildlight/README.md`](../vfx/Wildlight/README.md) | 4.6 KB | Wildlight VFX documentation and Studio/Luau usage guide (FX.play API). |
| [`vfx/FieldFX.rbxmx`](../vfx/FieldFX.rbxmx) | 3.8 KB | Client-side Luau ModuleScript for animating Field VFX flipbooks on an Attachment. |
| [`vfx/recipes.json`](../vfx/recipes.json) | 2.47 MB | Field VFX JSON recipes (5,000 entries: palette, timing, frames, pack, usage, keywords). |
| [`animations/animation-pack.rbxm`](../animations/animation-pack.rbxm) | 24.91 MB | Roblox binary model pack containing NAAG Studio animations (846 animations per roblox-animations SKILL.md). |
| [`animations/roblox-animations.zip`](../animations/roblox-animations.zip) | 13.2 KB | roblox-animations v0.11.0 helper skill & scripts bundle (12 entries: SKILL.md, Python CLI scripts, API/Roblox docs). |

- Raw download base: `https://raw.githubusercontent.com/Ogxcoders/RobloxAssets/main/<path>`
- Note: `vfx/Relief/README.md` is documentation only (`ReliefFX.rbxm` / `Preview.rbxl` are not in this repo).
<!-- NAAGSTUDIO_END -->

<!-- EXT_LIB_START -->
## External 3D Filmmaking Library (`Assets/01_Zips/External_3D_Library/`)

Server-side copied from shared folder `1YDhvA2Sj7iuSU8mNsUSpi4SkAKGcn4Nr` — **54 files (75.04 GB)** indexed in [external_library_index.json](external_library_index.json) and [external_library_files.csv](external_library_files.csv) ([open Drive folder](https://drive.google.com/drive/folders/1tu4qnbuOFpAN8zCMWvSxK8M43aDZ5Ojj)).

| Category | Files | Size | Drive Folder ID |
| --- | ---: | ---: | --- |
| `Animations` | 9 | 3.04 GB | `16DrlgjJOewlIf-iA526sWUIgxrD0sx6u` |
| `Docs` | 3 | 0.00 GB | `1aw8uoV2zEHz1A-fmpAho4UzeWQx6rYn7` |
| `Fonts` | 1 | 0.04 GB | `1kf3nCpWuJ2jtGQZg8Z39CAfJoN9yFO5H` |
| `HDRIs` | 7 | 23.63 GB | `19DdkBVIPaeePOwPSxH0BBUvP8Zv7sc_n` |
| `Lookdev` | 2 | 0.00 GB | `1mdlO0OsfTeeJydeNU2ia32pX_jseqZGM` |
| `Props` | 4 | 1.27 GB | `1ITWNU-wBl73v_nXkucmEoqrmgQgozDBc` |
| `Textures` | 10 | 23.25 GB | `1fnud8gQLAVM3AvPKF7-DHUyTvPojUYiR` |
| `VFX_VDB` | 18 | 23.83 GB | `1nnA0BtWHVii3LGeaYNSaJFtbc34oxkyf` |
<!-- EXT_LIB_END -->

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
