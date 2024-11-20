**CommandLib** is a library allowing you to create custom commands to run functions. It includes a vanilla-like GUI with keyboard and mouse shortcuts to autocomplete command suggestions.

# Setup

> [!NOTE]
> This library uses global functions. You only need to `require()` so the library runs before your script.

```lua
require("CommandLib")
```
<!-- ~================================================================================~ -->
# Methods
## Commands
### `createCommand()`

Creates a command

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| name $\color{#FF0000}{*}$ | String | Name of this interaction |

**Returns:**

| Type | Description |
| - | - |
| CommandLib | Return self for chaining |

**Example:**

```lua
commands:createCommand("command")
```

---

### `getCommand()`

Returns a command's table

**Returns:**

| Type | Description |
| - | - |
| table | - |

**Example:**

```lua
local myCommand = commands:createCommand("command")
printTable(myCommand:getCommand())
```

---

### `removeCommand()`

Removes a command

**Example:**

```lua
local myCommand = commands:createCommand("command")
myCommand:removeCommand()
```
<!-- ~================================================================================~ -->
## Functions
### `setFunction()`

Sets the function of a command

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| fun $\color{#FF0000}{*}$ | function | - |
| packed | boolean | Whether or not to pack arguments into a table before running the function. `Defaults to false` |

**Returns:**

| Type | Description |
| - | - |
| CommandLib | Return self for chaining |

**Examples:**

Packed = false — *Each argument is passed as its own argument in the function*
```lua
local function exampleFunction(before, after) -- Takes two arguments
  print(string.format("%s comes before %s", before, after))
end

commands:createCommand("command"):setFunction(exampleFunction, false)
```

Packed = true — *Arguments are passed into the function in a table*
```lua
local function exampleFunction(args) -- Takes a table
  print(string.format("%s comes before %s", args[1], args[2]))
end

commands:createCommand("command"):setFunction(exampleFunction, true)
```
---

### `getFunction()`

Return the function assigned to this command

**Returns:**

| Type | Description |
| - | - |
| function\|nil | Returns a function if one is assigned |

**Example:**

```lua
local myCommand = commands:createCommand("command"):setFunction(exampleFunction)
printTable(myCommand:getFunction())
```

---

### `removeFunction()`

Removes a command's function

**Example:**

```lua
local myCommand = commands:createCommand("command"):setFunction(exampleFunction)
myCommand:removeFunction()
```

---