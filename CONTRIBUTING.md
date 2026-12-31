# Contributing

You need an installed `salp` and a clone of this repository. Run the commands in the clone.

## Trying a change

```sh
salp data dev
```

This rebuilds the data each time you save a file, and prints how to use it:

```text
✓ Built in 0.7 s

Web app      https://edit.salp.app/?data=http://127.0.0.1:19152
VS Code      "salp.dataPath": "/home/you/data/target/bedrock.bin"
Desktop app  SALP_BEDROCK_DATA=/home/you/data/target/bedrock.bin
```

The web app reloads after each build. Use Chrome or Firefox for it, and allow access to the local network if the browser asks. In VS Code, add the printed line to your settings, and the language server restarts after each build. The desktop app reads the environment variable when it starts, so you have to restart it yourself.

If a file has an error, `salp data dev` prints its location and Salp continues with the last working build.

## Examples

Please add an example file for what you fixed. Examples are sorted by file type, which is the `id` in `bedrock/fileDefinition/`. For an entity, there are two folders:

- `bedrock/tests/entity/valid/` is for files in which Salp shouldn't report anything.
- `bedrock/tests/entity/invalid/` is for files with mistakes that Salp should report.

Each file in `invalid/` has an `.expected` file with the problems Salp reports. `salp data test --update` writes it:

```text
16:26 error [std/schema/invalid-value] Expected object or integer, found a string.
17:4 warning [std/schema/unknown-property] Unknown property `minecraft:movemnt`. Did you mean `minecraft:movement`?
```

Check that the list is right before you commit it. `salp data test` then compares all examples with their `.expected` files, and also checks the data itself.

## Pull requests

Tell us how you know that the change is right, for example from Mojang's changelog, the sample packs or a test in the game. Don't add files from Mojang, including as examples.

Commit messages start with `feat(bedrock):` or `fix(bedrock):`.

## Working on Salp at the same time

Some changes also need new code in [Salp](https://github.com/salplabs/salp). To build Salp with your clone of the data, create a file named `data.local.json` in your Salp checkout and run `cargo bedrock-data` there:

```json
{ "path": "../data" }
```

Then open one pull request in each repository. The one in Salp can point to your data commit during review. We merge the data first.
