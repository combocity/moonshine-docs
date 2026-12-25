---
layout: page
title: Sprite Grid Masks And Rotation
---

A scrolling board can use one alpha mask across all its tiles, sprites and
outlines. The mask stays fixed while the content moves behind it. You can also
rotate the finished group, or rotate only a grid inside a fixed mask.

> **Rotation availability:** the optional `transform` arguments described here
> are an upcoming extension to Lua API v1. Use a Moonshine build and SDK that
> include `SpriteDrawRotation` to run the rotation examples. The first example
> uses the existing grid and alpha-mask functions without rotation.

## The Mask Uses Alpha

Declare the mask as an ordinary sprite in an image resource. Only its alpha
channel controls visibility:

| Mask alpha | Result |
|------------|--------|
| `0` | Hide the content at this point. |
| `255` | Keep the content's existing opacity. |
| Between `0` and `255` | Reduce the content's opacity proportionally. |

RGB does not control the mask. A black-to-white gradient with alpha `255`
everywhere will not fade the content. Use a transparent-to-opaque gradient.

This is separate from atlas `mode: "mask"` and `maskColor`, which find sprite
rectangles using colored frames. An alpha mask works with a normal `manual`
atlas. See [Sprite Atlases]({% link sprite-atlases.md %}).

## Source Rectangle, Window And Borders

```lua
api.graphics.draw_masked(mask, x, y, width, height, DrawContent, ninePatch)
```

| Values | Coordinate system and purpose |
|--------|-------------------------------|
| The sprite's manifest `rect` | Selects the mask image inside the atlas. |
| `x`, `y` | Top-left of the mask window in the game's drawing coordinates. |
| `width`, `height` | Size of the window, in pixels. |
| `left`, `right`, `top`, `bottom` | Widths of the nine-patch borders in source sprite pixels. |
| `scale` | Multiplies the displayed border thickness and corner size; defaults to `1`. |

`DrawContent` is a function that Moonshine calls immediately. Draw everything
that shares this mask inside it, using its usual coordinates. Drawing outside
the callback is unaffected by this mask. The content is clipped to the window
before it is composited; changing the window does not resize the content.

For example, `(-80, -160, 160, 320)` places the window's center at `(0, 0)`.
A sprite drawn at `(0, 0)` inside the callback keeps that position; do not
subtract the window's origin yourself.

Without `ninePatch`, or with `nil`, the entire mask sprite stretches to fill
`width × height`. Its proportions may change with the window.

With a nine-patch table, the corners keep their scaled dimensions, each edge
stretches along its length, and the center fills the remaining space. For an
18 × 18 mask with an opaque 2 × 2 center:

```lua
local ninePatch = { left = 8, right = 8, top = 8, bottom = 8, scale = 2 }
```

Each displayed border is `8 * 2 = 16` pixels thick. Changing the window's
dimensions keeps this thickness. `scale` affects the mask's borders, not the
grid, callback coordinates or window size. The mask retains the atlas's
pixel-art filtering; `scale` does not change texture filtering.

The four border values must be non-negative finite numbers and must leave a
positive source center. `scale` must be a positive finite number. The scaled
left and right borders must fit within `width`, and the scaled top and bottom
borders within `height`. This example needs at least 32 pixels on each axis.

## A Scrolling Grid Under A Fixed Mask

Create `assets/images/tiles.png`, at least 34 × 18 pixels, with two 8 × 8 tile
sprites and an 18 × 18 mask. Give the mask an opaque 2 × 2 center and an
eight-pixel alpha fade on each side. The source rectangles below must match
your image.

Use this `manifest.json` and place the following Lua code in `main.lua`:

```json
{
  "name": "Masked Grid",
  "version": "1.0.0",
  "modeType": "Solo",
  "manifestApiVersion": 1,
  "milestones": [],
  "variants": [{ "id": "demo", "label": "Masked Grid" }],
  "resources": {
    "images": [{
      "id": "tiles",
      "fileName": "tiles.png",
      "mode": "manual",
      "sprites": [
        { "id": "tile_a", "rect": { "x": 0, "y": 0, "w": 8, "h": 8 } },
        { "id": "tile_b", "rect": { "x": 8, "y": 0, "w": 8, "h": 8 } },
        { "id": "fade", "rect": { "x": 16, "y": 0, "w": 18, "h": 18 } }
      ]
    }]
  }
}
```

