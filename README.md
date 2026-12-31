# Salp data

Everything [Salp](https://github.com/salplabs/salp) knows about Minecraft: Bedrock Edition: which files an add-on can have, what may be in them, all commands, and the names of vanilla blocks, items and entities. Every release of Salp contains this data.

Is a component missing, or does Salp report a mistake that isn't one? Fix it here. You only need an installed `salp`:

```sh
git clone https://github.com/salplabs/data
cd data
salp data dev    # try your changes in Salp while you edit
salp data test   # check them
```

[Contributing](CONTRIBUTING.md) shows the way from there to a pull request.

## Where to find what

Data about Minecraft is in `bedrock/`:

| To change | Edit | Read |
| --- | --- | --- |
| What a JSON file may contain | `schema/` | [Writing schemas](docs/writing-schemas.md), [schema keywords](docs/schema-keywords.md) |
| How Salp recognizes a file, and which files belong together | `fileDefinition/` | [PackSpider](https://github.com/salplabs/salp/blob/main/docs/pack-spider.md) |
| Commands and their arguments | `language/mcfunction/` | [Command arguments](https://github.com/salplabs/salp/blob/main/docs/mcfunction-language.md) |
| Which names Salp collects from a project | `lightningCache/` | [Lightning cache](https://github.com/salplabs/salp/blob/main/docs/lightning-cache.md) |
| Whether a missing name is an error | `referenceKinds.json` | [Missing names](docs/schema-keywords.md#missing-names) |
| Minecraft versions, experiments and pack types | `minecraftVersions.json`, `formatVersions.json`, `experimentalGameplay.json`, `packDefinitions.json` | [New Minecraft version](https://github.com/salplabs/salp/blob/main/docs/catalog-policy.md#new-minecraft-version) |
| Sprites, templates and block shapes in the app | `studio/` | [Studio data](bedrock/studio/README.md) |
| Example files for the tests | `tests/` | [Contributing](CONTRIBUTING.md#2-add-an-example) |

These files support the ones above:

- `schema/general/vanilla/` and `vanillaDefinitions.json` hold the vanilla names. A command in the Salp repository [writes them](https://github.com/salplabs/salp/blob/main/docs/catalog-policy.md#new-minecraft-version), so don't edit them by hand. `vanillaLists.json` says what goes into which list.
- `vanillaMaterials.json` describes the [vanilla materials](https://github.com/salplabs/salp/blob/main/docs/material-files.md#vanilla-materials) of 1.16.201.
- `plainFields.json` lists [fields that look like a name but aren't one](https://github.com/salplabs/salp/blob/main/docs/catalog-policy.md#fields-without-a-reference).

`salp/` holds `schema/`, `fileDefinition/` and `tests/` for Salp's own files: `config.json` and the `manifest.json` of an extension. Files in `bedrock/` may use files in `salp/`, but not the other way round.

## Use it in your own tool

The schemas are JSON Schema (draft 7), with a few [extra keywords](docs/schema-keywords.md) that other tools can ignore or support.

## License

[MIT](LICENSE). Salp itself is AGPL-3.0.

Parts of this data come from [`bridge-core/editor-packages`](https://github.com/bridge-core/editor-packages) (base `10e360dc`, some files from `a1e052c1`), which is MIT too: [LICENSE.bridge-core](LICENSE.bridge-core). In `bedrock/` these are parts of `schema/`, `fileDefinition/`, `lightningCache/`, `language/`, `packDefinitions.json`, `formatVersions.json` and `experimentalGameplay.json`; in `salp/`, the file type of `config.json`.

Minecraft is a trademark of Mojang. This repository isn't affiliated with Mojang or Microsoft, and never holds Mojang's files.
