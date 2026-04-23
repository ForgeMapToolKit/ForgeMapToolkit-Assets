# Water Overview

Water in Supreme Commander maps is more than just a visual backdrop — it affects gameplay, defines traversal routes, and sets the entire atmosphere of a map. Understanding how it works will help you make intentional choices instead of tuning randomly values until it looks okay.

## Does your map even need water?

Not every map needs water. Water is enabled or disabled per map with a simple on/off toggle. If your map has no water at all, you can leave it off entirely and ignore all water settings. But even if you intend to make a Map without Navy you can use small puddles and ponds to create aesthetically valuable chokepoints and obstacles.

If you do use water, the engine always renders it as a **flat horizontal plane** at a fixed height. You cannot tilt water or create waterfalls — you'll always stuck with a global plane with a fixed `y-value`.

## The three elevation levels

Water has three elevation values that controls the most basic water settings:

| Level | What it means | How to find the right value |
|---|---|---|
| **Elevation** | The surface — The `y-value` where the water plane sits in the world | Since water is a global plane, every point below the y-value will be flooded — including inland depressions you never intended to be underwater. Set it as close to your intended shoreline as possible so amphibious and hover units can access the water cleanly, then walk your terrain and check for unwanted flooding. Usually a small tweak of 1–2 units resolves it; sometimes raising the surrounding terrain is the better fix.
| **ElevationDeep** | At this Height the ingame minimap indicates shallow water. | The general recommendation of −5 from the surface works for most maps — only adjust it if you want the shallow zone to appear wider or narrower on the minimap.
| **ElevationAbyss** | The elevation at which the water color ramp reaches its darkest value. Below this point, only the darkest color is displayed. | ElevationAbyss is the one value you'll likely revisit often — there's no universal setting. Depending on your terrain, you may want underwater ridges to remain visible or disappear into darkness entirely. Adjust it until the underwater detail matches your intent. |

Like standing at the shore and looking out to sea — the water changes from light turquoise in the shallows to deep navy in the open ocean. The Waterramp, in combination with ElevationAbyss, determines where those transitions appear.


> **Tip:** The actual color changes between zones are controlled by the Water Ramp texture and color settings — covered in the Color & Refraction guide.

![Elevation zones diagram](water/overview-elevation.svg)

## Graphics quality levels

The water shader has three rendering modes depending on the player's graphics settings:

- **Low** — A flat, semi-transparent blue. No reflections, no waves. Very cheap to render.
- **Medium** — Adds wave crests on top of the low-fidelity base. Still no reflections.
- **High** — Full rendering: reflections, refraction, wave normals, sun specular, foam. This is what screenshots look like.

As a mapper, you configure for High quality. Players on lower settings will see a simplified version automatically — you don't need to do anything special for them.

## What water settings actually control

When you open the water panel in the editor, you're setting:

1. **Where** the water sits (elevation)
2. **How it looks** — color, transparency, reflections
3. **How it moves** — wave textures and their speed
4. **How it reacts to light** — sun color, shininess, specular highlights
5. **Special effects** — foam, shoreline wave generators

Each of these has its own guide. Start with whichever affects what you're trying to fix.

## A note on "unused" parameters

Some settings like (`FresnelBias` or `FresnelPower`) are **not actually used** by the current shader. They're legacy values left in the file format for compatibility.