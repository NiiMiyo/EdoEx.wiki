Uma macro é simplesmente uma expressão que o EdoEx interpretará e substituirá pelo resultado desse macro, para que você não precise digitar o texto completo.

Os macros são aplicadas nos seguintes campos de um cartão:

- `description`
- `name`
- `pendulum_effect`
- `strings`

Para uma lista de todos os macros disponíveis, leia o `readme.md.txt` na pasta `cards`.

Por enquanto, usaremos as macros `card` e `meta`.

A macro `meta` substituirá o id ou alias de um meta pelo seu nome e a macro `card` substituirá o id de um card pelo seu nome. Substitua a descrição de "Eloexplorador Minerador" por esta:

```YAML
descrição: |-
    Invoque por Invocação-Especial 1 monstro "${ meta : spl} " do seu Cemitério para o seu lado do campo. Você só pode usar este efeito de "${card:self}" uma vez por turno.
```

O macro `meta` irá substituir `${ meta : spl }` por `Eloexplorador` e o macro `card` irá substituir `${card:self}` por `Eloexplorador Minerador` (Na descrição de um card você pode usar `self` em vez do id de um card para que um cartão mencione a si mesmo).

Se quiser, você também pode usar a macro `meta` no nome.

Agora, se você precisar alterar o nome do arquétipo `Eloexplorador` por algum motivo, você só precisará alterar o meta. Isso também é útil para digitar menos.

Agora você pode começar [[Construindo sua expansão]].