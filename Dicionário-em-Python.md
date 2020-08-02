**O que é um { Dicionário } em python ?**
- os dicionários são coleções de itens desordenados com uma diferença bem grande quando comparados às outras coleções (lists, sets, tuples, etc): um elemento dentro de um dicionário possui uma chave atrelada a ele, uma espécie de identificador.

- Um { Dicionário } consiste em uma chave e depois emum valor associado.
  esse valor pode ser quase qualquer tipo objeto em Python

 Ex : dico = {1 : 'Fabio', 2 : 'Maria', 3 : 'João', 4 : 'José'}
      print(type(dico))

      dico2 = dict({1 : 'Fabio', 2 : 'Maria', 3 : 'João', 4 : 'José'})
      print(type(dico2))


**Retornando elementos pelo índice**
Para retornar um elemento pelo seu índice de um dicionário, há duas formas. A primeira é passando, entre colchetes ([]) o índice do elemento desejado. Já a segunda é utilizando o método get() com a posição do elemento como parâmetro:

meu_dicionario = {1 : 'Fabio', 2 : 'Maria', 3 : 'João', 4 : 'José'}

#get()
print(meu_dicionario[2])
print(meu_dicionario.get(4))
