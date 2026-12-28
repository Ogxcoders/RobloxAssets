# RobloxAssets

Central asset catalog for Roblox GFX, Blender rigs, PBR textures, lighting packs, and sound effects.

- **All heavy files live on Google Drive (`Assets/`):** [Open Drive `Assets/`](https://drive.google.com/drive/folders/18u7i5I0PFzNzt41gIFHEpZIaBJkbKm4o)
  - `00_Inbox/` — drop folder for new downloads
  - `01_Zips/` — **20 complete `.zip` packs (1543.43 MB)** *(former split `.part-*` files are already joined)*
  - `02_Raw/` — **2265 unzipped files (2107.0 MB)** for instant single-file downloads (`2055` unique by SHA-256, `210` duplicates flagged)
  - `03_Catalog_Backup/` — backup mirror of this catalog
- **GitHub `main` holds the lightweight index (`catalog/`)**, preview sheets, docs, and **12 new `texture/juios/` packs (26 files, 1571.07 MB)** pending migration to Google Drive.

## Start Here (Humans & AI Agents)

1. **[catalog/README.md](catalog/README.md)** — visual preview sheets (`A`–`X`), Drive storage map, and lookup guide.
2. **[catalog/repo_index.json](catalog/repo_index.json)** — master machine-readable manifest (`schema 4.0`).
3. **[catalog/drive_index.json](catalog/drive_index.json)** / **[catalog/drive_files.csv](catalog/drive_files.csv)** — every Drive file's exact `drive_file_id`, `drive_path`, `sha256`, `duplicate_of`, and `gdown` command.
4. **[catalog/codes.csv](catalog/codes.csv)** — all **2,618 asset codes (`A1`–`X937`)** linked directly to Drive zip & raw IDs.
5. **[catalog/all_files.csv](catalog/all_files.csv)** — all **2,295 archive entries** mapped to Drive IDs and SHA-256 fingerprints.

## How AI Agents Download a Single File

- **Signed-in agent (`rclone`):** `rclone copy "gdrive:<drive_raw_path>" ./`
- **Public agent (`gdown`, when `Assets/` is shared as *Anyone with the link → Viewer*):** `gdown <drive_file_id>`

## `texture/juios/` Status

See **[texture/juios/README.md](texture/juios/README.md)** — **6 packs** are migrated to Google Drive (`01_Zips/` + `02_Raw/`) and removed from GitHub; **12 newly added packs** remain on GitHub pending upload to Drive.
