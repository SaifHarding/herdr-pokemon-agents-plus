# Pokemon agents plus

Built on [mathieucroset](https://github.com/mathieucroset)'s
[herdr-pokemon-agents](https://github.com/mathieucroset/herdr-pokemon-agents),
whose strip, sprites and picker these are; this version adds the sidebar faces,
the cries, Poké Ball entrances and scenery from the games. A strip along the bottom of the Herdr window where every agent
is a pixel-art Pokemon from any generation (#001 to #1025). Working agents walk back and forth,
idle ones stroll and fall asleep after a while, a blocked agent stops and
shows a pulsing "!", and a finished one shows a "✓". Click a Pokemon to jump
to its agent; right-click it to choose which Pokemon it is. The sidebar's
agents list shows each agent's Pokemon face, and a Pokemon cries when its
agent needs you.

![Pokemon agents plus](preview.png)

## What you see

- **One strip, 112 px tall**, full width, at the bottom of the window's main
  column (above the status bar in the default layout). Background is the
  theme's `chrome`. A 1 px `border` line runs across it 20 px above the
  bottom: the ground (only when the scenery is off).
- **Scenery** behind everything: a band of a game's route map, 2× nearest-
  neighbour (one map pixel is 2×2), its foot on the strip's foot, repeated
  to 3840 px wide (the band, then mirrored, and again), saturation 85 %.
  Over it lies the theme's `chrome` at 50 % opacity, and a stepped fade
  (6 px rows of `chrome` at 0.8, 0.55, 0.3, 0.12) at the scene's top edge.
  A 9.5 px `muted` label at top-left, 0.85 opacity, says
  `<game> · <route>` ("Emerald · Route 117"). Name tags then sit on a pill
  of `chrome` at `d9` alpha, radius 9, text in `foreground`.
- **One Pokemon per agent**, standing on the ground line in a 128 px wide
  column. Sprites come from PMD SpriteCollab sheets, pixel-doubled (2×) with
  nearest-neighbour scaling; Pokemon whose walk frame is taller than 64 px
  (Onix, Gyarados, ...) are drawn at 1×. Each has a soft shadow ellipse
  (`#00000030`, 6 px tall, 70 % of the sprite's visible width) under its feet.
  The sprite is aligned by its visible pixels: feet on the ground, body
  centered on the column.
- **A name tag** under each Pokemon, 10.5 px text in `muted` (`foreground`
  when hovered or focused), preceded by a 6 px dot in the agent's status color
  (`theme().working | blocked | done | idle`). The tag is the tab's name when
  the tab was named, otherwise the space's name. Hovered, it reads
  `<Pokemon> · <tag>`. Tags never overlap: when two would collide, the one
  that matters more stays (hovered > blocked > done > focused > the rest).
- **Bubbles above the head**, 12.5 px bold white on a 7 px-rounded pill:
  `!` on `blocked` (opacity pulse 0.7 ↔ 1 every 900 ms), `✓` on `done`.
  A sleeping Pokemon shows `z` → `zZ` → `zZz` → `zZ` in `muted`, 700 ms apart.
- **While a sprite downloads**, a small Poké Ball (18 px circle, red
  `#e3350d` top, `#f4f4f4` bottom, `foreground` outline) pulses in its place.
- **No agents**: centered 12 px `dim` text, "No agents yet. Each agent you
  start shows up here as a Pokemon."
- **No ImageMagick**: Poké Balls stay, and a note at the top right says
  "Install ImageMagick (magick) to see the Pokemon".
- **The picker** (dialog, 640×620): title "Choose a Pokemon" (15 px
  semibold), a line "for <tag> · now <Pokemon>", a **Cries** row (a
  segmented toggle, Let's Go | Showdown | Off, and a hint), a **Scene** row
  (wrapping chips: Shuffle, Red/Blue, Yellow, Gold/Silver, Crystal,
  Ruby/Sapphire, FireRed/LeafGreen, Emerald, Off; the chosen one `selected`
  with a `border`), a search input with an
  `accent` border, then a scrolling grid of every Pokemon shown (`AVAILABLE`) in Pokédex order: 92×96
  cells with the Gen VII menu icon (80×60), `#025` in `dim` and the name.
  The current pick has an `accent` border and `selected` background.

- **The sidebar's agents list** (`pokemon-agents-list`, Herdr's `agents` mod
  0.1.13 with one change): each agent row shows its Pokemon's PMDCollab
  portrait, 32 px with a 7 px radius, in a 38 px row (rows without one stay
  30 px). The face follows the status: `working` Determined, `blocked`
  Worried, `done` Happy, otherwise Normal. A Pokemon without that face shows
  Normal; without portraits, its Gen VII menu icon (22×16). Sub-agents keep
  their program icon. Herdr's "Needs you" section and badge read "Waiting on
  you".

## How it behaves

- **working**: walks. Picks a random spot at least 60 px away, faces that
  way (side-walking animation), walks there at 70 px/s, pauses 0.3–1.8 s,
  repeats.
- **idle**: strolls at 32 px/s with 4–12 s pauses, standing (idle
  animation, facing the viewer slightly left or right, the way it last
  walked) between strolls. After 3 minutes without a change in its tab
  (`changed_at`), it lies down and sleeps (sleep animation + `zZz`).
  A null `changed_at` (nothing changed since Herdr started) counts as idle
  all along: it sleeps.
- **blocked**: stops where it is (mid-walk too), stands, `!` bubble; its tag
  wins over neighbours.
- **done**: stops, stands, `✓` bubble. Herdr turns `done` into `idle` once
  the person looks at the tab.
- **Click**: `pane.focus { pane }`: Herdr shows that agent's tab and pane
  (`agent.focus { terminal }` for a sub-agent, which has no pane).
- **Right-click**: opens the picker for that agent. Click a Pokemon (or type
  until one is left and press Enter, the input's `submit` event) to choose;
  Esc closes. Search matches names and numbers (`25`, `#025`). The choice is
  saved per pane in shared state, so it survives restarts and a new agent in
  the same pane keeps the same Pokemon.
- **Sounds**: when an agent turns `blocked`, its Pokemon's cry plays
  (`playSound`). When it turns `done` (finished while the person wasn't
  looking), a chirp plays: the cry with ffmpeg's
  `aresample=44100,asetrate=57330,aresample=44100,volume=0.5,afade=t=out:st=0.45:d=0.35`
  (30 % higher and quicker, half volume, fading out); the plain cry when
  ffmpeg can't run. Once per change, never for an agent already blocked when
  the strip starts, at most one sound per 1.5 s. Herdr's own sounds still
  play unless `settings.json` points `sounds.blocked` / `sounds.done` at
  `mods/pokemon-agents/silent.mp3` (eight empty MPEG-1 Layer III frames).
- **Entrance**: a Pokemon that appears comes in a Poké Ball (60×60, the
  PokeAPI item icon at 2×). Several arriving together come 220 ms apart.
  The ball falls in on a spring (700 ms), then wobbles — rest 600 ms, rock
  one way (tilted −9°, −18°, −9°), rest, rock the other (9°, 18°, 9°), rest
  300 ms — for at least 1.3 s and until the sprite is ready, then opens
  between rocks: lid tipped back, a white flash and six ✦ sparks from its
  mouth, the Pokemon growing from 15 % at the mouth to full size over
  380 ms while the ball hops up and fades. Sounds (agents that appear
  more than 5 s after the strip starts only): throw on the drop, a click on
  each rock, the open sound, and the cry 350 ms after it.
- **Scenery**: shared `"pokemon-agents.scene"`: `"shuffle"` (default) shows
  scene ⌊now / 20 min⌋ mod 10 of all ten; a game id shows that game's
  scenes in turn the same way; `"off"` shows none. A Scene chip sets it,
  for every copy at once.
- **Cries**: shared `"pokemon-agents.cries"`, `"letsgo"` (default) or
  `"showdown"`; a Cries chip sets it and plays the agent's Pokemon in that
  set as a preview. **Off** sets shared `"pokemon-agents.cries-off"` to
  `true` (the set is kept, and picking a set turns it back to `false`):
  no cries, chirps or Poké Ball sounds; instead, on the same changes and
  with the same 1.5 s gap, `blocked` plays `mods/pokemon-agents/herdr-blocked.mp3`
  and `done` plays `mods/pokemon-agents/herdr-done.mp3`, Herdr's own two
  alert sounds copied out of the app (since `settings.json` points Herdr's at
  `silent.mp3`). Nothing plays when `settings().sounds.enabled` is `false`.
- **New agents** get a Pokemon from a hash of their pane id, skipping ones
  already on screen, and that pick is saved at once so it never shifts.
- **Key** (optional, `keys.json`): `alt-shift-p` → `pokemon-agents.pick`
  opens the picker for the focused agent (else the first one).

## Built from

- **Layout**: one block `{ "id": "pokemon-agents", "type": "block",
  "content": { "mod": "pokemon-agents" }, "size": { "px": 112 }, "min": 72,
  "max": 240 }` placed in the main (`work`) column, below the tab content and
  above the status bar. `mod.json` is `{ "place": "bottom", "size": 112 }`;
  in a layout whose root is a row, Herdr docks it as a right-hand column
  instead, so move the block into the column by hand.
- **One mod, two roles**: `mods/pokemon-agents/main.js` draws the strip, and
  the same mod opened with `openOverlay({ mod: "pokemon-agents", kind:
  "dialog", width: 640, height: 560, props: { picker: true, slot, current,
  tag } })` draws the picker. It decides which in `init` from `props().picker`.
- **herdr functions**: `agents()`, `spaces()` (tab `named` / `changed_at`),
  `theme()`, `run("pane.focus")` / `run("agent.focus")`, `shared` / `setShared("pokemon-agents",
  { panes: { <pane id>: <dex no> } })` (oldest entries dropped past 300),
  `openOverlay` / `closeOverlay`, `nextCommand()` (`pick`), `exec`, `appHome()`,
  `fs/promises` (`exists`, `mkdir`, `readFile`, `writeFile`).
- **Motion**: one `cx.timer.every(250)` that only calls `cx.notify()` when a
  walk starts or ends, a mood changes, or an agent comes or goes. Each
  Pokemon's 128 px column is absolutely positioned with
  `.transition("left", { duration: <walk time>, easing: "linear" })`, so the
  walk itself is native. Sprite frames are animated GIFs (`image()` plays
  them); bubbles use `.loop("opacity")` and `.frames()`.
- **Art, fetched at first use** into `~/.config/herdr-app/data/pokemon-agents/`
  (nothing Pokemon ships in the repo):
  - Sprites: `https://raw.githubusercontent.com/PMDCollab/SpriteCollab/master/sprite/<0025>/`
    `AnimData.xml`, `Walk-Anim.png`, `Idle-Anim.png`, `Sleep-Anim.png` (follow
    `<CopyOf>`: some Idle animations are copies of Walk). Sheets have one
    row per facing: 0 down, 1 down-right, 2 right, 6 left, 7 down-left.
    Cut `walkR` (row 2), `walkL` (6), `idleR` (1), `idleL` (7), `sleep` (0,
    or the last row if fewer) with ImageMagick:
    `magick sheet.png -crop <n·fw>x<fh>+0+<row·fh> +repage -crop <fw>x<fh> +repage -scale 200% -set delay '%[fx:t==0?13:t==1?17:…]' -set dispose Background -loop 0 out.gif`
    (durations are 1/60 s game frames, GIF delays 1/100 s). Then measure the
    visible box with `-coalesce -background none -flatten -format %@ info:`
    and store sizes and boxes in `meta.json`, written last as the "done" mark.
  - Picker icons: `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-vii/icons/<id>.png`,
    #1 to #809 in one `curl --parallel` call, the later ones cut from Showdown's icon sheet, all
    made in `icons/part` and moved in by one `magick mogrify -path icons -scale 200%`.
  - Portraits: `https://raw.githubusercontent.com/PMDCollab/SpriteCollab/master/portrait/<0025>/<Face>.png`
    (40×40) for Normal, Determined, Worried and Happy; a 404 means that face
    doesn't exist. `have.json` lists the ones fetched and marks it done. The
    strip shares them as `setShared("pokemon-agents.portraits", { <dex no>: [faces] })`,
    and `"pokemon-agents.icons": true` once the menu icons are in.
  - Cries: Let's Go (default) `https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/latest/<id>.ogg`,
    made MP3 with ffmpeg; Showdown `https://play.pokemonshowdown.com/audio/cries/<name>.mp3`, the name
    lower case with ♀/♂ as f/m and everything but a–z and 0–9 dropped
    (`nidoranf`, `mrmime`, `farfetchd`). In both, Pikachu and Eevee use
    Showdown's `pikachu-starter` / `eevee-starter`. Each is softened with
    `aresample=44100,asetrate=46746,aresample=44100,highpass=f=150,lowpass=f=3200,acompressor=threshold=0.125:ratio=4:attack=5:release=150,loudnorm=I=-21:TP=-6:LRA=6,aresample=44100,afade=t=in:d=0.05,areverse,afade=t=in:d=0.3,areverse`;
    the chirp is the soft cry through `asetrate=57330 … volume=0.7, afade out`.
  - Poké Ball: `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/items/poke-ball.png`
    at 2×, tilted with `-filter point -distort SRT` for the wobble frames;
    the open ball is the lid rotated back on its hinge over a glow.
    Sounds: Pokémon Essentials' `Battle throw.ogg`, `Battle ball shake.ogg`
    and `Battle recall.ogg` from the commits pinned in `sprites.js`
    (`GAME_SFX_FROM`), loudness-matched to MP3; synthesized with ffmpeg if
    none download; your own `throw.mp3` / `shake.mp3` / `open.mp3` in
    `data/pokemon-agents/sfx/` win.
  - Scenery (`scenes.js`): `https://www.vgmaps.com/Atlas/<GB-GBC|GBA>/<file>`
    (the file name URL-encoded), downloaded when a scene is first shown,
    then `magick map.png -crop <band> +repage -filter point -resize 200% -modulate 100,85 ( +clone -flop ) +append -write mpr:band +delete -size 3840x<2h> tile:mpr:band out.png`.
    The bands (`WxH+X+Y`) avoid the maps' legends and markers; they are
    listed in `GAMES` at the top of `scenes.js`.
- **Programs it runs**: `curl`, `magick` (or ImageMagick 6's
  `convert` / `identify` / `mogrify`), `ffmpeg`, `mv`.

## Watch out

- **Network and programs**: the mod downloads from raw.githubusercontent.com,
  media.githubusercontent.com, play.pokemonshowdown.com and vgmaps.com,
  and runs `curl`, ImageMagick and ffmpeg. It writes only under
  `~/.config/herdr-app/data/pokemon-agents/`. Say so before installing.
- Don't draw an image before its file exists: render the Poké Ball until
  `loadSprite` resolves, so a missing file is never cached as broken.
- `init(props, cx)`'s first argument isn't the overlay's props; read
  `props()` to tell the picker from the strip.
- An agent can briefly have no `pane` when it appears: don't persist picks
  keyed by anything but a pane id, or that agent's Pokemon will change once
  the pane shows up.
- `transition("left")` animates from the last drawn position, so the
  element needs a stable `.id()` per agent, and a stop mid-walk must
  compute the current position (`from + (target − from) · progress`).
- Herdr's `done` becomes `idle` as soon as the tab is seen, so the `✓` is
  short-lived on the shown tab.
- Limits: the 1025 Pokemon up to Generation IX, less the ones PMDCollab has no walking sprite for
  yet (`NO_SPRITE` in names.js); up to ~1 Pokemon per 128 px of width before they
  crowd (tags then hide). exec calls time out after 30 s; one sprite needs
  ~4 small downloads, and failures retry after a minute.
- Tested on Linux with ImageMagick 7 and Herdr app 0.1.12; macOS and Windows
  need `curl` and ImageMagick on PATH.

- Herdr's `fs/promises` has no `rename`: move a finished download into place
  with `exec("mv")`, so a cut-off one is never played or drawn.
- The strip and the list can't import from each other's folders; they talk
  through shared state only. The list reads the strip's picks
  (`"pokemon-agents".panes`), so without the strip it shows program icons.
- The sounds play only while the strip is in the layout.
- `.bg()` takes colors, not `Background.linear_gradient(...)`: passing one
  fails the render ("unsupported argument type"). Fade with a few stacked
  divs of falling opacity instead.
- VGMaps' Gold/Silver, Crystal and Yellow maps carry a legend and markers:
  crop inside the map and clear of them. A band that ends on the map's
  edge column shows a dark seam where it repeats; trim a few pixels.
- Scene files are named with a version (`<game>-<n>-v2.png`): bump
  `VERSION` in `scenes.js` when a crop changes, or the old picture stays.

## Done when

- `herdr-app check mods/pokemon-agents` passes.
- With agents running, each one has a Pokemon in the bottom strip within a
  few seconds of first use (Poké Balls until the art is ready); a second start
  is instant (cached).
- A working agent walks left and right facing the way it moves; an idle one
  strolls rarely and, 3 minutes after its last change, sleeps with `zZz`.
- An agent waiting for permission stops and shows a pulsing `!`, and its
  name tag stays visible next to a crowd.
- Clicking a Pokemon shows its agent; right-clicking opens the picker with
  every icon; searching "pika" leaves Pikachu, Enter or a click picks it, and
  the strip shows the new Pokemon. After restarting Herdr it is still there.
- `alt-shift-p` (with the `keys.json` snippet) opens the picker for the
  focused agent.
- The sidebar list shows each agent's portrait, and the face changes when the
  agent starts working, waits on you or finishes.
- An agent that starts waiting on you makes its Pokemon cry once; one that
  finishes in a tab you aren't looking at chirps once.
- A new agent's Pokemon drops in a Poké Ball, wobbles with clicks, and pops
  out with its cry.
- A route shows behind the strip within a few seconds, labelled in the
  corner, with every Pokemon and tag still easy to read. The picker's Scene
  row switches to each game and to Off, and Shuffle moves on after 20
  minutes.
