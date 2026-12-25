---
layout: page
title: Lua API v1 Reference
---

Moonshine exposes the runtime API through the global `api` table. The selected
API version comes from `manifestApiVersion` in `manifest.json`. Version `1` is
the only public Lua API version today.

This page describes the API as Authors should use it. For a first runnable ROM,
start with [Getting Started]({{ site.baseurl }}{% link getting-started.md %}).

The SDK stubs shipped with Moonshine mirror this API for EmmyLua completion:

```text
sdk/api/v1/
├── api.lua
├── audio.lua
├── globals.lua
├── graphics.lua
├── input.lua
├── log.lua
├── progress.lua
├── ranking.lua
├── safety.lua
├── session.lua
└── types.lua
```

## Runtime Lifecycle

Moonshine loads the Lua entry module, prepares the `api` table, restores the
session context, and then calls the lifecycle functions.

| Function | Required | When it runs |
|----------|----------|--------------|
| `init()` | No | Once before the first frame, after `api` is ready. |
| `update()` | Yes | Once per frame. Put gameplay, input handling, save changes, progression changes, and result decisions here. |
| `draw()` | Yes | Once per rendered frame after `update()` in interactive play. Use it for presentation. |

```lua
local frame = 0

function init()
  api.log.info("ROM started")
end

function update()
  frame = frame + 1

  if api.input.Start.DownCount == 1 then
    api.session.end_game()
  end
end

function draw()
  api.graphics.draw_text(24, 24, "Frame: " .. frame)
end
```

Keep result-changing logic in `update()`. Server audit replays sessions in a
headless runtime, so rendering code should not decide save state, progression,
score, or outcome.

## Lua Environment

The runtime is sandboxed. Direct filesystem and operating system access are not
part of the public API.

Moonshine removes or blocks:

- `os`, `io`, and `debug`.
- `dofile`, `loadfile`, and `load`.
- `package.searchpath`.
- `rawset`.
- Native module loading in normal runtime.

`require()` can load ROM modules. In local maker mode, modules are resolved under
the ROM package root. In packed or server-backed play, modules are loaded from
the package module map. Module names use dot notation, such as
`require("lib.helper")`.

Do not try to work around the sandbox. If a result depends on hidden filesystem
state, operating system APIs, native modules, or rendering measurements that
headless audit cannot reproduce, Avalon may not be able to validate the
session.

`math.random` is seeded from the session ticket. `math.randomseed` is removed
after the initial seed, so ROM code cannot reseed randomness during play.

Most API tables are read-only. `api.save` is the mutable table intended for
persistent ROM state.

## API Root

| Field | Description |
|-------|-------------|
| `api.version` | Current Lua API version. For this page, `1`. |
| `api.session` | Session context and lifecycle helpers. |
| `api.save` | Mutable persistent save table. |
| `api.progress` | Milestone and badge helpers. |
| `api.ranking` | Ranking result submission helper. |
| `api.input` | Per-frame input snapshot. |
| `api.graphics` | Rendering and visual resource helpers. |
| `api.audio` | Sound and music helpers. |
| `api.log` | Host logging helpers. |
| `api.safety` | Reserved safety hooks. Currently no-op. |

## `api.session`

`api.session` contains launch context and lifecycle helpers. The table and its
`selection` child are read-only.

| Field or function | Type | Description |
|-------------------|------|-------------|
| `api.session.player_id` | `string \| nil` | Current player id when supplied by the host. |
| `api.session.variant_id` | `string` | Selected variant id from the manifest. |
| `api.session.debug` | `boolean` | `true` when launched with local maker debugging enabled. |
| `api.session.selection` | `table<string, string>` | Selected menu values keyed by menu input id. |
| `api.session.end_game()` | function | Requests submission of the session result once. |
| `api.session.shutdown()` | function | Ends the ROM immediately and returns control to Moonshine. |

```lua
function init()
  local variant = api.session.variant_id
  local difficulty = api.session.selection.difficulty or "Normal"

  api.log.info("Variant: " .. variant)
  api.log.info("Difficulty: " .. difficulty)
end
```

Use bracket access for menu ids that are not valid Lua field names:

```lua
local start_level = api.session.selection["start-level"]
```

### Ending A Session

Call `api.session.end_game()` after all final result state has been updated.
The current `update()` finishes, then Moonshine can collect the session result.
Calling `end_game()` more than once has no additional effect.

