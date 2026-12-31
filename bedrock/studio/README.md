# Studio data

Data for the studios in the Salp app:

- `particle/` has the [sprites and templates of Particle Studio](particle/README.md).
- `feature/` has the settings in **Create Feature**.
- `voxel/` has the shapes of vanilla blocks. Edit `blockModels.json` by hand. `specialModels.json` is [generated](https://github.com/salplabs/salp/blob/main/docs/catalog-policy.md#block-shapes).

`particle/` and `feature/` are built into the app, so `salp data dev` doesn't show changes to them. Use a [Salp checkout with your data](../../CONTRIBUTING.md#working-on-salp-at-the-same-time) instead.

Files with a `formatVersion` keep it until a change to their structure also needs a change in Salp's code.
