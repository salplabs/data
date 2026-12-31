# Schema keywords

Our schemas are JSON Schema draft 7 with some additional keywords. They describe things that JSON Schema has no way to express, for example that a string has to be the identifier of an entity in the project. Salp uses them for completions, navigation and errors. Tools that don't support them can ignore them.

## Example

An entity file defines an identifier, and another file uses it:

```json
{ "description": { "identifier": "reef:turtle" } }
```

```json
{ "entity_type": "reef:turtle" }
```

In the schema of the entity file, `x-salp-index` marks the identifier as something other files can refer to:

```json
"identifier": {
  "type": "string",
  "x-salp-index": { "key": "identifier" }
}
```

In the other schema, `x-salp-reference` refers to it:

```json
"entity_type": {
  "type": "string",
  "x-salp-reference": { "kind": "entity", "key": "identifier" }
}
```

With this, Salp suggests `reef:turtle` for `entity_type`, can jump to the entity, and renames both together.

The `kind` is a file type, which is the `id` of a file in `bedrock/fileDefinition/`. The `key` groups the names in files of that type. Entities, for example, have the keys `identifier`, `event` and `componentGroup`.

## Overview

| Keyword | Purpose |
| --- | --- |
| [`x-salp-index`](#x-salp-index) | Defines a name |
| [`x-salp-reference`](#x-salp-reference) | Refers to a name or a file |
| [`x-salp-completion`](#x-salp-completion) | Suggests a value |
| [`x-salp-requires`](#x-salp-requires) | Limits something to certain versions or experiments |
| [`x-salp-version`](#x-salp-version) | Lists the format versions of a file |
| [`x-salp-removed`](#x-salp-removed) | Reports something that Minecraft no longer supports |
| [`x-salp-namespace`](#x-salp-namespace) | Allows a namespace in front of the values of an `enum` |
| [`x-salp-embedded-language`](#x-salp-embedded-language) | Configures Molang and commands in strings |

Salp also supports `markdownDescription`, `enumDescriptions`, `defaultSnippets`, `deprecationMessage`, `doNotSuggest` and [`patternErrorMessage`](writing-schemas.md#patterns), which you may know from VS Code.

## `x-salp-index`

```json
{ "type": "string", "x-salp-index": { "key": "identifier" } }
```

Adds the value to the names of the current file type. Set `kind` to add it to a different one. If the names are property names, use the keyword in `propertyNames`.

Most names are collected by the [lightning cache](https://github.com/salplabs/salp/blob/main/docs/lightning-cache.md) instead, which also works for scripts and other files without a schema.

## `x-salp-reference`

```json
{ "type": "string", "x-salp-reference": { "kind": "entity", "key": "identifier" } }
```

If a value can refer to several kinds of names, use an `anyOf` with one reference in each branch.

| Option | Description |
| --- | --- |
| `scope` | Where to look for the name: `project` (default), `document` for the current file, a pack such as `resourcePack`, or `pack` for the `texts` folder next to the file |
| `prefix` | Text that is added in front of suggestions |
| `transform: "shortName"` | Suggests only the last part of each name |
| `output: "properties"` | Uses the names as property names of the object |
| `symbolKey` | The key under which this value is collected itself. Renaming then changes both names |
| `provider` | Uses names that Salp computes: `recipeKeys`, `entityProperties` or `customComponents` |
| `owner`, `usedBy` | See [names inside another file](#names-inside-another-file) |
| `path` | See [files](#files) |
| `check`, `unknown` | See [missing names](#missing-names) |

### Names inside another file

Two entities can have events with the same name. Use `owner` to look only at the events of one entity:

```json
{ "x-salp-reference": { "kind": "entity", "key": "event", "owner": "1/entity_type" } }
```

`owner` is the path to the field with the entity's identifier. It starts with the number of levels to go up from the current value, where `1` is the object around it. `1/entity_type` is therefore the `entity_type` next to this field.

Some files don't contain such a field. An animation controller doesn't say which entities use it, so `usedBy` searches for them:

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

This finds the client entities and attachables that use the animation controller, and then the locators in their geometries. Salp warns if one of them doesn't have the locator. If nothing uses the controller, there is no warning.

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

This refers to a texture by its path without the extension, such as `textures/entity/turtle`. Without `pack`, Salp searches all packs.

`output` is the format of the path. These are the results for `RP/textures/entity/turtle.png`:

| `output` | Result |
| --- | --- |
| `relative` (default) | `entity/turtle` |
| `packRelative` | `textures/entity/turtle` |
| `name` | `turtle` |

There are two special formats: `structureIdentifier` for structure files as commands name them, and `properties` for paths that are property names.

### Missing names

By default, Salp doesn't report a name that isn't defined anywhere. The `check` option changes that. `"exists"` reports an error. `"declared"` reports a warning, for names that a script, a player or another add-on might define.

Extensions set `check` in their schemas. For the schemas in this repository, use `bedrock/referenceKinds.json`, which has one setting for each kind and key:

| Setting | Result for a missing name |
| --- | --- |
| `"report"` | Error. The schema also has to contain the vanilla names |
| `{ "reportWithoutVanilla": "reason" }` | Error, but without a list of vanilla names, for example because vanilla has none |
| `{ "undeclared": "reason" }` | Warning |
| `{ "unchecked": "reason" }` | Nothing yet, but we want to check it later |
| `{ "never": "reason" }` | Nothing |

To turn the check off for a single field, add `"unknown": { "never": "reason" }` to its reference.

Names with a check also have to be in one of the `declare` groups in `referenceKinds.json`. Users can add their own names to these groups with `salp.check.definedElsewhere`.

Salp skips the check if it can't know all names, for example because a generator might still create them during the build.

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

Suggests a value without checking it. In `turtle.json`, this example suggests `reef:turtle` if the project's namespace is `reef`. Other sources are `uuid` and `formatVersions`.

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

Salp doesn't suggest a field if its requirements aren't met, and reports an error if someone uses it anyway. [Writing schemas](writing-schemas.md#limiting-a-member-to-some-versions) explains where to put the keyword.

| Requirement | Description |
| --- | --- |
| `targetVersion` | The Minecraft version of the project |
| `formatVersion` | The `format_version` of the file, as an object with `minimum`, `maximum` or `exclusiveMaximum`. Add `"includeBeta": true` to also allow `beta`, or use `"beta"` instead of the object to allow only that |
| `experimentalGameplay` | Experiments that have to be on in the project |
| `bdsProject` | Whether the project is for a dedicated server |

## `x-salp-version`

```json
{ "x-salp-version": { "minimum": "1.16.200", "maximum": "1.16.210" } }
```

Allows the versions from `bedrock/formatVersions.json` in this range. It is used for the `format_version` field. With `"target": true`, versions newer than the project's Minecraft version aren't allowed.

## `x-salp-removed`

```json
{ "x-salp-removed": true, "deprecationMessage": "Use `minecraft:block_climber` instead." }
```

Reports an error with the message. Combine it with `x-salp-requires` to do so only from the format version in which Minecraft removed the feature.

If Minecraft still supports the feature, use `deprecationMessage` alone. Salp then shows a warning.

## `x-salp-namespace`

```json
{
  "enum": ["set_count", "set_damage"],
  "x-salp-namespace": { "namespace": "minecraft", "optional": true }
}
```

Allows both `set_count` and `minecraft:set_count`. Without `optional`, the namespace is required.

## `x-salp-embedded-language`

A string with `"contentMediaType": "text/x-molang"` contains Molang, and one with `text/x-mcfunction` contains a command. This keyword has the options for them.

### Molang

Not all queries work everywhere. `bedrock/schema/molang/contexts.json` has a profile for each place where Molang can be used, and schemas refer to it with `$ref`. If a string has no profile, Salp uses the `molangContext` of the file type.

| Option | Description |
| --- | --- |
| `queries.allow`, `queries.deny` | The queries that can or can't be used. `"*"` means all, and `deny` has priority |
| `capabilities` | What is available when the Molang runs, such as `client`, `actor` or `block`. Salp reports queries that need anything else |
| `arguments` | Suggestions for the arguments of a query, such as block tags. Shared ones are in `bedrock/schema/molang/arguments.json` |
| `variables` | [Which files share variables](https://github.com/salplabs/salp/blob/main/docs/lightning-cache.md#molang-variables) |
| `joinArray` | Treats an array of strings as one script, for example in `pre_animation` |

The [list of queries](https://github.com/salplabs/salp/blob/main/crates/molang/data/molang_signatures.txt) is in the Salp repository.

### Commands in scripts

Scripts don't have a schema, so `bedrock/fileDefinition/script.json` lists the calls that take a command:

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

The syntax of `match` is the same as in the [lightning cache](https://github.com/salplabs/salp/blob/main/docs/lightning-cache.md#scripts). Template strings aren't supported.
