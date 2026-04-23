# Wave Generators

Wave generators create animated wave effects at shorelines — splashing surf, foam, and spray where water meets land. They're different from the four global wave texture layers, which cover the entire map uniformly. Wave generators are localized to the water's edge.

## How they work

Wave generators are **particle emitters specialized for water effects**. Each generator continuously spawns animated sprites that drift in a direction, fade out over time, and cycle through animation frames — creating the appearance of breaking surf or shoreline foam.

## Automatic generation

In the editor, wave generators are **not placed manually**. The **Shore Waves** tool generates them automatically along the water-land boundary. You configure the parameters and click **Generate** — the editor walks the shoreline and places generators wherever water meets terrain.

The key generation parameters are:

- **Shore depth** — How far below the water surface the shoreline detection reaches. Higher values include shallower slopes further from the actual water edge.
- **Density** — How many generators are placed per unit of shoreline length. Higher density = more coverage, but also more rendering cost.
- **Try prevent close waves** — Attempts to avoid placing generators too close to each other, reducing overlap.
- **Search angle / Angle range** — Controls the angular spread used when detecting the shore direction at each placement point.
- **Wave type** — Selects which sprite effect is used (e.g. *short waves*, *long waves*, foam variants).

After generating, you can use **Export waves** and **Import waves** to save and reload generator placement across editing sessions.

## The animation system

Each generator sprite is animated using a **sprite strip** — a single texture with multiple frames in a row, cycled to create animation.

- **FrameCount** — Number of frames in the texture
- **FrameRateFirst / FrameRateSecond** — Animation speed is randomized between these two values, preventing all generators from pulsing in sync
- **StripCount** — Number of separate animation strips in the texture (for atlases with multiple effect variants)

![Wave generator sprite strip diagram](water/generators-sprite.svg)

## Timing and scale randomization

Each generator randomizes several properties per emitted sprite to look organic:

- **LifetimeFirst / LifetimeSecond** — Each sprite lives for a random duration (in seconds) between these values
- **PeriodFirst / PeriodSecond** — New sprites emit on a random interval between these values
- **ScaleFirst / ScaleSecond** — Each sprite spawns at a random size between these values

This variance is what makes a line of generators along a shore look natural rather than mechanical.

## Textures

Each generator references two textures:

- **TextureName** — The main sprite texture (the visual wave/foam/spray content)
- **RampName** — Controls color and opacity over the sprite's lifetime

These are engine assets — you choose from available ones rather than creating custom ones.

## Practical advice

- Use **Generate** first, then tweak density and shore depth if coverage is too sparse or too heavy.
- More generators = more rendering cost. Start with lower density and increase only if gaps are visible.
- For calm shores, try lower density and longer lifetimes. For rough surf, higher density and shorter lifetimes.
- The wave type dropdown significantly changes the visual character — try a few presets on your specific shoreline shape.

![Shoreline placement diagram](water/generators-placement.svg)
