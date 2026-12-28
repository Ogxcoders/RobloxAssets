# Wildlight · Intelfy VFX

Open index.html to browse offline. The Voxel and Natural reels show selections with IDs. P001–P100 are 20 general families with five compositions each. V0001–V1000 are 100 physically animated block effects with ten emission patterns per effect. Group, motion, use case and search fields are available in the gallery and Catalog.csv.

## Roblox Studio

Open Roblox/Preview.rbxl, press Play, enter V0001 and select Go. R replays, T rotates the camera, and the arrow keys change effects. Try V0031 for linked blasts, V0151 for water, V0605 for stone growth and P031 for a blooming water lily. Camera controls and the solid navy backdrop are specific to the preview place.

For your own project, insert Roblox/WildlightFX.rbxm as a ModuleScript in ReplicatedStorage. With Rojo, map the Roblox/WildlightFX directory there instead. The module contains a Presets folder. Each preset file is data consumed by the parent module. Keep both together. You can remove unused preset modules from a game that references a smaller selection. No API, uploaded images or flipbooks are required.

Use a LocalScript. Replace the sample position with an effect origin from your game.

```luau
local FX = require(game:GetService("ReplicatedStorage"):WaitForChild("WildlightFX"))
local position = Vector3.new(0, 1, -8)
local blast = FX.play("V0001", position, {scale = 1, speed = 1})
```

- FX.play accepts a string ID and a CFrame, Vector3, BasePart or Attachment. By default, the position and rotation are captured at the start. Use follow = true to move with the attachment or part.
- Local Y is up. The source's horizontal X direction projects along the mount's LookVector. Voxel effects simulate a local contact plane at Y = 0, independent of terrain. Place the origin at ground level for outward explosions. Airbursts and falling effects include their own height.
- scale controls studs per scene unit. speed changes playback speed. lite = true reduces part count. light = false disables point lights. parent selects a destination under Workspace.
- Automatic playback cleans up after 2 / speed seconds. blast:stop() cancels it. With manual = true call blast:seek(seconds) yourself, then blast:stop().
- Trigger cosmetic playback for each observing client via your game's existing events. Profile overlapping effects on target devices. The largest full preset in headless tests created 148 parts.
- The offline clips use denser geometry and Metal volume lighting. The Roblox effects use fewer blocks, native materials, light pulses and mesh approximations for atmospheric scattering. The headless tests do not verify Studio picture quality or device performance.

## Editable scenes

Previews contains 1080p60 natural shots and 720p30 voxel shots, each two seconds long. Blender contains standalone Blender 5.2 scenes with keyframed solids and procedural volume shaders. Use Cycles Rendered view or F12. Wireframe volume boundaries are visible in Solid view. Lighting and volume sampling differ between Cycles and the Metal previews. The background is Field navy #080A17. There are no image cards in the effects.

## Sources and checks

Source/motion.py and Source/voxel.py define emission and trajectories. Source/geometry.py defines 3D solids. Source/render.mm and Source/fx.metal implement the Metal renderer. Source/bake.py creates and checks Blender files. Source/export.py emits Roblox data and the catalog. Build holds the generated natural motion tracks used by Blender. Keep those files with the source for regeneration. Checks includes decoded video checksums, headless logs and selected low-sample Cycles renders.

To rebuild in a separate working copy on macOS with Metal, Clang, FFmpeg with libx264, Python 3 with NumPy, Pillow and OpenCV, Blender 5.2, Rojo and rbx-headless, run the following commands. The renderer skips existing previews unless REDO=1 is set. Build and export commands overwrite generated files. Load only the included local motion tracks.

```sh
bash Source/build.sh
mkdir -p Blender Checks Build
python3 Source/produce.py photo 1-100 2304 288
python3 Source/produce.py voxel 1-1000 1280
blender -b --factory-startup -t 5 --python-exit-code 1 -P Source/bake.py -- build "$(seq -s, 1 100)"
VOXEL=1 blender -b --factory-startup -t 5 --python-exit-code 1 -P Source/bake.py -- build "$(seq -s, 1 1000)"
python3 Source/export.py
python3 Source/reels.py
python3 Source/verify.py
python3 Source/gallery.py
cd Roblox
rojo build package.project.json -o WildlightFX.rbxm
rojo build preview.project.json -o Preview.rbxl
rojo build default.project.json -o Test.rbxl
rbx-headless --timeout 150 --heap-mib 768 -p Test.rbxl --json tests
rbx-headless --play -p Preview.rbxl --players 1 --duration 4 --json
```