```lua
local GRID_COLUMNS, GRID_ROWS, CELL_SIZE = 20, 20, 16
local x, y, width, height = -80, -160, 160, 320
local grid, mask
local scroll = 0
local ninePatch = { left = 8, right = 8, top = 8, bottom = 8, scale = 2 }

local function DrawContent()
  api.graphics.draw_sprite_grid(grid, x - scroll, y, 255)
  -- Draw any sprites that share the mask here too.
end

function init()
  mask = api.graphics.get_sprite_handle("tiles", "fade")
  assert(mask > 0, "Missing fade sprite")
  local errorMessage
  grid, errorMessage = api.graphics.create_sprite_grid({
    image_id = "tiles",
    sprite_ids = { "tile_a", "tile_b" },
    columns = GRID_COLUMNS, rows = GRID_ROWS,
    cell_width = CELL_SIZE, cell_height = CELL_SIZE,
  })
  assert(grid > 0, errorMessage)

  local cells = {}
  for row = 0, GRID_ROWS - 1 do
    for column = 0, GRID_COLUMNS - 1 do
      cells[#cells + 1] = (column + row) % 2 + 1
    end
  end
  api.graphics.set_sprite_grid_cells(grid, cells)
end

function update()
  scroll = (scroll + 1) % (2 * CELL_SIZE)
  if api.input.D.DownCount == 1 then api.session.shutdown() end
end

function draw()
  api.graphics.draw_masked(mask, x, y, width, height, DrawContent, ninePatch)
  api.graphics.draw_text(-80, 176, "D: exit")
end
```

The grid is wider than the window and is created once. Its changing position
produces the scrolling; its cells remain the same. The label is outside the
callback, so the mask does not affect it.

## Rotate The Mask And Content Together

This uses the upcoming rotation extension. In the example above, replace only
`draw()` and add the `turn` table below. `DrawContent` continues to draw normally.

```lua
local turn = {
  rotation = math.rad(30),
  originX = width / 2,
  originY = height / 2,
}

function draw()
  api.graphics.draw_masked(mask, x, y, width, height, DrawContent, ninePatch, turn)
  api.graphics.draw_text(-80, 176, "D: exit")
end
```

Moonshine draws the content, clips it to the window, applies the mask, then
turns the completed image. The pivot `(80, 160)` is local to the 160 × 320
window, so its world position is `(x + 80, y + 160)`, here `(0, 0)`. The label
still stays outside the group.

The rotated result can extend outside the original window rectangle. It is
still clipped by the surrounding viewport or screen. No new content is drawn
into corners exposed by the rotation: the window was already rendered.

For the same rotation with a stretched mask, use:

```lua
api.graphics.draw_masked(mask, x, y, width, height, DrawContent, nil, turn)
```

## Rotate Only The Grid

Alternatively, start from the fixed-mask example and replace its `draw()` and
`update()` with the following code. This also requires the rotation extension:

```lua
local gridTurn = {
  rotation = math.rad(30),
  originX = GRID_COLUMNS * CELL_SIZE / 2,
  originY = GRID_ROWS * CELL_SIZE / 2,
}
local scrollDirection = 1

local function DrawRotatedContent()
  api.graphics.draw_sprite_grid(grid, x - scroll, y, 255, gridTurn)
end

function update()
  scroll = scroll + scrollDirection
  if scroll == 0 or scroll == 2 * CELL_SIZE then
    scrollDirection = -scrollDirection
  end
  if api.input.D.DownCount == 1 then api.session.shutdown() end
end

function draw()
  api.graphics.draw_masked(mask, x, y, width, height, DrawRotatedContent, ninePatch)
  api.graphics.draw_text(-80, 176, "D: exit")
end
```

Here the grid turns around its own center `(160, 160)` in its 320 × 320 local
pixel area. That pivot moves with the scrolling grid. The mask and window
remain fixed. This example scrolls back and forth: the horizontal wrap used in
the first example would jump because the rotated pattern has a different
repeat direction. Passing a transform to both calls combines both rotations.

Rotating this finite grid can expose the background at the window's corners.
Use a larger grid if the content should cover the whole window while it turns.

Both functions use clockwise angles in radians. `originX` and `originY`
default to zero, the top-left before rotation; they are pixel offsets, not
fractions of the size or atlas coordinates. Omit the transform, pass `nil`,
or use `rotation = 0` for the original orientation. A transform table requires
a finite numeric `rotation`; supplied pivot values must also be finite numbers.
The rotation applies to that draw only and does not change cell indices or
gameplay positions.

## Callback And Grid Update Rules

- `draw_masked` invokes the callback immediately, including in headless replay.
  Keep gameplay updates in `update()`, not in a draw callback.
- A mask applies to drawings in its callback. Nested `draw_masked` calls are
  unsupported and raise an error.
- `width` and `height` must be positive integers and the mask handle must be
  valid. Callback errors propagate after the drawing state is restored.
- Grid `set` and `update` calls accumulate until the next `draw_sprite_grid`.
  A later full set replaces earlier changes of that kind; a later partial
  update replaces its selected values. The last value for a cell wins.
- Drawing a grid inside a mask applies its pending changes at that point.
  Reusing the grid for another draw uses its latest values. A rotation table
  with invalid fields raises an error before drawing or consuming those changes.
- A mask clips the drawing, but does not manage a tile map or automatically
  cull the off-screen grid cells. For a large world, keep its data in Lua and
  maintain a grid sized for the visible area and the scrolling margin.

## Related

- [Lua API v1 Reference]({% link lua-api-v1.md %}) — signatures and option tables.
- [Sprite Atlases]({% link sprite-atlases.md %}) — source rectangles and atlas authoring.
- [ROM Resources]({% link resources.md %}) — loading image resources.
