Como você deve ter notado, o exemplo em [[Criando seu primeiro card]] usa um arquétipo que não existe, "Eloexplorador".

Aqui você aprenderá como criar este arquétipo.

Você precisará criar um arquivo YAML na pasta `metas`.

```YAML
código: 0x123
name: Eloexplorador
type: set
alias: spl
```

Isso criará um conjunto (um arquétipo) com o nome "Eloexplorador" com o código 291 (hexadecimal 123). O `alias` será explicado mais tarde.

E está pronto! Agora basta dizer ao nosso "Eloexplorador Minerador" que ele faz parte desse arquétipo. No arquivo que você colocou "Eloexplorador Minerador", adicione o seguinte:

```YAML
sets:
     - spl
```

Isso dirá ao EdoEx que "Eloexplorador Minerador" é uma parte do set com um `alias` "spl". Você também pode usar o id do set (`0x123` ou `291`).

Agora, como uma etapa adicional, você pode começar [[Usando Macros]]. Você também pode pular para [[Construindo sua expansão]].