# Comandos de Jogos
## Apresentação
Os comandos de jogos tem a finalidade de entreter o usuário, eles envolvem jogos simples contra o bot ou multipropósito. As funcionalidades envolvem a sorte do utilizador.

## Lista de Comandos

### [Rolldice](https://github.com/Yuri3358/sungbot/blob/master/commands/rolldice.py)
O comando `/roll` rola um dado, seu uso pode ser escalado para apostas dentro da comunidade, por exemplo. O número de faces é personalizável, mas a quantia padrão é 6, ou seja, se o usuário não passar nenhum parâmetro, um dado de 6 faces será lançado.

O comando funciona a partir da biblioteca random do Python, ao usuário lançar um dado, a função `randrange()` escolherá um número de 1 a N através do array gerado. O dado não é totalmente aleatório, tendo em vista que os resultados podem repetir com certa facilidade, fenômeno conhecido como pseudoaleatoriedade.

Forma de utilização: `/roll [faces=6]`

### [Jokenpo](https://github.com/Yuri3358/sungbot/blob/master/commands/rockpaper.py)
Este comando representa o jogo pedra, papel ou tesoura. O usuário disputará uma partidas simples com o bot, determinando quem é o vencedor. A funcionalidade aplica o conceito de `Selectbox()` do Discord, tornando a visualização bem mais atrativa para o jogador. Assim como o `/roll`, esse trabalha com a pseudoaleatoriedade, ou seja, é possível que saia o mesmo resultado múltiplas vezes.

O `/jokenpo` funciona a partir do núcleo [Choice](https://github.com/Yuri3358/sungbot/blob/master/commands/choices.py), que aplica conceitos de programação orientada a objetos ao encapsular uma funcionalidade inteira para ser utilizada em outra. O módulo Choice retorna um objeto contendo a escolha do bot, a do usuário e o resultado através do método homônimo `.choice(option)`. 

Forma de utilização: `/jokenpo`

### [Choose](https://github.com/Yuri3358/sungbot/blob/master/commands/choose.py)
O propósito deste comando é entregar ao bot a tomada de decisões por parte do usuário. A quantidade de entradas é indeterminada, portanto, pode ser carregado uma lista de opções desde que essas sejam corretamente separadas por vírgula e um espaço `, `.

O `/choose` funciona recebendo as opções em um único argumento `elements`, que serão os elementos a serem decididos. Posteriomente, os valores são separados a partir de cada vírgula, retornando uma lista (`[]`) com todas as opções enviadas pelo usuário. Por fim, a biblioteca `random` escolhe um elemento aleatório da lista mediante a função `choice()`, retornando a decisão como interação.

Forma de utilização: `/chooose {...elements}`

