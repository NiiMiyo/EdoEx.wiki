O EdoEx foi projetado para ser o mais simples possível de usar. Se seguir os passos em [[Como instalar o EdoEx]] e [[Após a instalação]], você pode executar o `edoex help` no seu terminal para listar todos os comandos dispon�veis no EdoEx.

Para usar o EdoEx, você precisará de conhecimentos básicos sobre como usar um terminal e como escrever arquivos [YAML](https://yaml.org/). As etapas a seguir pressupõem que você tenha conhecimento suficiente (para terminais, navegar entre diretórios e usar comandos, para YAML, preencher as propriedades corretas com os tipos corretos).

## Criando a expansão

Criar uma expansão usando EdoEx é o mais simples possível. Usando seu terminal, vá para uma pasta vazia e digite:
```bash
edoex init minha-expansão
```

Isso criará uma expansão chamada `minha-expansão`. É importante que você não use expansões com o mesmo nome, pois elas se sobrescreverão ao usar o `edoex sync`.

Agora você pode começar a construir seus cards! Cada pasta criada terá um arquivo `readme.md.txt`. Cada arquivo informará como essa pasta funciona.

Mas para resumir:

- O `edoex.config.yaml` é o arquivo de configuração para sua expansão.
- A pasta `cards` guardará seus cards. Cada arquivo YAML (extensão `.yaml` ou `.yml`) dentro dele será carregado ao construir sua expansão.
- A pasta `meta` conterá seus sets (arquétipos), contadores e aliases.
- A pasta `artworks` conterá as artes que serão usadas para cada card ao construir a imagem do card.
- A pasta `scripts` conterá o script Lua para cada card. Se você não estiver familiarizado com programação de cards, vá para a [Wiki do ProjectIgnis CardScript](https://github.com/ProjectIgnis/CardScripts/wiki).

A pasta `cards` também terá um `macros.md.txt`. Este arquivo é um README sobre como usar macros.

Depois disso, você pode passar para [[Criando seu primeiro card]].