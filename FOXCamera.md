**FOXCamera** is a library that makes it easy for players to control the camera by targeting a modelpart.

It is designed to support three major use cases:

- **Vanilla-feeling:** Cameras that feel similar to vanilla gameplay, following the avatar's visual height while fixing issues like the camera clipping into floors or walls. Use the `CASUAL` or `CASUAL_FAIR` presets for these scenarios.

- **Quake:** Cameras that are gimbal-locked but still follow the player’s movement. This includes similar fixes to the casual camera. It can be used in conjunction with player lean scripts. Use the `PRO` or `PRO_FAIR` presets for this case.

- **Animations:** Cameras designed specifically for use in animations. The camera will strictly follow the modelpart's position and rotation when used in animations. Animated camera modelparts work best when parented to the world. Use the `WORLD` preset here.

> [!WARNING]  
> Before using FOXCamera, please be aware of potential issues
>
> - FOXCamera uses events.pre_render, which exists in Goofy Plugin and added to Figura in 0.1.6. However, if you don't have pre_render, there is a built-in compatibility mode which is toggled on automatically. The only notable issue with this is the camera will be a frame delayed.
> - Using the paper doll causes stuttering, specifically with unlocking the rotation and position. This is normally only an issue with the PRO and WORLD presets.
> - Using an entity culling mod may cause your camera to lock up if your player ever gets culled by it.
> - There is a very rare issue that can happen when unlocking camera rotations, which cause your camera to spin uncontrollably. If you do experience this issue, PLEASE report it.

