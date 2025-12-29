# About FOXFiltersAPI

FOXFiltersAPI is a relatively simple API which adds texture filters to Figura. These filters can be given modifiers such as contrast, saturation, brightness, opacity, etc. in a chainable and intuitive way.

Download: https://github.com/Bitslayn/FOX-s-Figura-APIs/blob/main/Utilities/Filters.lua

## Contributors

[@auriafoxgirl](https://github.com/auriafoxgirl) - Wrote gradient modifier matrices

[@Captain8771](https://github.com/Captain8771) - Wrote hue rotation modifier and some filter examples

# Getting started

This section will run you through the process of creating a filter, applying modifiers, and applying filters to textures. Please install VSCode and GSDocs to have in-line annotations and an easier time using this API.

<img width="841" height="374" alt="image" src="https://github.com/user-attachments/assets/955044cc-0efd-4fed-9a49-d23e94ff0210" />

## Creating a filter

Creating filters is simple. All you have to do is require the script then call `.newFilter()`. This creates an empty filter which you can then apply modifiers to.

```lua
-- Require the script

local filters = require("Filters")

-- Create a filter

local myFilter = filters.newFilter()
```

## Applying modifiers

Filters can be given several modifiers which will be explained in-depth further in the wiki. These modifiers return self to allow for chaining, and apply in order. You can also apply the same modifier multiple times in a single filter.

This example makes a filter which is grayscale with deeper blacks and whites.

```lua
-- The same filter created earlier

local myFilter = filters.newFilter()
	:saturation(0)
	:contrast(2)
```

## Applying filters to textures

Once you have set the modifiers, you can apply your filter to any texture by calling `:applyFilter()`. When applying your filter, you can specify the area or UV inside the texture to apply that filter to. A single texture can have multiple filters applied, and multiple textures can use the same filter.

> [!IMPORTANT]
> It is recommended to call `:update()` after applying a filter.

```lua
-- Store the texture to apply a filter to

local tex = textures.example

-- Apply a filter to the stored texture "tex", applying to the whole texture area

tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, myFilter):update()
```

## Applying filters in a loop

Sometimes, you'll want to be able to have a filter be applied based on an action happening in-game. For this, you'll want to set a filter for your texture every tick. Always create a new filter to avoid mutating your filters.

> [!WARNING]
> Multiple filters can be applied to a single texture in sequence. This is not ideal behavior for looping, and as such, `:restore()` is called before applying the filter.

> [!TIP]
> Masks aren't applied and don't waste instructions if their filter doesn't apply any modifiers.

This example applies hue rotation based on world time.

```lua
-- Store the texture to apply a filter to

local tex = textures.example

function events.tick()
	-- Create a new filter every tick

	local filter = filters.newFilter()
		:hue(world.getTime())

	-- Apply the new filter every tick

	tex:restore():applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Using masks

Masks, which were added in 1.1, allow you to apply a filter to only part of your texture. A mask is just a second filter which controls the intensity the main filter is applied per pixel. This means that light pixels will apply the mask more intently than darker ones.

> [!CAUTION]
> This feature will use a lot of instructions. High permissions is likely required.

Applying filters using masks uses 2 normal filters. For this example, a mono filter and a gameboy filter will be used. The third image is how the filter will be applied after going through the mask.

<img width="32.5%" alt="image" src="https://github.com/user-attachments/assets/544fb072-22c9-446f-a032-84c782b0a51d" />
<img width="32.5%" alt="image" src="https://github.com/user-attachments/assets/e53700dd-b771-4905-b3d0-474b46cb9aa0" />
<img width="32.5%" alt="image" src="https://github.com/user-attachments/assets/7001e00c-d024-4117-be19-3ce150b87ab9" />

```lua
-- The filter to apply

local filter = filters.newFilter()
	:grayscale()
	:limit(4)
	:gradient(
		vectors.hexToRGB("#294139"),
		vectors.hexToRGB("#39594a"),
		vectors.hexToRGB("#5a7942"),
		vectors.hexToRGB("#7b8210")
	)

-- The mask to use

local mask = filters.newFilter()
	:mono()

-- Localize texture

local tex = textures.example

-- Apply filter, using second filter as mask

tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter, mask):update()
```

---

# Modifiers

There are several color modifiers which can be applied. This is an unfiltered avatar preview for reference.

<img width="418" height="417" alt="image" src="https://github.com/user-attachments/assets/ce829918-d278-469a-b65e-7a4a00b0d3e0" />

## Tint

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description         |
| ------------------------ | ------- | ------------------- |
| col $\color{#FF0000}{*}$ | Vector3 | An RGB color vector |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a tint to your texture. More specifically, this scales each color channel's intensity. Takes an RGB color vector.

It is recommended to combine this with `:grayscale()` or `:saturation(0)` to get a solid color tint.

```lua
local filter = filters.newFilter()
	:tint(vectors.hexToRGB("#ff0000"))
```

<img width="420" height="419" alt="image" src="https://github.com/user-attachments/assets/261503eb-3dc7-494b-b3f1-61b9ecd4c448" />
<img width="418" height="419" alt="image" src="https://github.com/user-attachments/assets/259bac8f-01dd-4701-b7e4-c641557510e3" />

## Hue rotation

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description      |
| ------------------------ | ------ | ---------------- |
| deg $\color{#FF0000}{*}$ | number | A rotation value |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier adjusts the hue of each color of the texture. It takes a rotation from 0 to 360, where at 180, all hues become inverted.

https://lisyarus.github.io/blog/posts/transforming-colors-with-matrices.html

```lua
local filter = filters.newFilter()
	:hue(112.5)
```

<img width="420" height="421" alt="image" src="https://github.com/user-attachments/assets/d986fa70-11e8-4eea-aac2-bff7d60bc6d5" />
<img width="420" height="421" alt="image" src="https://github.com/user-attachments/assets/aa6ed9dc-edf2-4280-a9ad-06985aa3c96b" />

## Gradient

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                      | Type    | Description                                |
| ------------------------- | ------- | ------------------------------------------ |
| col1 $\color{#FF0000}{*}$ | Vector3 | An RGB color applied to the darkest tones  |
| col2 $\color{#FF0000}{*}$ | Vector3 | An RGB color applied to midtones           |
| col3                      | Vector3 | An RGB color applied to ligter tones       |
| col4                      | Vector3 | An RGB color applied to the lightest tones |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a gradient to a grayscale texture or grayscale filter modifier. The given colors are applied in order from black to white, where the first given color applies to darker colors and the other colors apply to lighter colors. This can be used like a palette swap.

```lua
local gradient_two_filter = filters.newFilter()
	:gradient(
		vectors.hexToRGB("#ff0000"), -- Red
		vectors.hexToRGB("#ffff00") -- Yellow
	)

local gradient_three_filter = filters.newFilter()
	:gradient(
		vectors.hexToRGB("#ff0000"), -- Red
		vectors.hexToRGB("#ffff00"), -- Yellow
		vectors.hexToRGB("#00ff00") -- Green
	)

local gradient_four_filter = filters.newFilter()
	:gradient(
		vectors.hexToRGB("#ff0000"), -- Red
		vectors.hexToRGB("#ffff00"), -- Yellow
		vectors.hexToRGB("#00ff00"), -- Green
		vectors.hexToRGB("#0000ff") -- Blue
	)
```

<img width="418" height="421" alt="image" src="https://github.com/user-attachments/assets/175a67bf-9caa-4b61-8e71-9b25e2edb3b7" />
<img width="422" height="421" alt="image" src="https://github.com/user-attachments/assets/071fab06-3f01-4bbe-9312-f0cf84d98b36" />

## Brightness

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description       |
| ------------------------ | ------ | ----------------- |
| val $\color{#FF0000}{*}$ | number | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier changes how bright the texture is. A lower value applies a darker color, with a value of 1 not changing brightness at all. Takes any number greater than or equal to 0.

```lua
local filter = filters.newFilter()
	:brightness(1.2)
```

<img width="418" height="420" alt="image" src="https://github.com/user-attachments/assets/506d7c80-c58a-44f5-ab20-44322b9cacf7" />
<img width="417" height="419" alt="image" src="https://github.com/user-attachments/assets/c4f0437e-3ef7-43ac-9057-19c483186fe5" />

## Gamma

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description |
| ------------------------ | ------ | ----------- |
| val $\color{#FF0000}{*}$ | number | Any number  |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier adjusts the gamma the texture. A positive value will increase the gamma making the texture brighter. A negative value will do the opposite. A value of 1 makes no change.

> [!CAUTION]
> This modifier will use a lot of instructions. High permissions is likely required.

```lua
local filter = filters.newFilter()
	:gamma(1.5)
```

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/5c5ff341-3ff1-4daa-8252-ec5cc18cb794" />
<img width="418" height="418" alt="image" src="https://github.com/user-attachments/assets/c8d5bb63-b1de-453a-9a7d-0dbe65a64364" />

## Saturation

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description       |
| ------------------------ | ------ | ----------------- |
| val $\color{#FF0000}{*}$ | number | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier changes the saturation of the texture. A value less than 1 desaturates the texture making it gray. A value of 1 doesn't change saturation at all. Higher values oversaturate the texture.

```lua
local filter = filters.newFilter()
	:saturation(1.2)
```

<img width="418" height="417" alt="image" src="https://github.com/user-attachments/assets/1e7c35a9-049b-407a-85a9-360c270b65a9" />
<img width="419" height="419" alt="image" src="https://github.com/user-attachments/assets/b424a720-244d-4371-b0f9-e13902856736" />

## Contrast

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description       |
| ------------------------ | ------ | ----------------- |
| val $\color{#FF0000}{*}$ | number | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier changes the contrast of the texture. A value less than 1 makes the texture more gray and muted. A value of 1 doesn't change the contrast at all. Higher values increase the contrast.

```lua
local filter = filters.newFilter()
	:contrast(1.2)
```

<img width="421" height="419" alt="image" src="https://github.com/user-attachments/assets/d3c27123-6c14-45eb-ad09-54668c516c29" />
<img width="421" height="420" alt="image" src="https://github.com/user-attachments/assets/c21881d0-7d48-46bd-abbf-335b99e41197" />

## Temperature

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description |
| ------------------------ | ------ | ----------- |
| val $\color{#FF0000}{*}$ | number | Any number  |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier sets the color temperature of the texture. A positive value makes the texture warmer. A negative value makes the texture cooler.

```lua
local filter = filters.newFilter()
	:temperature(1)
```

<img width="420" height="419" alt="image" src="https://github.com/user-attachments/assets/42523cf6-2065-46d7-846b-7075809005b2" />
<img width="418" height="418" alt="image" src="https://github.com/user-attachments/assets/bfac8bc2-cde3-44ac-89ab-b2d44e0b616b" />

## Opacity

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description              |
| ------------------------ | ------ | ------------------------ |
| val $\color{#FF0000}{*}$ | number | A number between 0 and 1 |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier sets the texture's transparency. A value of 1 is fully opaque or unchanged. A lower value will make the texture more transparent.

```lua
local filter = filters.newFilter()
	:opacity(0.5)
```

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/42b9314c-dd8b-4f6e-a378-92f8e47b6d20" />

## Invert

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier inverts the texture.

```lua
local filter = filters.newFilter()
	:invert()
```

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/2fddc565-8dc3-442d-b820-e7ad2336398c" />

## Grayscale

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier makes the texture grayscale. This is the same as setting the saturation to 0.

```lua
local filter = filters.newFilter()
	:grayscale()
```

<img width="419" height="419" alt="image" src="https://github.com/user-attachments/assets/633b4a7b-ba4a-4c75-ab5b-75d528b817b0" />

## Mono

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier makes the texture black and white.

```lua
local filter = filters.newFilter()
	:mono()
```

<img width="417" height="418" alt="image" src="https://github.com/user-attachments/assets/e53700dd-b771-4905-b3d0-474b46cb9aa0" />

## Limit

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                       | Type   | Description                                         |
| -------------------------- | ------ | --------------------------------------------------- |
| count $\color{#FF0000}{*}$ | number | Number of colors of each channel to limit colors to |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier limits the number of colors used in the texture.

> [!CAUTION]
> This modifier will use a lot of instructions. High permissions is likely required.

```lua
local filter = filters.newFilter()
	:limit(2)
```

<img width="420" height="418" alt="image" src="https://github.com/user-attachments/assets/fed2b340-ec76-4740-a3e4-61544d6db260" />

## Sepia

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description       |
| ------------------------ | ------- | ----------------- |
| scl $\color{#FF0000}{*}$ | Vector3 | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a reddish brown tint to the texture. A scale of 0 doesn't apply this modifier at all. Higher scales increase this modifier's intensity.

```lua
local filter = filters.newFilter()
	:sepia(1)
```

<img width="421" height="420" alt="image" src="https://github.com/user-attachments/assets/cfe1a5b4-8322-417b-a6c4-a6a09bfc6c5c" />

## Protanopia

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description       |
| ------------------------ | ------- | ----------------- |
| scl $\color{#FF0000}{*}$ | Vector3 | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a red-green color blindness filter to the texture. A scale of 0 doesn't apply this modifier at all. Higher scales increase this modifier's intensity.

```lua
local filter = filters.newFilter()
	:protanopia(1)
```

<img width="419" height="417" alt="image" src="https://github.com/user-attachments/assets/98e92670-3974-4a2b-aa52-cdceb91319a8" />

## Deuteranopia

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description       |
| ------------------------ | ------- | ----------------- |
| scl $\color{#FF0000}{*}$ | Vector3 | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a red-green color blindness filter to the texture. A scale of 0 doesn't apply this modifier at all. Higher scales increase this modifier's intensity.

```lua
local filter = filters.newFilter()
	:deuteranopia(1)
```

<img width="417" height="420" alt="image" src="https://github.com/user-attachments/assets/36e6114e-c7e7-418a-8b6e-03f9705f7538" />

## Tritanopia

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description       |
| ------------------------ | ------- | ----------------- |
| scl $\color{#FF0000}{*}$ | Vector3 | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a blue-yellow color blindness filter to the texture. A scale of 0 doesn't apply this modifier at all. Higher scales increase this modifier's intensity.

```lua
local filter = filters.newFilter()
	:tritanopia(1)
```

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/ab8a163f-3f5a-4dfb-8d18-810c38fce6bd" />

## Matrix

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description                                                                  |
| ------------------------ | ------- | ---------------------------------------------------------------------------- |
| mat $\color{#FF0000}{*}$ | Matrix4 | Matrix to apply                                                              |
| mul                      | boolean | Whether this matrix can be multiplied with other matrices. `true` by default |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies the given matrix to the texture. Matrices in the filter can be multiplied together or merged to save on performance.

All matrix modifiers can be shared in avatar store.

```lua
local filter = filters.newFilter()
	:applyMatrix(matrices.mat4(
		vec(1, 0, 0, 0), -- r
		vec(0, 1, 0, 0), -- g
		vec(0, 0, 1, 0), -- b
		vec(0, 0, 0, 1)  -- a
	))
```

## Function

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type     | Description       |
| ------------------------ | -------- | ----------------- |
| fun $\color{#FF0000}{*}$ | function | Function to apply |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies the given function to the texture. This function is called in a loop, recieving callback parameters which are this pixel's color, x position, and y position. The return of this function should be the color this pixel should be changed to. If the return of this function is nil or not given, this pixel will not be changed.

User-defined function modifiers cannot be shared in avatar store.

> [!CAUTION]
> This modifier will use a lot of instructions. High permissions is likely required.

```lua
local filter = filters.newFilter()
	:applyFunction(function(col, x, y)
		-- Your code here

		local r, g, b, a = col:unpack()

		-- The new color returned here

		return vec(r, g, b, a)
	end)
```

## Kernel

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type                | Description     |
| ------------------------ | ------------------- | --------------- |
| ker $\color{#FF0000}{*}$ | Matrix3\|number[][] | Kernel to apply |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies the given kernel to the texture. Kernels apply 2D convolution to surrounding pixels. Kernels can be any odd number width and height, but the more indices used, the more computationally expensive it is to apply.

Kernel modifiers with more than 9 indices cannot be shared in avatar store.

> [!CAUTION]
> This modifier will use a lot of instructions. High permissions is likely required.

```lua
local filter = filters.newFilter()
	:applyKernel({
		{ 0, 0, 0 },
		{ 0, 1, 0 },
		{ 0, 0, 0 },
	})
```

---

# Examples

Here are some cool filters which have been created to show off this API.

## Gameboy

<img width="421" height="422" alt="image" src="https://github.com/user-attachments/assets/ed257828-f1b0-4124-b5e3-bde14774ef11" />

```lua
-- Require the script

local filters = require("Filters")

-- Create gameboy filter and apply modifiers

local filter = filters.newFilter()
	:grayscale()
	:contrast(10)
	:gradient(vectors.hexToRGB("#0f380f"), vectors.hexToRGB("#9bbc0f"))
	:contrast(0.65)

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Gameboy (Accurate)

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/544fb072-22c9-446f-a032-84c782b0a51d" />

> [!CAUTION]
> This filter will use a lot of instructions. High permissions is likely required.

```lua
-- Require the script

local filters = require("Filters")

-- Create gameboy filter and apply modifiers

local filter = filters.newFilter()
	:grayscale()
	:limit(4)
	:gradient(
		vectors.hexToRGB("#294139"),
		vectors.hexToRGB("#39594a"),
		vectors.hexToRGB("#5a7942"),
		vectors.hexToRGB("#7b8210")
	)

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Avatar color

<img width="421" height="421" alt="image" src="https://github.com/user-attachments/assets/6b73ad90-73bb-46bc-a6bc-3ad0fe7c846a" />

```lua
-- Require the script

local filters = require("Filters")

-- Create black and white filter and apply modifiers

local filter = filters.newFilter()
	:grayscale()
	:tint(vectors.hexToRGB(avatar:getColor()))
	:brightness(1.5)

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Rainbow

<img width="418" height="420" alt="image" src="https://github.com/user-attachments/assets/1a47e89b-d93f-4e94-974c-6630dc22b236" />

> [!CAUTION]
> This filter will use a lot of instructions. High permissions is likely required.

```lua
-- Require the script

local filters = require("Filters")

-- Create rainbow filter and apply modifier

local filter = filters.newFilter()
	:applyFunction(function(col, x, y)
		local h, s, v = vectors.rgbToHSV(col.xyz):unpack()
		return vectors.hsvToRGB((h * 90 + x + y / 2) / 90, s, v):augmented(col.w)
	end)

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Jolly

<img width="419" height="419" alt="image" src="https://github.com/user-attachments/assets/8e258f5b-5e6f-490a-b62c-bc8db4f3061b" />

````lua
-- Require the script

local filters = require("Filters")

-- Create jolly filter and apply modifiers

local filter = filters.newFilter()
	:mono()
	:gradient(vectors.hexToRGB("red"), vectors.hexToRGB("green"))

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```# About FOXFiltersAPI

FOXFiltersAPI is a relatively simple API which adds texture filters to Figura. These filters can be given modifiers such as contrast, saturation, brightness, opacity, etc. in a chainable and intuitive way.

Download: https://github.com/Bitslayn/FOX-s-Figura-APIs/blob/main/Utilities/Filters.lua

## Contributors

[@auriafoxgirl](https://github.com/auriafoxgirl) - Wrote gradient modifier matrices

[@Captain8771](https://github.com/Captain8771) - Wrote hue rotation modifier and some filter examples

# Getting started

This section will run you through the process of creating a filter, applying modifiers, and applying filters to textures. Please install VSCode and GSDocs to have in-line annotations and an easier time using this API.

<img width="841" height="374" alt="image" src="https://github.com/user-attachments/assets/955044cc-0efd-4fed-9a49-d23e94ff0210" />

## Creating a filter

Creating filters is simple. All you have to do is require the script then call `.newFilter()`. This creates an empty filter which you can then apply modifiers to.

```lua
-- Require the script

local filters = require("Filters")

-- Create a filter

local myFilter = filters.newFilter()
````

## Applying modifiers

Filters can be given several modifiers which will be explained in-depth further in the wiki. These modifiers return self to allow for chaining, and apply in order. You can also apply the same modifier multiple times in a single filter.

This example makes a filter which is grayscale with deeper blacks and whites.

```lua
-- The same filter created earlier

local myFilter = filters.newFilter()
	:saturation(0)
	:contrast(2)
```

## Applying filters to textures

Once you have set the modifiers, you can apply your filter to any texture by calling `:applyFilter()`. When applying your filter, you can specify the area or UV inside the texture to apply that filter to. A single texture can have multiple filters applied, and multiple textures can use the same filter.

> [!IMPORTANT]
> It is recommended to call `:update()` after applying a filter.

```lua
-- Store the texture to apply a filter to

local tex = textures.example

-- Apply a filter to the stored texture "tex", applying to the whole texture area

tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, myFilter):update()
```

## Applying filters in a loop

Sometimes, you'll want to be able to have a filter be applied based on an action happening in-game. For this, you'll want to set a filter for your texture every tick. Always create a new filter to avoid mutating your filters.

> [!WARNING]
> Multiple filters can be applied to a single texture in sequence. This is not ideal behavior for looping, and as such, `:restore()` is called before applying the filter.

> [!TIP]
> Masks aren't applied and don't waste instructions if their filter doesn't apply any modifiers.

This example applies hue rotation based on world time.

```lua
-- Store the texture to apply a filter to

local tex = textures.example

function events.tick()
	-- Create a new filter every tick

	local filter = filters.newFilter()
		:hue(world.getTime())

	-- Apply the new filter every tick

	tex:restore():applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Using masks

Masks, which were added in 1.1, allow you to apply a filter to only part of your texture. A mask is just a second filter which controls the intensity the main filter is applied per pixel. This means that light pixels will apply the mask more intently than darker ones.

> [!CAUTION]
> This feature will use a lot of instructions. High permissions is likely required.

Applying filters using masks uses 2 normal filters. For this example, a mono filter and a gameboy filter will be used. The third image is how the filter will be applied after going through the mask.

<img width="32.5%" alt="image" src="https://github.com/user-attachments/assets/544fb072-22c9-446f-a032-84c782b0a51d" />
<img width="32.5%" alt="image" src="https://github.com/user-attachments/assets/e53700dd-b771-4905-b3d0-474b46cb9aa0" />
<img width="32.5%" alt="image" src="https://github.com/user-attachments/assets/7001e00c-d024-4117-be19-3ce150b87ab9" />

```lua
-- The filter to apply

local filter = filters.newFilter()
	:grayscale()
	:limit(4)
	:gradient(
		vectors.hexToRGB("#294139"),
		vectors.hexToRGB("#39594a"),
		vectors.hexToRGB("#5a7942"),
		vectors.hexToRGB("#7b8210")
	)

-- The mask to use

local mask = filters.newFilter()
	:mono()

-- Localize texture

local tex = textures.example

-- Apply filter, using second filter as mask

tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter, mask):update()
```

---

# Modifiers

There are several color modifiers which can be applied. This is an unfiltered avatar preview for reference.

<img width="418" height="417" alt="image" src="https://github.com/user-attachments/assets/ce829918-d278-469a-b65e-7a4a00b0d3e0" />

## Tint

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description         |
| ------------------------ | ------- | ------------------- |
| col $\color{#FF0000}{*}$ | Vector3 | An RGB color vector |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a tint to your texture. More specifically, this scales each color channel's intensity. Takes an RGB color vector.

It is recommended to combine this with `:grayscale()` or `:saturation(0)` to get a solid color tint.

```lua
local filter = filters.newFilter()
	:tint(vectors.hexToRGB("#ff0000"))
```

<img width="420" height="419" alt="image" src="https://github.com/user-attachments/assets/261503eb-3dc7-494b-b3f1-61b9ecd4c448" />
<img width="418" height="419" alt="image" src="https://github.com/user-attachments/assets/259bac8f-01dd-4701-b7e4-c641557510e3" />

## Hue rotation

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description      |
| ------------------------ | ------ | ---------------- |
| deg $\color{#FF0000}{*}$ | number | A rotation value |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier adjusts the hue of each color of the texture. It takes a rotation from 0 to 360, where at 180, all hues become inverted.

https://lisyarus.github.io/blog/posts/transforming-colors-with-matrices.html

```lua
local filter = filters.newFilter()
	:hue(112.5)
```

<img width="420" height="421" alt="image" src="https://github.com/user-attachments/assets/d986fa70-11e8-4eea-aac2-bff7d60bc6d5" />
<img width="420" height="421" alt="image" src="https://github.com/user-attachments/assets/aa6ed9dc-edf2-4280-a9ad-06985aa3c96b" />

## Gradient

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                      | Type    | Description                                |
| ------------------------- | ------- | ------------------------------------------ |
| col1 $\color{#FF0000}{*}$ | Vector3 | An RGB color applied to the darkest tones  |
| col2 $\color{#FF0000}{*}$ | Vector3 | An RGB color applied to midtones           |
| col3                      | Vector3 | An RGB color applied to ligter tones       |
| col4                      | Vector3 | An RGB color applied to the lightest tones |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a gradient to a grayscale texture or grayscale filter modifier. The given colors are applied in order from black to white, where the first given color applies to darker colors and the other colors apply to lighter colors. This can be used like a palette swap.

```lua
local gradient_two_filter = filters.newFilter()
	:gradient(
		vectors.hexToRGB("#ff0000"), -- Red
		vectors.hexToRGB("#ffff00") -- Yellow
	)

local gradient_three_filter = filters.newFilter()
	:gradient(
		vectors.hexToRGB("#ff0000"), -- Red
		vectors.hexToRGB("#ffff00"), -- Yellow
		vectors.hexToRGB("#00ff00") -- Green
	)

local gradient_four_filter = filters.newFilter()
	:gradient(
		vectors.hexToRGB("#ff0000"), -- Red
		vectors.hexToRGB("#ffff00"), -- Yellow
		vectors.hexToRGB("#00ff00"), -- Green
		vectors.hexToRGB("#0000ff") -- Blue
	)
```

<img width="418" height="421" alt="image" src="https://github.com/user-attachments/assets/175a67bf-9caa-4b61-8e71-9b25e2edb3b7" />
<img width="422" height="421" alt="image" src="https://github.com/user-attachments/assets/071fab06-3f01-4bbe-9312-f0cf84d98b36" />

## Brightness

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description       |
| ------------------------ | ------ | ----------------- |
| val $\color{#FF0000}{*}$ | number | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier changes how bright the texture is. A lower value applies a darker color, with a value of 1 not changing brightness at all. Takes any number greater than or equal to 0.

```lua
local filter = filters.newFilter()
	:brightness(1.2)
```

<img width="418" height="420" alt="image" src="https://github.com/user-attachments/assets/506d7c80-c58a-44f5-ab20-44322b9cacf7" />
<img width="417" height="419" alt="image" src="https://github.com/user-attachments/assets/c4f0437e-3ef7-43ac-9057-19c483186fe5" />

## Gamma

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description |
| ------------------------ | ------ | ----------- |
| val $\color{#FF0000}{*}$ | number | Any number  |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier adjusts the gamma the texture. A positive value will increase the gamma making the texture brighter. A negative value will do the opposite. A value of 1 makes no change.

> [!CAUTION]
> This modifier will use a lot of instructions. High permissions is likely required.

```lua
local filter = filters.newFilter()
	:gamma(1.5)
```

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/5c5ff341-3ff1-4daa-8252-ec5cc18cb794" />
<img width="418" height="418" alt="image" src="https://github.com/user-attachments/assets/c8d5bb63-b1de-453a-9a7d-0dbe65a64364" />

## Saturation

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description       |
| ------------------------ | ------ | ----------------- |
| val $\color{#FF0000}{*}$ | number | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier changes the saturation of the texture. A value less than 1 desaturates the texture making it gray. A value of 1 doesn't change saturation at all. Higher values oversaturate the texture.

```lua
local filter = filters.newFilter()
	:saturation(1.2)
```

<img width="418" height="417" alt="image" src="https://github.com/user-attachments/assets/1e7c35a9-049b-407a-85a9-360c270b65a9" />
<img width="419" height="419" alt="image" src="https://github.com/user-attachments/assets/b424a720-244d-4371-b0f9-e13902856736" />

## Contrast

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description       |
| ------------------------ | ------ | ----------------- |
| val $\color{#FF0000}{*}$ | number | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier changes the contrast of the texture. A value less than 1 makes the texture more gray and muted. A value of 1 doesn't change the contrast at all. Higher values increase the contrast.

```lua
local filter = filters.newFilter()
	:contrast(1.2)
```

<img width="421" height="419" alt="image" src="https://github.com/user-attachments/assets/d3c27123-6c14-45eb-ad09-54668c516c29" />
<img width="421" height="420" alt="image" src="https://github.com/user-attachments/assets/c21881d0-7d48-46bd-abbf-335b99e41197" />

## Temperature

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description |
| ------------------------ | ------ | ----------- |
| val $\color{#FF0000}{*}$ | number | Any number  |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier sets the color temperature of the texture. A positive value makes the texture warmer. A negative value makes the texture cooler.

```lua
local filter = filters.newFilter()
	:temperature(1)
```

<img width="420" height="419" alt="image" src="https://github.com/user-attachments/assets/42523cf6-2065-46d7-846b-7075809005b2" />
<img width="418" height="418" alt="image" src="https://github.com/user-attachments/assets/bfac8bc2-cde3-44ac-89ab-b2d44e0b616b" />

## Opacity

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type   | Description              |
| ------------------------ | ------ | ------------------------ |
| val $\color{#FF0000}{*}$ | number | A number between 0 and 1 |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier sets the texture's transparency. A value of 1 is fully opaque or unchanged. A lower value will make the texture more transparent.

```lua
local filter = filters.newFilter()
	:opacity(0.5)
```

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/42b9314c-dd8b-4f6e-a378-92f8e47b6d20" />

## Invert

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier inverts the texture.

```lua
local filter = filters.newFilter()
	:invert()
```

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/2fddc565-8dc3-442d-b820-e7ad2336398c" />

## Grayscale

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier makes the texture grayscale. This is the same as setting the saturation to 0.

```lua
local filter = filters.newFilter()
	:grayscale()
```

<img width="419" height="419" alt="image" src="https://github.com/user-attachments/assets/633b4a7b-ba4a-4c75-ab5b-75d528b817b0" />

## Mono

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier makes the texture black and white.

```lua
local filter = filters.newFilter()
	:mono()
```

<img width="417" height="418" alt="image" src="https://github.com/user-attachments/assets/e53700dd-b771-4905-b3d0-474b46cb9aa0" />

## Limit

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                       | Type   | Description                                         |
| -------------------------- | ------ | --------------------------------------------------- |
| count $\color{#FF0000}{*}$ | number | Number of colors of each channel to limit colors to |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier limits the number of colors used in the texture.

> [!CAUTION]
> This modifier will use a lot of instructions. High permissions is likely required.

```lua
local filter = filters.newFilter()
	:limit(2)
```

<img width="420" height="418" alt="image" src="https://github.com/user-attachments/assets/fed2b340-ec76-4740-a3e4-61544d6db260" />

## Sepia

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description       |
| ------------------------ | ------- | ----------------- |
| scl $\color{#FF0000}{*}$ | Vector3 | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a reddish brown tint to the texture. A scale of 0 doesn't apply this modifier at all. Higher scales increase this modifier's intensity.

```lua
local filter = filters.newFilter()
	:sepia(1)
```

<img width="421" height="420" alt="image" src="https://github.com/user-attachments/assets/cfe1a5b4-8322-417b-a6c4-a6a09bfc6c5c" />

## Protanopia

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description       |
| ------------------------ | ------- | ----------------- |
| scl $\color{#FF0000}{*}$ | Vector3 | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a red-green color blindness filter to the texture. A scale of 0 doesn't apply this modifier at all. Higher scales increase this modifier's intensity.

```lua
local filter = filters.newFilter()
	:protanopia(1)
```

<img width="419" height="417" alt="image" src="https://github.com/user-attachments/assets/98e92670-3974-4a2b-aa52-cdceb91319a8" />

## Deuteranopia

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description       |
| ------------------------ | ------- | ----------------- |
| scl $\color{#FF0000}{*}$ | Vector3 | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a red-green color blindness filter to the texture. A scale of 0 doesn't apply this modifier at all. Higher scales increase this modifier's intensity.

```lua
local filter = filters.newFilter()
	:deuteranopia(1)
```

<img width="417" height="420" alt="image" src="https://github.com/user-attachments/assets/36e6114e-c7e7-418a-8b6e-03f9705f7538" />

## Tritanopia

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description       |
| ------------------------ | ------- | ----------------- |
| scl $\color{#FF0000}{*}$ | Vector3 | A positive number |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies a blue-yellow color blindness filter to the texture. A scale of 0 doesn't apply this modifier at all. Higher scales increase this modifier's intensity.

```lua
local filter = filters.newFilter()
	:tritanopia(1)
```

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/ab8a163f-3f5a-4dfb-8d18-810c38fce6bd" />

## Matrix

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                     | Type    | Description                                                                  |
| ------------------------ | ------- | ---------------------------------------------------------------------------- |
| mat $\color{#FF0000}{*}$ | Matrix4 | Matrix to apply                                                              |
| mul                      | boolean | Whether this matrix can be multiplied with other matrices. `true` by default |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies the given matrix to the texture. Matrices in the filter can be multiplied together or merged to save on performance.

```lua
local filter = filters.newFilter()
	:applyMatrix(matrices.mat4(
		vec(1, 0, 0, 0), -- r
		vec(0, 1, 0, 0), -- g
		vec(0, 0, 1, 0), -- b
		vec(0, 0, 0, 1)  -- a
	))
```

## Function

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                      | Type     | Description       |
| ------------------------- | -------- | ----------------- |
| func $\color{#FF0000}{*}$ | function | Function to apply |

**Returns:**

| Type      | Description               |
| --------- | ------------------------- |
| FOXFilter | Returns self for chaining |

This modifier applies the given function to the texture. This function is called in a loop, recieving callback parameters which are this pixel's color, x position, and y position. The return of this function should be the color this pixel should be changed to. If the return of this function is nil or not given, this pixel will not be changed.

> [!CAUTION]
> This modifier will use a lot of instructions. High permissions is likely required.

```lua
local filter = filters.newFilter()
	:applyFunction(function(col, x, y)
		-- Your code here

		local r, g, b, a = col:unpack()

		-- The new color returned here

		return vec(r, g, b, a)
	end)
```

---

# Examples

Here are some cool filters which have been created to show off this API.

## Gameboy

<img width="421" height="422" alt="image" src="https://github.com/user-attachments/assets/ed257828-f1b0-4124-b5e3-bde14774ef11" />

```lua
-- Require the script

local filters = require("Filters")

-- Create gameboy filter and apply modifiers

local filter = filters.newFilter()
	:grayscale()
	:contrast(10)
	:gradient(vectors.hexToRGB("#0f380f"), vectors.hexToRGB("#9bbc0f"))
	:contrast(0.65)

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Gameboy (Accurate)

<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/544fb072-22c9-446f-a032-84c782b0a51d" />

> [!CAUTION]
> This filter will use a lot of instructions. High permissions is likely required.

```lua
-- Require the script

local filters = require("Filters")

-- Create gameboy filter and apply modifiers

local filter = filters.newFilter()
	:grayscale()
	:limit(4)
	:gradient(
		vectors.hexToRGB("#294139"),
		vectors.hexToRGB("#39594a"),
		vectors.hexToRGB("#5a7942"),
		vectors.hexToRGB("#7b8210")
	)

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Avatar color

<img width="421" height="421" alt="image" src="https://github.com/user-attachments/assets/6b73ad90-73bb-46bc-a6bc-3ad0fe7c846a" />

```lua
-- Require the script

local filters = require("Filters")

-- Create black and white filter and apply modifiers

local filter = filters.newFilter()
	:grayscale()
	:tint(vectors.hexToRGB(avatar:getColor()))
	:brightness(1.5)

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Rainbow

<img width="418" height="420" alt="image" src="https://github.com/user-attachments/assets/1a47e89b-d93f-4e94-974c-6630dc22b236" />

> [!CAUTION]
> This filter will use a lot of instructions. High permissions is likely required.

```lua
-- Require the script

local filters = require("Filters")

-- Create rainbow filter and apply modifier

local filter = filters.newFilter()
	:applyFunction(function(col, x, y)
		local h, s, v = vectors.rgbToHSV(col.xyz):unpack()
		return vectors.hsvToRGB((h * 90 + x + y / 2) / 90, s, v):augmented(col.w)
	end)

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```

## Jolly

<img width="419" height="419" alt="image" src="https://github.com/user-attachments/assets/8e258f5b-5e6f-490a-b62c-bc8db4f3061b" />

```lua
-- Require the script

local filters = require("Filters")

-- Create jolly filter and apply modifiers

local filter = filters.newFilter()
	:mono()
	:gradient(vectors.hexToRGB("red"), vectors.hexToRGB("green"))

-- Apply filter to all textures

for _, tex in pairs(textures:getTextures()) do
	tex:applyFilter(0, 0, tex:getDimensions().x, tex:getDimensions().y, filter):update()
end
```
