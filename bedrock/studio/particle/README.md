# Particle Studio data

The sprites and starter effects of Particle Studio.

| File | Holds |
| --- | --- |
| `sprites.json` | The sprites to choose from |
| `templates.json` | The effects in the start gallery |
| `textures/` | The images of the sprites |

## Sprites

Each sprite has a name, a description, an image and a `mode`:

- **`static`:** the image is one picture of 8×8 pixels.
- **`animated`:** the sprite is a row of `particle-atlas.png`. `atlasRow` is the number of the row, counted from 0.

The atlas is 64×56 pixels: seven rows with eight pictures of 8×8 pixels each, which play from left to right at 12 pictures per second. `layout` holds these numbers. If you add a row or change a size, change `layout` too.

Keep the background of the images transparent. New images need no code.

Don't change the `value` of a sprite, because templates refer to it. Projects keep their own copy of an image, so a new image doesn't change them.

## Templates

A template names a `sprite` and a `material`, and holds the `components` of the particle file. `curves` is optional. `preview` says what the effect is attached to and how that moves, such as for a trail.

Leave out `uv` in the billboard component. Salp adds it for the sprite.

A template replaces the components, curves, material and sprite of an effect. It keeps the identifier and the events.

## Test

Run this in a [Salp checkout that uses your data](../../../CONTRIBUTING.md#changes-that-also-need-salp-code). It checks the images and plays every template:

```sh
pnpm -C apps/ide test app/features/particle/particleTemplates.test.ts app/features/particle/particleStudioData.test.ts
```