The ROM keeps control until it calls `api.session.shutdown()`. This allows a
short result screen or acknowledgement after the result boundary.

```lua
local result_sent = false
local shutdown_countdown = 0

local function finish_run()
  api.save.best_score = math.max(api.save.best_score or 0, score)
  api.progress.unlock_milestone("first_clear")
  api.session.end_game()
  result_sent = true
  shutdown_countdown = 120
end

function update()
  if won and not result_sent then
    finish_run()
    return
  end

  if result_sent then
    shutdown_countdown = shutdown_countdown - 1
    if shutdown_countdown <= 0 then
      api.session.shutdown()
    end
  end
end
```

For the broader server-backed flow, see
[Session Lifecycle]({{ site.baseurl }}{% link session-lifecycle.md %}).

## `api.save`

`api.save` is a persistent table selected before Moonshine loads the variant's
entry-point module, so both top-level Lua code and `init()` can read it. Its
initial contents come from the first available source in this order:

1. The player's persisted save, including an explicitly saved empty table.
2. The ROM's optional `default-save-state.json` file.
3. An empty table.

The default file is used only when no persisted save exists; its fields are
never merged into a player's save. See
[Default Save State]({{ site.baseurl }}{% link default-save-state.md %}) for its
JSON format and validation limits.

The `api` root is read-only, so a ROM cannot replace `api.save`. The table
contents are mutable:

```lua
function init()
  api.save.play_count = (api.save.play_count or 0) + 1
end

local function remember_best(score)
  api.save.best_score = math.max(api.save.best_score or 0, score)
end
```

Assigning `nil` removes a field from the next saved state:

```lua
api.save.temporary_flag = nil
```

Nested tables can be updated in place, but initialize them first:

```lua
if type(api.save.settings) ~= "table" then
  api.save.settings = {}
end

api.save.settings.speed = "fast"
```

Lists are regular Lua tables. Keep them compact with `table.insert` and
`table.remove`:

```lua
if type(api.save.items) ~= "table" then
  api.save.items = {}
end

table.insert(api.save.items, "new_item")
table.remove(api.save.items, 1)
```

Save data should stay plain and small. Supported values are:

- Booleans, finite numbers, and strings.
- Tables with string or finite-number keys.
- Nested tables without metatables or cycles.

Do not store functions, threads, userdata, tables as keys, boolean keys,
metatables, or self-referencing tables. If Moonshine cannot encode `api.save`,
it keeps the initial state selected for that session instead of saving the
invalid value.

The encoded save state is currently limited to 16 KiB. Treat save data as player
progress and preferences, not as a full replay log or large content store.

## `api.progress`

Progression is represented as milestones and badges. Declare the public ids in
the manifest, then unlock them from Lua when the player earns them.

| Function | Description |
|----------|-------------|
| `api.progress.has_milestone(id)` | Returns `true` when the milestone is already unlocked in this session context. |
| `api.progress.unlock_milestone(id)` | Adds a milestone to the session result. Blank ids are ignored. |
| `api.progress.get_milestones()` | Returns a sorted snapshot array of unlocked milestone ids. |
| `api.progress.has_badge(id)` | Returns `true` when the badge is already awarded in this session context. |
| `api.progress.unlock_badge(id)` | Adds a badge to the session result. Blank ids are ignored. |
| `api.progress.get_badges()` | Returns a sorted snapshot array of awarded badge ids. |

```lua
if level_completed then
  api.progress.unlock_milestone("beat_level_1")
end

if api.progress.has_milestone("beat_level_1") then
  bonus_mode_available = true
end
```

The runtime treats ids case-insensitively. `get_milestones()` and
`get_badges()` return copies; mutating those arrays does not change progression.

```lua
for _, milestone in ipairs(api.progress.get_milestones()) do
  api.log.info("Milestone: " .. milestone)
end
```

Only milestones and badges added during the session are included as newly added
progress in the session result.

## `api.ranking`

`api.ranking` submits deterministic results to ranking tables declared in the
manifest.

```lua
local submitted, submission_error = api.ranking.submit_score(
  "easy",
  score,
  {
    Score = score,
    Time = elapsed_ms,
    Apples = apples_eaten
  })

if not submitted then
  error(submission_error)
end

api.session.end_game()
```

| Function | Returns | Description |
|----------|---------|-------------|
| `api.ranking.submit_score(ranking_table_id, score, values)` | `boolean, string \| nil` | Submits one result to a ranking table declared in the manifest. |

