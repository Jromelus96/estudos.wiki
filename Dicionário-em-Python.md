**O que é um { Dicionário } em python ?**
- os dicionários são coleções de itens desordenados com uma diferença bem grande quando comparados às outras coleções (lists, sets, tuples, etc): um elemento dentro de um dicionário possui uma chave atrelada a ele, uma espécie de identificador.

- Um { Dicionário } consiste em uma chave e depois emum valor associado.
  esse valor pode ser quase qualquer tipo objeto em Python

      `dico = {1 : 'Fabio', 2 : 'Maria', 3 : 'João', 4 : 'José'}`
      `print(type(dico))`

      `dico2 = dict({1 : 'Fabio', 2 : 'Maria', 3 : 'João', 4 : 'José'})`
      `print(type(dico2))`


**Retornando elementos pelo índice**
Para retornar um elemento pelo seu índice de um dicionário, há duas formas. A primeira é passando, entre colchetes ([]) o índice do elemento desejado. Já a segunda é utilizando o método get() com a posição do elemento como parâmetro:

      `dico = {1 : 'Fabio', 2 : 'Maria', 3 : 'João', 4 : 'José'}`

      `#get()`
      `print(dico[2])`
      `print(dico.get(4))`

**Retornando o tamanho de um dicionário**
Para retornar o tamanho de um dicionário, podemos utilizar o método len() e passar o dicionário a ser analisado como parâmetro:

      `dico = {1 : 'Fabio', 2 : 'Maria', 3 : 'João', 4 : 'José'}`

      `#len()`
      `print(len(dico))`


**Adicionando elementos em um dicionário**
Para inserir novos elementos em um dicionário, existem duas formas. A primeira é passar o valor ao índice de um dicionário e a segunda é utilizando o método update(), passando como parâmetro a chave e o elemento a ser adicionado:

    ` dico = {1 : 'Fabio', 2 : 'Maria', 3 : 'João', 4 : 'José'}`

     `dico[5] = 'Joaquina'`
     `print(dico)`

     `dico.update({6: 'Pedro'})`
     `print(dico)`

**Removendo elementos de um dicionário**
Para remover elementos de um dicionário utilizamos o método pop() seguido do índice do elemento que deve ser removido. Isso fará com que o elemento seja removido, como podemos ver no código abaixo:

    ` dico = {1 : 'Fabio', 2 : 'Maria', 3 : 'João', 4 : 'José'}`

     `#pop()`
     `dico.pop(2)`
     `print(dico)`
