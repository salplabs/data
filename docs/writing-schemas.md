# Writing schemas

Advice for changing the schemas in `bedrock/schema/` and `salp/schema/`. The [schema keywords](schema-keywords.md) are explained on their own page.

`salp data dev` checks a schema whenever you save it, and rejects keywords and options that it doesn't know.

## Folders

A `$ref` in `bedrock/` may lead to `salp/`. One in `salp/` stays in `salp/`.

## Add a member

Salp warns about every member that no schema lists. How sure you have to be depends on your source:

- **Mojang's packs use it, but nobody documents it:** add it with `"doNotSuggest": true`.
- **Only Mojang's published JSON schemas list it:** do the same and leave out its type and version. Those schemas have been wrong before.
- **The changelog says which release added it:** require that `targetVersion`. It says nothing about the format version.
- **A Mojang file uses it below your `minimum`:** the limit is wrong. Remove it.
- **It is in the wrong place:** set the member to `false`. If only the version is wrong, use [`x-salp-removed`](schema-keywords.md#x-salp-removed), which gives a better message.

There is no warning in an object that has `propertyNames`, `patternProperties`, an `additionalProperties` other than `false`, or a reference with `output: "properties"`. Names with a namespace other than `minecraft` are never reported.

## Limit a member to some versions

How to write [`x-salp-requires`](schema-keywords.md#x-salp-requires) depends on the object:

- **The object allows only listed members** (`additionalProperties: false`): put the requirement on the member.
- **The object allows any member**, such as a list of components: use `if`. Otherwise the member is an error in older files that simply don't know it.

  ```json
  {
    "minecraft:kinetic_weapon": {
      "if": { "x-salp-requires": { "formatVersion": { "minimum": "1.21.130" } } },
      "then": { "$ref": "./kinetic_weapon.json" }
    }
  }
  ```

- **The member changed between versions:** add the older one in `else`. Start with the newest version.

To limit one value of a list, put it in its own `anyOf` branch with `const`.

## Remove a member

Use [`x-salp-removed`](schema-keywords.md#x-salp-removed) only from the version that rejects the value. Take that version from the server's content log ("this component was found in the input, but is not present in the Schema"), not from the changelog. Many things keep working long after they are deprecated.

## Patterns

`patternErrorMessage` replaces the error for a `pattern`:

```json
{
  "propertyNames": {
    "pattern": "^animation\\..+$",
    "patternErrorMessage": "Start the name with `animation.`, such as `animation.player.walk`."
  }
}
```

Say what to write instead, in a full sentence. If different branches allow different patterns, name all allowed forms in the first branch's message.

Validation ignores keywords beside a `$ref`, so put both in an `allOf`. Lookaheads don't work, except at the start to exclude a fixed text: `^(?!minecraft:)`.
