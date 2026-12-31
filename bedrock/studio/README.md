# Studio data

Data for the studios in the Salp app:

- `particle/` has the [sprites and templates of Particle Studio](particle/README.md).
- `feature/` has the settings in **Create Feature**.
- `voxel/blockModels.json` has the [shapes of vanilla blocks](#block-shapes).

`particle/` and `feature/` are built into the app, so `salp data dev` doesn't show changes to them. Use a [Salp checkout with your data](../../CONTRIBUTING.md#working-on-salp-at-the-same-time) instead.

Files with a `formatVersion` keep it until a change to their structure also needs a change in Salp's code.

## Block shapes

`blockModels.json` has a shape for every vanilla block that isn't a simple cube. We write the shapes ourselves: from the size of the block in the game, its textures and what it looks like. Please don't copy or convert models from Minecraft Java or from Mojang's packs.

A shape is a list of boxes with textures:

```json
"composter_contents1": {
  "textures": { "*": "textures/blocks/compost" },
  "boxes": [
    { "box": [2, 3, 2, 14, 3, 14], "faces": { "down": null } }
  ]
}
```

`box` goes from the west, bottom, north corner to the east, top, south corner. A block is 16 wide. A box without thickness is a plane with two sides.

Without anything else, all faces use the texture `*`, and each one shows the part of it that lies at the same place in the block. These members change that:

| Member | Meaning |
| --- | --- |
| `texture` | The name of the texture for the whole box |
| `faces` | What single faces show: `north`, `east`, `south`, `west`, `up`, `down`, or `sides` for the first four. See below |
| `unfold` | For entity textures: the top left corner of the unfolded box in the texture. Add width, height and depth if they differ from the box |
| `mirror` | Mirrors the unfolded texture |
| `rotation`, `around` | Degrees around x, y and z as in Bedrock geometry, and the point to turn around. The default is the middle of the box |
| `grow` | Makes the box bigger on all sides without changing its texture |
| `inside` | Shows the box from the inside |

A face can be:

- the name of a texture, such as `"top"`
- the part of the texture to show, as left, top, right and bottom. Swap left and right, or top and bottom, to mirror it
- both, and a turn of 90, 180 or 270 degrees: `{ "texture": "top", "uv": [0, 0, 16, 8], "turn": 90 }`
- `null` to hide it

If a texture isn't 16×16, add its size to the shape: `"textureSize": [64, 32]`.

Blocks that look alike share a shape. `like` takes the boxes and textures of another shape. Then only write what is different: other textures, more boxes, or `move` to shift the shared boxes.

```json
"rose_bush_top": { "like": "cross", "textures": { "*": "textures/blocks/double_plant_rose_top" } }
```

Some shapes have no textures, such as signs, doors and candles. Salp picks those by the block's wood, color or state. The names of shapes and textures are used in Salp's code, so you can't rename them here alone.

The four entries with `bones`, such as `minecraft:geometry.full_block`, are shapes that the game offers to custom blocks. They are written as [Bedrock geometry](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/schemasreference/schemas/minecraftschema_geometry_1.12.0). Don't add more of them.
