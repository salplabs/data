# Studio data

What the studios of the Salp app offer:

| Folder | Holds | See your change with |
| --- | --- | --- |
| `particle/` | [Sprites and templates of Particle Studio](particle/README.md) | A Salp checkout |
| `feature/` | The settings in **Create Feature** | A Salp checkout |
| `voxel/` | The shapes of vanilla blocks | `salp data dev` |

`particle/` and `feature/` are built into the app, so you need a [Salp checkout that uses your data](../../CONTRIBUTING.md#changes-that-also-need-salp-code) to see changes to them.

In `voxel/`, edit only `blockModels.json`. `specialModels.json` is [generated](https://github.com/salplabs/salp/blob/main/docs/catalog-policy.md#block-shapes).

`$schema` in a file lets your editor check it. Raise `formatVersion` only if Salp's code has to change with the file.
