# Writing schemas

This page is about changing the schemas in `bedrock/schema/` and `salp/schema/`. For the `x-salp-*` keywords, see [Schema keywords](schema-keywords.md).

`salp data dev` checks a schema when you save it. It also reports keywords and options that it doesn't know.

## Adding a member

Salp warns about members that aren't in the schema. Before you add one, consider where you found it:

| Where you found it | What to do |
| --- | --- |
| In Mojang's packs, without documentation | Add it with `"doNotSuggest": true` |
| Only in the JSON schemas that Mojang publishes | Add it with `"doNotSuggest": true`, without a type or version, because these schemas have had mistakes |
| In a changelog | Require that Minecraft version as `targetVersion`. The changelog doesn't tell you the format version |
| In a Mojang file with a lower format version than your `minimum` | Remove the `minimum` |

If a member is in the wrong place, set it to `false` there. If only the version is wrong, use [`x-salp-removed`](schema-keywords.md#x-salp-removed) for a better message.

Salp doesn't warn about unknown members in objects with `propertyNames`, `patternProperties`, a reference with `output: "properties"`, or `additionalProperties` set to anything except `false`. It also ignores names with a namespace other than `minecraft`.

## Limiting a member to some versions

If the object has `additionalProperties: false`, add [`x-salp-requires`](schema-keywords.md#x-salp-requires) to the member itself.

Other objects, such as the components of an item, accept unknown members. Use `if` there. Without it, Salp would report an error in older files, where Minecraft just ignores the member:

```json
{
  "minecraft:kinetic_weapon": {
    "if": { "x-salp-requires": { "formatVersion": { "minimum": "1.21.130" } } },
    "then": { "$ref": "./kinetic_weapon.json" }
  }
}
```

If the member looked different in older versions, put the newest version into the first `if` and the older ones into `else`.

To limit a single value of an `enum`, move it into its own `anyOf` branch with `const`.

## Removing a member

Minecraft often accepts a member long after the changelog calls it deprecated. Only use [`x-salp-removed`](schema-keywords.md#x-salp-removed) from the version in which the server's content log reports "this component was found in the input, but is not present in the Schema".

## Patterns

Add a `patternErrorMessage` to each `pattern`. It should tell people what to write:

```json
{
  "propertyNames": {
    "pattern": "^animation\\..+$",
    "patternErrorMessage": "Start the name with `animation.`, such as `animation.player.walk`."
  }
}
```

If the branches of an `anyOf` have different patterns, mention all allowed forms in the message of the first branch.

Patterns can't use lookaheads, except at the start to exclude a fixed text: `^(?!minecraft:)`.

## References to other schemas

`$ref` takes a path relative to the current file. It can also be a URL, where `file:///data/` is the root of this repository: `file:///data/bedrock/schema/entity/main.json`.

Keywords next to a `$ref` are ignored during validation. Put the `$ref` and the other keywords into an `allOf` if you need both.
