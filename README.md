# Pokemon agents plus

Built on [mathieucroset](https://github.com/mathieucroset)'s
[herdr-pokemon-agents](https://github.com/mathieucroset/herdr-pokemon-agents): the strip, the sprites
and the picker are his work. This version adds faces in the sidebar, cries when your agents need you, Poke Ball entrances and
scenery from the games behind the strip.

![Pokemon agents plus](preview.png)

Every agent in [Herdr](https://herdr.dev) gets its own Pokemon, from all nine generations (#001 to #1025). They wander a
strip along the bottom of the window: working agents walk about, idle ones stroll and nod off, and
one that needs you stops and calls for you. Click a Pokemon to jump to its agent, right-click to
choose which Pokemon it is. On top of that:

- **Faces in the sidebar.** The agents list shows each agent's Pokemon portrait, and the face
  follows what the agent is doing: determined while it works, worried while it waits on you,
  happy when it's done.
- **Cries.** When an agent needs you, its Pokemon cries. When one finishes while you're looking
  elsewhere, you hear a softer, higher chirp of the same cry. You soon learn who's calling.
  Pikachu and Eevee use their voiced cries ("Pika!", "Vee!") rather than the original 1996 ones.
  Right-click a Pokemon to switch every cry between Let's Go's (the default) and Showdown's, or
  turn them Off: no cries, chirps or Poke Ball sounds, and Herdr's usual blocked and done sounds
  play instead.
- **Poke Ball entrances.** A new agent's Pokemon drops in inside a Poke Ball, wobbles, and pops
  out, with the games' throw, shake and open sounds.
- **Scenery.** Behind the strip runs a route from one of the games, from Red/Blue to Emerald
  (ten routes across seven games), dimmed so the Pokemon stand out. It shuffles to a new one every
  20 minutes; right-click a Pokemon to pick a game or turn it off.

![The agents list while they work: each face looks determined](sidebar.png)
![When an agent finishes, its face turns happy](sidebar-done.png)

## Install

Ask your agent: *"add the Herdr mod at github.com/SaifHarding/herdr-pokemon-agents-plus"*. Or by hand:

```sh
cp -r mods/pokemon-agents mods/pokemon-agents-list ~/.config/herdr-app/mods/
herdr-app check ~/.config/herdr-app/mods/pokemon-agents
herdr-app check ~/.config/herdr-app/mods/pokemon-agents-list
```

Then make two changes to your layout. Herdr's own layouts are read-only, so clone one first
(`herdr-app do layout.clone '{"name":"main","as":"my-layout"}'`).

1. Put the strip at the bottom of the main column:
   `{ "type": "block", "content": { "mod": "pokemon-agents" }, "size": { "px": 112 } }`
   ([RECIPE.md](RECIPE.md) shows where).
2. Swap the sidebar's agents list for this one: change `"mod": "agents"` to
   `"mod": "pokemon-agents-list"`.

To hear only the Pokemon, point Herdr's own alert sounds at the silent file that comes with the
mod, in `~/.config/herdr-app/settings.json`:

```json
"sounds": {
  "enabled": true,
  "blocked": "mods/pokemon-agents/silent.mp3",
  "done": "mods/pokemon-agents/silent.mp3"
}
```

Leave that out and you'll hear Herdr's sound and the Pokemon together.

There's an optional key too: merge [keys.json](keys.json) and `alt-shift-p` picks a Pokemon for
the focused agent.

You'll need `curl` and [ImageMagick](https://imagemagick.org) on your PATH, and
[ffmpeg](https://ffmpeg.org) for the done chirp. Without ffmpeg, the full cry plays both times.

## What it downloads

Nothing Pokemon is in this repo. The first time a Pokemon turns up, the mod fetches what it needs
into `~/.config/herdr-app/data/pokemon-agents/` and keeps it there:

- walking sprites and portraits from PMDCollab's SpriteCollab, on raw.githubusercontent.com
- menu icons from PokeAPI's sprites, on raw.githubusercontent.com (up to #809), and Showdown's
  icon sheet on play.pokemonshowdown.com for the later ones
- cries: Let's Go's from PokeAPI's cries (raw.githubusercontent.com), Showdown's from
  play.pokemonshowdown.com
- the Poke Ball, PokeAPI's item icon; its throw, shake and open sounds from two fan projects that
  ship Pokemon Essentials' sound effects (media.githubusercontent.com, pinned to a commit)
- scenery: a route map from [VGMaps](https://www.vgmaps.com), one per scene as it's first shown

It runs `curl`, ImageMagick and ffmpeg on your machine, and sends nothing anywhere.

The cries play only while the strip is in your layout, because the strip is the part that
listens. A layout with just the sidebar list shows the faces but stays quiet.

## Credits

- The original mod, [herdr-pokemon-agents](https://github.com/mathieucroset/herdr-pokemon-agents), is by
  Mathieu Croset ([mathieucroset](https://github.com/mathieucroset)), under MIT.
- Sprites and portraits: [PMD SpriteCollab](https://github.com/PMDCollab/SpriteCollab) by the
  PMDCollab artists, CC BY-NC 4.0 (each sprite's credits are in their repo).
- Menu icons: [PokeAPI/sprites](https://github.com/PokeAPI/sprites) and
  [Pokemon Showdown](https://pokemonshowdown.com)'s icon sheet.
- Names and heights: [PokeAPI](https://github.com/PokeAPI/pokeapi)'s species data.
- Cries: [PokeAPI/cries](https://github.com/PokeAPI/cries) and
  [Pokemon Showdown](https://pokemonshowdown.com)'s audio files.
- Scenery: route maps from [VGMaps](https://www.vgmaps.com), by their mappers (the Gold/Silver,
  Crystal and Yellow maps are Daniel Chaviers'). The mod cuts a band from each.
- Herdr's blocked and done sounds (`herdr-blocked.mp3`, `herdr-done.mp3`, played when cries are
  Off): copied from [Herdr](https://herdr.dev), under Apache 2.0.
- Poke Ball sounds: Pokemon Essentials' effects, via
  [pokemon-southern-cross](https://github.com/gabebartolo-spec/pokemon-southern-cross) and
  [Pokemon-Godot-Essentials](https://github.com/Kurokamori/Pokemon-Godot-Essentials).
- `mods/pokemon-agents-list` is Herdr's own agents list with the portraits added. Herdr's mods are
  Apache-2.0; the licence is in that folder.
- Pokémon and all related names are trademarks of Nintendo, Creatures and GAME FREAK. This is an
  unofficial fan mod and isn't affiliated with them.
- `strip.png` is Mathieu's mock-up of the strip, drawn by `tools/make-preview.py`. `preview.png` is
  this version's gallery image, and `sidebar.png` and `sidebar-done.png` are screenshots of the
  agents list.

The code is MIT; see [LICENSE](LICENSE).
