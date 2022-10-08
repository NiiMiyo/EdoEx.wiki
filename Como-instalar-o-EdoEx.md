Existem duas maneiras principais de instalar o EdoEx

## 1. Instalando a partir de um binário pré-construído

A maneira mais comum de instalar qualquer programa. Vá para a [última versão](https://github.com/NiiMiyo/EdoEx/releases/latest) e baixe a versão correta de acordo com o seu sistema. Após baixar o arquivo .zip e extrair em uma pasta você já tem uma versão funcional do EdoEx em sua máquina.

Agora você pode ir para [[Após a instalação]].

## 2. Construindo a partir da fonte

Se o seu sistema não estiver listado na página de releases, mas roda [Go](https://go.dev/), você poderá compilá-lo a partir do código-fonte. Essas etapas pressupõem que você tenha conhecimento básico de como usar um terminal.

Primeiro, clone este repositório em sua máquina executando os seguintes comandos

```bash
git clone https://github.com/NiiMiyo/EdoEx
cd EdoEx
```
Agora, você precisa das fontes usadas para criar imagens dos cards. Essas fontes não podem ser distribuídas neste repositório, então você precisará baixá-las no [Servidor Discord da EDOPro](https://discord.gg/ygopro-percy).

Após entrar no servidor e ler todas as regras, acesse o canal `#card-scripting101` e procure por uma mensagem fixada que contém um link para baixar as fontes do [YGOFabrica](https://github.com/piface314/ygo-fabrica ). Basta baixar o `ygofab-fonts.zip` e colocar a pasta `fonts` dentro de `embedfiles/files`. Agora você deve ter `EdoEx/embedfiles/files/fonts`.

Agora você pode buildar EdoEx executando `make build`. EdoEx agora deve estar instalado na pasta `bin`.

Se seu sistema não suporta `make` ou você não pode instalá-lo, compile o programa na pasta `bin` e copie o conteúdo de `buildfiles` para esse diretório.

```bash
go build -o bin/ .
cp -r buildfiles/* bin/
```

Agora você pode ir para [[Após a instalação]].