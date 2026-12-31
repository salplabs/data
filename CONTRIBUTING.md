# Contributing

You need an installed `salp`, nothing else. Run all commands in the folder of this repository.

## 1. Try your change

```sh
salp data dev
```

```text
✓ Built in 0.7 s

Web app      https://edit.salp.app/?data=http://127.0.0.1:19152
VS Code      "salp.dataPath": "/home/you/data/target/bedrock.bin"
Desktop app  SALP_BEDROCK_DATA=/home/you/data/target/bedrock.bin
```

Open Salp in one of these ways, then edit the data. Salp gets the new data whenever you save:

- **Web app:** open the link in Chrome or Firefox, and allow it to reach your local network if it asks. The page reloads by itself.
- **VS Code:** add the line to your settings. The language server restarts by itself.
- **Desktop app:** start it with this environment variable, and restart it after each change.

If you make a mistake, the command prints the file and line, and Salp keeps the last data that worked.

The [README](README.md#where-to-find-what) says which file to edit.

## 2. Add an example

Every fix needs an example file, so that the mistake can't come back. Put it into the folder of its file type, which is the `id` in `bedrock/fileDefinition/`:

- **Salp reported something that is fine:** add the file to `bedrock/tests/entity/valid/`.
- **Salp missed a mistake:** add the file to `bedrock/tests/entity/invalid/`, then write the expected problems with `salp data test --update`.

That command writes `cow.expected` next to `cow.json`:

```text
16:26 error [std/schema/invalid-value] Expected object or integer, found a string.
17:4 warning [std/schema/unknown-property] Unknown property `minecraft:movemnt`. Did you mean `minecraft:movement`?
```

Read it before you commit. It must list the mistakes of the file and nothing else.

## 3. Test everything

```sh
salp data test
```

This checks the data itself and all examples.

## 4. Open a pull request

- Say where the change comes from: Mojang's changelog, the samples or a test in the game.
- Never add Mojang's files, not even as an example.
- Write commits as `feat(bedrock): …` or `fix(bedrock): …`.

## Changes that also need Salp code

Open a pull request here and one in [Salp](https://github.com/salplabs/salp). The one in Salp may use the commit of your open pull request, but the one here is merged first.

To build Salp with your data, create `data.local.json` in your Salp checkout and run `cargo bedrock-data` there:

```json
{ "path": "../data" }
```
