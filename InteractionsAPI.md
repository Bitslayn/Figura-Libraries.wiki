**InteractionsAPI** is an API which lets players interact with other avatars by colliding with or looking at an interaction region. Additionally, interactions can require a key or mouse button to be pressed.

> [!IMPORTANT]
> Every interaction must have either a keybind or a region. You can have both but you cannot have neither. If you just set a keybind, the interaction will be considered global meaning as long as the player presses a keybind the interaction will be considered interacted with.

> [!NOTE]
> Hitboxes are rendered using GNlineLib. If you don't have that, you can get it [here](https://github.com/lua-gods/GNs-Avatar-2/tree/main/libraries/GNlineLib.lua). It is not required.

# Setup
```lua
local interactions = require("InteractionsAPI")

interactions:create("Bubble")
      :setRegion(vec(-230, 63, 173), vec(-231, 64, 172), "Hitbox", 3)
      :setKey("key.mouse.right")
      :setColor("white")
      :setSwing("Every Tick")

function events.entity_init()
  interactions.Bubble:update()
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
**Alias:** `newInteraction()`

Creates an interaction
```lua
create(name)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| name $\color{#FF0000}{*}$ | String | Name of this interaction |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("Example")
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

Set the region vectors and mode for this interaction
```lua
setRegion(fromVec, toVec, mode, distance)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| fromVec $\color{#FF0000}{*}$ | Vector3 | First corner |
| toVec $\color{#FF0000}{*}$ | Vector3 | Second corner |
| mode $\color{#FF0000}{*}$ | [InteractionModes](#interactionmodes) | - |
| distance | number | The raycast distance, defaults to 3 |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("setRegionExample")
interactions.setRegionExample:setRegion(vec(0, 0, 0), vec(1, 1, 1), "Hitbox", 3)
```

---

### `setKey()`
Set the key for this interaction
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

### `setColor()`
Sets the interaction's color for use as a hitbox
```lua
setColor(color)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| color $\color{#FF0000}{*}$ | string\|Vector3 | Color as a hex, string, or rgb vector |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("setColorExample")
interactions.setColorExample:setColor("#ffffff")
```

---

### `setSwing()`
Sets swing frequency when interacting
```lua
setSwing(swing)
```

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| swing $\color{#FF0000}{*}$ | [InteractionSwingFrequency](#interactionswingfrequency) | If and how often the interactor should swing their arm |

**Returns:**

| Name | Type | Description |
| - | - | - |
| self | InteractionsAPI | Return self for chaining |

**Example:**

```lua
interactions:create("setSwingExample")
interactions.setSwingExample:setSwing("Once")
```

---

### `getRegion()`
Get the region vectors and the mode for this interaction
```lua
getRegion()
```

**Returns:**

| Name | Type | Description |
| - | - | - |
| region | table | - |
| mode $\color{#FF0000}{*}$ | [InteractionModes](#interactionmodes) | - |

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

### `getColor()`
Gets the interaction's hitbox color
```lua
getColor()
```

**Returns:**

| Name | Type | Description |
| - | - | - |
| name | string\|Vector3 | - |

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

### `getSwing()`
Gets swing frequency when interacting
```lua
getSwing()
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

---

### `getTargetedInteraction()`
Returns the name, position, and owner of the interaction you're looking at
```lua
getTargetedInteraction()
```

**Returns:**

| Name | Type | Description |
| - | - | - |
| name | string | - |
| position | Vector3 | - |
| owner | string | - |

**Example:**

```lua
local name, position, owner = interactions:getTargetedInteraction()
```
<!-- ~================================================================================~ -->
# Types

### `InteractionModes`

The modes an interaction could have

| Mode | Description |
| - | - |
| Hitbox | Activates when a player looks at this region |
| Collider | Activates when a player collides with this region |

### `InteractionSwingFrequency`

If and how often a player should swing their arm when interacting

| Mode | Description |
| - | - |
| Never | Never swing the players arm |
| Once | Swing when the player interacts |
| Every Tick | Swing while player is interacting |

### `Minecraft.keyCode`

A valid key code for use in keybinds

[FiguraRewriteVSDocs](https://github.com/GrandpaScout/FiguraRewriteVSDocs/blob/latest/src/.vscode/docs/minecraft/_meta/keybind.lua#L83)