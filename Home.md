# The Sungbot Wiki (A Wiki Sungbot)
## Apresentação
Esta é a wiki oficial do Projeto Sungbot, aqui você encontrará maiores detalhes sobre cada funcionalidade do bot. Essa produção é destinada para usuários curiosos e desenvolvedores que desejam fazer fork deste repositório.

## Comandos
O Sungbot provê de comandos úteis que facilitam o cotidiano dos usuários do Discord, além de entretê-los e informá-los. Para facilitar a catalogação, as funcionalidades foram dividas em 5 categorias:

- Consulta: comandos responsáveis por retornar informações de quaisquer natureza para o autor da interação;
- Economia: representa o sistema monetário do bot, responsáveis pela utilização da moeda virtual do mesmo;
- Jogos: servem para entreter os usuários com interações com o bot, são jogos simples de jogar;
- Matemática: categoria que engloba as funcionalidades que interagem com matemática, como gráficos e cálculos;
- Servidor: envolvem a configuração do servidor.

### Legendas
As seções de comandos possuem alguns símbolos para reduzir o excesso de texto na tela, principalmente para desenvolvedores de bots mais experientes, contudo, a compreensão destes marcadores não requer tempo e estudo aprofundado.

- Colchetes [ ]: os colchetes são utilizados para denotar parâmetros opcionais em comandos, isto é, argumento cuja a falta não compromete o funcionamento do comando;

- Chaves { }: as chaves representam argumentos obrigatórios, ou seja, caso não sejam passados, o comando não funcionará.

## Dependências
Para executar alguns comandos, o Sungbot requisita algumas variáveis de ambiente, que estão organizadas em dois arquivos: `.firebase_credentials.env` e o `.env`, ambos localizados na raíz do projeto (mesmo local que o `main.py`)

- `.firebase_credentials.env`: arquivo que contém todos os dados considerados privados do certificado de autorização JSON do firebase, tal certificação pode ser obtida no [site](https://firebase.google.com) na seção de configurações do projeto. No arquivo, as variáveis devem ser nomeadas com os nomes das chaves da imagem.

<img src="https://i.imgur.com/nhdMifz.png" width="480px" height="250px">

- `.env`: aqui se localiza o token do bot e os das APIs mencionadas na seção de [Consulta](https://github.com/Yuri3358/sungbot/wiki/Consulta). Além disso, o arquivo também comporta o código de acionamento do [M.A.D](https://github.com/Yuri3358/sungbot/wiki/Servidor#modo-de-autodestruição). As variáveis devem ser nomeadas conforme a imagem abaixo.

![pilot_naming](https://i.imgur.com/ctOJZEg.png)

###
