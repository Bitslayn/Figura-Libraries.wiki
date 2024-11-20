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

| Type | Description |
| - | - |
| CommandLib | Return self for chaining |

**Example:**

```lua
local myCommand = commands:createCommand("command"):setFunction(exampleFunction)
myCommand:removeFunction()
```
<!-- ~================================================================================~ -->
## Info
### `setInfo()`

Sets this command's info to display in the status box

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| info $\color{#FF0000}{*}$ | string | - |

**Returns:**

| Type | Description |
| - | - |
| CommandLib | Return self for chaining |

**Examples:**

```lua
commands:createCommand("command"):setInfo("My custom command")
```
---

### `getInfo()`

Return the command's info

**Returns:**

| Type | Description |
| - | - |
| string | - |

**Example:**

```lua
local myCommand = commands:createCommand("command"):setInfo("My custom command")
print(myCommand:getInfo())
```

---

### `removeInfo()`

Removes a command's info

| Type | Description |
| - | - |
| CommandLib | Return self for chaining |

**Example:**

```lua
local myCommand = commands:createCommand("command"):setInfo("My custom command")
myCommand:removeInfo()
```
<!-- ~================================================================================~ -->
## Configuration
### `setPrefix()`

Change the command prefix
Defaults to `.`

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| pfx | string | The prefix to apply. If nil, resets prefix to `.` |
| persist | boolean | Should the prefix be saved to the config? |

**Example:**

```lua
commands:setPrefix(".", true)
```

---

### `getPrefix()`

Return the command prefix

**Returns:**

| Type | Description |
| - | - |
| string | - |

**Example:**

```lua
print(commands:getPrefix())
```

---

### `setMaxSuggestions()`

Sets the maximum amount of commands that can be displayed at once
Defaults to `10`

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| num | string | The number of suggestions. If nil, resets count to `10` |
| persist | boolean | Should this be saved to the config? |

**Example:**

```lua
commands:setMaxSuggestions(10, true)
```

---

### `getMaxSuggestions()`

Returns the number of suggestions that can be displayed at once

**Returns:**

| Type | Description |
| - | - |
| number | - |

**Example:**

```lua
print(commands:getMaxSuggestions())
```
<!-- ~================================================================================~ -->
## Tables
Advanced functions that modify the command table directly. Cannot be chained
### `commandTable()`

Create a new command or update an existing command

**Parameters:**

$\color{#FF0000}{*}$ required

| Name | Type | Description |
| - | - | - |
| p1 $\color{#FF0000}{*}$ | string\|table | Either the name of a table entry or a table itself. Setting this to a table will overwrite all other commands! |
| p2 | function\|table | Table of subcommands and or fields, or a function |

**Examples:**

```lua
commands.tables:commandTable("command", {
  [1] = print, -- Defining either _func or [1] works for assigning the function
  subcommand = {
    _func = printTable,
    _args = { _packed = true } -- Arguments configuration
  },
})
```

```lua
commands.tables:commandTable({
  command = {
    [1] = print, -- Defining either _func or [1] works for assigning the function
    subcommand = {
      _func = printTable,
      _args = { _packed = true }, -- Arguments configuration
    },
  },
  ["another-command"] = {
    _func = print,
    ["another-subcommand"] = {
      -- This command has no function defined so sending `.another-command another-subcommand` will not run a function
      tertiary = print
    }
  }
})
```

---

### `getCommandTable()`

Return the table or function of a command

**Parameters:**

| Name | Type | Description |
| - | - | - |
| p1 | string\|table | Name of table entry (command), returns entire table of all commands if nothing is entered here |

**Returns:**

| Type | Description |
| - | - |
| function\|table | - |

**Example:**

```lua
printTable(commands.tables:getCommandTable())
```

---

### `removeCommandTable()`

Removes a command

**Parameters:**

| Name | Type | Description |
| - | - | - |
| p1 $\color{#FF0000}{*}$ | string\|table | Name of table entry (command) |

**Example:**

```lua
commands.tables:removeCommandTable("command")
```

---