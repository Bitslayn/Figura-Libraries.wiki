**InteractionsAPI** is an API which lets players interact with other avatars by colliding with or looking at an interaction region. Additionally, interactions can require a key or mouse button to be pressed.

> [!IMPORTANT]
> Every interaction must have either a keybind or a region. You can have both but you cannot have neither. If you just set a keybind, the interaction will be considered global meaning as long as the player presses a keybind the interaction will be considered interacted with.

# Setup
```lua
local interactions = require("InteractionsAPI")

function events.entity_init()
  interactions:create("Bubble")
      :setRegion(vec(-230, 63, 173), vec(-231, 64, 172))
      :setMode("Hitbox")
      :setKey("key.mouse.right")
      :update()
end

function events.tick()
  -- If any player right clicks this interaction, create a bubble :3
  if interactions.Bubble:getInteractors() then
    particles:newParticle("minecraft:bubble", -230.5, 63.5, 172.5)
  end
end
```
<!-- ~================================================================================~ -->
# Methods
### `create()`
Creates an interaction with optional parameters
```lua
create(name, fromVec, toVec, mode, key)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| name $\color{#FF0000}{*}$ | String | Name of this interaction |
| fromVec | Vector3 | First corner |
| toVec | Vector3 | Second corner |
| mode | [InteractionModes](#interactionmodes) | - |
| key | [Minecraft.keyCode](#minecraftkeycode) | - |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("Example", vec(0, 0, 0), vec(1, 1, 1), "Hitbox", "key.mouse.right")
```

---

### `remove()`
Removes the interaction
```lua
remove()
```

**Example:**

```lua
interactions:Example:remove()
```


---

### `update()`
> [!WARNING]
> Interactions which are registered `interactions.this:update()` must be called in an `events.entity_init()` function! This will be addressed in a future version.

Updates this interaction for everyone, storing it to avatar:store
```lua
update()
```

**Example:**

```lua
interactions:Example:update()
```

---

### `setRegion()`
> [!WARNING]
> Setting the region also requires setting the mode! Setting the region is optional.

Set the region vectors for this interaction
```lua
setRegion(fromVec, toVec)
```

**Parameters:**

$\color{#FF0000}{*}$ required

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

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| mode $\color{#FF0000}{*}$ | [InteractionModes](#interactionmodes) | - |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("setModeExample")
interactions.setModeExample:setMode("Hitbox")
```

---

### `setKey()`
Set the mode for this interaction
```lua
setKey(key)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| key $\color{#FF0000}{*}$ | [Minecraft.keyCode](#minecraftkeycode) | - |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("setKeyExample")
interactions.setKeyExample:setKey("key.mouse.right")
```

---

### `getRegion()`
Get the region vectors for this interaction
```lua
getRegion()
```

**Returns:**

| Name | Type | Description |
| - | - | - |
| region | table | - |

---

### `getMode()`
Get the mode defined for this interaction
```lua
getMode()
```

**Returns:**

| Name | Type | Description |
| - | - | - |
| mode | [InteractionModes](#interactionmodes) | - |

---

### `getKey()`
Get key defined for this interaction
```lua
getKey()
```

**Returns:**

| Name | Type | Description |
| - | - | - |
| key | [Minecraft.keyCode](#minecraftkeycode) | - |

---

### `getName()`
Gets the interaction's name
```lua
getName()
```

**Returns:**

| Name | Type | Description |
| - | - | - |
| name | string | - |

---

### `getInteractors()`
Gets a list of players interacting with this interaction
```lua
getInteractors()
```

**Returns:**

| Name | Type | Description |
| - | - | - |
| players | table | - |
<!-- ~================================================================================~ -->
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