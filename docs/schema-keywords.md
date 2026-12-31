# Schema keywords

The schemas in this repository are JSON Schema (draft 7), so any tool that reads JSON Schema can use them. A plain schema can say that a field is a string. It can't say that the string must be the name of an entity in your project. For that, these schemas have extra keywords that start with `x-salp-`.

This page is for you if you change the schemas, or if you want your own tool to understand the keywords. A tool that doesn't know them can ignore them: it still checks everything else.

## An example

An add-on has an entity file and a file that mentions the entity:

```json
{ "description": { "identifier": "reef:turtle" } }
```

```json
{ "entity_type": "reef:turtle" }
```

The schema of the first file **collects** the name:

```json
"identifier": {
  "type": "string",
  "x-salp-index": { "key": "identifier" }
}
```

The schema of the second file **refers to** it:

```json
"entity_type": {
  "type": "string",
  "x-salp-reference": { "kind": "entity", "key": "identifier" }
}
```

An editor can now suggest `reef:turtle` in the second file, jump from there to the entity, and rename both together.

`entity` is a **file type**: the `id` of a file in `bedrock/fileDefinition/`. `identifier` is a **key**: a label for one kind of name in files of that type. Most keywords below use these two terms.

## All keywords

| Keyword | What it says |
| --- | --- |
| [`x-salp-index`](#x-salp-index) | This value is a name that others can refer to |
| [`x-salp-reference`](#x-salp-reference) | This value is such a name, or the path of a file |
| [`x-salp-completion`](#x-salp-completion) | Suggest this value, but allow others |
| [`x-salp-requires`](#x-salp-requires) | This only works in some versions of Minecraft or with an experiment |
| [`x-salp-version`](#x-salp-version) | These format versions are allowed |
| [`x-salp-removed`](#x-salp-removed) | Minecraft no longer accepts this |
| [`x-salp-namespace`](#x-salp-namespace) | These names can have `minecraft:` in front |
| [`x-salp-embedded-language`](#x-salp-embedded-language) | This string holds Molang or a command |

The schemas also use some keywords that VS Code knows: `doNotSuggest`, `deprecationMessage`, `markdownDescription`, `enumDescriptions`, `defaultSnippets` and [`patternErrorMessage`](writing-schemas.md#patterns).

`$ref` takes a path relative to its file. It can also be a URL, where `file:///data/` stands for this repository: `file:///data/bedrock/schema/entity/main.json` is `bedrock/schema/entity/main.json`.

## `x-salp-index`

```json
{ "type": "string", "x-salp-index": { "key": "identifier" } }
```

Collects the value under `key`, for the file type of the file it is in. Set `kind` to collect it for another file type. If the names are property names, put the keyword into `propertyNames`.

Only few schemas need it. Most names are collected by the files in `bedrock/lightningCache/`, which can also read scripts and other languages. [How they work](https://github.com/salplabs/salp/blob/main/docs/lightning-cache.md)

## `x-salp-reference`

```json
{ "type": "string", "x-salp-reference": { "kind": "entity", "key": "identifier" } }
```

The value is a name that is collected under `key` in files of the type `kind`. If several kinds are possible, put one reference for each into an `anyOf`.

| Option | Meaning |
| --- | --- |
| `scope` | Where to look: `project` (default), `document` for only this file, a pack such as `resourcePack`, or `pack` for the `texts` folder beside the file |
| `prefix` | Text to put in front of suggestions |
| `transform: "shortName"` | Suggest only the last part of the name |
| `output: "properties"` | The names are property names of this object |
| `symbolKey` | The key under which this value is itself collected, so that a rename changes both |
| `provider` | Use names that Salp works out: `recipeKeys`, `entityProperties` or `customComponents` |
| `owner`, `usedBy` | [Look only in the file that the name belongs to](#names-that-belong-to-something) |
| `path` | [Refer to a file](#files) instead of a name |
| `check`, `unknown` | [What a missing name means](#missing-names) |

### Names that belong to something

Two entities can have an event with the same name. `owner` says where this file names the entity, so that only its events count:

```json
{ "x-salp-reference": { "kind": "entity", "key": "event", "owner": "1/entity_type" } }
```

The path starts with how many levels to go up. `1` is the object that holds this field, so `1/entity_type` is the field `entity_type` next to it. `4/description/identifier` goes up four levels and then down again.

Some files don't say what they belong to. An animation controller doesn't name the entities that use it, for example. `usedBy` finds them the other way round:

```json
{
  "x-salp-reference": {
    "kind": "geometry",
    "key": "locator",
    "usedBy": {
      "kinds": ["clientEntity", "attachable"],
      "key": "animationIdentifier",
      "through": "geometryIdentifier"
    }
  }
}
```

This field names a locator. Salp takes all client entities and attachables that use this animation controller, and looks for the locator in the geometries they use. It warns if some of them don't have it, and stays quiet if nothing uses the controller.

### Files

```json
{
  "x-salp-reference": {
    "path": {
      "pack": "resourcePack",
      "directory": "textures",
      "extensions": [".png", ".jpeg", ".jpg", ".tga"],
      "fallback": ".png",
      "stripExtension": true,
      "output": "packRelative"
    }
  }
}
```

This is the path of a texture, written without its extension: `textures/entity/turtle`. Leave out `pack` to look in all packs. `output` says how the path is written:

| `output` | `RP/textures/entity/turtle.png` is written as |
| --- | --- |
| `relative` (default) | `entity/turtle`, starting in `directory` |
| `packRelative` | `textures/entity/turtle`, starting in the pack |
| `name` | `turtle` |
| `structureIdentifier` | The way commands name a structure file |
| `properties` | The paths are property names of this object |

### Missing names

`check` says what it means if nothing defines the name:

| `check` | A missing name |
| --- | --- |
| not set | is fine |
| `declared` | is a warning, because a script, a player or another add-on could define it |
| `exists` | is an error |

Extensions write `check` into their schemas. The schemas in this repository don't: `bedrock/referenceKinds.json` decides it for each kind of name, and gives a reason:

| Setting | A missing name |
| --- | --- |
| `"report"` | is an error. The schema must also list the vanilla names |
| `{ "reportWithoutVanilla": "why" }` | is an error, although there is no list of vanilla names |
| `{ "undeclared": "why" }` | is a warning |
| `{ "unchecked": "why" }` | is fine for now, but should be checked one day |
| `{ "never": "why" }` | is fine and always will be |

A single field can be less strict than its kind: add `"unknown": { "never": "why" }` to its reference. Checked names also need a place in one of the `declare` groups of that file. Users add names from outside their project to these groups in `salp.check.definedElsewhere`.

Salp only reports a missing name if it can know all names. While you edit, it stays quiet if a generator could still add the name.

## `x-salp-completion`

```json
{
  "type": "string",
  "x-salp-completion": {
    "source": "template",
    "parts": [{ "context": "project.namespace" }, ":", { "context": "file.stem" }]
  }
}
```

Suggests a value, but allows any other. This one puts the project's namespace and the file name together: `reef:turtle` in `turtle.json`. The other sources are `uuid` and `formatVersions`. To suggest names or files of the project, use [`x-salp-reference`](#x-salp-reference).

## `x-salp-requires`

```json
{
  "x-salp-requires": {
    "targetVersion": [">=", "1.26.60"],
    "experimentalGameplay": ["pointsOfInterest"]
  },
  "$ref": "./clouds.json"
}
```

The rest of the schema only holds if all requirements are met. Otherwise the field isn't suggested, and using it is an error.

| Requirement | Meaning |
| --- | --- |
| `targetVersion` | The Minecraft version that the project is made for |
| `formatVersion` | The `format_version` of the file: `minimum`, `maximum` or `exclusiveMaximum`. `"beta"` stands for `"format_version": "beta"`, and `"includeBeta": true` adds it to a range |
| `experimentalGameplay` | Experiments that the project turned on |
| `bdsProject` | Whether the project is for a dedicated server |

[How to limit a member](writing-schemas.md#limit-a-member-to-some-versions)

## `x-salp-version`

```json
{ "x-salp-version": { "minimum": "1.16.200", "maximum": "1.16.210" } }
```

For the `format_version` field: allows every version of `bedrock/formatVersions.json` in this range. `"target": true` leaves out versions that are newer than the project's Minecraft version.

## `x-salp-removed`

```json
{ "x-salp-removed": true, "deprecationMessage": "Use `minecraft:block_climber` instead." }
```

Using this is an error with that message. Combine it with the `formatVersion` from which Minecraft rejects the value. With only a `deprecationMessage`, it is a warning, because Minecraft still accepts the value.

## `x-salp-namespace`

```json
{
  "enum": ["set_count", "set_damage"],
  "x-salp-namespace": { "namespace": "minecraft", "optional": true }
}
```

Allows `set_count` and `minecraft:set_count`. Without `optional`, only `minecraft:set_count` is allowed.

## `x-salp-embedded-language`

`"contentMediaType": "text/x-molang"` says that a string holds Molang, and `text/x-mcfunction` that it holds a command. `x-salp-embedded-language` adds the details.

### Molang

Which queries work depends on where the string is. The profiles in `bedrock/schema/molang/contexts.json` describe the places: use one with `$ref`, or add one there. For strings without a profile, the `molangContext` of the file type counts.

| Option | Meaning |
| --- | --- |
| `queries.allow`, `queries.deny` | Which queries can be used. `deny` wins, and `"*"` means all |
| `capabilities` | What is there when it runs, such as `client`, `actor` or `block`. Queries that need something else are errors |
| `arguments` | Which names to suggest inside a query, such as block tags for `tag`. Shared ones are in `bedrock/schema/molang/arguments.json` |
| `variables` | Who owns the variables. See [Molang variables](https://github.com/salplabs/salp/blob/main/docs/lightning-cache.md#molang-variables) |
| `joinArray` | Read the strings of an array as one script, as in `pre_animation` |

The queries themselves are listed [in Salp](https://github.com/salplabs/salp/blob/main/crates/molang/data/molang_signatures.txt).

### Commands in scripts

Scripts have no schema. `bedrock/fileDefinition/script.json` lists which strings hold commands:

```json
"embeddedLanguages": [
  {
    "contentMediaType": "text/x-mcfunction",
    "x-salp-embedded-language": { "leadingSlash": "forbidden" },
    "match": [
      {
        "type": "CallExpression",
        "callee": { "type": "MemberExpression", "property": "runCommand" },
        "arguments": { "0": { "type": "Literal", "typeof": "string" } }
      }
    ],
    "select": "arguments.0.value"
  }
]
```

`match` works as in the [lightning cache](https://github.com/salplabs/salp/blob/main/docs/lightning-cache.md#scripts). Template strings are not read.
