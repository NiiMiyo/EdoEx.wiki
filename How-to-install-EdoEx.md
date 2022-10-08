There are two main ways of installing EdoEx

## 1. Installing from pre-built binary

The most common way of installing any program. Head to the [latest release](https://github.com/NiiMiyo/EdoEx/releases/latest) and download the correct version according to your system. After downloading the .zip file and extracting in a folder you have already a working version of EdoEx on your machine.

You can now head to [[After Installation]].

## 2. Building from source

If your system is not listed in the releases page but does run [Go](https://go.dev/) you can build it from source. These steps assume you have basic knowledge of how to use a terminal.

First, clone this repository on your machine by running the following commands

```bash
git clone https://github.com/NiiMiyo/EdoEx
cd EdoEx
```
Now, you need the fonts used to build card images. These fonts can't be distributed in this repository, so you will need to download these on [EDOPro's Discord Server](https://discord.gg/ygopro-percy).

After joining the server and reading all the rules, go to the `#card-scripting101` channel and look for a pinned message that contains a link to download the [YGOFabrica](https://github.com/piface314/ygo-fabrica) fonts. Simply download the `ygofab-fonts.zip` and put the `fonts` folder inside `embedfiles/files`. Now you should have `EdoEx/embedfiles/files/fonts`.

You can now build EdoEx by running `make build`. EdoEx now should be installed into the `bin` folder.

If your system does not support `make` or you can't install it, compile the program into the `bin` folder and copy the content of `buildfiles` into that directory.

```bash
go build -o bin/ .
cp -r buildfiles/* bin/
```

You can now head to [[After Installation]].