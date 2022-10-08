Creating a card is simple. Simply create a YAML file inside the `cards` folder and it will be loaded as a card. But first you will need to fill the properties a card can have. You can see them in the `readme.md.txt` of the `cards` folder.

Let's start with the required ones.

Start by putting your card's name. Inside the file, write the name like this:

```YAML
name: Spellinker Miner
```

This sets your card's name to "Spellinker Miner" (or whatever you put there). You can do the same thing with the other properties.

```YAML
name: Spellinker Miner
id: 12345678
description: Special Summon 1 "Spellinker" monster from your GY to your side of the field. You can only use this effect of "Spellinker Miner" once per turn.
card_type: monster
```

This should be self explanatory.

- The `id` is your card's code, it should **never** be the same of any other card.
- The `name` is your card's name.
- The `description` is the text on your card's main text box. It could be an effect or flavor text.
- The `card_type` is the main type of your card (monster, spell or trap).

These are the most important properties in your card and are required for all cards. Let's continue filling the other properties. For a detailed explanation on each property you can read the `readme.md.txt` on the `cards` folder.

```YAML
name: Spellinker Miner
id: 12345678
description: Special Summon 1 "Spellinker" monster from your GY to your side of the field. You can only use this effect of "Spellinker Miner" once per turn.
card_type: monster
sub_types:
    - effect
ruleset:
    - tcg
    - ocg
    - custom
atk: 500
def: 700
level: 2
race:
    - warrior
attribute:
    - earth
category:
    - special_summon
```

This is enough for now. You can make more cards if you want before [[Creating an Archetype]].