# Comandos de Consulta
## Apresentação
Os comandos de consulta envolvem a obtenção de dados de qualquer natureza através de APIs ou bibliotecas. Nesse contexto, são comandos simples
de criar e utilizar por não conterem mais do que um método GET.

As requisições por meio da API são realizadas pela biblioteca nativa do Python conhecida por Requests, em todos os comandos de API, os dados tiveram
de ser convertidos no formato JSON para serem trabalhados dentro do código.

## Lista de Comandos de Consulta
### [Weather](https://github.com/Yuri3358/sungbot/blob/master/commands/weather.py)
O comando Weather é responsável por coletar dados meteorológicos através da API [Tomorrow.io](https://tomorrow.io). A interação 
retorna informações sobre a temperatura, a umidade, a velocidade dos ventos e a probabilidade de chuva de uma cidade.

A API requer um *token de autorização*, para consegui-lo, basta criar uma conta no site mencionado (através do Github ou Google)
e gerar o código. A credencial deve ser inserida em um arquivo .env sob o nome de `TOMORROW_TOKEN` (caso sensitivo).

Caso não consiga logar com o Github ou Google, a conta pode ser facilmente criada fornecendo email e senha adequados. A senha deve começar com letra maiúscula e ser alfanumérica, ou seja, composta por letras e números.

Forma de utilização: `/weather {cidade}`

***

### [Cepinfo](https://github.com/Yuri3358/sungbot/blob/master/commands/cep.py)
Esse comando retorna dados relevantes sobre o endereço inserido, obviamente o comando só localiza endereços brasileiros pois recebe
o Código de Endereçamento Postal (CEP) como argumento. As informações retornadas são as seguintes

- Endereço: retorna o tipo do logradouro (rua, avenida...) e o nome deste, é a parte principal do comando;
- Bairro ou distrito: embora na interação mostre apenas "bairro", ele mostrará o nome do distrito caso o CEP pertença à um;
- Cidade: o município pertencente ao CEP;
- Estado: representado pela sigla oficial;
- DDD: o Dígito de Discagem Direta da região do CEP também é retornado;
- Código IBGE: o Instituto Brasileiro de Geografia e Estatística (IBGE) cataloga todas as cidades brasileiras com um código de 7 dígitos, sendo o último verificador. 

A API utilizada para obter as informações é a [Awesomeapi](https://awesomeapi.com.br), ela é simples de usar e não requer quaisquer tokens de autorização. Entretanto há a ausência de mais opções, tendo em vista que ela só provê informações de cotação de moedas e de CEP.

Forma de utilização: `/cepinfo {cep}`

***

### [Img](https://github.com/Yuri3358/sungbot/blob/master/commands/images.py)
Este retorna imagens do Google a partir de um parâmetro de pesquisa, imagens consideradas inapropriadas são borradas pelo SafeSearch. As
imagens são retornadas em formato de páginas no Discord, tais páginas são formadas por botões que levam para a imagem anterior e posterior. As imagens são armazenadas em um array próprio contendo todas as imagens em formato de links, sendo renderizados pelo próprio Discord.

A API pertence ao site [Serpapi](https://serpapi.com), podendo também ser configurada para encontrar sites, bastando selecionar as chaves certas do grande dicionário retornado pela requisição. O seu uso requer um token de autenticação, que pode ser facilmente obtido logando no site com uma conta Github ou Google. O plano gratuito suporta até 100 requisições mensais, limite podendo ser expandido para 5000 pesquisas por $50,00 (cinquenta dólares) mensais. 

O token de acesso à API deve ser colocado no arquivo .env sob o nome de `SERPAPI_TOKEN` e no formato string (aspas simples ou duplas), quaisquer inadequações resultará em um erro de acesso não autorizado. 

O comando Img é, de longe, o mais complexo da categoria de consulta, pois teve de ser aplicada uma manipulação de listas e dicionários melhor trabalhada. É possível dizer que este comando é o carro-chefe da categoria *Consultas*.

Forma de utilização: `/img {pesquisa}`

***

### [Dólar](https://github.com/Yuri3358/sungbot/blob/master/commands/currencyrates.py)
Este comando converte Dólar Americano para Real Brasileiro, caso nenhum parâmetro seja passado, ele apenas retorna a cotação atual da moeda. A API utilizada para este comando é a mesma do `/cepinfo`.

A resposta da API contém (não limitado ao) os maiores e menores valores do dólar na semana e a data que a requisição foi realizada em formato `YYYY-MM-DD HH:MM:SS`. A saída do comando também é formatada em Embeds, melhorando a organização das informações obtidas.

Forma de utilização: `/dolar [quantia]`

***

### [Whois](https://github.com/Yuri3358/sungbot/blob/master/commands/whois.py)
O comando Whois retorna alguns dados sobre um domínio da World Wide Web, o site pode ser informado sem o protocolo de segurança (http://). Os dados retornados são os seguintes:

- Nome do domínio: nome registrado do site, se houver mais de 1 nome, serão retornados em forma de array.
- Data de criação: data de registro do domínio no formato `YYYY-MM-DD HH:MM:SS`;
- País de registro: o país que o domínio foi oficialmente registrado;
- Cidade de registro: localização mais especifica do domínio.

Obs.: em alguns domínios é possível ver os termos `DATA REDACTED` e `None` em alguns dados. O primeiro significa que o domínio não disponibiliza a informação publicamente, já o segundo significa que a informação não foi registrada.

O comando não funciona a partir de uma API como os outros comandos de consulta, mas através da biblioteca `python-whois`. A biblioteca não requer tokens de autorização e pode ser utilizada facilmente. As informações são retornadas em forma de dicionário (objetos Python).

Forma de utilização: `/whois {site}`

***

### [Userinfo](https://github.com/Yuri3358/sungbot/blob/master/commands/userinfo.py)
Este comando retorna informações sobre um usuário do Discord independentemente do indivíduo estar no servidor ou não. O alvo pode ser referenciado pelo ID e menção. O ícone de perfil, a data de criação da conta (junto a contagem em anos) e o nome de usuário são os dados retornados pelo comando. 

A intenção principal desse comando é obter informações de uma conta que você não compartilha um espaço em comum (servidor, grupos ou DMs), porém como citado anteriormente, é possível fazer a consulta com pessoas próximas, ou até do próprio autor da interação.

Forma de utilização: `/userinfo {id do usuário | menção}`

*** 

### [Icon](https://github.com/Yuri3358/sungbot/blob/master/commands/icon.py) 
É possível dizer que o comando Icon é uma versão simplificada do `/userinfo`, pois esse retorna somente o ícone de perfil. A intenção desse comando é obter de forma enxuta somente a foto que o usuário está usando no momento, evitando o excesso de informações dispensáveis.

Caso nenhum usuário seja passado, o ícone do autor do comando será retornado normalmente. Assim como o comando `/userinfo`, é possível obter o avatar de contas que não estão no servidor.

Forma de utilização: `/icon [id do usuário | menção]`

***

### [Ping](https://github.com/Yuri3358/sungbot/blob/master/commands/latency.py)
Assim como o anterior, o comando `/ping` funciona a partir da biblioteca discord.py. Este comando mede, em milissegundos, o tempo que o usuário leva para receber uma resposta do bot.

Forma de utilização: `/ping`

### [Color](https://github.com/Yuri3358/sungbot/blob/master/commands/color.py)

O `/color` é um comando útil para saber qual a cor de um código hex (referência universal para qualquer cor vísivel). Para utilizar, basta inserir o hex (com ou sem a hastag (#) e ver a cor retornada. Saber a cor de um hex é útil em várias aplicações como design de sites, colorização de cargos e embeds.

Diferente dos citados anteriormente, este comando não trabalha com solicitações de API utilizando o requests ou as funções embutidas do Discord.py. A obtenção da imagem gerada é por meio de uma URL pronta que necessita apenas passar o hex e as dimensões da imagem. Desse modo, o Discord se responsabiliza pela apresentação da imagem.

Forma de utilização: `/color {hex_code}`
