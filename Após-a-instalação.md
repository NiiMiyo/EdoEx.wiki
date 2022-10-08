Depois de ter uma instalação funcional do EdoEx na sua máquina, você precisará executar algumas etapas adicionais para uma melhor experiência (se vocÊ nunca lidou com [YAML](https://yaml.org/) ou um terminal antes, é recomendável que vocÊ estude o básico de ambos os assuntos. Você só precisará do básico para usar o EdoEx).

Primeiro, adicione a pasta que você instalou EdoEx em seu PATH. Você pode pesquisar como fazer isso de acordo com seu sistema. Isso permitirá que você execute comandos facilmente.

Agora você pode alterar a propriedade `gamedir` em `edoex.config.yaml` para a pasta que você instalou o EDOPro (por exemplo, `C:/ProjectIgnis`). Isso pode ser configurado independentemente para cada expansão. Isso é importante para o comando `edoex sync`.


### Esquemas

A pasta de instalação contém uma subpasta `schemas` com [JSON Schemas](https://json-schema.org) para seus arquivos. Alguns IDEs e editores de texto oferecem suporte a esquemas JSON para arquivos YAML, se esse for o seu caso, é altamente recomendável que você aplique os esquemas em seu editor. Eles o ajudarão a sempre preencher seus arquivos YAML corretamente.

- `card_schema.json` deve ser aplicado a qualquer arquivo `.yaml` dentro de um diretório `cards` (`cards/**/*.yaml`).
- `meta_schema.json` deve ser aplicado a qualquer arquivo `.yaml` dentro de um diretório `meta` (`meta/**/*.yaml`).
- `config_schema.json` deve ser aplicado apenas a `edoex.config.yaml` na raiz do seu projeto.

Feito isso, o EdoEx está em todo o seu potencial e agora você pode começar a [[Criar sua primeira expansão]]!