Criar um card é simples. Basta criar um arquivo YAML dentro da pasta `cards` e ele será carregado como um card. Mas primeiro você precisará preencher as propriedades que um card pode ter. Você pode vê-las no `readme.md.txt` da pasta `cards`.

Vamos começar com os essenciais.

Comece colocando o nome do seu card. Dentro do arquivo, escreva o nome assim:

```YAML
name: Eloexplorador Minerador
```

Isso define o nome do seu cartão como "Eloexplorador Minerador" (ou o que você colocar lá). Você pode fazer a mesma coisa com as outras propriedades.

```YAML
name: Eloexplorador Minerador
id: 12345678
description: Invoque por Invocação-Especial 1 monstro "Eloexplorador" do seu Cemitério para o seu lado do campo. Você só pode usar este efeito de "Eloexplorador Minerador" uma vez por turno.
card_type: monster
```

Isso deve ser autoexplicativo.

- O `id` é o código do seu card, ele **nunca** deve ser igual a qualquer outro card.
- O `name` é o nome do seu card.
- A `description` é o texto na caixa de texto principal do seu card. Pode ser um efeito ou texto ilustrativo.
- O `card_type` é o tipo principal do seu card (`monster` para monstro, `spell` para magia ou `trap` para armadilha).

Estas são as propriedades mais importantes do seu card e são necessárias para todos os cards. Vamos continuar preenchendo as outras propriedades. Para uma explicação detalhada de cada propriedade você pode ler o `readme.md.txt` na pasta `cards`.

```YAML
name: Eloexplorador Minerador
ID: 12345678
description: Invoque por Invocação-Especial 1 monstro "Eloexplorador" do seu Cemitério para o seu lado do campo. Você só pode usar este efeito de "Eloexplorador Minerador" uma vez por turno.
card_type: monster
sub_types:
    - effect
conjunto de regras:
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

Isso é suficiente por enquanto. Você pode fazer mais cards se quiser antes de [[Criar um Arquétipo]].