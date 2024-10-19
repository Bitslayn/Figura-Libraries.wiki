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
| mode | [InteractionModes](https://github.com/Bitslayn/FOX-s-Figura-APIs/wiki/InteractionsAPI#interactionmodes) | - |
| key | [Minecraft.keyCode](https://github.com/Bitslayn/FOX-s-Figura-APIs/wiki/InteractionsAPI#minecraftkeycode) | - |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("Example", vec(0, 0, 0), vec(1, 1, 1), "Hitbox", "key.mouse.right")
```

---

### `setRegion()`
Set the region vectors for this interaction
```lua
setRegion(fromVec, toVec)
```

**Parameters:**

$\color{#FF0000}{*}$ means required

| Name | Type | Description |
| - | - | - |
| fromVec $\color{#FF0000}{*}$ | Vector3 | First corner |
| toVec $\color{#FF0000}{*}$ | Vector3 | Second corner |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("setRegionExample")
interactions.setRegionExample:setRegion(vec(0, 0, 0), vec(1, 1, 1))
```

---

### `setMode()`
Set the mode for this interaction
```lua
setMode(mode)
```

**Parameters:**

$\color{#FF0000}{*}$ means required

| Name | Type | Description |
| - | - | - |
| mode $\color{#FF0000}{*}$ | [InteractionModes](https://github.com/Bitslayn/FOX-s-Figura-APIs/wiki/InteractionsAPI#interactionmodes) | - |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("setModeExample")
interactions.setModeExample:setMode("Hitbox")
```

# Types

### `InteractionModes`

The modes an interaction could have

| Mode | Description |
| - | - |
| Hitbox | Activates when a player looks at this region |
| Collider | Activates when a player collides with this region |

### `Minecraft.keyCode`


A valid key code for use in keybinds

[FiguraRewriteVSDocs](https://github.com/GrandpaScout/FiguraRewriteVSDocs/blob/latest/src/.vscode/docs/minecraft/_meta/keybind.lua#L83)