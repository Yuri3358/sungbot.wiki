# Comandos de Economia
## Sumário
* [Apresentação](https://github.com/Yuri3358/sungbot/wiki/Economia/_edit#apresenta%C3%A7%C3%A3o)
* [Arquitetura do Banco de Dados](https://github.com/Yuri3358/sungbot/wiki/Economia/_edit#arquitetura-do-banco-de-dados)
* [Lista de Comandos](https://github.com/Yuri3358/sungbot/wiki/Economia/_edit#arquitetura-do-banco-de-dados)
* [Operadores de Banco de Dados](https://github.com/Yuri3358/sungbot/wiki/Economia/_edit#operadores-de-banco-de-dados)

## Apresentação
Os comandos de economia envolvem todo o sistema monetário do Bot, ou seja, a moeda virtual. A criação desta categoria envolveu alguns dias de planejamento até chegar no produto atual. Esta seção de comandos marca o início da integração do Bot com o banco de dados Firestore, abrindo portas para outros projetos envolvendo CRUD.

Os comandos desta categoria são acionados a partir do `/finance {nome do comando}`, essa característica é justificada pela organização dos comandos em `SlashCommandsGroups`, assim como os comandos de moderação vistos em Servidor. Este agrupamento tem como finalidade organizar todos os comandos em um único arquivo.

## Arquitetura do banco de dados
O Firestore é um banco de dados não-relacional, ou seja, é organizado em coleções e documentos. No caso deste projeto, os dados são armazenados nas coleções `users` e `settings`. A primeira representa todos os usuários do bot registrados pelo comando de registro, cada documento é nomeado com o ID dos mesmos. A segunda coleção, por sua vez, representa as configurações da moeda virtual.

```mermaid 
---
title: Diagrama da arquitetura do banco de dados
---

classDiagram

note for UserID "Users"
note for CurrencyData "Settings"

class UserID
 UserID : +Number credits

class UserID
 UserID : +Number credits

class UserID
 UserID : +Number credits

class CurrencyData
 CurrencyData: +String symbol
 CurrencyData: +Number wage
 CurrencyData: +Number inflation
```

## Lista de Comandos

### Register
O comando `/finances register` é obrigatório antes de qualquer outro, pois ele é o responsável por criar um documento nomeado pelo ID do usuário, ou seja, ao utilizar outro comando da categoria antes deste, resultará em uma mensagem de alerta. Ao criar uma conta no banco do bot, o usuário terá a possibilidade de obter credits (codinome da moeda virtual do bot).

Forma de utilização: `/finances register`

### Wealth
Com o comando Wealth, é possível ver o saldo da sua conta. O ID do usuário é capturado e a função `get_user_wealth()` o recebe como parâmetro. Por fim, o valor da conta é retornado ao usuário.

Forma de utilização: `/finances wealth`

### Work
Este comando serve para receber uma determinada quantidade de dinheiro diariamente. O valor da diária é obtida pela função  `get_current_wage()` e o núcleo do comando é representado pela função `work()`. Na resposta, são retornados o valor da diária e o saldo atual da conta.

Forma de utilização: `/finances work`

### Pix
Inspirado no sistema de transferência brasileiro, o `/finances pix` transfere uma determinada quantia de dinheiro para outra conta registrada. Vale ressaltar que o usuário deve ter saldo suficiente para realizar a transação, do contrário o bot retornará um alerta informando da falta de dinheiro. Caso a transação seja bem sucedida, o nome do remetente, o destinatário e a quantia transferida serão retornados.

O comando funciona a partir da função `transfer_money()`, que recebe 3 parâmetros, respectivamente: remetente, quantia e destinatário. Um detalhe importante é que a verificação do saldo da conta acontece no arquivo do próprio comando através do `if-else` e não na função.

Forma de utilização: `/finances pix {quantia} {para}`

### Dashboard
O comando dashboard retorna as informações sobre o sistema monetário do bot, isto é, o símbolo da moeda, o valor da diária e o índice de inflação. Não é necessário que o usuário se registre para acessar essa funcionalidade, tornando-o essencialmente prático de usar. Seu funcionamento utiliza todos as funções de consulta (`get_inflation()`, `get_current_wage()`, `get_currency_symbol()`) para retornar os dados.

Forma de utilização: `/finances dashboard`

### Inflation
Este comando ajusta a inflação da moeda, ou seja, a desvalorização dela. Simultaneamente, o valor da diária recebe um incremento para ser corrigido pela taxa inflacionária. Vale salientar que ao alterar para uma inflação alta demais, as diárias e as contas bancárias terão números altíssimos, tornando o sistema monetário um pouco caótico. 

Inserir uma inflação negativa irá reduzir a taxa atual e se o módulo dos números forem o mesmo (n e -n, 15 e -15) a taxa inflacionária será zero. Ao colocar o valor nulo, acontecerá algo semelhante a inflação será "cancelada". 

O núcleo desse comando é a função `inflation()`, que recebe a taxa (em porcentagem) mediante interação do usuário. É notório o conhecimento básico em porcentagem e de noções de economia básica para construir o sistema de inflação do Sungbot.

Forma de utilização: `/finances inflation {taxa}`

### Symbol
Esta funcionalidade altera o simbolo da moeda corrente, o caractere padrão é o símbolo do dólar "$". Essa ferramenta afeta todas as labels que contém do valor da moeda e o resultado do comando `/finances dashboard`, trazendo originalidade para a moeda. 

O `/finances symbol` funciona a partir da função `set_currency_symbol()`, responsável pela interação com o banco de dados, onde está armazenado o símbolo.

Forma de utilização: `/finances symbol {novo símbolo}`

## Operadores de banco de dados

### Consulta

#### Wealth: `get_user_wealth()`
A função `get_user_wealth()` é responsável por acessar o documento do usuário, através da coleção `Users` e acessar o documento nomeado pelo ID do usuário, posteriormente, obtêm-se o campo `credits`, onde está armazenado o saldo da conta.

#### Symbol: `get_currency_symbol()`
Responsável por retornar o símbolo atual da moeda, esta função contribui para a visualização de todas as labels dos comandos de consulta formatando os valores em notação monetária. O obtenção ocorre ao acessar a coleção `Settings` e acessar o documento `currencydata`, que contém o campo `symbol`.

#### Inflation: `get_inflation()`
Esta função retorna o valor atual da inflação da moeda corrente. A busca ocorre de maneira similar ao anterior, divergindo-se no campo-alvo, que neste caso é o `inflation`.

#### Wage: `get_current_wage()`
Para retornar o valor atual da diária, é indispensável o trabalho desta função. Assim como as duas funções anteriores, esta faz o uso do documento `currencydata`, onde está armazenado o valor da diária. 

### Alteradores

#### Work: `work()`
Função responsável por alterar o saldo da conta do usuário a partir do trabalho realizado. A lógica funciona alterando o campo `credits` do documento próprio do usuário para o valor da soma do saldo antigo e a diária do trabalho, funcionando junto com o `get_current_wage()`.

#### Symbol: `set_currency_symbol()`
Para alterar o símbolo da moeda corrente, é utilizada esta função. O valor do símbolo é obtido no documento `currencydata` e atualizado a partir do parâmetro passado.

#### Inflation: `inflation()`
Para o pleno funcionamento do comando `/finances inflation`, o valor da taxa é passado através dessa função. O valor da inflação é alterado no banco de dados, que pode ser lido mediante a função `get_inflation()`.

#### Pix: `transfer_money()`
Esta é a função mais complexa do grupo das alteradoras, pois atualiza dois documentos simultaneamente. A quantia especificada é subtraída do remetente da transação e adicionada ao destinatário, as subtrações e adições usam o valor anterior da conta (saldo atual +- quantia) como referência.

#### Register: `create_account()`
A maioria das funções explicadas anteriormente dependem primordialmente desta para funcionar, tendo em vista que ela cria o documento com o ID do usuário que aciona o comando `/finances register`. 

Primeiramente, a função verifica se o documento existe na coleção `Users`, caso sim, ele não criará a repartição. Do contrário, ele criará o documento com o campo `credits` de valor 0.
