# Setup

It is HIGHLY recommended that you install Sumneko's Lua Language Server and GS Figura Docs

Lua Language Server VSCode Extension: https://marketplace.visualstudio.com/items/?itemName=sumneko.lua

GS Docs: https://discord.com/channels/1129805506354085959/1144132395906388038

## Step 1. Create a camera modelpart

Create a modelpart inside your avatar's head or body at eye level. It is generally not recommended for casual play to put your camera in your head group.

![image](https://github.com/user-attachments/assets/24ccfc4f-49b6-41b6-b11e-9305b5c62d4c)

## Step 2. Create a new camera with your modelpart

There are three methods of doing this; generating from a preset, generating by giving configs, or putting your configs in a table.

> [!NOTE]  
> You can change the camera's configs at any point by modifying the camera's variables. This works regardless of what method is used.
>
> You do not have to apply the camera again to make changes to configs. If you modify the currently active camera, configs are applied automatically
>
> ```lua
> myCamera.doEyeOffset = true
> myCamera.distance = 8
> myCamera.doCollisions = false
> ```

### From a preset

You can use the newPresetCamera function to help you create a camera from a config. Set the cameraPart to your newly created pivot, and the hiddenPart to your head or what should be hidden in first person.

`CASUAL` - A preset optimized for casual play. Has a near-vanilla feel with crouching and crawling. Recommended to use this with a modelpart placed inside the body at eye level.

`PRO` - A preset optimized for a gimbal locked camera. Recommended to use this with a modelpart placed inside the head.

`WORLD` - A preset optimized for animations or drones. Recommended to use with world modelparts.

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

You can use the newCamera function to help you create a camera. Set the cameraPart to your newly created pivot, and the hiddenPart to your head or what should be hidden in first person.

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
  nil, -- (vec(0, 0, 0)) offsetGlobalPos
  nil, -- (vec(0, 0, 0)) offsetLocalPos
  nil, -- (vec(0, 0, 0)) offsetRot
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

# Functions

### `newCamera()`

Generates a new camera with the given configurations

**Parameters:**

$\color{#FF0000}{*}$ required

| Name            | Type                           | Description                                                                                                                        |
| --------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| cameraPart      | ModelPart $\color{#FF0000}{*}$ | The modelpart which the camera will follow. You would usually want this to be a pivot inside your body positioned at eye level.    |
| hiddenPart      | ModelPart                      | The modelpart which will become hidden in first person. You would usually want this to be your head group.                         |
| parentType      | Camera.parentType              | What the camera is following. Set to `WORLD` if the camera isn't meant to follow the player or isn't attached to the player model. |
| distance        | number                         | The distance to move the camera out in third person.                                                                               |
| scale           | number                         | The camera's scale, used for camera collisions, and position offsets                                                               |
| unlockPos       | boolean                        | Unlocks the camera's horizontal movement to follow the modelpart's position.                                                       |
| unlockRot       | boolean                        | Unlocks the camera's rotation to follow the modelpart's rotation.                                                                  |
| doCollisions    | boolean                        | Prevents the camera from passing through solid blocks.                                                                             |
| doEyeOffset     | boolean                        | Moves the player's eye offset with the camera.                                                                                     |
| doEyeRotation   | boolean                        | Rotates the player's eye offset with the camera rotation. Only applied when doEyeOffset is also set to true                        |
| doLerpH         | boolean                        | If the camera's horizontal position is lerped to the modelpart. Only applied with the PLAYER camera parent type                    |
| doLerpV         | boolean                        | If the camera's vertical position is lerped to the modelpart. Only applied with the PLAYER camera parent type                      |
| offsetGlobalPos | Vector3                        | Offsets the camera relative to the world. Uses world coordinates. Applied even if unlockPos is set to false.                       |
| offsetLocalPos  | Vector3                        | Offsets the camera relative to the modelpart. Uses blockbench coordinates. Applied even if unlockPos is set to false.              |
| offsetRot       | Vector3                        | Offsets the camera rotation. Applied even if unlockRot is set to false.                                                            |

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
  nil, -- (vec(0, 0, 0)) offsetGlobalPos
  nil, -- (vec(0, 0, 0)) offsetLocalPos
  nil, -- (vec(0, 0, 0)) offsetRot
)
```

### `newPresetCamera()`

Generates a new camera from a preset

`CASUAL` - A preset optimized for casual play. Has a near-vanilla feel with crouching and crawling. Recommended to use this with a modelpart placed inside the body at eye level.

`PRO` - A preset optimized for a gimbal locked camera. Recommended to use this with a modelpart placed inside the head.

`WORLD` - A preset optimized for animations or drones. Recommended to use with world modelparts.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name       | Type                                | Description                                                                                                                     |
| ---------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| preset     | Camera.presets $\color{#FF0000}{*}$ | The preset to apply to this camera. The available presets are `CASUAL`, `PRO`, and `WORLD`                                      |
| cameraPart | ModelPart $\color{#FF0000}{*}$      | The modelpart which the camera will follow. You would usually want this to be a pivot inside your body positioned at eye level. |
| hiddenPart | ModelPart                           | The modelpart which will become hidden in first person. You would usually want this to be your head group.                      |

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

### `setCamera()`

Sets the active camera. When no camera is given, this disables FOXCamera, using the vanilla camera instead.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name   | Type   | Description |
| ------ | ------ | ----------- |
| camera | Camera | -           |

```lua
CameraAPI.setCamera(myCamera)
```

### `getCamera()`

Gets the camera currently active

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

What the camera is following. This should be set to `"WORLD"` if the camera isn't meant to follow the player, or isn't attached to the player model

Takes a string, either "PLAYER" or "WORLD"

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

## `offsetGlobalPos`

Offsets the camera relative to the world. Uses world coordinates. Applied even if unlockPos is set to false.

| Type    | Default      |
| ------- | ------------ |
| Vector3 | vec(0, 0, 0) |

## `offsetLocalPos`

Offsets the camera relative to the modelpart. Uses blockbench coordinates. Applied even if unlockPos is set to false.

| Type    | Default      |
| ------- | ------------ |
| Vector3 | vec(0, 0, 0) |

## `offsetRot`

Offsets the camera rotation. Applied even if unlockRot is set to false.

| Type    | Default      |
| ------- | ------------ |
| Vector3 | vec(0, 0, 0) |
