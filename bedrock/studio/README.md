# Studio data

What the studios of the Salp app offer: Particle Studio (`particle/`), Create Feature (`feature/`) and the block shapes (`voxel/`).

The app imports `particle/` and `feature/` when it is built, so they aren't in the data file and `salp data dev` doesn't show changes to them. `voxel/` is in the data file.

Every catalog names its `$schema`, so editors check it, and has a `formatVersion`. Raise that only for a change that Salp's code must follow. Catalogs hold data only, never code.

[How to change Particle Studio's data](particle/README.md).
