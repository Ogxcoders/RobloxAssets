# Relief · 600 Roblox effects

Open Review.html locally. Choose a card to compare the original on the left and the 3D remake on the right. Space pauses playback and the arrow keys change effects. The comparison synchronizes the original's 64 active frames to the 2-second remake. The original MP4 files are preserved in Originals.

The 600 IDs span 60 motion designs in 12 families, each with 10 themed variations. This is a private review package. Nothing replaces the published assets. The gallery videos use the same Luau trajectories as the model, rendered through an offline Metal camera and glow pass. Studio lighting, shading, post-processing and hardware performance vary.

## Try it in Studio

Open Roblox/Preview.rbxl and press Play. Enter an original ID and click Go. The arrow keys browse, R restarts, and T rotates. Use Full / Lite to change geometry density. This local demo adds the neutral stage and six-part performer for melee effects only.

For an existing game, insert Roblox/ReliefFX.rbxm into ReplicatedStorage. Use a LocalScript. The module creates temporary anchored, noncolliding geometry. It does not change Lighting, use textures or require network access. It does not animate a player's avatar or apply damage.

```luau
local FX = require(game:GetService("ReplicatedStorage"):WaitForChild("ReliefFX"))
local root = game.Players.LocalPlayer.Character or game.Players.LocalPlayer.CharacterAdded:Wait()
local origin = root:WaitForChild("HumanoidRootPart").CFrame
FX.play(1711, origin * CFrame.new(0, 0, -9), {lite=true})
```

CFrame and Vector3 inputs place the center of the artwork at the origin. For a punch or kick, pass an Attachment at the fist or foot with its LookVector pointing along the attack. Call at the start of the windup. For example, with a previously created attachment named strikePoint in scope,

```luau
local handle = FX.play(4707, strikePoint, {follow=true, scale=1, speed=1, lite=true})
```

The effect follows the attachment until impact at 0.68 seconds for punches or 0.64 for kicks at normal speed. Set lockImpact=false to follow through recovery. speed scales duration and impact time inversely. An optional previewActor=true shows the separate demo figure for melee. Leave it off in gameplay.

FX.ids is the sorted list. FX.info(id) returns the title, usage and duration. FX.play accepts a BasePart or Attachment as well as CFrame and Vector3. Use handle:stop() for cancellation. For manual scrubbing use manual=true and call handle:seek(seconds), then handle:stop(). Reaching the end destroys the handle's geometry.

## Performance and checks

Use lite=true for gameplay and profile on target devices before stacking casts. Across 60 sampled poses per preset the largest per-effect pools were 184 parts in Lite and 680 in Full, excluding the optional performer. The part pools are local to an active cast and cleaned up at completion. Each client should choose which nearby effects to play.

Run from the Roblox folder with Rojo and rbx-headless installed.

```sh
rojo build package.project.json -o ReliefFX.rbxm
rojo build preview.project.json -o Preview.rbxl
rbx-headless --timeout 180 --heap-mib 768 -p Preview.rbxl --json tests
rbx-headless --play -p Preview.rbxl --players 1 --duration 5 --json
```

The headless suite checks motion, depth, actor isolation, cleanup, collision settings, attachment tracking and impact locking. It does not compare Studio pixels or certify framerate. Media.sha256 covers the originals, previews and posters.

## Re-render

On macOS with Metal, clang++, Luau CLI, FFmpeg, Python, NumPy and Pillow, run from the package root. Source/catalog.py is only needed for a fresh import from the sibling overdrive-forge project. The catalog is included.

```sh
mkdir -p work
clang++ -O3 -std=c++17 -fobjc-arc -framework Foundation -framework Metal Source/render.mm -o work/render
TARGET=./sample python3 Source/preview.py 4707 3606
```
