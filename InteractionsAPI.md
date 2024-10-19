InteractionsAPI is an API which lets players interact with other avatars by colliding with or looking at an interaction region. Additionally, interactions can require a key or mouse button to be pressed.

# Setup
Every interaction calls the InteractionsAPI function! To setup, you're going to want to [require](https://figura-wiki.pages.dev/globals/MiscGlobals#require) the InteractionsAPI script.

```lua
local interactions = require("InteractionsAPI") -- Path to script
```

# Methods
### `create()`
Creates an interaction with optional parameters
```lua
create(name, fromVec, toVec, mode, key)
```

**Parameters:**

$\color{#FF0000}{*}$ means required

| Name | Type | Description |
| - | - | - |
| name $\color{#FF0000}{*}$ | String | Name of this interaction |
| fromVec | Vector3 | First corner |
| toVec | Vector3 | Second corner |
| mode | InteractionModes (String) | - |
| key | Minecraft.keyCode (String) | - |

**Example:**

```lua
interactions:create("Example", vec(0, 0, 0), vec(1, 1, 1), "Hitbox", "key.mouse.right")
```