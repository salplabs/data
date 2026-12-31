# Contributing

You need an installed `salp`, nothing else.

## See your changes

```sh
salp data dev
```

It checks the data and rebuilds it whenever you save. A mistake is printed with its file and line, and the last working data stays in use. The command prints how to open Salp with your data:

- **Web app:** open the printed link in Chrome or Firefox, and allow it to reach your local network if it asks. The page reloads after every change.
- **VS Code:** set `salp.dataPath` to the printed file. Only the language server restarts.
- **Desktop app:** start it with the printed `SALP_BEDROCK_DATA`, and restart it after a change.

To build Salp itself with your data, put `{ "path": "../data" }` into `data.local.json` in your Salp checkout and run `cargo bedrock-data`.

## Schemas

[Writing schemas](docs/writing-schemas.md) says how to add, limit and remove members. [Schema keywords](docs/schema-keywords.md) lists the `x-salp-*` keywords.

## Tests

```sh
salp data test
```

It checks the data itself, then your example files:

- `bedrock/tests/<file type>/valid/` holds files without any problem.
- `bedrock/tests/<file type>/invalid/` holds files with mistakes. `cow.expected` lists exactly the problems of `cow.json`.

The file type is the `id` in `bedrock/fileDefinition/`. `salp data test --update` writes the `.expected` files; read them before you commit.

Add an example with every fix, so the mistake can't come back.

## Rules

- Say in the commit where a change comes from: Mojang's changelog, the samples or a test in the game. Never add Mojang's files.
- Write commits as `feat(bedrock): …` or `fix(bedrock): …`.
- A change that also needs new Salp code gets a pull request in both repositories. The one in Salp may use a commit of your open pull request here, but this one is merged first.
