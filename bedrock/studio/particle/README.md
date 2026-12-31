# Maintaining Particle Studio data

## Layout and ownership

```text
studio/particle/
  sprites.json             # Bundled sprites and the shared sprite layout
  templates.json           # Complete starter effects for the start gallery
  schemas/
    sprites.schema.json
    templates.schema.json
  textures/
    particle-atlas.png     # Animated sprites, one row each
    particle-ember.png
    particle-bubble.png
    particle-shard.png
    particle-halo.png
```

Artwork is imported by file name; a new PNG needs no code.

The Recipe's sections, their choices and their first values are code in Salp:
`packages/editor-particle/src/effect/recipe.ts`.

Both catalogs use `formatVersion: 1` and a relative `$schema`. Normal edits to
labels, ordering, artwork or recipe values do not require a version bump. A
breaking change to the catalog structure requires a version bump, schema update
and matching consumer change. The schema IDs identify local schemas; they are
not network endpoints.

## Sprites

`sprites.json` lists the sprites the Look section offers and templates use.
Each has a stable `value`, label, description, icon, tone, swatch, `mode`
(`static` or `animated`), its PNG and, for animated sprites, a zero-based
`atlasRow`. `layout` is the shared contract for frame size, frames per row,
atlas rows and playback rate; it drives thumbnails, PNG validation and the UVs
written into the particle.

Choosing a sprite copies its artwork into the project once. Existing generated
copies are preserved, so edits made in the Texture Studio survive.

## Templates

`templates.json` lists complete starter effects shown in the start gallery.
Each names a `sprite`, a `material` and the full `components` object (plus
optional `curves`). `preview` says what the example is attached to and how that
moves, for effects that need it (an aura, a trail). Applying one replaces the effect's components and curves,
sets the material and copies the sprite. The identifier, events and other
description data are kept, and one undo restores the previous effect.

Write components as they should appear in the particle file. The sprite pass
adds the billboard `uv` block, so templates leave `uv` out. Template tests apply
every template and simulate it in the renderer: each must emit particles
without warnings.

## Replacing artwork

Open the PNG in a pixel editor and retain alpha. The atlas is 64×56: seven
rows, each with eight 8×8 frames running left to right at 12 FPS. Row mapping
is explicit in `sprites[].atlasRow`:

| Row | Sprite |
| --- | --- |
| 0 | Ball |
| 1 | Dirt |
| 2 | Leaves |
| 3 | Smoke |
| 4 | Dust |
| 5 | Sparkle |
| 6 | Magic |

Static PNGs are 8×8. If you change dimensions, frame count or rows, update
`layout` and all affected artwork together. The catalog test checks dimensions
and atlas-row bounds.

## Tests

In a Salp checkout that uses this folder (see `data.local.json` in
[Contributing](../../../CONTRIBUTING.md#see-your-changes)):

```sh
pnpm -C apps/ide test app/features/particle/particleTemplates.test.ts app/features/particle/particleStudioData.test.ts
```
