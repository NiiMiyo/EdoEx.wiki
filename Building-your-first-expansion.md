EdoEx is designed to be as simple as possible to use. If followed the steps on [[How to install EdoEx]] and [[After Installation]] you can run `edoex help` on your terminal to list all available commands on EdoEx.

In order to use EdoEx, you will need basic knowledge on how to use a terminal and how to write [YAML](https://yaml.org/) files. The following steps will assume you have sufficient knowledge (for terminals, navigating between directories and using commands, for YAML, filling the right properties with right types).

## Creating the Expansion

Creating an expansion using EdoEx is as simple as it can be. Using your terminal, move to an empty folder and type:
```bash
edoex init my-expansion
```

This will create an expansion named `my-expansion`. Its important that you do not use expansions with the same name, since they will overwrite one another when using `edoex sync`.

You can now start building your cards! Each created folder will have a `readme.md.txt` file. Each file will tell you how that folder works.

But for short:

- The `edoex.config.yaml` is the configuration file for your expansion.
- The `cards` folder will hold your cards. Every YAML file (extension `.yaml` or `.yml`) inside it will be loaded when building your expansion.
- The `meta` folder will hold your sets (archetypes), counters and aliases.
- The `artworks` folder will hold the artworks that will be used for each card when building the card image.
- The `scripts` folder will hold the Lua script for each card. If you are not familiarized with scripting cards, head to the [ProjectIgnis CardScript Wiki](https://github.com/ProjectIgnis/CardScripts/wiki).

The `cards` folder also will have a `macros.md.txt`. This file is a README on how to use macros.

After this you can now move to [[Creating your first card]].