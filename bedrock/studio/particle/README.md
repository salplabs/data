# Particle Studio data

`sprites.json` lists the sprites in Particle Studio, and `templates.json` the effects in its start gallery. The images are in `textures/`.

## Sprites

A `static` sprite has its own image of 8×8 pixels. An `animated` sprite is one row of `particle-atlas.png`, and `atlasRow` is the index of that row, starting at 0.

The atlas has seven rows of eight frames. Each frame is 8×8 pixels, and they play from left to right at 12 frames per second. These numbers are also in `layout`, so update it if you add a row or change a size.

Images need a transparent background. Don't change the `value` of an existing sprite, because templates use it. Projects have their own copy of the image and won't change when you edit it here.

## Templates

A template has a `sprite`, a `material` and the `components` of the particle file, and can have `curves`. For effects such as trails, `preview` describes what the particle is attached to and how that moves.

Leave `uv` out of the billboard component, since Salp fills it in for the sprite.

When someone applies a template, it replaces the components, curves, material and sprite of their effect. The identifier and events stay.

## Tests

The tests check the images and simulate every template. Run them in a [Salp checkout with your data](../../../CONTRIBUTING.md#working-on-salp-at-the-same-time):

```sh
pnpm -C apps/ide test app/features/particle/particleTemplates.test.ts app/features/particle/particleStudioData.test.ts
```