`true` means the result was accepted into the current session report. It does
not mean the result has already been audited, persisted, or displayed in a
public ranking.

`score` is the integer technical ordering value. It is stored separately from
the table columns. `values` must contain exactly one Lua integer for every
declared column label, with no missing or additional columns. `Chrono` values
are non-negative durations in milliseconds.

Ranking table ids and column labels are matched without regard to case. Only one
successful result can be submitted per table in a session. A later submission
to the same table returns `false` and an error message, as does an invalid table,
score, or values table.

Submit every result before `api.session.end_game()`. Ranking submissions are
frozen when that function is called, so later calls to `submit_score()` fail.
Keep the calculation in deterministic gameplay code, not in `draw()` or a wall
clock.

See [Leaderboards]({{ site.baseurl }}{% link leaderboards.md %}) for manifest
examples, validation rules, and ranking behavior.

## `api.input`

`api.input` is a read-only snapshot of the current frame input state.

Available keys:

```text
A, B, C, D, Up, Down, Left, Right, Start
```

Each key is an `InputState` table:

| Field | Description |
|-------|-------------|
| `Key` | Input key name. |
| `DownCount` | `0` when up, `1` on the first pressed frame, greater than `1` while held. |

```lua
local function pressed(key)
  return api.input[key].DownCount == 1
end

local function held(key)
  return api.input[key].DownCount > 0
end

function update()
  if pressed("A") then
    jump()
  end

  if held("Left") then
    move_left()
  end
end
```

All public keys are present every frame. Missing host input state is exposed as
`DownCount = 0`.

## `api.graphics`

Graphics functions are for presentation. In headless replay, drawing functions
produce no pixels, while resource handle lookups and `measure_text()` remain
deterministic. A valid `draw_masked()` call still invokes its callback. Do not
use graphics calls or measured text sizes to decide gameplay results.

Color tables use `r`, `g`, `b`, and `a` channels from `0` to `255`. `nil` color
or missing channels default to `255`.

```lua
local red = { r = 255, g = 64, b = 64, a = 255 }
```

### Built-In Fonts

`api.graphics.FontName` contains built-in font constants:

```lua
api.graphics.FontName.PixelVa
api.graphics.FontName.B2BS
api.graphics.FontName.ScoreDozer
```

Use the constants by name rather than depending on their numeric values.

### Text

| Function | Description |
|----------|-------------|
| `api.graphics.draw_text(x, y, text)` | Draws text with the default font. |
| `api.graphics.draw_text_ex(x, y, text, fontNameOrHandle, scale, color)` | Draws text with a built-in font constant or custom font handle. |
| `api.graphics.draw_text_loc(x, y, fontHandle, key)` | Draws localized text from a custom font resource. |
| `api.graphics.measure_text(text, fontName)` | Returns `{ width, height }` for visual layout. |
| `api.graphics.get_font_handle(fontId)` | Returns a custom font handle from manifest `resources.fonts`, or `-1` when missing. |

```lua
api.graphics.draw_text(24, 24, "Ready")

api.graphics.draw_text_ex(
  24,
  48,
  "Danger",
  api.graphics.FontName.B2BS,
  1.5,
  { r = 255, g = 64, b = 64, a = 255 }
)
```

Custom fonts come from manifest `resources.fonts`:

```lua
local font = -1

function init()
  font = api.graphics.get_font_handle("main")
end

function draw()
  api.graphics.draw_text_ex(24, 80, "Custom font", font, 1.0, nil)
end
```

`get_font_handle(fontId)` returns a stable handle for a resolved font. It
returns `-1` when the id is blank, the manifest resource is missing, or the
current renderer cannot provide font handles. In headless replay, a manifest
font can still receive a deterministic positive handle.

`draw_text_loc(x, y, fontHandle, key)` resolves `key` through the localization
map of the font resource associated with `fontHandle`. If the key is missing,
the key itself is drawn. If the handle is invalid in interactive play, Moonshine
falls back to drawing the key with the default text renderer. In headless replay,
the draw call is a no-op.

```lua
function draw()
  api.graphics.draw_text_loc(24, 112, font, "title")
end
```

`measure_text(text, fontName)` returns a table:

```lua
local size = api.graphics.measure_text("Ready", api.graphics.FontName.B2BS)
api.graphics.draw_text(24, 24 + size.height, "Go")
```

