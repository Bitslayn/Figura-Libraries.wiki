FoxAFK is an AFK handler which shows your AFK status and how long you've been AFK for in your nameplate. You will go AFK after 2 minutes of not moving.

# Setup

It is HIGHLY recommended that you install Sumneko's Lua Language Server and GS Figura Docs

Lua Language Server VSCode Extension: https://marketplace.visualstudio.com/items/?itemName=sumneko.lua

GS Docs: https://discord.com/channels/1129805506354085959/1144132395906388038

## Step 1. Create a camera

You can use the newCamera function to help you create a camera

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
  nil, -- (false) doEyeOffset
)
```

Alternatively, a table can be defined. Setting the type to Camera allows for viewing annotations

```lua
local CameraAPI = require("FOXCamera")

---@type Camera
local myCamera = {
  cameraPart = models.the.path.to.your.camera.part,
  hiddenPart = models.the.path.to.your.hidden.part,
  doEyeOffset = true,
  distance = 8
}
```

## Step 2. Apply the camera

Multiple cameras can be defined, and then applied. Only one camera can be applied at once

```lua
CameraAPI.setCamera(myCamera)
```

## Step 3. Changing configuration

You can change the camera's configs at any point by modifying the camera's variables

You do not have to apply the camera again to make changes to configs. If you modify the currently active camera, configs are applied automatically

```lua
myCamera.doEyeOffset = true
myCamera.distance = 8
```

# Functions

### `newCamera()`

Generates a camera table to use in `<CameraAPI>.setCamera()`

**Parameters:**

$\color{#FF0000}{*}$ required

| Name         | Type                           | Description                                                                                                                          |
| ------------ | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| cameraPart   | ModelPart $\color{#FF0000}{*}$ | The modelpart which the camera will follow. You would usually want this to be a pivot inside your body positioned at eye level.      |
| hiddenPart   | ModelPart                      | The modelpart which will become hidden in first person. You would usually want this to be your head group.                           |
| parentType   | Camera.parentType              | What the camera is following. Set to `"WORLD"` if the camera isn't meant to follow the player or isn't attached to the player model. |
| distance     | number                         | The distance to move the camera out in third person.                                                                                 |
| scale        | number                         | The camera's scale, used for camera collisions and setting the camera matrix scale on 1.20.6 and above.                              |
| unlockPos    | boolean                        | Unlocks the camera's horizontal movement to follow the modelpart's position.                                                         |
| unlockRot    | boolean                        | Unlocks the camera's rotation to follow the modelpart's rotation.                                                                    |
| doCollisions | boolean                        | Prevents the camera from passing through solid blocks.                                                                               |
| doEyeOffset  | boolean                        | Moves the player's eye offset with the camera.                                                                                       |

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
  nil, -- (false) doEyeOffset
)
```

### `setCamera()`

Sets the active camera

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

The camera's scale, used for camera collisions and setting the camera matrix scale on 1.20.6 and above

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
