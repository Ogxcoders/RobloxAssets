# RobloxAssets

Central asset catalog for Roblox GFX, Blender rigs, PBR textures, lighting packs, and sound effects.

- **All heavy files live on Google Drive (`Assets/`):** [Open Drive `Assets/`](https://drive.google.com/drive/folders/18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o)
  - `00_Inbox/` — drop folder for new downloads
  - `01_Zips/` — **20 complete `.zip` packs (1543.43 MB)** *(former split `.part-*` files are already joined)*
  - `02_Raw/` — **2265 unzipped files (2107.0 MB)** for instant single-file downloads (`2055` unique by SHA-256, `210` duplicates flagged)
  - `03_Catalog_Backup/` — backup mirror of this catalog
- **GitHub `main` holds the lightweight index (`catalog/`)**, preview sheets, docs, **9 VFX & animation files (42.38 MiB)** under `vfx/` & `animations/`, and **12 new `texture/juios/` packs (26 files, 1571.07 MB)** pending migration to Google Drive.

## Start Here (Humans & AI Agents)

1. **[catalog/README.md](catalog/README.md)** — visual preview sheets (`A`–`X`), Drive storage map, and lookup guide.
2. **[catalog/repo_index.json](catalog/repo_index.json)** — master machine-readable manifest (`schema 4.0`).
3. **[catalog/drive_index.json](catalog/drive_index.json)** / **[catalog/drive_files.csv](catalog/drive_files.csv)** — every Drive file's exact `drive_file_id`, `drive_path`, `sha256`, `duplicate_of`, and `gdown` command.
4. **[catalog/codes.csv](catalog/codes.csv)** — all **2,618 asset codes (`A1`–`X937`)** linked directly to Drive zip & raw IDs.
5. **[catalog/all_files.csv](catalog/all_files.csv)** — all **2,295 archive entries** mapped to Drive IDs and SHA-256 fingerprints.

<!-- PUBLIC_DRIVE_START -->
## Public Google Drive Access (No Login Required for AI Agents)

**Public Root Folder:** [https://drive.google.com/drive/folders/18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o](https://drive.google.com/drive/folders/18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o) (`anyoneWithLink`, role: `reader` — verified `2026-12-28T16:26:56Z`)

### How Any AI Agent Should Download Assets

1. **Look up the exact `drive_file_id`** first (never guess folder paths — read the lightweight index on GitHub):
   - Asset codes (`A1`–`X937`): [`catalog/codes.csv`](catalog/codes.csv)
   - Full RobloxAssets Drive files (20 zips + 2,265 raw files): [`catalog/drive_index.json`](catalog/drive_index.json) / [`catalog/drive_files.csv`](catalog/drive_files.csv)
   - External 3D Filmmaking Library (54 files, 75.04 GB): [`catalog/external_library_index.json`](catalog/external_library_index.json) / [`catalog/external_library_files.csv`](catalog/external_library_files.csv)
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

## How AI Agents Download a Single File

- **Signed-in agent (`rclone`):** `rclone copy "gdrive:<drive_raw_path>" ./`
- **Public agent (`gdown`, public — no login required):** `gdown <drive_file_id>`

## `texture/juios/` Status

See **[texture/juios/README.md](texture/juios/README.md)** — **6 packs** are migrated to Google Drive (`01_Zips/` + `02_Raw/`) and removed from GitHub; **12 newly added packs** remain on GitHub pending upload to Drive.

<!-- NAAGSTUDIO_START -->
## VFX & Animations on GitHub `main` (`vfx/` & `animations/`)

Direct-hosted **9 files (42.38 MiB)** downloaded from `naagstudio.com` (stored directly on GitHub `main` — not yet migrated to Google Drive; indexed in `repo_index.json` under `naagstudio_vfx_and_animations`).

| Repo Path | Size | Contents |
| --- | ---: | --- |
| [`vfx/Wildlight/Roblox.zip`](vfx/Wildlight/Roblox.zip) | 13.95 MB | Wildlight Intelfy VFX Roblox package (1,111 files: WildlightFX.rbxm, Preview.rbxl, 1,100 Luau presets P001-P100 & V0001-V1000, Rojo project JSONs, Catalog.csv, README.md). |
| [`vfx/Wildlight/Catalog.csv`](vfx/Wildlight/Catalog.csv) | 170.7 KB | Wildlight VFX catalog (1,100 rows: 100 Natural P001-P100 + 1,000 Voxel V0001-V1000 across 39 groups). |
| [`vfx/Effect-Guide.csv`](vfx/Effect-Guide.csv) | 871.1 KB | Field VFX effect guide (5,000 effects across 51 pack labels and 146 families; 515 loops, 664 actor-linked). |
| [`vfx/Relief/README.md`](vfx/Relief/README.md) | 3.8 KB | Relief 600 Roblox effects documentation (docs only; ReliefFX.rbxm and Preview.rbxl not included). |
| [`vfx/Wildlight/README.md`](vfx/Wildlight/README.md) | 4.6 KB | Wildlight VFX documentation and Studio/Luau usage guide (FX.play API). |
| [`vfx/FieldFX.rbxmx`](vfx/FieldFX.rbxmx) | 3.8 KB | Client-side Luau ModuleScript for animating Field VFX flipbooks on an Attachment. |
| [`vfx/recipes.json`](vfx/recipes.json) | 2.47 MB | Field VFX JSON recipes (5,000 entries: palette, timing, frames, pack, usage, keywords). |
| [`animations/animation-pack.rbxm`](animations/animation-pack.rbxm) | 24.91 MB | Roblox binary model pack containing NAAG Studio animations (846 animations per roblox-animations SKILL.md). |
| [`animations/roblox-animations.zip`](animations/roblox-animations.zip) | 13.2 KB | roblox-animations v0.11.0 helper skill & scripts bundle (12 entries: SKILL.md, Python CLI scripts, API/Roblox docs). |

- Raw download base: `https://raw.githubusercontent.com/Ogxcoders/RobloxAssets/main/<path>`
- Note: `vfx/Relief/README.md` is documentation only (`ReliefFX.rbxm` / `Preview.rbxl` are not in this repo).
<!-- NAAGSTUDIO_END -->

<!-- EXT_LIB_START -->
## External 3D Filmmaking Library (`Assets/01_Zips/External_3D_Library/`)

Server-side copied from shared folder `1YDhvA2Sj7iuSU8mNsUSpi4SkAKGcn4Nr` — **54 files (75.04 GB)** indexed in [external_library_index.json](catalog/external_library_index.json) and [external_library_files.csv](catalog/external_library_files.csv) ([open Drive folder](https://drive.google.com/drive/folders/1tu4qnbuOFpAN8zCMWvSxK8M43aDZ5Ojj)).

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