Headless replay uses a deterministic approximation for measured text size, so
measurements are useful for layout only.

### Sprites

| Function | Description |
|----------|-------------|
| `api.graphics.create_sprite_grid(options)` | Creates a persistent grid backed by one image resource and returns `(handle, error)`. |
| `api.graphics.set_sprite_grid_cells(handle, cells)` | Replaces the sprites of all cells in reading order. |
| `api.graphics.set_sprite_grid_cell_alphas(handle, alphas)` | Replaces the opacity values of all cells in reading order. |
| `api.graphics.update_sprite_grid_cells(handle, changes)` | Changes the sprites of selected cells. |
| `api.graphics.update_sprite_grid_cell_alphas(handle, changes)` | Changes the opacity of selected cells using values from `0` to `255`. |
| `api.graphics.draw_sprite_grid(handle, x, y, alpha, transform)` | Draws a grid at top-left coordinates with its latest cell values and an alpha from `0` to `255`. Optional `transform` is **preview-only**. |
| `api.graphics.draw_masked(maskSpriteHandle, x, y, width, height, draw, ninePatch, transform)` | Draws a group through a sprite's alpha inside a destination rectangle. `ninePatch` is optional; optional `transform` is **preview-only**. |
| `api.graphics.get_sprite_handle(imageId, spriteId)` | Returns a sprite handle from manifest `resources.images`, or `-1` when missing. |
| `api.graphics.get_sprite_handles(imageId)` | Returns a table of sprite handles keyed by sprite id for one image resource, or an empty table when missing. |
| `api.graphics.draw_sprite(spriteHandle, x, y)` | Draws a sprite at top-left coordinates using its source size. |
| `api.graphics.draw_sprite_ex(spriteHandle, x, y, width, height, rotation, originX, originY, color)` | Draws a sprite with explicit size, rotation, origin, and tint. |
| `api.graphics.set_background(index)` | Selects the active background by index. |

