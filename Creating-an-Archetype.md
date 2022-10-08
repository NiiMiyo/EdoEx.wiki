As you may have noticed, the example on [[Creating your first card]] uses a archetype that does not exists, "Spellinker".

Here you will learn how to create this archetype.

You will need to create a YAML file on the `metas` folder.

```YAML
id: 0x123
name: Spellinker
type: set
alias: spl
```

This will create a set (an archetype) with name "Spellinker" with code 291 (hexadecimal 123). The `alias` will be explained later.

And its done! Now you simply need to tell our "Spellinker Miner" that it is part of that archetype. On the file you put "Spellinker Miner", add the following:

```YAML
sets:
    - spl
```

This will tell EdoEx that "Spellinker Miner" is a part of the set with an `alias` "spl". You can also use the set id (`0x123` or `291`).

Now, as an additional step, you can start [[Using Macros]]. You can also skip to [[Building your expansion]].