> [!CAUTION] > **Using "unfair" presets can be detected by servers with anti-cheat and could get you banned.** You could use [Katt Dynamic Crosshair](https://github.com/KitCat962/Figura-DynamicCrosshair), another Figura library, to move the crosshair instead in these situations.

# List of Features

- Fully animatable camera pivots that track position and rotation
- Fully working camera collisions and option to disable camera collisions
- Setting the camera distance to zoom in and out in third person
- Support for creating multiple cameras and applying them later
- Built-in camera presets for player or animatable cameras
- Player-specific QoL fixes when the camera parent type is set to PLAYER such as:
  - Vanilla-like camera lerping
  - Disabling the camera collisions in third person when in spectator
  - Crouching, swimming, and gliding shifting the camera properly
- First Person model support, hiding a modelpart or group in first person
- Hiding the hand when the camera parent type is set to WORLD
- Eye pivot offsetting, with support for Chloe piano and drums
- Eye pivot rotating which lets you break blocks and punch entities in front of the camera modelpart

# Setup

It is HIGHLY recommended that you install [Sumneko's Lua Language Server](https://marketplace.visualstudio.com/items/?itemName=sumneko.lua) and [GS Figura Docs](https://discord.com/channels/1129805506354085959/1144132395906388038) to get inline hints and auto-complete

## Step 1. Create a camera modelpart

Create a modelpart inside your avatar's head or body at eye level. It is generally not recommended for casual play to put your camera in your head group

![image](https://github.com/user-attachments/assets/24ccfc4f-49b6-41b6-b11e-9305b5c62d4c)

## Step 2. Create a new camera with your modelpart

There are three methods of doing this: using a preset, defining your own configs as arguments in a function, or storing the configs in a table.

You can always change configs later by setting the camera's fields regardless of the method used.

### From a preset

You can use the newPresetCamera function to help you create a camera from a config. Set the cameraPart to your newly created pivot, and the hiddenPart to your head or what should be hidden in first person

`CASUAL` - A preset optimized for casual play. Has a near-vanilla feel with crouching and crawling. Recommended to use this with a modelpart placed inside the body at eye level

`CASUAL_FAIR` - Same as CASUAL, but disables offseting the eye pivot

`PRO` - A preset optimized for a gimbal locked camera. Recommended to use this with a modelpart placed inside the head

`PRO_FAIR` - Same as PRO, but disables offseting the eye pivot

`WORLD` - A preset optimized for animations or drones. Recommended to use with world modelparts

You can view more information about the other arguments in this function [here](#newpresetcamera)

```lua
local CameraAPI = require("FOXCamera")

local myCamera = CameraAPI.newPresetCamera(
  "CASUAL", -- (nil) preset
  models.model.root.Body.eyePivot, -- (nil) cameraPart
  models.model.root.Head -- (nil) hiddenPart
)
```

### Using your own configuration

You can use the newCamera function to help you create a camera. Set the cameraPart to your newly created pivot, and the hiddenPart to your head or what should be hidden in first person

Then give any optional configs you want. You can view more information about each argument [here](#newcamera)

```lua
local CameraAPI = require("FOXCamera")

local myCamera = CameraAPI.newCamera(
  models.model.root.Body.eyePivot, -- (nil) cameraPart
  models.model.root.Head, -- (nil) hiddenPart
  nil, -- ("PLAYER") parentType
  nil, -- (nil) distance
  nil, -- (1) scale
  nil, -- (false) unlockPos
  nil, -- (false) unlockRot
  nil, -- (true) doCollisions
  true, -- (false) doEyeOffset
  nil, -- (false) doEyeRotation
  nil, -- (true) doLerpH
  nil, -- (true) doLerpV
  nil, -- (vec(0, 0, 0)) offsetPos
  nil, -- (vec(0, 0, 0)) offsetRot
  nil, -- ("CAMERA") offsetSpace
)
```

### Using a table

Alternatively, a table can be defined. Setting the type to Camera allows for viewing annotations

```lua
local CameraAPI = require("FOXCamera")

---@type Camera
local myCamera = {
  cameraPart = models.model.root.Body.eyePivot,
  hiddenPart = models.model.root.Head,
  doEyeOffset = true
}
```

## Step 3. Apply the your camera

Multiple cameras can be defined, and then applied. Only one camera can be applied at once

You can also disable the currently applied camera and go back to the vanilla one by running the function without an argument

```lua
CameraAPI.setCamera(myCamera)
```

# Examples

## Toggle between two cameras

Toggle between a CASUAL camera and a PRO camera when pressing F7

You need to change what modelparts are indexed for this to work

```lua
local FOXCamera = require("Scripts.Libs.FOX.FOXCamera")

-- Define the modelparts

local root = models.model.root

local eyeCasual = root.Body.EyePivot -- Pivot parented to body for casual preset
local eyePro = root.Head.EyePivot -- Pivot parented to head for pro preset
local head = PlayerModel.Neck -- Group that will be hidden in first person

-- Create the cameras

local casualCamera = FOXCamera.newPresetCamera("CASUAL", eyeCasual, head)
local proCamera = FOXCamera.newPresetCamera("PRO", eyePro, head)

-- Apply the default camera

FOXCamera.setCamera(casualCamera)

-- Keybind for toggling between cameras

local usingPro = false
keybinds:newKeybind("Switch camera mode", "key.keyboard.f7"):onPress(function()
  usingPro = not usingPro
  FOXCamera.setCamera(usingPro and proCamera or casualCamera)
end)
```

## Scroll the camera distance

Use the scroll wheel while holding left alt to scroll the camera distance of the active camera

Nothing needs to be changed about this code for it to work

```lua
local FOXCamera = require("Scripts.Libs.FOX.FOXCamera")

-- Keybind that must be held to scroll

local holdingAlt = false
local altKey = keybinds:newKeybind("Distance scroll keybind"):setKey("key.keyboard.left.alt")
altKey.press = function() holdingAlt = true end
altKey.release = function() holdingAlt = false end

-- Set the target distance by scrolling while holding alt

local target = 4
function events.mouse_scroll(dir)
  -- Check if you're holding alt, are not in a GUI, and are in third person
  if not holdingAlt or renderer:isFirstPerson() or host:getScreen() or action_wheel:isEnabled() then return end
  target = math.clamp(target - (dir * math.max(1, target) / 4), 0, 128) -- Prevent the distance from going below 0 and above 128
  return true -- Prevent the hotbar from scrolling
end

-- Lerp the distance

local old, new = 4, 4
function events.tick()
  old = new
  new = math.lerp(new, target, 0.5)
end

-- Apply the distance

function events.render(delta)
  local lerped = math.lerp(old, new, delta)
  local appliedCamera = FOXCamera.getCamera()
  if not appliedCamera then return end -- If there's no camera applied, don't set the distance
  appliedCamera.distance = lerped
end
```

![2025-05-06 11-34-54](https://github.com/user-attachments/assets/a3510d52-5d1b-4f43-a724-1c47573f9b8b)

## Shoulder surfing

Moves the currently active camera to your shoulder when you're in third person

```lua
local FOXCamera = require("Scripts.Libs.FOX.FOXCamera")

function events.render()
  local appliedCamera = FOXCamera.getCamera()
  if not appliedCamera then return end -- If there's no camera applied, don't move the camera to the player's shoulder
  local x = renderer:isFirstPerson() and 0 or 0.5
  appliedCamera.offsetPos = vec(x, 0, 0)
end
```

<img src="https://github.com/user-attachments/assets/297d43b6-ecc4-4230-804e-802c59dd6586" width="600px">

## Orthographic camera

Makes the camera orthographic

Won't work without some adjusting if you use this with the scroll distance example above

```lua
-- Create a camera, disabling collisions, and moving the camera up to eye level.

---@type Camera
local orthographicCamera = {
  cameraPart = models,

  doCollisions = false,
  doEyeOffset = true,

  offsetSpace = "LOCAL",
  offsetPos = vec(0, 24, 0)
}

FOXCamera.setCamera(orthographicCamera)

-- Make orthographic projection mode only enabled in third person

local wasThirdPerson
function events.tick()
  local isThirdPerson = not renderer:isFirstPerson()
  if wasThirdPerson == isThirdPerson then return end
  wasThirdPerson = isThirdPerson

  orthographicCamera.distance = isThirdPerson and 100 or 1
  renderer:fov(isThirdPerson and 0.1 or nil)
end
```

# Functions

## `newCamera()`

Generates a new camera with the given configurations

**Parameters:**

$\color{#FF0000}{*}$ required

| Name          | Type                           | Description                                                                                                                    |
| ------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| cameraPart    | ModelPart $\color{#FF0000}{*}$ | The modelpart which the camera will follow. You would usually want this to be a pivot inside your body positioned at eye level |
| hiddenPart    | ModelPart                      | The modelpart which will become hidden in first person. You would usually want this to be your head group                      |
| parentType    | Camera.parentType              | What the camera is following, whether it be a player part or a world part. This should reflect the modelpart parent type       |
| distance      | number                         | The distance to move the camera out in third person                                                                            |
| scale         | number                         | The camera's scale, used for camera collisions, and position offsets                                                           |
| unlockPos     | boolean                        | Unlocks the camera's horizontal movement to follow the modelpart's position                                                    |
| unlockRot     | boolean                        | Unlocks the camera's rotation to follow the modelpart's rotation                                                               |
| doCollisions  | boolean                        | Prevents the camera from passing through solid blocks                                                                          |
| doEyeOffset   | boolean                        | Moves the player's eye offset with the camera                                                                                  |
| doEyeRotation | boolean                        | Rotates the player's eye offset with the camera rotation. Only applied when doEyeOffset is also set to true                    |
| doLerpH       | boolean                        | If the camera's horizontal position is lerped to the modelpart. Only applied with the PLAYER camera parent type                |
| doLerpV       | boolean                        | If the camera's vertical position is lerped to the modelpart. Only applied with the PLAYER camera parent type                  |
| offsetPos     | Vector3                        | Offsets the camera position. Uses the space defined in `offsetSpace`. Applied even if unlockPos is set to false                |
| offsetRot     | Vector3                        | Offsets the camera rotation. Applied even if unlockRot is set to false                                                         |
| offsetSpace   | Camera.offsetSpace             | The space which offsets are applied relative to                                                                                |

**Returns:**

| Type   | Description |
| ------ | ----------- |
| Camera | -           |

```lua
local CameraAPI = require("FOXCamera")

local myCamera = CameraAPI.newCamera(
  models.the.path.to.your.camera.part, -- (nil) cameraPart
  nil, -- (nil) hiddenPart
  nil, -- ("PLAYER") parentType
  nil, -- (nil) distance
  nil, -- (1) scale
  nil, -- (false) unlockPos
  nil, -- (false) unlockRot
  nil, -- (true) doCollisions
  true, -- (false) doEyeOffset
  nil, -- (false) doEyeRotation
  nil, -- (true) doLerpH
  nil, -- (true) doLerpV
  nil, -- (vec(0, 0, 0)) offsetPos
  nil, -- (vec(0, 0, 0)) offsetRot
  nil, -- ("CAMERA") offsetSpace
)
```

## `newPresetCamera()`

Generates a new camera from a preset

`CASUAL` - A preset optimized for casual play. Has a near-vanilla feel with crouching and crawling. Recommended to use this with a modelpart placed inside the body at eye level

`CASUAL_FAIR` - Same as CASUAL, but disables offseting the eye pivot

`PRO` - A preset optimized for a gimbal locked camera. Recommended to use this with a modelpart placed inside the head

`PRO_FAIR` - Same as PRO, but disables offseting the eye pivot

`WORLD` - A preset optimized for animations or drones. Recommended to use with world modelparts

**Parameters:**

$\color{#FF0000}{*}$ required

| Name       | Type                                | Description                                                                                                                    |
| ---------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| preset     | Camera.presets $\color{#FF0000}{*}$ | The preset to apply to this camera. The available presets are `CASUAL`, `PRO`, and `WORLD`                                     |
| cameraPart | ModelPart $\color{#FF0000}{*}$      | The modelpart which the camera will follow. You would usually want this to be a pivot inside your body positioned at eye level |
| hiddenPart | ModelPart                           | The modelpart which will become hidden in first person. You would usually want this to be your head group                      |

**Returns:**

| Type   | Description |
| ------ | ----------- |
| Camera | -           |

```lua
local CameraAPI = require("FOXCamera")

local myCamera = CameraAPI.newPresetCamera(
  "CASUAL", -- (nil) preset
  models.the.path.to.your.camera.part, -- (nil) cameraPart
  nil -- (nil) hiddenPart
)
```

## `setCamera()`

Sets the active camera

Camera easing will not happen when disabling the camera by giving nil

**Parameters:**

$\color{#FF0000}{*}$ required

| Name     | Type     | Description                                                      |
| -------- | -------- | ---------------------------------------------------------------- |
| camera   | Camera   | -                                                                |
| lerpTick | number   | How many ticks to ease the camera when switching between cameras |
| easeFunc | function | The ease function, uses easeInOutCubic if none is defined        |

```lua
local function easeInOutCubic(x)
  return x < 0.5 and 4 * x * x * x or 1 - math.pow(-2 * x + 2, 3) / 2
end

CameraAPI.setCamera(myCamera, 10, easeInOutCubic)
```

## `getCamera()`

Gets the camera currently active. Useful for changing the configuration of a currently active camera

Returns nil if none is active

**Returns:**

| Type   | Description |
| ------ | ----------- |
| Camera | -           |

```lua
local returnedCamera = CameraAPI.getCamera()

returnedCamera.doCollisions = false
```

# Configuration

$\color{#FF0000}{*}$ required

## `cameraPart`

The modelpart which the camera will follow. You would usually want this to be a pivot inside your body positioned at eye level

| Type                           | Default |
| ------------------------------ | ------- |
| ModelPart $\color{#FF0000}{*}$ | -       |

## `hiddenPart`

The modelpart which will become hidden in first person. You would usually want this to be your head group

| Type      | Default |
| --------- | ------- |
| ModelPart | -       |

## `parentType`

What the camera is following, whether it be a player part or a world part. This should reflect the modelpart parent type

`PLAYER` - Applies optimizations meant for cameras attached to the player

`WORLD` - Applies optimizations meant for cameras attached to a world modelpart

| Type              | Default  |
| ----------------- | -------- |
| Camera.parentType | "PLAYER" |

## `distance`

The distance to move the camera out in third person

| Type   | Default |
| ------ | ------- |
| number | -       |

## `scale`

The camera's scale, used for camera collisions, and position offsets

| Type   | Default |
| ------ | ------- |
| number | 1       |

## `unlockPos`

Unlocks the camera's horizontal movement to follow the modelpart's position

| Type    | Default |
| ------- | ------- |
| boolean | false   |

## `unlockRot`

Unlocks the camera's rotation to follow the modelpart's rotation

| Type    | Default |
| ------- | ------- |
| boolean | false   |

## `doCollisions`

Prevents the camera from passing through solid blocks

| Type    | Default |
| ------- | ------- |
| boolean | true    |

## `doEyeOffset`

Moves the player's eye offset with the camera

| Type    | Default |
| ------- | ------- |
| boolean | false   |

## `doEyeRotation`

Rotates the player's eye offset with the camera rotation. Only applied when doEyeOffset is also set to true

| Type    | Default |
| ------- | ------- |
| boolean | false   |

## `doLerpH`

If the camera's horizontal position is lerped to the modelpart. Only applied with the PLAYER camera parent type

| Type    | Default |
| ------- | ------- |
| boolean | true    |

## `doLerpV`

If the camera's vertical position is lerped to the modelpart. Only applied with the PLAYER camera parent type

| Type    | Default |
| ------- | ------- |
| boolean | true    |

## `offsetPos`

Offsets the camera position. Uses the space defined in `offsetSpace`. Applied even if unlockPos is set to false

| Type    | Default      |
| ------- | ------------ |
| Vector3 | vec(0, 0, 0) |

## `offsetRot`

Offsets the camera rotation. Applied even if unlockRot is set to false

| Type    | Default      |
| ------- | ------------ |
| Vector3 | vec(0, 0, 0) |

## `offsetSpace`

The space which offsets are applied relative to

`LOCAL` - Offsets the camera relative to the modelpart. Uses blockbench coordinates

`WORLD` - Offsets the camera relative to the world. Uses world coordinates

`CAMERA` - Offsets the camera relative to the camera. Uses world coordinates

| Type               | Default  |
| ------------------ | -------- |
| Camera.offsetSpace | "CAMERA" |

# Fields

## `attributes`

A table that stores vanilla attributes used by the library.

| Name           | Type   | Description                                                        |
| -------------- | ------ | ------------------------------------------------------------------ |
| cameraDistance | number | Changeable using attributes in 1.21.6, the vanilla camera distance |
| scale          | number | The player's physical scale set by Pehkui and vanilla.             |

## `isActive`

A boolean that says whether any camera is applied.

## `isRendering`

A boolean that says if the active camera modelpart is rendering at all. This is usually the case when in first person with the paper doll disabled.

Becomes nil if no camera is applied.

## `isCulled`

A boolean that says if the active camera modelpart is culled. This is usually the case when going into F1, or your modelpart is hidden, but can have other reasons.

Becomes nil if no camera is applied.