The optional `transform` arguments and `SpriteDrawRotation` type are an upcoming
API v1 extension, not yet merged into the main engine. They require a preview
build with grid and masked-group rotation support. Calls that omit `transform`
keep their existing behavior. See [SpriteDrawRotation (Preview)](#spritedrawrotation-preview)
below and the [Sprite Grid Masks guide]({% link sprite-grid-masks.md %})
for examples.

```lua
local player_sprite = -1

function init()
  player_sprite = api.graphics.get_sprite_handle("characters", "player")
end

function draw()
  api.graphics.draw_sprite(player_sprite, 100, 120)
end
```

You can also load every sprite from one image resource at once:

```lua
local character_sprites = {}

function init()
  character_sprites = api.graphics.get_sprite_handles("characters")
end

function draw()
  api.graphics.draw_sprite(character_sprites.player, 100, 120)
end
```

`get_sprite_handle(imageId, spriteId)` looks up an image resource and one of its
declared sprites. A resolved handle is stable and cached for the session. The
function returns `-1` when either id is blank, the resource is missing, or the
current renderer cannot provide texture handles.

`get_sprite_handles(imageId)` resolves all declared sprites for an image resource
and returns a table keyed by sprite id. Resolved handles use the same session
cache as `get_sprite_handle()`. The function returns an empty table when the
image id is blank, the image resource is missing, or the current renderer cannot
provide texture handles.

Invalid sprite handles are safe: `draw_sprite()` and `draw_sprite_ex()` simply
do nothing.

```lua
api.graphics.draw_sprite_ex(
  player_sprite,
  100,
  120,
  32,
  32,
  0,
  16,
  16,
  { r = 255, g = 255, b = 255, a = 255 }
)
```

For `draw_sprite_ex()`, `rotation` is clockwise in radians. `originX` and
`originY` locate the pivot in source sprite pixels, relative to its top-left.
The pivot scales with the destination: its displayed offset is
`(originX * width / source width, originY * height / source height)`.
The preview grid and masked-group transforms instead use pivots directly in
displayed pixels, as described below.

### Sprite Grids

Sprite grids make tile maps, boards, inventories, and other regular layouts
simple and efficient. Every cell has the same displayed size and uses a sprite
from one image resource. Create the grid once, set its initial contents, then
update only the cells that change. Moonshine keeps the grid ready to draw, so a
small change does not require recreating the complete grid.

`create_sprite_grid(options)` accepts a `SpriteGridDefinition` table:

| Field | Type | Description |
|-------|------|-------------|
| `image_id` | `string` | Image id from manifest `resources.images`. |
| `sprite_ids` | `string[]` | Ordered list of sprite ids from that image. The maximum is `256`. |
| `columns` | `integer` | Positive column count. The maximum is `120`. |
| `rows` | `integer` | Positive row count. The maximum is `70`. |
| `cell_width` | `integer` | Positive destination width applied uniformly to every cell. |
| `cell_height` | `integer` | Positive destination height applied uniformly to every cell. |

Every palette entry must be declared under the same image resource. See
[Sprite Atlases]({{ site.baseurl }}{% link sprite-atlases.md %}) for image and
sprite definitions.

The returned handle is positive and the second return value is `nil` on
success. Creation returns `-1` and an actionable error string when the
definition or rendering resource cannot be resolved:

```lua
local GRID_COLUMNS = 3
local grid = -1
local wall_visible = false

function init()
  local creation_error
  grid, creation_error = api.graphics.create_sprite_grid({
    image_id = "tiles",
    sprite_ids = { "grass", "wall" },
    columns = GRID_COLUMNS,
    rows = 2,
    cell_width = 16,
    cell_height = 16
  })

  if grid == -1 then
    api.log.error("Unable to create sprite grid: " .. tostring(creation_error))
    return
  end

  -- Initialize the complete 3 x 2 grid.
  api.graphics.set_sprite_grid_cells(grid, {
    1, 0, 2,
    2, 1, 0
  })

  api.graphics.set_sprite_grid_cell_alphas(grid, {
    128, 255, 255,
    255, 0, 255
  })
end

function update()
  if grid ~= -1 and api.input.A.DownCount == 1 then
    wall_visible = not wall_visible

    -- Change only the top-middle cell.
    api.graphics.update_sprite_grid_cells(grid, {
      [2] = wall_visible and 2 or 0
    })
    api.graphics.update_sprite_grid_cell_alphas(grid, {
      [2] = wall_visible and 255 or 128
    })
  end
end

function draw()
  if grid ~= -1 then
    api.graphics.draw_sprite_grid(grid, 40, 24, 192)
  end
end
```

`sprite_ids` is the fixed, one-based sprite palette for the grid. A cell value
of `0` makes a cell empty, `1` selects the first sprite id, `2` selects the
second sprite id, and so on.

Cells are numbered from `1`, from left to right and then top to bottom. A
`3 * 2` grid uses these numbers:

```text
1 2 3
4 5 6
```

For a cell at one-based `(column, row)` coordinates, its number is
`(row - 1) * columns + column`.

Use `set_sprite_grid_cells()` and `set_sprite_grid_cell_alphas()` to initialize
or replace a complete grid. Their dense arrays must contain exactly
`columns * rows` values in the cell order shown above. Use
`update_sprite_grid_cells()` and `update_sprite_grid_cell_alphas()` when only a
few cells change; their sparse tables are keyed by cell number.

All four methods can be combined before drawing. A `set` replaces every earlier
value of the same kind, while a following `update` changes only its selected
cells. When a cell is assigned more than once, the latest value wins. Changes
take effect the next time `draw_sprite_grid()` is called.

A cell alpha is between `0` and `255`: `0` makes that cell transparent and
`255` keeps all the opacity allowed by the grid. Every cell starts at `255`.
The alpha passed to `draw_sprite_grid()` applies to the complete grid, using
`final alpha = cell alpha * grid alpha / 255`. For example, a cell at `128`
drawn with a grid alpha of `128` has a final opacity of about `64`. Changing a
cell alpha does not change its sprite.

Sprite changes and opacity changes are validated separately. If one entry is
invalid, all changes of the same kind are ignored for that draw; valid changes
of the other kind are still applied.

Moving the grid or changing the opacity of the whole grid does not require a
cell update. Pass the new position or alpha directly to `draw_sprite_grid()`.

In a rotation preview build, the fifth argument accepts a `SpriteDrawRotation`
table. It rotates the entire grid around a pivot measured from its top-left in
displayed pixels; cell contents and indices stay unchanged. Omitting the
argument or passing `nil` draws without rotation.

Invalid handles are safe: `update_sprite_grid_cells()`,
`update_sprite_grid_cell_alphas()`, both `set` methods, and
`draw_sprite_grid()` do nothing. A draw call with an alpha outside `0` to `255`
is also ignored.

The palette, dimensions, and cell size cannot be changed after creation. A
handle remains valid for the current session, and a session can create at most
`32` grids. There is currently no destroy function.

A grid can contain at most `120 * 70 = 8,400` cells. Automatic viewport culling
is not currently performed. For a large world, keep the full map in your game
state and use a sprite grid for the visible playfield rather than the complete
world.

In headless replay, valid definitions, complete sets, and partial updates
preserve deterministic control flow, while `draw_sprite_grid()` performs no
rendering.

### Alpha Masks

```lua
api.graphics.draw_masked(maskSpriteHandle, x, y, width, height, draw, ninePatch)
```

`maskSpriteHandle` is a sprite handle resolved from an image resource. The
integer `x` and `y` give the top-left of the destination window in world pixels;
`width` and `height` are positive integer sizes in pixels. Content outside this
window is clipped.

For a valid call, the `draw` function runs once, immediately, with no arguments.
Its sprites and grids use their usual world coordinates: the callback does not
switch to coordinates relative to the window. Moonshine combines those draws
and multiplies the resulting opacity by the mask's alpha. Mask RGB is ignored:
an opaque black pixel reveals content just like an opaque white pixel, while
zero alpha hides it.

Without `ninePatch`, or with `nil`, the whole mask sprite stretches to fill the
window. Supply a `SpriteNinePatch` table to preserve scaled border widths as
the window changes size. The mask uses its image resource's texture filtering
mode.

Nested masks are unsupported: calling `draw_masked()` from inside its callback
raises an error. An unknown mask handle, non-positive window size, invalid
nine-patch options, or unavailable masking renderer also raises an error rather
than drawing the group without a mask. Errors from the callback propagate after
the drawing state is restored.

In headless mode, valid mask calls still execute the callback synchronously and
validate their options, but produce no pixels.

#### `SpriteNinePatch`

| Field | Type | Description |
|-------|------|-------------|
| `left` | `number` | Required non-negative left border width in source sprite pixels. |
| `right` | `number` | Required non-negative right border width in source sprite pixels. |
| `top` | `number` | Required non-negative top border height in source sprite pixels. |
| `bottom` | `number` | Required non-negative bottom border height in source sprite pixels. |
| `scale` | `number`, optional | Positive border scale, default `1`. Each destination border is its source size multiplied by this value. |

All values must be finite numbers. The source must retain a positive center:
`left + right < sprite width` and `top + bottom < sprite height`. Scaled borders
must fit the destination: `(left + right) * scale <= width` and
`(top + bottom) * scale <= height`. Corners retain those scaled sizes, edges
stretch along their length, and the center fills the remaining area.

### `SpriteDrawRotation` (Preview)

This upcoming extension adds a final optional `transform` argument to
`draw_sprite_grid()` and `draw_masked()`; it requires a preview build with
rotation support.

| Field | Type | Description |
|-------|------|-------------|
| `rotation` | `number` | Required clockwise angle in radians. `math.pi / 2` is a clockwise quarter-turn. |
| `originX` | `number`, optional | Horizontal pivot coordinate in local destination pixels, default `0`. |
| `originY` | `number`, optional | Vertical pivot coordinate in local destination pixels, default `0`. |

All supplied fields must be finite numbers; pivot coordinates can be negative
or fractional. `(0, 0)` is the top-left of the grid or mask window, and the
pivot's world position is `(x + originX, y + originY)`. Omitting `transform`,
passing `nil`, or setting `rotation = 0` leaves the drawing unrotated. An invalid
transform raises an error, including in headless mode.

For `draw_masked()`, the rotation applies to the finished masked group: the mask
and its content turn together after clipping and masking. To rotate content
inside a stationary mask, pass the transform to `draw_sprite_grid()` inside the
callback instead.

```lua
-- Preview syntax: rotate a grid around its local top-left.
api.graphics.draw_sprite_grid(grid, 40, 24, 255, { rotation = math.pi / 2 })

-- Preview syntax: rotate a 160 x 320 masked group around its center.
-- nil keeps the stretched mask instead of using nine-patch borders.
api.graphics.draw_masked(maskSpriteHandle, -80, -160, 160, 320, drawContent, nil,
  { rotation = math.pi / 2, originX = 80, originY = 160 })
```

## `api.audio`

Audio functions use manifest resources when handles are needed. In headless
replay, audio playback is no-op.

| Function | Description |
|----------|-------------|
| `api.audio.play_sfx(sfxId)` | Plays a sound effect by id. |
| `api.audio.get_music_handle(musicId)` | Returns a music handle from manifest `resources.musics`, or `-1` when missing. |
| `api.audio.play_music(musicHandle, startLoopMs, endLoopMs)` | Plays music by handle with loop bounds in milliseconds. |
| `api.audio.stop_music()` | Stops the current music. |

```lua
local theme = -1

function init()
  theme = api.audio.get_music_handle("theme")
  api.audio.play_music(theme, 0, -1)
end

function update()
  if api.input.A.DownCount == 1 then
    api.audio.play_sfx("confirm")
  end
end
```

`get_music_handle(musicId)` returns `-1` when the id is blank, the manifest
resource is missing, or the current renderer cannot provide music handles.
Passing `-1` or any handle below `1` to `play_music()` is safe and does nothing.

For `play_music`, `startLoopMs = 0` means the start of the track and
`endLoopMs = -1` means the full track loop.

## `api.log`

Logging helpers forward messages to the host log sink.

| Function | Description |
|----------|-------------|
| `api.log.debug(message)` | Debug-level log. |
| `api.log.info(message)` | Info-level log. |
| `api.log.warn(message)` | Warning log. |
| `api.log.error(message)` | Error log. |

```lua
api.log.info("Loaded variant " .. api.session.variant_id)
```

Use logs for diagnostics, not gameplay state.

## `api.safety`

`api.safety` is reserved for future runtime safety hooks.

| Field or function | Description |
|-------------------|-------------|
| `api.safety.enabled` | Reserved flag. Currently `false`. |
| `api.safety.checkpoint()` | Reserved checkpoint hook. Currently no-op. |

Do not build gameplay behavior around this module.

## Types

| Type | Shape |
|------|-------|
| `SpriteHandle` | Integer returned by `api.graphics.get_sprite_handle` or `api.graphics.get_sprite_handles`; `-1` means missing. |
| `SpriteGridHandle` | Positive session-local integer returned by `api.graphics.create_sprite_grid`; `-1` means creation failed. |
| `SpriteGridDefinition` | `{ image_id: string, sprite_ids: string[], columns: integer, rows: integer, cell_width: integer, cell_height: integer }`. |
| `SpriteNinePatch` | `{ left: number, right: number, top: number, bottom: number, scale?: number }`. Source borders for a mask; `scale` defaults to `1`. |
| `SpriteDrawRotation` | **Preview-only:** `{ rotation: number, originX?: number, originY?: number }`. Clockwise radians around a local pixel pivot; both origin coordinates default to `0`. |
| `FontHandle` | Integer returned by `api.graphics.get_font_handle`; `-1` means missing. |
| `MusicHandle` | Integer returned by `api.audio.get_music_handle`; `-1` means missing. |
| `Color` | `{ r?: integer, g?: integer, b?: integer, a?: integer }`, channel values `0` to `255`. |
| `TextSize` | `{ width: integer, height: integer }`. |
| `InputState` | `{ Key: string, DownCount: integer }`. |

## Not Part of API v1

These are not part of Lua API v1:

- Leaderboard score querying.
- Multi-player Lua session APIs.

## Related

- **[Getting Started]({{ site.baseurl }}{% link getting-started.md %})** - First ROM setup.
- **[Session Lifecycle]({{ site.baseurl }}{% link session-lifecycle.md %})** - Session start, result submission, and shutdown flow.
- **[Manifest Reference]({{ site.baseurl }}{% link manifest.md %})** - Manifest fields and validation.
- **[Default Save State]({{ site.baseurl }}{% link default-save-state.md %})** - Initial `api.save` data for new players.
- **[ROM Resources]({{ site.baseurl }}{% link resources.md %})** - Images, audio, fonts, and badge assets.
- **[Sprite Grid Masks]({% link sprite-grid-masks.md %})** - Masked drawing, nine-patch borders, and upcoming rotation examples.
- **[Menus & Configuration]({{ site.baseurl }}{% link menus-configuration.md %})** - `api.session.selection`.
- **[Progression System]({{ site.baseurl }}{% link progression-milestones.md %})** - Milestones and badges.
- **[Leaderboards]({{ site.baseurl }}{% link leaderboards.md %})** - Ranking tables and score submission.
