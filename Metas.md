# Metas
*(new in 0.19.0-beta)*

Metas are a way to use other (or old) functionnalities in Nougaro.
They’re used by adding `@meta metaName` or `@meta metaName value` at the beginning of a file or in an interactive shell.

## `legacyAbs`
The `legacyAbs` meta lets you use the old syntax (in the `prototype-1` version) for absolute value, which is `|...|`.

Example:
```nougaro
@meta legacyAbs
print(|-1|)  # 1
var a = 12
print(|-a|)  # 12
```

## `nbspBetweenFrenchGuillemets`
The `nbspBetweenFrenchGuillemets` meta requires you, if you use the french string quotes (`«»`), to put a no-break space (or a narrow no-break space) after the `«` and before the `»`.

Example:
```nougaro
@meta nbspBetweenFrenchGuillemets
print(« hello, world »)  /* hello, world
                          * note that the quotes aren’t regular spaces
                          */
```
