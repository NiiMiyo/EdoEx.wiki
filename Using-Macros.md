A macro is simply an expression that EdoEx will interpret and replace with the result of that macro, so you don't need to type the full text.

Macros are applied in the following fields of a card:

- `description`
- `name`
- `pendulum_effect`
- `strings`

For a list of all macros available, read the `readme.md.txt` on the `cards` folder.

For now, we will be using the `card` and the `meta` macros.

The `meta` macro will replace a meta's id or alias with it's name and the `card` macro will replace a card's id with its name. Replace the "Spellinker Miner" description with this:

```YAML
description: |-
    Special Summon 1 "${ meta : spl }" monster from your GY to your side of the field. You can only use this effect of "${card:self}" once per turn.
```

The `meta` macro will replace `${ meta : spl }` with `Spellinker` and the `card` macro will replace `${card:self}` with `Spellinker Miner` (In a card's description you can use `self` instead of a card's id for a card to mention itself).

If you want, you can use the `meta` macro on the name too.

Now, if you need to change the name of the `Spellinker` archetype for some reason you will only need to change the meta. This is also useful to type less.

You can now start [[Building your expansion]].