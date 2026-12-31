# Salp data

What [Salp](https://github.com/salplabs/salp) knows about Minecraft: JSON schemas, file types, commands and vanilla names. Salp's releases contain this data.

| Folder | Holds |
| --- | --- |
| `salp/` | Salp's own files: `config.json` and the `manifest.json` of an extension |
| `bedrock/` | Minecraft: Bedrock Edition |

The schemas use [keywords of their own](docs/schema-keywords.md), such as `x-salp-reference`. Other tools are welcome to support them.

`bedrock/` may use `salp/`, but `salp/` never uses another folder.

## In `bedrock/`

| Folder or file | Holds | More |
| --- | --- | --- |
| `schema/` | JSON schemas | [Schema keywords](docs/schema-keywords.md) |
| `fileDefinition/` | File types and how they belong together | [PackSpider](https://github.com/salplabs/salp/blob/main/docs/pack-spider.md) |
| `tests/` | Example files for `salp data test` | [Contributing](CONTRIBUTING.md#tests) |
| `minecraftVersions.json` | The latest stable and preview version the data covers | [New Minecraft version](https://github.com/salplabs/salp/blob/main/docs/catalog-policy.md#new-minecraft-version) |
| `formatVersions.json` | Every format version, oldest first, up to that preview | |
| `schema/general/vanilla/`, `vanillaDefinitions.json` | Vanilla names, written by `cargo vanilla-names` in Salp | |
| `lightningCache/` | Which values Salp indexes | [Lightning cache](https://github.com/salplabs/salp/blob/main/docs/lightning-cache.md) |
| `referenceKinds.json` | What happens when a name isn't defined | [Names](docs/schema-keywords.md#names-a-bundled-schema-refers-to) |
| `plainFields.json` | Fields `cargo vanilla-fields` leaves out, and why | [Data policy](https://github.com/salplabs/salp/blob/main/docs/catalog-policy.md#fields-without-a-reference) |
| `language/mcfunction/` | Commands | [Command arguments](https://github.com/salplabs/salp/blob/main/docs/mcfunction-language.md) |
| `vanillaMaterials.json` | Vanilla materials of 1.16.201 | [Material files](https://github.com/salplabs/salp/blob/main/docs/material-files.md) |
| `studio/` | What the studios of the app offer | [Studios](bedrock/studio/README.md) |

## License

[MIT](LICENSE). Salp itself is AGPL-3.0.

Parts of this data come from [`bridge-core/editor-packages`](https://github.com/bridge-core/editor-packages) (base `10e360dc`, some files from `a1e052c1`), which is MIT too: [LICENSE.bridge-core](LICENSE.bridge-core). In `bedrock/` these are parts of `schema/`, `fileDefinition/`, `lightningCache/`, `language/`, `packDefinitions.json`, `formatVersions.json` and `experimentalGameplay.json`; in `salp/`, the file type of `config.json`.

Minecraft is a trademark of Mojang. This repository isn't affiliated with Mojang or Microsoft, and never holds Mojang's files.
